# wacig — Monkey Language Interpreter in Go

This repository contains a tree-walking interpreter and interactive REPL for the **Monkey** programming language, written in Go as a single `package main` at the repository root. It is based on the initial interpreter baseline (`00`) from Thorsten Ball's *Writing A Compiler In Go* (see [CODE_README.md](CODE_README.md)).

## What It Does

Reads Monkey source code line-by-line in a REPL, runs it through a lexer, recursive-descent Pratt parser, and tree-walking evaluator, and prints each evaluated result.

### Language Features

- **Types:** integers, booleans, strings, arrays, hashes (with integer, boolean, and string keys), `null`, and first-class functions/closures
- **Syntax:** `let` bindings, `return` statements, `if`/`else` expressions, `fn` literals, array/hash indexing, and prefix/infix operators (`+`, `-`, `*`, `/`, `!`, `<`, `>`, `==`, `!=`)
- **Built-in functions:** `len`, `puts`, `first`, `last`, `rest`, `push`

## Project Layout

| File(s) | Purpose |
| --- | --- |
| `main.go`, `repl.go` | Entry point and interactive REPL loop |
| `token.go` | Token types, keywords, and identifier lookup |
| `lexer.go`, `lexer_test.go` | Tokenizer for Monkey source input |
| `ast.go`, `ast_test.go` | AST node definitions |
| `parser.go`, `parser_test.go`, `parser_tracing.go` | Pratt parser and optional tracing helpers |
| `object.go`, `object_test.go`, `environment.go` | Runtime object types, hash keys, and lexical environments |
| `evaluator.go`, `evaluator_test.go`, `builtins.go` | Tree-walking evaluator and built-in functions |
| `go.mod` | Go module definition (`module monkey`) |

## Usage

### Run

Start the interactive Monkey REPL:

```sh
go run .
```

Or build a binary and run it:

```sh
go build -o monkey .
./monkey
```

### Format

Format all Go source files:

```sh
gofmt -w .
```

Or check which files need formatting without modifying them:

```sh
gofmt -l .
```

### Test

Run all unit tests:

```sh
go test ./...
```

Run tests with verbose output:

```sh
go test -v ./...
```

## License

See [LICENSE](LICENSE) and [CODE_README.md](CODE_README.md) for license and attribution details.
