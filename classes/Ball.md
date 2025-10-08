# Class `Ball`

## Properties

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

### `blockSlot`

```lua
---@type BlockSlot
blockSlot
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

### `isAlive`

```lua
---@type boolean
isAlive
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `currentMove`

```lua
---@type EntityMoveType
currentMove
```

- **Type:** `EntityMoveType`
- **Read\-only:** Yes
- **Static:** No

### `currentGroundSide`

```lua
---@type Side
currentGroundSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

### `isOnAir`

```lua
---@type boolean
isOnAir
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `jumpMode`

```lua
---@type BallJumpMode
jumpMode
```

- **Type:** `BallJumpMode`
- **Read\-only:** Yes
- **Static:** No

### `slowMode`

```lua
---@type boolean
slowMode
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `mirrorMode`

```lua
---@type boolean
mirrorMode
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `isBurning`

```lua
---@type boolean
isBurning
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `burningAmount`

```lua
---@type number
burningAmount
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `isIcy`

```lua
---@type boolean
isIcy
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `hasShield`

```lua
---@type boolean
hasShield
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `skin`

```lua
---@type integer
skin
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `respawnSide`

```lua
---@type Side
respawnSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

### `respawnOrientation`

```lua
---@type Orientation
respawnOrientation
```

- **Type:** `Orientation`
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

### `kill`

```lua
--- @param cause LostLevelCause
--- @param timeToDie number
--- @return any
function Ball:kill(cause, timeToDie)
```

- **Static:** No
- #### Parameters:
  - **cause:** `LostLevelCause`
  - **timeToDie:** `number`
- **Returns:** `any`

```lua
--- @param cause string
--- @param timeToDie number
--- @return any
function Ball:kill(cause, timeToDie)
```

- **Static:** No
- #### Parameters:
  - **cause:** `string`
  - **timeToDie:** `number`
- **Returns:** `any`

### `instaKill`

```lua
--- @param cause LostLevelCause
--- @return any
function Ball:instaKill(cause)
```

- **Static:** No
- #### Parameters:
  - **cause:** `LostLevelCause`
- **Returns:** `any`

```lua
--- @param cause string
--- @return any
function Ball:instaKill(cause)
```

- **Static:** No
- #### Parameters:
  - **cause:** `string`
- **Returns:** `any`

### `teleportToSide`

```lua
--- @param side Side
--- @param orientation Orientation
--- @return boolean
function Ball:teleportToSide(side, orientation)
```

- **Static:** No
- #### Parameters:
  - **side:** `Side`
  - **orientation:** `Orientation`
- **Returns:** `boolean`

### `increaseJumpMode`

```lua
--- @return any
function Ball:increaseJumpMode()
```

- **Static:** No
- **Returns:** `any`

### `decreaseJumpMode`

```lua
--- @return any
function Ball:decreaseJumpMode()
```

- **Static:** No
- **Returns:** `any`

### `doMove`

```lua
--- @param move EntityMoveType
--- @return any
function Ball:doMove(move)
```

- **Static:** No
- #### Parameters:
  - **move:** `EntityMoveType`
- **Returns:** `any`

### `linkBall`

```lua
--- @param ball Ball
--- @return any
function Ball:linkBall(ball)
```

- **Static:** No
- #### Parameters:
  - **ball:** `Ball`
- **Returns:** `any`

### `unlinkBall`

```lua
--- @param ball Ball
--- @return any
function Ball:unlinkBall(ball)
```

- **Static:** No
- #### Parameters:
  - **ball:** `Ball`
- **Returns:** `any`

### `unlinkAllBalls`

```lua
--- @return any
function Ball:unlinkAllBalls()
```

- **Static:** No
- **Returns:** `any`

### `isBallLinked`

```lua
--- @param ball Ball
--- @return boolean
function Ball:isBallLinked(ball)
```

- **Static:** No
- #### Parameters:
  - **ball:** `Ball`
- **Returns:** `boolean`

### `getLinkedBalls`

```lua
--- @return Ball[]
function Ball:getLinkedBalls()
```

- **Static:** No
- **Returns:** `Ball[]`

### `getLinkedBallsIterator`

```lua
--- @return Ball[]
function Ball:getLinkedBallsIterator()
```

- **Static:** No
- **Returns:** `Ball[]`

### `addBurningAmount`

```lua
--- @param amount number
--- @return any
function Ball:addBurningAmount(amount)
```

- **Static:** No
- #### Parameters:
  - **amount:** `number`
- **Returns:** `any`

### `increaseJumpAheadDistance`

```lua
--- @return any
function Ball:increaseJumpAheadDistance()
```

- **Static:** No
- **Returns:** `any`

### `decreaseJumpAheadDistance`

```lua
--- @return any
function Ball:decreaseJumpAheadDistance()
```

- **Static:** No
- **Returns:** `any`

### `changeGravity`

```lua
--- @param newFace Face
--- @return boolean
function Ball:changeGravity(newFace)
```

- **Static:** No
- #### Parameters:
  - **newFace:** `Face`
- **Returns:** `boolean`

### `enableShield`

```lua
--- @param seconds number
--- @return any
function Ball:enableShield(seconds)
```

- **Static:** No
- #### Parameters:
  - **seconds:** `number`
- **Returns:** `any`

### `increaseShieldTime`

```lua
--- @param seconds number
--- @return any
function Ball:increaseShieldTime(seconds)
```

- **Static:** No
- #### Parameters:
  - **seconds:** `number`
- **Returns:** `any`

### `setRespawnLocation`

```lua
--- @param side Side
--- @param orientation Orientation
--- @return any
function Ball:setRespawnLocation(side, orientation)
```

- **Static:** No
- #### Parameters:
  - **side:** `Side`
  - **orientation:** `Orientation`
- **Returns:** `any`

```lua
--- @param slot BlockSlot
--- @param face Face
--- @param orientation Orientation
--- @return any
function Ball:setRespawnLocation(slot, face, orientation)
```

- **Static:** No
- #### Parameters:
  - **slot:** `BlockSlot`
  - **face:** `Face`
  - **orientation:** `Orientation`
- **Returns:** `any`

### `collectItem`

```lua
--- @param item Item
--- @return any
function Ball:collectItem(item)
```

- **Static:** No
- #### Parameters:
  - **item:** `Item`
- **Returns:** `any`

___
___

## Static Methods

### `areBallsLinked`

```lua
--- @param ball1 Ball
--- @param ball2 Ball
--- @return boolean
function Ball.areBallsLinked(ball1, ball2)
```

- **Static:** Yes
- #### Parameters:
  - **ball1:** `Ball`
  - **ball2:** `Ball`
- **Returns:** `boolean`

### `linkBalls`

```lua
--- @param ball1 Ball
--- @param ball2 Ball
--- @return any
function Ball.linkBalls(ball1, ball2)
```

- **Static:** Yes
- #### Parameters:
  - **ball1:** `Ball`
  - **ball2:** `Ball`
- **Returns:** `any`
