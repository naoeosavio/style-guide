---
name: style-guide
description: >
  Enforces this project's coding style guide — naming, formatting,
  80-char/600-line limits, LF endings, single-responsibility functions,
  exhaustive branching, error handling, code reuse, file layout, import
  order, and test/proof structure — across TypeScript, Rust, C, Lua, and
  Bend. Also requires the ASD-STE100 writing rules, in the user's language,
  for all comments, docs, commit messages, and error messages. YOU MUST
  consult this skill, without being asked, before writing, editing,
  reviewing, or refactoring ANY code in these languages, no matter how small
  — a one-line fix, a renamed variable, boilerplate, or a full module all
  count — and before writing any comment or documentation, even if the user
  never says "style guide" or "conventions." Do not output TypeScript, Rust,
  C, Lua, or Bend code before reading this skill and the matching language
  reference file — these rules are not the language's defaults.
---

# Style Guide

Apply these rules to all code. Then read the language-specific reference file
for additional conventions:

| Language   | Reference file               |
|------------|-------------------------------|
| TypeScript | `references/typescript.md`   |
| Rust       | `references/rust.md`         |
| C          | `references/c.md`            |
| Lua        | `references/lua.md`          |
| Bend       | `references/bend.md`         |

Read only the file that matches the current language. If the task spans multiple
languages, read all relevant files.

---

## Universal Naming Conventions

| Element              | Convention         | Example                        |
|----------------------|--------------------|---------------------------------|
| Variables            | `snake_case`       | `player_score`                 |
| Functions / methods  | `snake_case`       | `calculate_score()`            |
| Classes              | `CamelCase`        | `PlayerCharacter`              |
| Type definitions     | `CamelCase`        | `GameState`, `PlayerData`      |
| Interfaces           | `CamelCase`        | `PlayerData`                   |
| Module imports       | `CamelCase`        | `import * as GameLogic from …` |
| Constants            | `UPPER_SNAKE_CASE` | `MAX_PLAYERS`                  |
| Source files         | `snake_case`       | `game_state.ts`                |

### Booleans

Always prefix boolean variables and return types with:
`is_`, `has_`, `can_`, `should_`

```
is_active     has_ammo     can_jump     should_respawn
```

### Ignored variables

Prefix with `_` to signal intentionally unused:

```
_unused    _err    _result
```

---

## Universal Formatting

| Setting           | Value                    |
|--------------------|--------------------------|
| Line endings      | LF (`\n`) — never CRLF   |
| Indent style      | spaces (never tabs)      |
| Indent width      | 2 spaces                 |
| Max line width    | 80 characters            |
| Max file length   | 600 lines                |
| Bracket spacing   | `true` — `{ key: val }`  |
| Expand            | `auto` (by line width)   |
| Format with errors| `true`                   |
| Editorconfig      | `true` (respect it)      |

If a file would cross 600 lines, that's a signal to split it by
responsibility (a new module, a new file in the same folder) — not to
compress it. See "Code Reuse & Language Idioms" below for how to decide
where the split goes.

---

## Comments

- Write all comments in the **language of the user**, with the ASD-STE100 rules (see "Documentation & Communication" below)
- Place comments **above** the code block they describe, never inline at end of line
- All public / exported functions require a doc comment (format per language)

---

## Documentation & Communication — ASD-STE100

Write all documentation and communication in the language of the user. Follow
the ASD-STE100 (Simplified Technical English) writing rules in that language.
This includes:

- code comments and doc comments
- README files and other documents
- commit messages and pull request descriptions
- error, log, and user-facing messages
- test descriptions
- your replies to the user

Read `references/ste.md` before you write any of this text. These five rules
apply most often:

1. Write 20 words or fewer in an instruction. Write 25 words or fewer in a
   description.
2. Write one instruction in each sentence.
3. Use the active voice and the simple tenses.
4. Use one word for one meaning. Use the same term for the same thing in the
   whole project.
5. Keep the articles (a, an, the, or the articles of your language). Do not
   use contractions.

Do not force English. If the user writes in Portuguese, write in Portuguese.
The official ASD-STE100 dictionary exists only for English. In another
language, use the same writing rules and simple, common words.

Identifiers follow the naming rules in this guide, not STE.

---

## Functions — Single Responsibility

**One function does one thing.** If you need "and" to describe what a function
does, split it.

- Max **5 parameters**. Above that, group into a struct / object / record.
- Functions must have **no side effects beyond their stated purpose**.

```typescript
// Bad — does two things
function update_and_render(player: Player): void { }

// Good — split
function update_player(player: Player): Player { }
function render_player(player: Player): void { }
```

---

## Code Reuse & Language Idioms

