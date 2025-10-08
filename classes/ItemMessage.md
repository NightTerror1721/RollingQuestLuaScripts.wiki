# Class `ItemMessage`

Inherits from `Item`

## Properties

### `messageId`

```lua
---@type string
messageId
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `foregroundColor`

```lua
---@type Color
foregroundColor
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** No

### `backgroundColor`

```lua
---@type Color
backgroundColor
```

- **Type:** `Color`
- **Read\-only:** Yes
- **Static:** No

### `isCloseable`

```lua
---@type boolean
isCloseable
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `name`

```lua
---@type string
name
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `tag`

```lua
---@type string
tag
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `position`

```lua
---@type Vector3
position
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `rotation`

```lua
---@type Quaternion
rotation
```

- **Type:** `Quaternion`
- **Read\-only:** Yes
- **Static:** No

### `basis`

```lua
---@type Basis
basis
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

### `slot`

```lua
---@type BlockSlot
slot
```

- **Type:** `BlockSlot`
- **Read\-only:** Yes
- **Static:** No

### `section`

```lua
---@type string
section
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `isEnabled`

```lua
---@type boolean
isEnabled
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `isTreasure`

```lua
---@type boolean
isTreasure
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `isKey`

```lua
---@type boolean
isKey
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `isFruit`

```lua
---@type boolean
isFruit
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `treasureScore`

```lua
---@type integer
treasureScore
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `developerModeOnly`

```lua
---@type boolean
developerModeOnly
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `properties`

```lua
---@type any[]
properties
```

- **Type:** `any[]`
- **Read\-only:** Yes
- **Static:** No

### `localData`

```lua
---@type RawLocalData
localData
```

- **Type:** `RawLocalData`
- **Read\-only:** Yes
- **Static:** No

___

## Methods

### `openAsCloseable`

```lua
--- @return any
function ItemMessage:openAsCloseable()
```

- **Static:** No
- **Returns:** `any`

### `collect`

```lua
--- @param collectorBall Ball
--- @return any
function ItemMessage:collect(collectorBall)
```

- **Static:** No
- #### Parameters:
  - **collectorBall:** `Ball`
- **Returns:** `any`

### `enable`

```lua
--- @return any
function ItemMessage:enable()
```

- **Static:** No
- **Returns:** `any`

### `disable`

```lua
--- @return any
function ItemMessage:disable()
```

- **Static:** No
- **Returns:** `any`

___
___
