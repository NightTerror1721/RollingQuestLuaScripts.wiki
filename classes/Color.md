# Class `Color`

## Properties

### `grayscale`

```lua
---@type number
Color.grayscale
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

___

### `linear`

```lua
---@type Color
Color.linear
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** No

___

### `gamma`

```lua
---@type Color
Color.gamma
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** No

___

### `maxColorComponent`

```lua
---@type number
Color.maxColorComponent
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

___

### `[][integer]: number`

```lua
---@param index integer
---@return number
function Color.__index(index)

---@param index integer
---@param value number
function Color.__newindex(index, value)
```

- **Type:** `number`
- **Read\-only:** No

## Static Properties

### `red`

```lua
--- static
---@type Color
Color.red
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

### `green`

```lua
--- static
---@type Color
Color.green
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

### `blue`

```lua
--- static
---@type Color
Color.blue
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

### `white`

```lua
--- static
---@type Color
Color.white
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

### `black`

```lua
--- static
---@type Color
Color.black
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

### `yellow`

```lua
--- static
---@type Color
Color.yellow
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

### `cyan`

```lua
--- static
---@type Color
Color.cyan
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

### `magenta`

```lua
--- static
---@type Color
Color.magenta
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

### `gray`

```lua
--- static
---@type Color
Color.gray
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

### `grey`

```lua
--- static
---@type Color
Color.grey
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

### `clear`

```lua
--- static
---@type Color
Color.clear
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

## Static Methods

### `new`

```lua
--- @return Color
function Color.new()
```

- **Static:** Yes
- **Returns:** `Color`

___
```lua
--- @param r number
--- @param g number
--- @param b number
--- @return Color
function Color.new(r, g, b)
```

- **Static:** Yes
- #### Parameters:
  - **r:** `number`
  - **g:** `number`
  - **b:** `number`
- **Returns:** `Color`

___
```lua
--- @param r number
--- @param g number
--- @param b number
--- @param a number
--- @return Color
function Color.new(r, g, b, a)
```

- **Static:** Yes
- #### Parameters:
  - **r:** `number`
  - **g:** `number`
  - **b:** `number`
  - **a:** `number`
- **Returns:** `Color`

___

### `lerp`

```lua
--- @param a Color
--- @param b Color
--- @param t number
--- @return Color
function Color.lerp(a, b, t)
```

- **Static:** Yes
- #### Parameters:
  - **a:** `Color`
  - **b:** `Color`
  - **t:** `number`
- **Returns:** `Color`

___

### `lerpUnclamped`

```lua
--- @param a Color
--- @param b Color
--- @param t number
--- @return Color
function Color.lerpUnclamped(a, b, t)
```

- **Static:** Yes
- #### Parameters:
  - **a:** `Color`
  - **b:** `Color`
  - **t:** `number`
- **Returns:** `Color`
