# Class `Ball`

Represents a controllable ball entity in the game. Provides access to ball properties, movement, state, and gameplay interactions for Lua scripting.

## Properties

### `type`

```lua
---@type EntityType
Ball.type
```

- **Type:** `EntityType`
- **Read\-only:** Yes
- **Static:** No

___

### `name`

```lua
---@type string
Ball.name
```

The unique identifier of the ball.

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `tag`

```lua
---@type string
Ball.tag
```

The tag associated with the ball.

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `position`

```lua
---@type Vector3
Ball.position
```

The current position of the ball in the game world.

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

### `rotation`

```lua
---@type Quaternion
Ball.rotation
```

The current rotation of the ball in the game world.

- **Type:** `Quaternion`
- **Read\-only:** Yes
- **Static:** No

___

### `basis`

```lua
---@type Basis
Ball.basis
```

The current basis of the ball.

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

___

### `blockSlot`

```lua
---@type BlockSlot
Ball.blockSlot
```

The block slot where the ball is currently located.

- **Type:** `BlockSlot`
- **Read\-only:** Yes
- **Static:** No

___

### `section`

```lua
---@type string
Ball.section
```

The ID of the section where the ball is located

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `isAlive`

```lua
---@type boolean
Ball.isAlive
```

Indicates whether the ball is currently alive and active in the game.

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `currentMove`

```lua
---@type EntityMoveType
Ball.currentMove
```

The current ball movement.

- **Type:** `EntityMoveType`
- **Read\-only:** Yes
- **Static:** No

___

### `currentGroundSide`

```lua
---@type Side
Ball.currentGroundSide
```

The side the ball is currently on. Returns nil if the ball is in the air.

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

___

### `isOnAir`

```lua
---@type boolean
Ball.isOnAir
```

Indicates whether the ball is currently on the ground.

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `jumpMode`

```lua
---@type BallJumpMode
Ball.jumpMode
```

The current jump mode of the ball.

- **Type:** `BallJumpMode`
- **Read\-only:** Yes
- **Static:** No

___

### `slowMode`

```lua
---@type boolean
Ball.slowMode
```

Enable or disable ball slow mode.

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `mirrorMode`

```lua
---@type boolean
Ball.mirrorMode
```

Enable or disable ball mirror mode.

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `isBurning`

```lua
---@type boolean
Ball.isBurning
```

Indicates whether the ball is burning

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `burningAmount`

```lua
---@type number
Ball.burningAmount
```

The current amount of burning affecting the ball.

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

___

### `isIcy`

```lua
---@type boolean
Ball.isIcy
```

Indicates whether the ball is icy or not

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `hasShield`

```lua
---@type boolean
Ball.hasShield
```

Indicates whether the ball currently has an active shield.

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `skin`

```lua
---@type integer
Ball.skin
```

The skin ID of the ball.

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

### `respawnSide`

```lua
---@type Side
Ball.respawnSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

___

### `respawnOrientation`

```lua
---@type Orientation
Ball.respawnOrientation
```

- **Type:** `Orientation`
- **Read\-only:** Yes
- **Static:** No

___

### `properties`

```lua
---@type any[]
Ball.properties
```

- **Type:** `any[]`
- **Read\-only:** Yes
- **Static:** No

___

### `localData`

```lua
---@type RawLocalData
Ball.localData
```

- **Type:** `RawLocalData`
- **Read\-only:** Yes
- **Static:** No

## Methods

### `kill`

```lua
--- @param cause LostLevelCause
--- @param timeToDie number
--- @return any
function Ball:kill(cause, timeToDie)
```

Kills the ball after a specified delay with a given cause.

- **Static:** No
- #### Parameters:
  - **cause:** `LostLevelCause`
  - **timeToDie:** `number`
- **Returns:** `any`

___
```lua
--- @param cause string
--- @param timeToDie number
--- @return any
function Ball:kill(cause, timeToDie)
```

Kills the ball after a specified delay with a custom cause.

- **Static:** No
- #### Parameters:
  - **cause:** `string`
  - **timeToDie:** `number`
- **Returns:** `any`

___

### `instaKill`

```lua
--- @param cause LostLevelCause
--- @return any
function Ball:instaKill(cause)
```

Instantly kills the ball with a given cause.

- **Static:** No
- #### Parameters:
  - **cause:** `LostLevelCause`
- **Returns:** `any`

___
```lua
--- @param cause string
--- @return any
function Ball:instaKill(cause)
```

Instantly kills the ball with a custom cause.

- **Static:** No
- #### Parameters:
  - **cause:** `string`
- **Returns:** `any`

___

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

___

### `increaseJumpMode`

```lua
--- @return any
function Ball:increaseJumpMode()
```

- **Static:** No
- **Returns:** `any`

___

### `decreaseJumpMode`

```lua
--- @return any
function Ball:decreaseJumpMode()
```

- **Static:** No
- **Returns:** `any`

___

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

___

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

___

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

___

### `unlinkAllBalls`

```lua
--- @return any
function Ball:unlinkAllBalls()
```

- **Static:** No
- **Returns:** `any`

___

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

___

### `getLinkedBalls`

```lua
--- @return Ball[]
function Ball:getLinkedBalls()
```

- **Static:** No
- **Returns:** `Ball[]`

___

### `getLinkedBallsIterator`

```lua
--- @return Ball[]
function Ball:getLinkedBallsIterator()
```

- **Static:** No
- **Returns:** `Ball[]`

___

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

___

### `increaseJumpAheadDistance`

```lua
--- @return any
function Ball:increaseJumpAheadDistance()
```

- **Static:** No
- **Returns:** `any`

___

### `decreaseJumpAheadDistance`

```lua
--- @return any
function Ball:decreaseJumpAheadDistance()
```

- **Static:** No
- **Returns:** `any`

___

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

___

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

___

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

___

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

___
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

___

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

### `asLevel`

```lua
--- @return Level
function Ball:asLevel()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Level`

___

### `asBlock`

```lua
--- @return Block
function Ball:asBlock()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Block`

___

### `asSide`

```lua
--- @return Side
function Ball:asSide()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Side`

___

### `asItem`

```lua
--- @return Item
function Ball:asItem()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Item`

___

### `asEnemy`

```lua
--- @return Enemy
function Ball:asEnemy()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Enemy`

___

### `asBall`

```lua
--- @return Ball
function Ball:asBall()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Ball`

___

### `asDecoration`

```lua
--- @return Decoration
function Ball:asDecoration()
```

Casts the current element to a specific type if possible. Throws an error if the cast is invalid.

- **Static:** No
- **Returns:** `Decoration`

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

___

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
