# komento (コメント)

A minimal standard for internal code comments.

## Rules

1.  **Foundation:** Use `Action` and `Task` labels for "what" and `Context` labels for "why".
2.  **Format:** `[LABEL]: [Description]`
3.  **Grammar:** Start with an imperative verb (e.g., "Initialize", "Fetch").
4.  **Spacing:** 1 empty line above and 0 empty lines below the comment block.
5.  **Placement:** No inline or multi-line comments.
6.  **Indentation:** Match the code's indentation level exactly.
7.  **Stacking:** Group the labels vertically in this order: `Context` → `Action` → `Task`.
8.  **Dead Code:** Do not comment out code. Delete it.
9.  **Scope:** Apply only to internal implementation code.

## Label Reference

Recommended verbs are non-exhaustive; prioritize context and clarity.

| Category | Label | Verbs | Notes |
| :--- | :--- | :--- | :--- |
| **Context** | `NOTE:` | *Assume, Bypass, Expect, Override* | Hints or edge cases. |
| | `WARN:` | *Avoid, Limit, Prevent, Restrict* | Hazards or workarounds. |
| | `REF:` | *N/A* | Links to resources. |
| **Action** | `SETUP:` | *Configure, Define, Export, Import, Initialize, Start* | Environment and services. |
| | `IO:` | *Create, Fetch, Link, Load, Read, Save, Send* | Files, Network, and DB. |
| | `LOGIC:` | *Calculate, Filter, Map, Parse, Validate* | In-memory processing. |
| | `UI:` | *Bind, Display, Listen, Render, Toggle* | Interface and events. |
| | `LOG:` | *Emit, Print, Record, Trace, Track* | Telemetry and logging. |
| | `WRAP:` | *Clear, Close, Destroy, Release, Stop* | Cleanup and teardown. |
| **Task** | `TODO:` | *Add, Change, Deprecate, Fix, Refactor, Remove* | Future work. |

## Exceptions

### 1. Context Labels
Context labels (`NOTE`, `WARN`, `REF`) allow descriptive language and are not restricted to imperative verbs.
```lua
-- WARN: Math.random is not cryptographically secure
-- LOGIC: Generate a temporary session ID
local session_id = math.random(1000, 9999)
```

### 2. File Headers
A comment block at the very top of a file applies to the entire file. It requires `1` empty line below it to detach from the code.
```rust
// REF: https://github.com/user/repo/issues/1
// NOTE: This module handles database connections.

use sqlx::PgPool;
```

### 3. Spacing in Scopes
If the comment is the first line of a new scope, there should be `0` empty lines above it.
```bash
init_system() {
    # SETUP: Create the temporary directory
    mkdir -p /tmp/myapp

    # LOG: Record successful startup
    echo "System online."
}
```

### 4. Trailing Tasks
Tasks at the end of a scope do not need an empty line below them if they are followed by the closing bracket.
```typescript
const disconnect = (): void => {
    // WRAP: Clear the active session
    session.clear();

    // TODO: Add retry logic if disconnect fails
};
```

### 5. Public APIs
Use standard Docstrings (JSDoc, PEP 257, etc.) for public-facing API documentation instead of komento.

## License
This project is licensed under the [MIT](LICENSE) license.
