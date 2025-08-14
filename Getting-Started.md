# Getting Started

This page helps you clone, build, run tests, and try fifthlang locally. It assumes macOS, .NET 8, and a terminal.

## Prerequisites

- .NET SDK 8 (global.json pins to 8.0.118)
- Make (optional, recommended)

Verify your SDK:

```fish
# Should print 8.0.x (global.json pins 8.0.118)
dotnet --version
```

## Clone

```fish
git clone https://github.com/aabs/fifthlang
cd fifthlang
```

## Build and test

Using Make (preferred):

```fish
make build-all
make test
```

Or using dotnet directly:

```fish
dotnet restore fifthlang.sln
dotnet build fifthlang.sln
dotnet test test/ast-tests/ast_tests.csproj
```

## Generate AST code

Some generated code is produced by the AST generator step:

```fish
make run-generator
```

This executes:

```fish
dotnet run --project src/ast_generator/ast_generator.csproj -- --folder src/ast-generated
```

## Quick smoke test

There are end-to-end tests that parse Fifth code and emit IL. For example, this is tested:

```text
main():int{return 42;}
```

Run the full test suite:

```fish
make test
```

## Project layout

- src/parser — ANTLR grammar and parser
- src/ast-model, src/ast-generated — AST definitions + generated nodes
- src/ast_generator — AST code generator tool
- src/compiler — compilation pipeline and phases
- src/code_generator — IL emission
- test/ast-tests — unit and integration tests

## Troubleshooting

- dotnet version mismatch: ensure your SDK is 8.x (global.json sets 8.0.118)
- Make missing: use dotnet commands directly
- Build fails on generated files: run make run-generator before building

## Next steps

- Read the [[Language Guide]] and skim [[Examples]]
- Visit [[Architecture]] for the compiler flow
- Pick an issue or idea from [[Roadmap]] or GitHub Issues
- See [[Contributing]] for workflow and code style
