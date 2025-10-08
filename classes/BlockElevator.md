# Class `BlockElevator`

Inherits from `Block`

## Properties

### `forwardSteps`

```lua
---@type integer
forwardSteps
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `backwardSteps`

```lua
---@type integer
backwardSteps
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `direction`

```lua
---@type WorldDirection
direction
```

- **Type:** `WorldDirection`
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

### `delayTime`

```lua
---@type number
delayTime
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `movementMode`

```lua
---@type integer
movementMode
```

- **Type:** `integer`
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

### `slot`

```lua
---@type BlockSlot
slot
```

- **Type:** `BlockSlot`
- **Read\-only:** Yes
- **Static:** No

### `upSide`

```lua
---@type Side
upSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

### `downSide`

```lua
---@type Side
downSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

### `leftSide`

```lua
---@type Side
leftSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

### `rightSide`

```lua
---@type Side
rightSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

### `frontSide`

```lua
---@type Side
frontSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

### `backSide`

```lua
---@type Side
backSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

### `sides`

```lua
---@type Side[]
sides
```

- **Type:** `Side[]`
- **Read\-only:** Yes
- **Static:** No

### `neighbors`

```lua
---@type Block[]
neighbors
```

- **Type:** `Block[]`
- **Read\-only:** Yes
- **Static:** No

### `adjacent`

```lua
---@type Block[]
adjacent
```

- **Type:** `Block[]`
- **Read\-only:** Yes
- **Static:** No

### `upNeighbor`

```lua
---@type Block
upNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

### `downNeighbor`

```lua
---@type Block
downNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

### `rightNeighbor`

```lua
---@type Block
rightNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

### `leftNeighbor`

```lua
---@type Block
leftNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

### `frontNeighbor`

```lua
---@type Block
frontNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

### `backNeighbor`

```lua
---@type Block
backNeighbor
```

- **Type:** `Block`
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

### `isVisited`

```lua
---@type boolean
isVisited
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `isMoving`

```lua
---@type boolean
isMoving
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `movingSpeed`

```lua
---@type number
movingSpeed
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `movingDirection`

```lua
---@type Vector3
movingDirection
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `isInMovingRest`

```lua
---@type boolean
isInMovingRest
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `intangible`

```lua
---@type boolean
intangible
```

- **Type:** `boolean`
- **Read\-only:** No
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

### `getSide`

```lua
--- @param face Face
--- @return Side
function BlockElevator:getSide(face)
```

- **Static:** No
- #### Parameters:
  - **face:** `Face`
- **Returns:** `Side`

### `markAsVisited`

```lua
--- @return any
function BlockElevator:markAsVisited()
```

- **Static:** No
- **Returns:** `any`

### `enable`

```lua
--- @return any
function BlockElevator:enable()
```

- **Static:** No
- **Returns:** `any`

### `disable`

```lua
--- @return any
function BlockElevator:disable()
```

- **Static:** No
- **Returns:** `any`

___

## Static Properties

### `mOVEMENT_MODE_CONSTANT`

```lua
--- static
---@type integer
mOVEMENT_MODE_CONSTANT
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** Yes

### `mOVEMENT_MODE_SINUSOIDAL`

```lua
--- static
---@type integer
mOVEMENT_MODE_SINUSOIDAL
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** Yes

### `mOVEMENT_MODE_TRANSPORT`

```lua
--- static
---@type integer
mOVEMENT_MODE_TRANSPORT
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** Yes

___
