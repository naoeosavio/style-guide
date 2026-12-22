# C — Language Reference

## File Extensions

| Purpose | Extension |
|---------|-----------|
| Source  | `.c`      |
| Header  | `.h`      |

## Special Files

| Filename  | Purpose                                         |
|------------|----------------------------------------------------|
| `type.h`  | Primary `struct` / `typedef` for the folder     |

```
src/
  player/
    type.h
    movement.h  /  movement.c
    movement_test.c
    inventory.h  /  inventory.c
    inventory_test.c
```

## Naming

| Element               | Convention    | Example               |
|------------------------|----------------|--------------------------|
| Variables             | `snake_case`  | `player_score`        |
| Functions             | `snake_case`  | `calculate_score()`   |
| Structs (tag+typedef) | `CamelCase`   | `PlayerCharacter`     |
| Typedefs              | `CamelCase`   | `Player`               |
| Enums (tag+typedef)   | `CamelCase`   | `GamePhase`            |
| Enum values           | `UPPER_SNAKE` | `GAME_PHASE_LOBBY`    |
| Macros / preprocessor | `UPPER_SNAKE` | `MAX_PLAYERS`          |
| Header guards         | `UPPER_SNAKE` | `PLAYER_TYPE_H`        |
| Source files          | `snake_case`  | `game_state.c`        |

## Pointers

Place the `*` next to the **variable name**, not the type:

```c
// Good
int *ptr;
Player *player;
char *name;

// Bad
int* ptr;
Player* player;
```

## Null / Zero

Use `0` (not `NULL`) for null pointers and zero initialization:

```c
// Good
Player *player = 0;
if (player == 0) { }

// Bad
Player *player = NULL;
if (player == NULL) { }
```

## Header Guards

Named after the file path, uppercased, slashes replaced by `_`:

```c
// src/player/type.h
#ifndef PLAYER_TYPE_H
#define PLAYER_TYPE_H

typedef struct Player {
  unsigned int id;
  char         name[64];
  int          score;
} Player;

#endif /* PLAYER_TYPE_H */
```

## Import Ordering

```c
/* 1. Standard library */
#include <stdint.h>
#include <string.h>

/* 2. External / system headers */
#include <SDL2/SDL.h>

/* 3. Internal headers */
#include "player/type.h"
#include "player/movement.h"
```

## Constants and Macros

Prefer typed `static const` over `#define` when the type matters:

```c
static const int   MAX_PLAYERS   = 4;
static const float DEFAULT_SPEED = 5.0f;

/* Use #define only for compile-time constants that have no type. */
#define BUFFER_SIZE 256
```

## Error Handling

Every function that can fail returns a status the caller must check —
never ignore the return value of `malloc`, file/socket operations, or any
function documented to fail. Use an explicit error enum for domain errors
rather than overloading a sentinel return value where it can be confused
with a valid result.

```c
typedef enum PlayerError {
  PLAYER_OK,
  PLAYER_ERROR_NOT_FOUND,
  PLAYER_ERROR_INVALID_STATE,
} PlayerError;

/**
 * This function moves the player by a delta.
 *
 * @return PLAYER_OK on success, or an error code.
 */
PlayerError move_player(Player *player, float dx, float dy);
```

```c
// Bad — return value ignored
malloc(size);

// Good — checked, failure handled
void *buf = malloc(size);
if (buf == 0) {
  return PLAYER_ERROR_INVALID_STATE;
} else {
  /* use buf */
}
```

## Doc Comments (Doxygen)

Required on all public functions declared in `.h` headers:

```c
/**
 * This function moves the player by a delta.
 *
 * @param player  Pointer to the player to move.
 * @param dx      Horizontal delta.
 * @param dy      Vertical delta.
 */
void move_player(Player *player, float dx, float dy);
```

## Function Declarations

Declare in `.h`, define in `.c`:

```c
/* movement.h */
#ifndef PLAYER_MOVEMENT_H
#define PLAYER_MOVEMENT_H

#include "type.h"

/**
 * This function moves the player by a delta.
 */
void move_player(Player *player, float dx, float dy);

#endif /* PLAYER_MOVEMENT_H */
```

```c
/* movement.c */
#include "movement.h"

void move_player(Player *player, float dx, float dy) {
  /* ... */
}
```

## Tests

Test file lives beside the source: `movement_test.c`.
Group tests by function using comment section headers:

```c
/* movement_test.c */
#include "movement.h"
#include <assert.h>

/* --- move_player --- */

static void test_move_player_positive_delta(void) {
  /* ... */
}

static void test_move_player_clamps_bounds(void) {
  /* ... */
}

/* --- teleport_player --- */

static void test_teleport_player_sets_exact_position(void) {
  /* ... */
}

int main(void) {
  test_move_player_positive_delta();
  test_move_player_clamps_bounds();
  test_teleport_player_sets_exact_position();
  return 0;
}
```
