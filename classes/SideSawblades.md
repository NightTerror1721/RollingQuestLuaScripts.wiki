# Class `SideSawblades`

Inherits from `Side`

## Properties

### `color`

```lua
---@type LevelColor
color
```

- **Type:** `LevelColor`
- **Read\-only:** Yes
- **Static:** No

### `numOfBlades`

```lua
---@type integer
numOfBlades
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `phase`

```lua
---@type number
phase
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `isClockwiseDirection`

```lua
---@type boolean
isClockwiseDirection
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `speed`

```lua
---@type number
speed
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `isActivated`

```lua
---@type boolean
isActivated
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `progress`

```lua
---@type number
progress
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `id`

```lua
---@type integer
id
```

- **Type:** `integer`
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

### `centerPosition`

```lua
---@type Vector3
centerPosition
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `normalVector`

```lua
---@type Vector3
normalVector
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `tangentVector`

```lua
---@type Vector3
tangentVector
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `bitangentVector`

```lua
---@type Vector3
bitangentVector
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `block`

```lua
---@type Block
block
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

### `blockSlot`

```lua
---@type BlockSlot
blockSlot
```

- **Type:** `BlockSlot`
- **Read\-only:** Yes
- **Static:** No

### `face`

```lua
---@type Face
face
```

- **Type:** `Face`
- **Read\-only:** Yes
- **Static:** No

### `faceName`

```lua
---@type string
faceName
```

- **Type:** `string`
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

### `isIntangible`

```lua
---@type boolean
isIntangible
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `hasJumpBan`

```lua
---@type boolean
hasJumpBan
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `hasMoveBan`

```lua
---@type boolean
hasMoveBan
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `item`

```lua
---@type Item
item
```

- **Type:** `Item`
- **Read\-only:** Yes
- **Static:** No

### `hasItem`

```lua
---@type boolean
hasItem
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `decoration`

```lua
---@type Decoration
decoration
```

- **Type:** `Decoration`
- **Read\-only:** Yes
- **Static:** No

### `hasDecoration`

```lua
---@type boolean
hasDecoration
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

### `getAssociatedBasis`

```lua
--- @param orientation Orientation
--- @return Basis
function SideSawblades:getAssociatedBasis(orientation)
```

- **Static:** No
- #### Parameters:
  - **orientation:** `Orientation`
- **Returns:** `Basis`

```lua
--- @param orientation integer
--- @return Basis
function SideSawblades:getAssociatedBasis(orientation)
```

- **Static:** No
- #### Parameters:
  - **orientation:** `integer`
- **Returns:** `Basis`

```lua
--- @return Basis
function SideSawblades:getAssociatedBasis()
```

- **Static:** No
- **Returns:** `Basis`

### `isDirectionBlocked`

```lua
--- @param orientation Orientation
--- @return boolean
function SideSawblades:isDirectionBlocked(orientation)
```

- **Static:** No
- #### Parameters:
  - **orientation:** `Orientation`
- **Returns:** `boolean`

```lua
--- @param orientation integer
--- @return boolean
function SideSawblades:isDirectionBlocked(orientation)
```

- **Static:** No
- #### Parameters:
  - **orientation:** `integer`
- **Returns:** `boolean`

___
___
