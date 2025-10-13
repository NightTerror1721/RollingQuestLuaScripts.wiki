# Class `BlockCounter`

Inherits from `Block`

## Properties

### `isBroken`

```lua
---@type boolean
BlockCounter.isBroken
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `times`

```lua
---@type integer
BlockCounter.times
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

### `type`

```lua
---@type EntityType
BlockCounter.type
```

- **Type:** `EntityType`
- **Read\-only:** Yes
- **Static:** No

___

### `id`

```lua
---@type integer
BlockCounter.id
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

### `name`

```lua
---@type string
BlockCounter.name
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `tag`

```lua
---@type string
BlockCounter.tag
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `position`

```lua
---@type Vector3
BlockCounter.position
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

### `rotation`

```lua
---@type Quaternion
BlockCounter.rotation
```

- **Type:** `Quaternion`
- **Read\-only:** Yes
- **Static:** No

___

### `slot`

```lua
---@type BlockSlot
BlockCounter.slot
```

- **Type:** `BlockSlot`
- **Read\-only:** Yes
- **Static:** No

___

### `upSide`

```lua
---@type Side
BlockCounter.upSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

___

### `downSide`

```lua
---@type Side
BlockCounter.downSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

___

### `leftSide`

```lua
---@type Side
BlockCounter.leftSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

___

### `rightSide`

```lua
---@type Side
BlockCounter.rightSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

___

### `frontSide`

```lua
---@type Side
BlockCounter.frontSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

___

### `backSide`

```lua
---@type Side
BlockCounter.backSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

___

### `sides`

```lua
---@type Side[]
BlockCounter.sides
```

- **Type:** `Side[]`
- **Read\-only:** Yes
- **Static:** No

___

### `neighbors`

```lua
---@type Block[]
BlockCounter.neighbors
```

- **Type:** `Block[]`
- **Read\-only:** Yes
- **Static:** No

___

### `adjacent`

```lua
---@type Block[]
BlockCounter.adjacent
```

- **Type:** `Block[]`
- **Read\-only:** Yes
- **Static:** No

___

### `upNeighbor`

```lua
---@type Block
BlockCounter.upNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

___

### `downNeighbor`

```lua
---@type Block
BlockCounter.downNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

___

### `rightNeighbor`

```lua
---@type Block
BlockCounter.rightNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

___

### `leftNeighbor`

```lua
---@type Block
BlockCounter.leftNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

___

### `frontNeighbor`

```lua
---@type Block
BlockCounter.frontNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

___

### `backNeighbor`

```lua
---@type Block
BlockCounter.backNeighbor
```

- **Type:** `Block`
- **Read\-only:** Yes
- **Static:** No

___

### `section`

```lua
---@type string
BlockCounter.section
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `isVisited`

```lua
---@type boolean
BlockCounter.isVisited
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `isMoving`

```lua
---@type boolean
BlockCounter.isMoving
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `movingSpeed`

```lua
---@type number
BlockCounter.movingSpeed
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

___

### `movingDirection`

```lua
---@type Vector3
BlockCounter.movingDirection
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

### `isInMovingRest`

```lua
---@type boolean
BlockCounter.isInMovingRest
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `intangible`

```lua
---@type boolean
BlockCounter.intangible
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `properties`

```lua
---@type any[]
BlockCounter.properties
```

- **Type:** `any[]`
- **Read\-only:** Yes
- **Static:** No

___

### `localData`

```lua
---@type RawLocalData
BlockCounter.localData
```

- **Type:** `RawLocalData`
- **Read\-only:** Yes
- **Static:** No

## Methods

### `breakBlock`

```lua
--- @return any
function BlockCounter:breakBlock()
```

- **Static:** No
- **Returns:** `any`

___

### `decrease`

```lua
--- @return any
function BlockCounter:decrease()
```

- **Static:** No
- **Returns:** `any`

___
```lua
--- @param ignoreActorsOnBlock boolean
--- @return any
function BlockCounter:decrease(ignoreActorsOnBlock)
```

- **Static:** No
- #### Parameters:
  - **ignoreActorsOnBlock:** `boolean`
- **Returns:** `any`

___

### `increase`

```lua
--- @return any
function BlockCounter:increase()
```

- **Static:** No
- **Returns:** `any`

___
```lua
--- @param ignoreActorsOnBlock boolean
--- @return any
function BlockCounter:increase(ignoreActorsOnBlock)
```

- **Static:** No
- #### Parameters:
  - **ignoreActorsOnBlock:** `boolean`
- **Returns:** `any`

___

### `setTimes`

```lua
--- @param times integer
--- @return any
function BlockCounter:setTimes(times)
```

- **Static:** No
- #### Parameters:
  - **times:** `integer`
- **Returns:** `any`

___
```lua
--- @param times integer
--- @param ignoreActorsOnBlock boolean
--- @return any
function BlockCounter:setTimes(times, ignoreActorsOnBlock)
```

- **Static:** No
- #### Parameters:
  - **times:** `integer`
  - **ignoreActorsOnBlock:** `boolean`
- **Returns:** `any`

___

### `getSide`

```lua
--- @param face Face
--- @return Side
function BlockCounter:getSide(face)
```

- **Static:** No
- #### Parameters:
  - **face:** `Face`
- **Returns:** `Side`

___

### `markAsVisited`

```lua
--- @return any
function BlockCounter:markAsVisited()
```

- **Static:** No
- **Returns:** `any`

___

### `enable`

```lua
--- @return any
function BlockCounter:enable()
```

- **Static:** No
- **Returns:** `any`

___

### `disable`

```lua
--- @return any
function BlockCounter:disable()
```

- **Static:** No
- **Returns:** `any`

___

### `asLevel`

```lua
--- @return Level
function BlockCounter:asLevel()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Level`

___

### `asBlock`

```lua
--- @return Block
function BlockCounter:asBlock()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Block`

___

### `asSide`

```lua
--- @return Side
function BlockCounter:asSide()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Side`

___

### `asItem`

```lua
--- @return Item
function BlockCounter:asItem()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Item`

___

### `asEnemy`

```lua
--- @return Enemy
function BlockCounter:asEnemy()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Enemy`

___

### `asBall`

```lua
--- @return Ball
function BlockCounter:asBall()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Ball`

___

### `asDecoration`

```lua
--- @return Decoration
function BlockCounter:asDecoration()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Decoration`
