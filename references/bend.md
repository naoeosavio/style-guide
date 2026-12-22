# Bend — Language Reference

Bend's own design already enforces several of this guide's universal rules
at the compiler level (exhaustive matching, no unsafe recursion by default,
Result/Maybe-shaped failure) — this reference says how to apply the rest
(naming, comments, imports) and where Bend's own conventions replace a
universal rule outright (no `if`, no per-file tests).

## File Extensions

| Purpose      | Extension                          |
|---------------|--------------------------------------|
| Source       | `.bend`                             |
| Law claims   | `LAWS.bend` (project root)          |
| Law proofs   | `PROOF.bend` (project root)         |

## Special Files

Bend follows the same `type.*`/entry-point pattern as the other languages
in this guide — just with different filenames:

| Filename     | Purpose                                                        |
|---------------|------------------------------------------------------------------|
| `type.bend`  | Primary datatype for the folder (like `type.ts` / `player_type.rs` / `type.lua`) |
| `main.bend`  | Folder's entry point — imports the sibling files; what other folders import (like `index.ts` / `mod.rs` / `init.lua`) |
| `LAWS.bend`  | Human-authored specs, at the **project root** — the claims the code must satisfy. Never edit this file when acting as the implementer. |
| `PROOF.bend` | One `def` per law, named after it, proving it, at the **project root**. Imports `LAWS.bend`. |

```
src/
  player/
    type.bend       # type Player is Data: Player{id, name, score}
    main.bend       # imports type.bend + movement.bend, entry point
    movement.bend
    inventory.bend
```

Consumers outside the folder import `main.bend`, not the individual files
directly — the same discipline as importing `index.ts` instead of reaching
into a sibling file.

`bend PROOF.bend` is the verification gate — see "Tests → Laws & Proofs"
below, which replaces this guide's universal per-file test convention for
Bend.

## Naming

| Element                          | Convention         | Example                    |
|------------------------------------|---------------------|-------------------------------|
| Defs (functions)                 | `snake_case`       | `calculate_score`          |
| Datatypes                        | `CamelCase`        | `Shape`, `GameState`       |
| Constructors                     | `CamelCase`        | `Circle{r}`, `Some{x}`, `Nil{}` |
| Fields                            | `snake_case`       | `r`, `dx`, `dy`             |
| Module aliases (`import ... as`) | `CamelCase`        | `import ./math.bend as M`  |
| Constants (0-arg defs)            | `UPPER_SNAKE_CASE` | `def MAX_PLAYERS() -> U32: 4` |
| Files / modules                   | `snake_case`, no dots before `.bend` | `game_state.bend` |

Bend has no `const` binding at the top level — model a named constant as a
0-argument `def` with an explicit return type, called like any other def
(`MAX_PLAYERS()`). Kinds (`Type`, `Data`, `Kind(a)`) and Base's own primitive
types (`U32`, `F32`, `Nat`) are written exactly as Base spells them — don't
rename them to fit the table above.

## Comments

