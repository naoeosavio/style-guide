# TypeScript — Language Reference

## File Extensions

| Purpose          | Extension |
|-------------------|-----------|
| Source           | `.ts`     |
| React components | `.tsx`    |
| Tests            | `.test.ts` / `.test.tsx` |

## Special Files

| Filename   | Purpose                                              |
|-------------|--------------------------------------------------------|
| `type.ts`  | Primary `type` / `interface` for the folder          |
| `index.ts` | Re-exports everything public (like `mod.rs` in Rust) |

```
src/
  Player/
    type.ts
    index.ts
    movement.ts
    movement.test.ts
    inventory.ts
    inventory.test.ts
```

## Import Ordering

```typescript
// 1. Node built-ins / runtime (e.g. Bun, Deno)
import { readFile } from "fs/promises";

// 2. External packages
import { z } from "zod";
import * as R from "remeda";

// 3. Internal modules
import type { Player } from "./type";
import { move_player } from "./movement";
```

## Types vs Interfaces

Prefer `type` for data shapes; `interface` only when declaration merging is
needed.

```typescript
// Prefer
type GameState = {
  score: number;
  level: number;
};
```

## Module Imports

`CamelCase` for namespace imports, named imports for specific items:

```typescript
import * as GameLogic from "./game_logic";
import { calculate_score } from "./scoring";
```

## Functions

Explicit return types on all exported functions:

```typescript
export function calculate_score(hits: number, misses: number): number {
  return hits - misses;
}

// Arrow functions for callbacks and lambdas only
const on_hit = (event: HitEvent): void => {
  register_hit(event);
};
```

## Doc Comments (JSDoc)

Required on all exported functions, types, and constants:

```typescript
/**
 * This function moves the player by a delta. It keeps the player in the world bounds.
 *
 * @param player - The player to move.
 * @param dx     - Horizontal delta.
 * @param dy     - Vertical delta.
 * @returns      Updated player with new position.
 */
export function move_player(player: Player, dx: number, dy: number): Player {
  // ...
}
```

## Enums

```typescript
enum GamePhase {
  Lobby,
  Playing,
  GameOver,
}
```

## Error Handling

Prefer a typed `Result`-style return for operations expected to fail in
normal operation (not exceptional); reserve `throw`/`catch` for truly
unexpected failures. Never leave a `catch` block empty, and never let a
`Promise` rejection go unhandled.

```typescript
// Prefer — expected failure modeled in the return type
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

function parse_amount(raw: string): Result<number, string> {
  const value = Number(raw);
  if (Number.isNaN(value)) {
    return { ok: false, error: `invalid amount: ${raw}` };
  } else {
    return { ok: true, value };
  }
}

// Bad — silently swallowed
try {
  await place_order(order);
} catch {
  // nothing
}

// Good — handled, with context preserved
try {
  await place_order(order);
} catch (error) {
  throw new Error(`failed to place order ${order.id}`, { cause: error });
}
```

## Constants

```typescript
const MAX_PLAYERS = 4;
const DEFAULT_SPAWN_POINT = { x: 0, y: 0 } as const;
```

## Tests

Test file lives beside the source: `movement.test.ts`.
Group with `describe`, one block per exported function:

```typescript
// movement.test.ts
import { describe, test, expect } from "bun:test";
import { move_player, teleport_player } from "./movement";

describe("move_player", () => {
  test("moves by positive delta", () => {
    // ...
  });

  test("clamps to world bounds", () => {
    // ...
  });
});

describe("teleport_player", () => {
  test("sets exact position", () => {
    // ...
  });
});
```

## Example — Full Module

```typescript
// src/Player/type.ts
export type Player = {
  id: string;
  name: string;
  score: number;
  is_alive: boolean;
};
```

```typescript
// src/Player/movement.ts
import type { Player } from "./type";

const MOVE_SPEED = 5;

/**
 * This function moves the player by a delta.
 */
export function move_player(player: Player, dx: number, dy: number): Player {
  return { ...player };
}
```

```typescript
// src/Player/index.ts
export type { Player } from "./type";
export { move_player } from "./movement";
export { add_item, remove_item } from "./inventory";
```
