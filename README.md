# NanoGen: a front end for a subset of C

A lexer, parser and semantic checker for a small subset of C, written in Lex and Yacc. It reads a C file and reports lexical, syntax and type errors. It does not generate code.

| Stage | Folder | What it does |
|---|---|---|
| Lexical analysis | `Lexical Analysis/` | Tokenises C source and builds a hashed symbol table of identifiers and constants |
| Syntax analysis | `Syntax Analysis/` | LALR parser (Yacc) for the grammar in `Grammar.txt`: functions, declarations, `if`, `while`, `for`, `printf`, arrays |
| Semantic analysis | `Semantic Analysis/` | Identifier and function tables; reports type mismatches in expressions and assignments, undeclared variables, arithmetic on `char`, and wrong argument counts or types in function calls |

## Run

```bash
cd "Semantic Analysis"
lex semanticAnalysis.l && yacc -d semanticAnalysis.y
gcc y.tab.c lex.yy.c -o nanogen
./nanogen
```

It reads the program from `input.txt` in the repository root. `test1.c` to `test6.c` are sample programs to copy into it.

## Limits

It covers a subset of C only. Preprocessor lines are skipped, and the grammar has no structs, pointers or `switch`. It stops at the first type error.
