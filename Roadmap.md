# Roadmap (April 2026)
<img width="1510" height="704" alt="image" src="https://github.com/user-attachments/assets/59f29874-6109-4a89-a295-c7764d958712" />

# Roadmap (August 2025)

High-level direction and milestones for fifthlang. See [[Next Steps]] for the raw, tactical list.

## Near-term (0-3 months)

- [x] Solidify grammar around:
  - [x] function declarations, params, return types
  - [x] if/else, while, assignment, var decl
  - [x] member access, calls
- [x] Extend operator coverage and precedence tests
- [x] Improve error reporting (lexer/parser) and diagnostics
- [x] Strengthen TypeAnnotationVisitor rules and messaging
- [x] Expand list literals and comprehension semantics
- ~~Add more end-to-end IL tests, including varied return types~~

  (IL generation pipeline dropped in favour of Roslyn backend)

## Mid-term (3-6 months)

- [x] Class and property definitions end-to-end
- [x] Destructuring patterns in parameters stabilized
- Collections beyond lists (maps/sets) design
- [x] Module system and imports sketch
- [-] Basic stdlib surface (fifthlang.system)

## Longer-term

- Type inference beyond simple promotions
- [x] Pattern matching constructs
- Interop story and FFI groundwork
- [x] Optimizations in IL generation (through Roslyn)

## How to influence the roadmap

- Open issues with proposals and small examples
- Contribute tests that capture desired behavior
- Join discussions on syntax and semantics
