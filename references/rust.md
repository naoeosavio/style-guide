# Rust — Language Reference

## Special Files

| Filename          | Purpose                                              |
|--------------------|--------------------------------------------------------|
| `player_type.rs`  | Primary `struct` / `enum` for the folder             |
| `mod.rs`          | Module entry point — re-exports everything public    |

> Avoid naming the file `type.rs` — `type` is a reserved keyword in Rust.
> Prefer `<folder_name>_type.rs` (e.g. `player_type.rs`).

```
src/
  player/
    player_type.rs  // pub struct Player { ... }
    mod.rs          // pub use self::player_type::Player;
    movement.rs
    movement_test.rs
    inventory.rs
    inventory_test.rs
```

## Naming

| Element         | Convention    | Example               |
|------------------|----------------|--------------------------|
| Variables       | `snake_case`  | `player_score`        |
| Functions       | `snake_case`  | `calculate_score`     |
| Structs         | `CamelCase`   | `PlayerCharacter`     |
| Enums           | `CamelCase`   | `GamePhase`           |
| Enum variants   | `CamelCase`   | `GamePhase::GameOver` |
| Traits          | `CamelCase`   | `Drawable`             |
| Type aliases    | `CamelCase`   | `GameState`           |
| Constants       | `UPPER_SNAKE` | `MAX_PLAYERS`         |
| Modules / files | `snake_case`  | `game_state.rs`       |

## Safety

- **No `unsafe` blocks.** If a dependency requires `unsafe`, isolate it behind
  a safe wrapper and document why it is sound.
- **No `unwrap()`.** Panics in production code are not acceptable.
- **No `?` operator.** Propagating errors silently makes call sites ambiguous.
  Use `unwrap_or_default()` or handle the `Result` / `Option` explicitly with
  `match` or `if let`.

```rust
// Bad
let value = map.get("key").unwrap();
let result = do_thing()?;

// Good
let value = map.get("key").unwrap_or_default();
let result = match do_thing() {
  Ok(v) => v,
  Err(_e) => return Default::default(),
};
```

## Error Handling

Prefer `match` for explicit branching; `unwrap_or_default()` for optional values
where the default is a valid outcome.

```rust
// Use an explicit match. Write an arm for each case, as in the if/else rule.
match find_player(id) {
  Some(player) => process(player),
  None => {
    // No player found. The caller writes the log message.
  }
}
```

## Import Ordering

```rust
// 1. Standard library
use std::collections::HashMap;
use std::fmt;

// 2. External crates
use serde::{Deserialize, Serialize};
use tokio::sync::Mutex;

// 3. Internal modules
use crate::player::Player;
use super::movement::move_player;
```

## Doc Comments

Use `///` for all public items:

```rust
/// This function returns the score of the player. The value is between 0 and MAX_SCORE.
pub fn get_score(player: &Player) -> i32 {
  player.score.clamp(0, MAX_SCORE)
}
```

Use `//!` at the top of `mod.rs` to describe the module:

```rust
//! This module has the types and the functions for player entities.
```

## Structs

```rust
// src/player/player_type.rs
#[derive(Debug, Clone, PartialEq, Default)]
pub struct Player {
  pub id: u32,
  pub name: String,
  pub score: i32,
}
```

Derive `Default` whenever a zero/empty value makes sense — it enables
`unwrap_or_default()` at call sites.

## Constants

```rust
pub const MAX_PLAYERS: u32 = 4;
pub const DEFAULT_SPEED: f32 = 5.0;
```

## Module Exports (`mod.rs`)

```rust
//! This module contains the player code.

mod movement;
mod inventory;
mod player_type;

pub use self::player_type::Player;
pub use self::movement::move_player;
pub use self::inventory::{add_item, remove_item};
```

## Tests

Test file lives beside the source: `movement_test.rs`.

```rust
// movement_test.rs
#[cfg(test)]
mod move_player {
  use super::*;

  #[test]
  fn positive_delta() {
    // ...
  }

  #[test]
  fn clamps_to_bounds() {
    // ...
  }
}

#[cfg(test)]
mod teleport_player {
  use super::*;

  #[test]
  fn sets_exact_position() {
    // ...
  }
}
```

Declare in `mod.rs`:

```rust
#[cfg(test)]
mod movement_test;
```
