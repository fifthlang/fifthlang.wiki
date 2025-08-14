# Contributing

We’re excited to welcome contributors at all levels. This page covers expectations, setup, workflow, and areas to help.

## Code of conduct

Be kind. Assume good intent. Prefer clear, actionable feedback. Help people learn.

## License

- GPL-3.0-only (see LICENSE in repo)

## Setup

- See [[Getting Started]] for environment and build steps
- Ensure .NET SDK 8 and make (optional)

## Workflow

1) Fork and clone aabs/fifthlang
2) Create a feature branch
3) Run generator and build:
   - make run-generator
   - make build-all
4) Add or update tests in test/ast-tests first
5) Implement changes in src/*
6) Run tests: make test
7) Open a PR with:
   - What changed and why
   - Any syntax/semantic updates
   - Before/after examples

## Style and quality

- Keep changes focused and small
- Prefer adding tests alongside code changes
- Maintain clear commit messages
- Use meaningful names and comments in grammar and visitors

## Good first issues and areas

- Improve parser error messages
- Expand operator coverage and edge cases
- Enhance type annotation rules (division, mixed types, unknowns)
- Flesh out list literals/comprehensions
- Add more end-to-end IL validation cases

## Discuss and align

- Open an issue to propose syntax or design changes
- Share small snippets when discussing grammar
- Encourage incremental changes; we iterate quickly

## Local tips

- If generated files go missing, run make run-generator
- If build fails on SDK, check that dotnet --version matches 8.x (global.json)
- Tests print useful diagnostics—scan failures for operator or type names