**Search before you write.** Before adding a new function, type, or utility,
look for one that already exists in the codebase — a helper, a base
class/type, an existing state or error-handling convention. Extend or call
it; don't fork logic that already exists elsewhere under a different name.
Duplicated logic is a bug waiting to happen the moment one copy gets fixed
and the other doesn't.

**Use the language's own idioms and standard library** over hand-rolled
equivalents:

- Pattern matching / destructuring over nested `if`s where the language
  supports it
- Built-in iterator/collection methods (`map`, `filter`, `reduce`, and
  language equivalents) over manual loops with accumulator variables
- The project's own Result/Option/union convention over inventing a new
  error shape
- Standard library data structures over a custom reimplementation, unless
  there's a documented, measured reason (see the fixed-point / performance
  notes for this project, if any apply)

A senior engineer reading the diff should recognize the pattern as "how this
codebase already does X," not as a new dialect.

---

## Error Handling

**Every function that can fail must handle the failure explicitly.** No
silently swallowed errors, no empty `catch`/`except` blocks, no ignored
return codes, no unhandled promise rejections, no discarded `Result`/`Maybe`
values. Silence is not the same as "nothing went wrong" — it's "we didn't
check."

- If a call can fail, the failure path must do something observable: return
  an error value the caller has to handle, log with enough context to
  debug, or propagate to a place that will.
- Don't catch an error just to re-throw a vaguer one — preserve the
  original cause (wrap it, don't discard it).
- An empty handler is only acceptable with a comment explaining why the
  failure is genuinely a no-op (mirrors the exhaustive-branching rule
  below).

See the language reference for the idiomatic mechanism in each language
(`Result`/`match` in Rust, typed `catch` in TypeScript, return-code checks
in C, `pcall`/`nil, err` in Lua, `Maybe`/`Result` types in Bend).

---

## Control Flow

### Every branch must be handled explicitly

Every `if` branch must have an explicit `else`. If the alternate path is
intentionally empty, leave a comment explaining why. (Bend has no `if` at
all — see `references/bend.md` for the `match`-based equivalent, which
carries the same rule: every arm handled, none skipped.)

```typescript
// Bad
if (is_alive) {
  respawn();
}

// Good
if (is_alive) {
  respawn();
} else {
  // The game loop removes dead players. Do nothing here.
}
```

### No magic numbers

Every numeric literal with domain meaning becomes a named constant.

```typescript
// Bad
if (score > 100) { }

// Good
const SCORE_THRESHOLD = 100;
if (score > SCORE_THRESHOLD) { }
```

---

## Import Ordering

Group imports in this order, separated by a blank line:

1. **Standard library / built-ins**
2. **External dependencies**
3. **Internal modules** (same project)

See language reference for exact syntax.

---

## Doc Comments

Required on all **public / exported** functions, types, and constants.
Write them in the language of the user, with the STE rules (see `references/ste.md`). Format per language — see the language reference. (Bend has no dedicated
doc-comment syntax — see `references/bend.md`.)

---

## Tests

### File location and naming

Each source file has exactly one test file, named after it:

| Source file      | Test file             |
|-------------------|-------------------------|
| `movement.ts`    | `movement.test.ts`    |
| `movement.rs`    | `movement_test.rs`    |
| `movement.c`     | `movement_test.c`     |
| `movement.lua`   | `movement_test.lua`   |
| `movement.bend`  | *(no per-file test — see `references/bend.md` for Bend's `LAWS.bend`/`PROOF.bend` proof gate instead)* |

Test files live **beside** the source file (not in a separate top-level folder).

### Internal structure

Tests inside the file are **grouped by section**, where each section corresponds
to one exported function or feature being tested. Use whatever grouping
mechanism the language / framework provides (`describe`, `#[cfg(test)] mod`,
comment headers).

```
movement_test.ts
  describe("move_player")
    ✓ moves by positive delta
    ✓ moves by negative delta
    ✓ clamps to world bounds
  describe("teleport_player")
    ✓ sets exact position
```

### Test function naming

```
test_<function_name>_<scenario>
```

```
test_move_player_positive_delta
test_move_player_clamps_bounds
```

---

## Folder / Module Structure

```
src/
  Player/
    type.*     ← primary type for this folder only
    index.*    ← public re-exports / entry point (main.bend in Bend)
    movement.*
    movement_test.*
    inventory.*
    inventory_test.*
```

Applies to all five languages. The entry-point file is named `index.*` in
TypeScript, `mod.rs` in Rust, `init.lua` in Lua, and `main.bend` in Bend —
see the matching language reference for the exact filename.

---

## Quick Reference

```
snake_case      → variables, functions, files
CamelCase       → classes, types, interfaces, module aliases
UPPER_SNAKE     → constants, macros, enum values (C)
is_ has_ can_ should_  → booleans
_name           → intentionally ignored
```

Names describe what a thing **is** or **does**, in English, without
abbreviations.
