# minishell: architecture and internals

This document explains how minishell turns a line of text into running processes: the data structures, the order of the stages, and which file does what. It is written for anyone who wants to read, change or evaluate the code. For build and usage, see the [README](../README.md).

- [Overview](#overview)
- [Source map](#source-map)
- [Stage 1: reading a complete line](#stage-1-reading-a-complete-line)
- [Stage 2: tokenizing](#stage-2-tokenizing)
- [Stage 3: syntax checking and subshells](#stage-3-syntax-checking-and-subshells)
- [Stage 4: execution by recursive descent](#stage-4-execution-by-recursive-descent)
- [Lazy parsing: only what will run](#lazy-parsing-only-what-will-run)
- [Stage 5: from command text to argv](#stage-5-from-command-text-to-argv)
- [Redirections and heredocs](#redirections-and-heredocs)
- [Pipes and process management](#pipes-and-process-management)
- [Builtins](#builtins)
- [Environment and global state](#environment-and-global-state)
- [Signals](#signals)
- [Exit status reference](#exit-status-reference)
- [Error messages](#error-messages)
- [Scope](#scope)

---

## Overview

![The life of one command line](article/png/03-pipeline.png)

```
main()                          src/minishell.c
 └─ read_line()                 src/read_line.c         prompt loop
     └─ controll_line()         src/controll_line.c     one line, start to finish
         ├─ complete_line()     src/complete_line.c     ask for more input if needed
         ├─ check_line()        src/controll_line.c     balanced parentheses
         ├─ tokenize()          src/tokenize/            flat token list
         ├─ check_tokenize()    src/tokenize/            syntax rules + subshell lists
         ├─ get_fds()           src/tokenize/            attach file names to redirections
         └─ operator()          src/executer/            recursive execution
```

There is no separate abstract syntax tree. The tokenizer produces a linked list in which every subshell `( … )` is already folded into one token that holds its own sub-list (`down`). The executor then works on ranges `[front, back]` of that list and finds the structure (operators, pipes, redirections) as it recurses. The list plus its `down` pointers is the tree.

## Source map

| Area | Files | Responsibility |
|---|---|---|
| Entry and loop | `minishell.c`, `read_line.c`, `controll_line.c`, `complete_line.c` | Copy the environment, bump `SHLVL`, run the prompt loop, complete unfinished lines |
| Tokenizer | `tokenize/tokenizer.c`, `tokenizer2.c`, `tokenize_checker.c`, `tokens_controll.c` | Build and check the `t_lsttoken` list |
| Word parsing | `tokenizer/*.c` | Build `t_arguments` lists from command text: quotes, separators, variables, joining |
| Expansion | `expander/expand_line.c`, `expander/tilde_expand.c`, `wild_cards.c`, `wild_cards_tools.c` | `$VAR`, `$?`, `~`, `*` |
| Redirections | `parsing_tools/redirections_parser_tools.c`, `herdoc_parser_tools*.c`, `executer/red_call_tools.c` | File names, heredoc delimiters, opening files |
| Executor | `executer/priorities_call*.c`, `parse_cmd.c`, `cmd_executer*.c`, `cmd_signals.c` | Recursive descent, `PATH` lookup, `fork`/`execve`, exit status |
| Builtins | `builtin/*.c`, `executer/builtin_executer*.c` | `echo cd pwd export unset env exit` |
| State | `getters_setters*.c`, `include/structs.h` | Environment list, `PATH`, `HOME`, `PWD`, global `g_glb` |
| Signals | `signal/sig.c`, `signal/signal.c` | Handlers for prompt, heredoc and running commands |

All type and flag definitions are in `include/structs.h` and `include/dictionary.h`.

## Stage 1: reading a complete line

`read_line()` loops on `readline(READLINE)`. An empty line is skipped. `NULL` (Ctrl-D) prints `exit`, frees everything through `set__get_option_variables(0, FREE)` and exits with the last status. Every non-empty line is added to the history after it is handled.

`complete_line()` scans the line once, tracking quote state, and asks for more input while the line is unfinished:

| Unfinished because | Prompt shown | What is appended |
|---|---|---|
| Open `"` | `dquote>` | `\n` + next line |
| Open `'` | `quote>` | `\n` + next line |
| Ends with `&&` | `cmdand>` | space + next line |
| Ends with `\|\|` | `cmdor>` | space + next line |
| Ends with `\|` | `pipe>` | space + next line |

It calls itself again after each append, so `ls |` then `grep "a` then `b"` is completed in two more rounds. Ctrl-D at one of these prompts prints `unexpected end of file` and drops the line.

`check_line()` then rejects a `)` without a matching `(` (or the reverse) outside quotes, using `close_parenthise()`.

## Stage 2: tokenizing

![Tokens are windows on the line](article/png/04-tokens.png)

```c
typedef struct s_token {
    int         type;   /* one t_etoken bit */
    char        *line;  /* the whole input line, shared */
    int         start;  /* offset of the first character */
    int         len;    /* number of characters */
    t_lsttoken  *down;  /* subshell body, or the file name of a redirection */
} t_token;
```

A token never copies text: it is a window `(start, len)` on the original line. `tokenize(line, endline, i)` walks from `i` to `endline` and tries, in order:

| Function | Matches | Token type |
|---|---|---|
| `quote_token` | `"…"` or `'…'` | `E_DQUOTE`, `E_QUOTE` (quotes included in the window) |
| `subsh_token` | `( … )` up to the matching `)` | `E_SUBSH` (window is the inside) |
| `operator_token` | `&&`, `\|\|`, `\|` (a single `&` is a syntax error) | `E_AND`, `E_OR`, `E_PIPE` |
| `red_right_token` | `>>`, `>` | `E_APPEND`, `E_OUTRED` |
| `red_left_token` | `<<`, `<>`, `<` | `E_HEREDOC`, `E_INRED \| E_IOUTRED`, `E_INRED` |
| `str_token` | any other run of characters, then a run of spaces | `E_STR`, then one `E_SPACE` |

Token types are bit flags (`E_SUBSH = 1 << 0` up to `E_IOUTRED = 1 << 14`), so a test such as `type & (E_AND | E_OR | E_PIPE)` checks a whole class in one expression.

## Stage 3: syntax checking and subshells

`check_tokenize()` first runs `a_check()` on the list:

- The line may not start with `&&`, `||` or `|`.
- A redirection must be followed (after one optional space) by a word, a quoted word or nothing else; otherwise the next token is reported.
- `&&`, `||` and `|` may not be directly followed by another of them.
- A command word or redirection may not be followed by `( … )` before the next operator (`echo (ls)` is an error).

Then, for every `E_SUBSH` token, it calls `tokenize()` again on the same line between `start` and `start + len`, checks that list the same way, and stores it in `down`. Nested parentheses produce nested lists.

`get_fds()` walks the list (and every subshell list). For each redirection it skips one `E_SPACE`, takes the following run of `E_STR`, `E_QUOTE` and `E_DQUOTE` tokens, marks them `E_EMPTY`, and hangs one `E_FD_NAME` token covering that run on the redirection's `down`. `> "my file"` and `>my"file"` both become one file-name token.

Any failure calls `panic()`, which prints `minishell: syntax error near unexpected token : …` and sets `$?` to 258, and the line is dropped.

## Stage 4: execution by recursive descent

![Execution is a recursive descent](article/png/05-recursive-descent.png)

Every executor function takes a range `[front, back]` of the token list and a `t_components` value:

```c
typedef struct s_components {
    int           infile;     /* fd to use as stdin  */
    int           outfile;    /* fd to use as stdout */
    int           close_red;  /* fd this level opened and must close */
    int           stuck;      /* the other end of the current pipe */
    unsigned int  is_pipe:1;  /* running inside a pipeline */
    int           *fd;        /* the current pipe pair */
} t_components;
```

`t_components` is passed **by value**, so each level can change `infile` or `outfile` for the commands below it without affecting its siblings. The levels, in `executer/priorities_call.c`, are tried from the loosest binding to the tightest:

| Level | Looks for (outside parentheses, because those are already single tokens) | Then |
|---|---|---|
| `operator()` | The **last** `&&` or `\|\|` in the range (`last_operaotr()`) | Run the left range with `operator()`. Run the right range only if `$? == 0` for `&&`, or `$? != 0` for `\|\|`. |
| `pipe_()` | The **first** `\|` | `pipe_call()`: see [Pipes](#pipes-and-process-management). |
| `redirection()` | The first `>`, `>>`, `<`, `<<` | Open it with `get_red()`, mark the token `E_EMPTY`, call `redirection()` again on the same range with the new fds. Close the fd afterwards. |
| `subsh()` | An `E_SUBSH` token | `fork()`; the child runs `operator()` on the `down` list and exits with its status; the parent waits. |
| `exec_call()` | Nothing left | Turn the range back into text and run it (see Stage 5). |

Splitting at the last `&&`/`||` and evaluating the left side first makes `a && b || c` behave as `(a && b) || c`, which is how bash groups them: left to right, equal precedence. Because a redirection marks itself `E_EMPTY` and the next call sees the updated `t_components`, every file in `cmd > a > b` is opened (and created) and the last one wins, as in bash.

## Lazy parsing: only what will run

![Left side, right side](article/png/06-left-right.png)

Only tokenizing and syntax checking (Stages 2 and 3) cover the whole line. Everything that depends on the environment or the file system is done when the executor reaches a command, never before:

| Work | Done in | When |
|---|---|---|
| Build words, split on spaces | `exec_call()` → `get_argument()` | The command is about to run |
| Expand `$VAR`, `$?`, `~` | `transform_args()` → `expand_line()` | Same |
| Match `*` | `wild_cards()` | Same |
| Open `<`, `>`, `>>` files | `redirection()` → `get_red()` | The redirection's range is executed |
| Read a heredoc | `get_red()` → `read_heredocs()` | Same |

`operator()` runs the left range, then decides from `$?` whether to call itself on the right range at all. A right side that is skipped (`&&` after a failure, `||` after a success) is never visited, so none of the work above happens for it:

```
minishell$ false && cat << EOF        # no heredoc prompt
minishell$ true || echo $HOME > /nope/x   # no error, nothing opened
```

![Parse only what will run](article/png/07-lazy-parsing.png)

Side effects of this design: `$?` used on the right side is always the left side's final status; and unlike bash, a heredoc in a skipped branch is not read.

For `|`, both sides always run; see [Pipes](#pipes-and-process-management).

## Stage 5: from command text to argv

![From a word to argv](article/png/09-arguments.png)

`exec_call()` rebuilds the command text from the non-empty tokens of the range (`get_lenght()` + `get_line()`), then builds a second, finer list:

```c
typedef struct s_arguments {
    char                 *str;
    unsigned short       q:1;
    unsigned short       type:6;   /* QUOTE, IS_STR, IS_VARIABLE, DQUOTE, IS_SEPARTOR, IS_FILE */
    struct s_arguments   *down;    /* contents of a quoted part */
    struct s_arguments   *next;
} t_arguments;
```

| Step | Function | Effect |
|---|---|---|
| 1 | `get_arguments()` | Split on quotes: plain text becomes `IS_STR`; `"…"` and `'…'` become `DQUOTE` / `QUOTE` nodes whose text sits in `down`. |
| 2 | `merge_arguments()` | Split plain text on spaces; spaces become `IS_SEPARTOR` nodes. |
| 3 | `tokenize_variables()` | Cut `$NAME` and `$?` out of plain text and out of `DQUOTE` contents (not `QUOTE`) into `IS_VARIABLE` nodes. |
| 4 | `expand_line()` | Replace each variable with its value (`is_env_var()`); the value is split on spaces again (`args_cat()`). Expand a leading `~`. |
| 5 | `wild_cards()` | Replace an unquoted word containing `*` with one `IS_FILE` node per matching entry of the current directory (hidden files only if the pattern starts with `.`). A pattern with no match stays as it is. |
| 6 | `args_join()`, `args_move_down()`, `args_join_down()` | Glue pieces that touch (no separator between them) into one word, so `"hi $USER"'!'` becomes one argument. |

`is_builtin()` checks the first word. Builtins receive the argument list directly; other commands get `get_path()` (a `/` in the name means use it as is, otherwise search `PATH`) and an argv from `args_to_cmd_dstr()`, then `cmd_executers()` forks.

## Redirections and heredocs

`get_red()` (`executer/red_call_tools.c`) handles one redirection:

| Token | `open()` flags | Field changed |
|---|---|---|
| `<` | `O_RDONLY` | `infile` |
| `>` | `O_CREAT \| O_TRUNC \| O_WRONLY`, `0644` | `outfile` |
| `>>` | `O_CREAT \| O_APPEND \| O_WRONLY`, `0644` | `outfile` |
| `<<` | temp file, see below | `infile` |

The file name goes through the same expansion as arguments (`transform_filename()`). If `*` matches more than one file, the shell prints `ambiguous redirect`. If `open()` fails, it prints the file name and `strerror`, sets `$?` to 1 and the command does not run.

Heredoc (`parsing_tools/herdoc_parser_tools*.c`):

1. `skip_q_hrdc_delim()` removes quotes from the delimiter and records whether there were any (`q`).
2. `read_heredocs()` opens `/tmp/.heredoc_<n>` (a counter makes each name unique), and reads lines with the `Heredoc>` prompt until a line equals the delimiter or Ctrl-D.
3. If the delimiter was not quoted, each line is expanded with `her_expand()` (variables only).
4. The file is closed, reopened read-only, **unlinked**, and the descriptor is returned as `infile`. The data lives until the descriptor is closed, and no file is left in `/tmp`.

## Pipes and process management

![Wiring a pipeline](article/png/08-pipes.png)

`pipe_call()` (`executer/priorities_call_helper.c`), for `left | rest`:

1. `pipe(fd)`.
2. Run `left` through `redirection()` with `outfile = fd[1]` and `is_pipe = 1`. `cmd_executers()` forks and, because `is_pipe` is set, returns the pid without waiting.
3. Close `fd[1]` in the parent, and the read end of the previous pipe if there is one.
4. Run `rest` through `pipe_()` with `infile = fd[0]`. If `rest` has another `|`, this recurses.
5. Close `fd[0]`. At the last command of the pipeline, `waitpid()` that pid and set `$?` from it (`cmd_sig_check()`), then `wait()` until no children are left.

In the child, `child()` `dup2()`s `infile` to 0 and `outfile` to 1, closes both ends of the pipe, builds a fresh `envp` from the environment list (`child_vars()`) and calls `execve()`. If `execve()` fails, `child_exit()` maps `errno` to an exit code: `ENOENT` → 127, `EACCES` / `ENOTDIR` → 126.

## Builtins

| Builtin | File | Notes |
|---|---|---|
| `echo [-n]` | `builtin/echo.c` | `skip_echo_option()` accepts repeated `-n` / `-nnn` flags |
| `cd [dir]` | `builtin/cd.c`, `tt_cd_tools.c` | Updates `PWD` and `OLDPWD`; handles a deleted current directory with the bash `getcwd` message |
| `pwd` | `builtin/pwd.c` | Uses the stored `PWD` when `getcwd()` fails |
| `export [name[=value]]` | `builtin/export.c` | Without arguments prints the sorted list (`sort_list()`) in `declare -x` form |
| `unset name…` | `builtin/tt_unset.c` | Removes from the environment list |
| `env` | `builtin/env.c` | Prints the environment list; any argument is refused with status 127 |
| `exit [n]` | `builtin/exit.c` | Numeric check, `numeric argument required`, `too many arguments` |

A builtin runs in the shell process, so `cd` and `export` change the shell itself. Inside a pipeline (`g_glb.is_pipe`), `builtin()` forks first so the builtin cannot block or change the parent, like bash.

## Environment and global state

The environment is copied at start-up into a `t_list` of `NAME=value` strings (`env_dup()`), and `SHLVL` is incremented (`adjust_shlvl()`). It is reached through a single accessor with static storage:

```c
void *set__get_option_variables(void *env, int option);
/* SET, SET|SET_PWD, GET|GET_ENV, GET|GET_PATH, GET|GET_HOME, GET|GET_PWD, FREE */
```

The one global, `t_globe g_glb`, holds what signal handlers and the main loop must share: `exit_val` (`$?`), `in_cmd` and `ctrl_c` (heredoc interruption), `is_sig`, `is_pipe`, and `out` (the output fd for builtins).

## Signals

![Signal handlers](article/png/10-signals.png)

| Moment | Installed by | Ctrl-C | Ctrl-\ |
|---|---|---|---|
| Waiting at the prompt | `sig_handl()` before every `readline()` | New line and empty prompt via `rl_on_new_line`, `rl_replace_line`, `rl_redisplay`; `$?` = 1 | Ignored |
| Typing a heredoc | `sig_here()` | `rl_event_hook` + `rl_done` end `readline()`; temp file unlinked; command cancelled; `$?` = 1 | Ignored |
| Running a command | `sig_exec_init()` after `fork()` | Child is killed; parent sets `$?` = 130 | Child quits; `$?` = 131 |

`rl_catch_signals = 0` stops readline from installing its own handlers. Children get default handlers back because `execve()` resets caught signals.

## Exit status reference

| `$?` | When |
|---|---|
| 0 | Success |
| 1 | Builtin error, failed redirection, Ctrl-C at the prompt or in a heredoc |
| 126 | Found but not executable, or a directory |
| 127 | Command not found, or `.` / `..` given as a command |
| 130 | Command killed by Ctrl-C |
| 131 | Command killed by Ctrl-\ |
| 258 | Syntax error |

## Error messages

All prefixes are defined in `include/dictionary.h` (`ERR_CMD`, `ERR_FILE`, `ERR_SNTX`, `ERR_AMBGIS` …) and written to stderr.

## Scope

These are design choices, listed so readers know where minishell's scope differs from bash:

- `;`, `\` escapes, `&` background jobs and job control are not supported (not required by the subject).
- Heredocs are read when the executor reaches them, not all before the line starts running as bash does. In `cat << A | cat << B`, both are still read in order, but a command before them may already have started.
- Wildcards only match in the current directory (`*.c`, not `src/*.c`).
- `readline()` is required, and minishell refuses to start when stdin is not a terminal (`isatty()`).
