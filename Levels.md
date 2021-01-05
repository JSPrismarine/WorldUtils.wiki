# Overview
- [API](#overview)
  - [`load_level(name, generator)`](#load_level)
  - [`get_level(name)`](#get_level)

## Load Level
```ts
load_level("world", "overworld");
```
| Parameters | Type   | Default       | Description                                        |
| ---------- | ------ | ------------- | -------------------------------------------------- |
| level      | string | `"world"`     | The identifier this level should have.             |
| generator  | string | `"overworld"` | A registered generator that this level should use. |

Loads a level into WorldUtils. This is almost the same as `create_level`.

## Get level

```js
const level_data = get_level("world");
// handle level data somehow.
```

