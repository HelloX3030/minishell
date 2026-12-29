# minishell

A small bash-like shell in C. It tokenizes and parses the input itself, then runs it with `fork`, `execve`, pipes and file descriptor redirection. Built as a two-person project at 42 Heilbronn.

## Features

- Pipes: `ls | grep .c | wc -l`
- Redirections: `<`, `>`, `>>` and heredoc `<<`
- `&&`, `||` and grouping with parentheses: `(make && ./test) || echo failed`
- Environment variables and `$?`
- Single and double quotes
- Wildcards `*` in the current directory
- Built-ins: `echo -n`, `cd`, `pwd`, `export`, `unset`, `env`, `exit`
- Ctrl-C, Ctrl-D and Ctrl-\ behave like in bash
- History via readline

## Build and run

Requires `readline`.

```sh
make
./minishell
```

## How it works

```
input ──► tokens ──► expressions ──► expansion ──► execution
          quotes      pipes, &&, ||    $VAR, $?, *     fork / execve
          operators   groups ( )       quote removal   built-ins in-process
                      redirections                     heredocs before pipes
```

```
src/token/         tokenizer: words, operators, quotes, groups
src/expressions/   builds the expression tree
src/expansions/    environment variables and wildcards
src/redirections/  <, >, >>, heredoc, saving and restoring fds
src/exec/          execution of pipelines and built-ins
src/builtins/      echo, cd, pwd, export, unset, env, exit
src/signals/       signal handling
```

## Authors

- [lseeger](https://github.com/HelloX3030): <!-- e.g. tokenizer and parser -->
- [lkubler](https://github.com/lkubler): main loop, built-ins (cd, exit, echo), environment, running external commands
