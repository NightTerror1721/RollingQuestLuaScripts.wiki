# Class `Color`

## Properties

### `grayscale`

```lua
---@type number
grayscale
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `linear`

```lua
---@type Color
linear
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** No

### `gamma`

```lua
---@type Color
gamma
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** No

### `maxColorComponent`

```lua
---@type number
maxColorComponent
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `[][integer]: number`

```lua
---@param index integer
---@return number
function __index(index)

---@param index integer
---@param value number
function __newindex(index, value)
```

- **Type:** `number`
- **Read\-only:** No

___
___

## Static Properties

### `red`

```lua
--- static
---@type Color
red
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

### `green`

```lua
--- static
---@type Color
green
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

### `blue`

```lua
--- static
---@type Color
blue
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

### `white`

```lua
--- static
---@type Color
white
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

### `black`

```lua
--- static
---@type Color
black
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

### `yellow`

```lua
--- static
---@type Color
yellow
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

### `cyan`

```lua
--- static
---@type Color
cyan
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

### `magenta`

```lua
--- static
---@type Color
magenta
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

### `gray`

```lua
--- static
---@type Color
gray
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

### `grey`

```lua
--- static
---@type Color
grey
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

### `clear`

```lua
--- static
---@type Color
clear
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** Yes

___

## Static Methods

### `new`

```lua
--- @return Color
function Color.new()
```

- **Static:** Yes
- **Returns:** `Color`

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