Bend has no dedicated doc-comment syntax (no `///`, no JSDoc-style block).
Use a plain `#` comment directly above the def, per the universal rule
(in the user's language with the ASD-STE100 rules, above the code, never inline at end of line):

```python
# This def moves the player by a delta. It keeps the player in the world bounds.
def move_player(player: Player, dx: U32, dy: U32) -> Player:
  ...
```

## Control Flow — no `if`, exhaustive `match`

Bend has no `if` syntax. Branch on `Bool` with `match` on `True{}`/`False{}`.
This is Bend's own version of the universal "every branch handled
explicitly" rule — every arm is mandatory, none skipped:

```python
# Good
match is_alive:
  case True{}:
    respawn()
  case False{}:
    # The game loop removes dead players. Do nothing here.
    Unit{}
```

A `match` may only inspect a parameter or a pattern-bound variable — never a
computed value (`match sum(xs, 0):` is rejected). To branch on a computed
value, pass it into a small helper `def` that matches on its own parameter —
this is also how you keep a def single-responsibility when a computed value
needs its own branching.

## Termination & `@unsafe`

Recursion must provably terminate — Bend checks that each recursive call
passes a strictly smaller part of one of its arguments (found by pattern
matching), read left to right, and mutual recursion is not allowed (combine
two mutually-recursive defs into one, with an extra selector argument
choosing which to run). Put the parameter that shrinks first.

- **Avoid `@unsafe` (or the `f?` sugar).** It skips the termination check
  and drops the def — and everything that calls it — out of Bend's proof
  guarantees; `bend --verdict` will name every def that relied on it. Only
  reach for it when a loop is genuinely bounded by the outside world (a
  server's main loop), and prefer a `Nat` fuel argument instead where that
  works.
- If `@unsafe` is unavoidable, document why right above the def — the same
  way this guide requires an `unsafe` block in Rust to be isolated and
  justified.

## Error Handling

Model expected failure in the return type — `Maybe<...>` or `Result<...>` —
matching this guide's universal "typed Result over silent failure" rule;
Bend is built around it natively:

```python
def parse_amount(raw: String) -> Maybe<&2, U32>:
  U32.read(raw)

# Bad — result discarded, failure invisible
add_strs("40", "2")

# Good — matched, both cases handled
match add_strs("40", "2"):
  case Some{value}:
    IO.print(U32.show(value))
  case None{}:
    IO.print("invalid amount")
```

At an `IO` boundary, `IO.try` unwraps a `Result` or exits with the error, and
`IO.die` exits with your own message — use these deliberately at the edge of
the program, not as a substitute for matching a `Result`/`Maybe` inside pure
code.

## Import Ordering

Same three groups as every other language in this guide, in Bend's own
syntax:

```python
# 1. Prelude (always first, always this exact name)
import Base

# 2. External packages (by content hash, or by published name)
import 0x1a2b3c.../main.bend as Vendor
import some_lib@1.2.0/main.bend as Lib

# 3. Internal modules
import ./player/movement.bend as Movement
```

## Tests → Laws & Proofs

Bend has no per-file `_test.bend` convention — its verification is formal
proof, not example-based unit tests. Every phase that changes behavior still
needs a check; here that check is a law:

- State the invariant as a `law` in `LAWS.bend` (human-authored — as the
  implementer, don't edit claims, only prove them).
- Prove it with a `def` of the same name in `PROOF.bend`.
- Gate: `bend PROOF.bend` must print `ALL PROOFS CHECK`, not `SOME PROOFS
  FAIL`. `bend PROOF.bend --verdict` is the stronger, kernel-checked gate —
  prefer it as the final verification step for anything that doesn't rely
  on `@unsafe` or foreign code.

## Code Reuse — check Base first

Base is small enough to read before writing a new utility: `bend base`
prints everything, `bend base --types` just the types, `bend base Map` one
name and everything under it. The naming scheme (`Type.verb` —
`add sub mul div mod`, `cmp`, `is_eq is_lt ...`, `show`/`read`) means most
needs are already named the same way across `Nat`, `U32`, and `F32` — check
there before adding a new helper.

## Example — Full Module

```python
# src/player/type.bend
import Base

type Player is Data:
  Player{id: U32, name: String, score: U32}
```

```python
# src/player/movement.bend
import Base
import ./type.bend as PlayerType

# This def adds a delta to the score of the player.
def move_score(p: PlayerType.Player, delta: U32) -> PlayerType.Player:
  match p:
    case PlayerType.Player{id, name, score}:
      PlayerType.Player{id, name, (score + delta : U32)}
```

```python
# src/player/main.bend
import Base
import ./type.bend as PlayerType
import ./movement.bend as Movement

def main() -> IO(Unit):
  do IO<Unit>:
    p : PlayerType.Player = PlayerType.Player{id: 1, name: "Ada", score: 0}
    updated = Movement.move_score(p, 10)
    match updated:
      case PlayerType.Player{id, name, score}:
        IO.print(U32.show(score))
```
