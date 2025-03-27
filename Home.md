# Ball


```lua
Ball
```


---

# Ball

## addBurningAmount


```lua
(method) Ball:addBurningAmount(amount: number)
  -> any
```

## basis


```lua
Basis
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## burningAmount


```lua
number
```

readonly

## changeGravity


```lua
(method) Ball:changeGravity(newFace: Face)
  -> boolean
```

## currentGroundSide


```lua
Side
```

readonly

## currentMove


```lua
EntityMoveType
```

readonly

## decreaseJumpAheadDistance


```lua
(method) Ball:decreaseJumpAheadDistance()
  -> any
```

## decreaseJumpMode


```lua
(method) Ball:decreaseJumpMode()
  -> any
```

## doMove


```lua
(method) Ball:doMove(move: EntityMoveType)
  -> any
```

## enableShield


```lua
(method) Ball:enableShield(seconds: number)
  -> any
```

## hasShield


```lua
boolean
```

readonly

## increaseJumpAheadDistance


```lua
(method) Ball:increaseJumpAheadDistance()
  -> any
```

## increaseJumpMode


```lua
(method) Ball:increaseJumpMode()
  -> any
```

## increaseShieldTime


```lua
(method) Ball:increaseShieldTime(seconds: number)
  -> any
```

## instaKill


```lua
(method) Ball:instaKill(cause: LostLevelCause)
  -> any
```

## isAlive


```lua
boolean
```

readonly

## isBurning


```lua
boolean
```

readonly

## isIcy


```lua
boolean
```

readonly

## isOnAir


```lua
boolean
```

readonly

## jumpMode


```lua
BallJumpMode
```

readonly

## kill


```lua
(method) Ball:kill(cause: LostLevelCause, timeToDie: number)
  -> any
```

## localData


```lua
LocalData
```

readonly

## mirrorMode


```lua
boolean
```

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## respawnOrientation


```lua
Orientation
```

readonly

## respawnSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## setRespawnLocation


```lua
(method) Ball:setRespawnLocation(side: Side, orientation: Orientation)
  -> any
```

## skin


```lua
number
```

readonly

## slowMode


```lua
boolean
```

## tag


```lua
string
```

readonly

## teleportToSide


```lua
(method) Ball:teleportToSide(side: Side, orientation: Orientation)
  -> boolean
```


---

# Ball.addBurningAmount


```lua
(method) Ball:addBurningAmount(amount: number)
  -> any
```


---

# Ball.changeGravity


```lua
(method) Ball:changeGravity(newFace: Face)
  -> boolean
```


---

# Ball.decreaseJumpAheadDistance


```lua
(method) Ball:decreaseJumpAheadDistance()
  -> any
```


---

# Ball.decreaseJumpMode


```lua
(method) Ball:decreaseJumpMode()
  -> any
```


---

# Ball.doMove


```lua
(method) Ball:doMove(move: EntityMoveType)
  -> any
```


---

# Ball.enableShield


```lua
(method) Ball:enableShield(seconds: number)
  -> any
```


---

# Ball.increaseJumpAheadDistance


```lua
(method) Ball:increaseJumpAheadDistance()
  -> any
```


---

# Ball.increaseJumpMode


```lua
(method) Ball:increaseJumpMode()
  -> any
```


---

# Ball.increaseShieldTime


```lua
(method) Ball:increaseShieldTime(seconds: number)
  -> any
```


---

# Ball.instaKill


```lua
(method) Ball:instaKill(cause: LostLevelCause)
  -> any
```


---

# Ball.kill


```lua
(method) Ball:kill(cause: LostLevelCause, timeToDie: number)
  -> any
```


---

# Ball.setRespawnLocation


```lua
(method) Ball:setRespawnLocation(side: Side, orientation: Orientation)
  -> any
```


---

# Ball.teleportToSide


```lua
(method) Ball:teleportToSide(side: Side, orientation: Orientation)
  -> boolean
```


---

# BallData


```lua
BallData
```


---

# BallData

## elem


```lua
BallData
```

readonly

## initialPosition


```lua
BlockLocation
```

readonly

## properties


```lua
ElementPropertiesData
```

readonly

## scriptRef


```lua
string
```

## scriptTag


```lua
string
```

## scriptVars


```lua
ScriptVariables
```

readonly

## template


```lua
string
```


---

# BallJumpMode


```lua
enum BallJumpMode
```


---

# Basis


```lua
Basis
```


---

# Basis

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## new


```lua
function Basis.new()
  -> Basis
```

## orientation


```lua
Orientation
```

readonly

## orientationName


```lua
string
```

readonly

## turnBack


```lua
Basis
```

readonly

## turnDown


```lua
Basis
```

readonly

## turnLeft


```lua
Basis
```

readonly

## turnRight


```lua
Basis
```

readonly

## turnUp


```lua
Basis
```

readonly

## withFace


```lua
(method) Basis:withFace(face: Face)
  -> Basis
```

## withOrientation


```lua
(method) Basis:withOrientation(orientation: Orientation)
  -> Basis
```


---

# Basis.new


```lua
function Basis.new()
  -> Basis
```


---

# Basis.withFace


```lua
(method) Basis:withFace(face: Face)
  -> Basis
```


---

# Basis.withOrientation


```lua
(method) Basis:withOrientation(orientation: Orientation)
  -> Basis
```


---

# Block

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## disable


```lua
(method) Block:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) Block:enable()
  -> any
```

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) Block:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## intangible


```lua
boolean
```

## isInMovingRest


```lua
boolean
```

readonly

## isMoving


```lua
boolean
```

readonly

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## markAsVisited


```lua
(method) Block:markAsVisited()
  -> any
```

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# Block


```lua
Block
```


---

# Block.disable


```lua
(method) Block:disable()
  -> any
```


---

# Block.enable


```lua
(method) Block:enable()
  -> any
```


---

# Block.getSide


```lua
(method) Block:getSide(face: Face)
  -> Side
```


---

# Block.markAsVisited


```lua
(method) Block:markAsVisited()
  -> any
```


---

# BlockBlinking


```lua
BlockBlinking
```


---

# BlockBlinking

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## disable


```lua
(method) BlockBlinking:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) BlockBlinking:enable()
  -> any
```

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) BlockBlinking:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## intangible


```lua
boolean
```

## isInMovingRest


```lua
boolean
```

readonly

## isMoving


```lua
boolean
```

readonly

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## markAsVisited


```lua
(method) BlockBlinking:markAsVisited()
  -> any
```

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## phase


```lua
number
```

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## timeActivated


```lua
number
```

## timeBlending


```lua
number
```

## timeDeactivated


```lua
number
```

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# BlockBlinking.disable


```lua
(method) BlockBlinking:disable()
  -> any
```


---

# BlockBlinking.enable


```lua
(method) BlockBlinking:enable()
  -> any
```


---

# BlockBlinking.getSide


```lua
(method) BlockBlinking:getSide(face: Face)
  -> Side
```


---

# BlockBlinking.markAsVisited


```lua
(method) BlockBlinking:markAsVisited()
  -> any
```


---

# BlockBreaking

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## breakBlock


```lua
(method) BlockBreaking:breakBlock()
  -> any
```

## disable


```lua
(method) BlockBreaking:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) BlockBreaking:enable()
  -> any
```

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) BlockBreaking:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## intangible


```lua
boolean
```

## isBroken


```lua
boolean
```

readonly

## isInMovingRest


```lua
boolean
```

readonly

## isMoving


```lua
boolean
```

readonly

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## markAsVisited


```lua
(method) BlockBreaking:markAsVisited()
  -> any
```

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# BlockBreaking


```lua
BlockBreaking
```


---

# BlockBreaking.breakBlock


```lua
(method) BlockBreaking:breakBlock()
  -> any
```


---

# BlockBreaking.disable


```lua
(method) BlockBreaking:disable()
  -> any
```


---

# BlockBreaking.enable


```lua
(method) BlockBreaking:enable()
  -> any
```


---

# BlockBreaking.getSide


```lua
(method) BlockBreaking:getSide(face: Face)
  -> Side
```


---

# BlockBreaking.markAsVisited


```lua
(method) BlockBreaking:markAsVisited()
  -> any
```


---

# BlockCounter


```lua
BlockCounter
```


---

# BlockCounter

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## breakBlock


```lua
(method) BlockCounter:breakBlock()
  -> any
```

## decrease


```lua
(method) BlockCounter:decrease()
  -> any
```

## disable


```lua
(method) BlockCounter:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) BlockCounter:enable()
  -> any
```

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) BlockCounter:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## increase


```lua
(method) BlockCounter:increase()
  -> any
```

## intangible


```lua
boolean
```

## isBroken


```lua
boolean
```

readonly

## isInMovingRest


```lua
boolean
```

readonly

## isMoving


```lua
boolean
```

readonly

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## markAsVisited


```lua
(method) BlockCounter:markAsVisited()
  -> any
```

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## setTimes


```lua
(method) BlockCounter:setTimes(times: number)
  -> any
```

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## times


```lua
number
```

readonly

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# BlockCounter.breakBlock


```lua
(method) BlockCounter:breakBlock()
  -> any
```


---

# BlockCounter.decrease


```lua
(method) BlockCounter:decrease()
  -> any
```


---

# BlockCounter.disable


```lua
(method) BlockCounter:disable()
  -> any
```


---

# BlockCounter.enable


```lua
(method) BlockCounter:enable()
  -> any
```


---

# BlockCounter.getSide


```lua
(method) BlockCounter:getSide(face: Face)
  -> Side
```


---

# BlockCounter.increase


```lua
(method) BlockCounter:increase()
  -> any
```


---

# BlockCounter.markAsVisited


```lua
(method) BlockCounter:markAsVisited()
  -> any
```


---

# BlockCounter.setTimes


```lua
(method) BlockCounter:setTimes(times: number)
  -> any
```


---

# BlockData


```lua
BlockData
```


---

# BlockData

## back


```lua
SideData
```

readonly

## down


```lua
SideData
```

readonly

## elem


```lua
BlockData
```

readonly

## front


```lua
SideData
```

readonly

## invalidate


```lua
(method) BlockData:invalidate()
  -> any
```

## left


```lua
SideData
```

readonly

## properties


```lua
ElementPropertiesData
```

readonly

## right


```lua
SideData
```

readonly

## scriptRef


```lua
string
```

## scriptTag


```lua
string
```

## scriptVars


```lua
ScriptVariables
```

readonly

## sides


```lua
SideData[]
```

readonly

## template


```lua
string
```

## up


```lua
SideData
```

readonly

## x


```lua
number
```

## y


```lua
number
```

## z


```lua
number
```


---

# BlockData.invalidate


```lua
(method) BlockData:invalidate()
  -> any
```


---

# BlockDimensional

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## disable


```lua
(method) BlockDimensional:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) BlockDimensional:enable()
  -> any
```

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) BlockDimensional:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## intangible


```lua
boolean
```

## isBackSideActivated


```lua
boolean
```

## isDownSideActivated


```lua
boolean
```

## isFrontSideActivated


```lua
boolean
```

## isInMovingRest


```lua
boolean
```

readonly

## isLeftSideActivated


```lua
boolean
```

## isMoving


```lua
boolean
```

readonly

## isRightSideActivated


```lua
boolean
```

## isSideActivated


```lua
(method) BlockDimensional:isSideActivated(face: Face)
  -> boolean
```

## isUpSideActivated


```lua
boolean
```

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## markAsVisited


```lua
(method) BlockDimensional:markAsVisited()
  -> any
```

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## setSideActivated


```lua
(method) BlockDimensional:setSideActivated(face: Face, activated: boolean)
  -> any
```

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# BlockDimensional


```lua
BlockDimensional
```


---

# BlockDimensional.disable


```lua
(method) BlockDimensional:disable()
  -> any
```


---

# BlockDimensional.enable


```lua
(method) BlockDimensional:enable()
  -> any
```


---

# BlockDimensional.getSide


```lua
(method) BlockDimensional:getSide(face: Face)
  -> Side
```


---

# BlockDimensional.isSideActivated


```lua
(method) BlockDimensional:isSideActivated(face: Face)
  -> boolean
```


---

# BlockDimensional.markAsVisited


```lua
(method) BlockDimensional:markAsVisited()
  -> any
```


---

# BlockDimensional.setSideActivated


```lua
(method) BlockDimensional:setSideActivated(face: Face, activated: boolean)
  -> any
```


---

# BlockElevator


```lua
BlockElevator
```


---

# BlockElevator

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## backwardSteps


```lua
number
```

readonly

## delayTime


```lua
number
```

readonly

## direction


```lua
WorldDirection
```

readonly

## disable


```lua
(method) BlockElevator:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) BlockElevator:enable()
  -> any
```

## forwardSteps


```lua
number
```

readonly

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) BlockElevator:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## intangible


```lua
boolean
```

## isInMovingRest


```lua
boolean
```

readonly

## isMoving


```lua
boolean
```

readonly

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## mOVEMENT_MODE_CONSTANT


```lua
number
```

static readonly

## mOVEMENT_MODE_SINUSOIDAL


```lua
number
```

static readonly

## mOVEMENT_MODE_TRANSPORT


```lua
number
```

static readonly

## markAsVisited


```lua
(method) BlockElevator:markAsVisited()
  -> any
```

## movementMode


```lua
number
```

readonly

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## speed


```lua
number
```

readonly

## tag


```lua
string
```

readonly

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# BlockElevator.disable


```lua
(method) BlockElevator:disable()
  -> any
```


---

# BlockElevator.enable


```lua
(method) BlockElevator:enable()
  -> any
```


---

# BlockElevator.getSide


```lua
(method) BlockElevator:getSide(face: Face)
  -> Side
```


---

# BlockElevator.markAsVisited


```lua
(method) BlockElevator:markAsVisited()
  -> any
```


---

# BlockGhost

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## disable


```lua
(method) BlockGhost:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) BlockGhost:enable()
  -> any
```

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) BlockGhost:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## intangible


```lua
boolean
```

## isInMovingRest


```lua
boolean
```

readonly

## isMoving


```lua
boolean
```

readonly

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## markAsVisited


```lua
(method) BlockGhost:markAsVisited()
  -> any
```

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# BlockGhost


```lua
BlockGhost
```


---

# BlockGhost.disable


```lua
(method) BlockGhost:disable()
  -> any
```


---

# BlockGhost.enable


```lua
(method) BlockGhost:enable()
  -> any
```


---

# BlockGhost.getSide


```lua
(method) BlockGhost:getSide(face: Face)
  -> Side
```


---

# BlockGhost.markAsVisited


```lua
(method) BlockGhost:markAsVisited()
  -> any
```


---

# BlockInvisible


```lua
BlockInvisible
```


---

# BlockInvisible

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## disable


```lua
(method) BlockInvisible:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) BlockInvisible:enable()
  -> any
```

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) BlockInvisible:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## intangible


```lua
boolean
```

## isFarInvisible


```lua
boolean
```

readonly

## isFullInvisible


```lua
boolean
```

readonly

## isInMovingRest


```lua
boolean
```

readonly

## isMoving


```lua
boolean
```

readonly

## isNearInvisible


```lua
boolean
```

readonly

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## markAsVisited


```lua
(method) BlockInvisible:markAsVisited()
  -> any
```

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# BlockInvisible.disable


```lua
(method) BlockInvisible:disable()
  -> any
```


---

# BlockInvisible.enable


```lua
(method) BlockInvisible:enable()
  -> any
```


---

# BlockInvisible.getSide


```lua
(method) BlockInvisible:getSide(face: Face)
  -> Side
```


---

# BlockInvisible.markAsVisited


```lua
(method) BlockInvisible:markAsVisited()
  -> any
```


---

# BlockLocation


```lua
BlockLocation
```


---

# BlockLocation

## direction


```lua
Orientation
```

## side


```lua
Face
```

## x


```lua
number
```

## y


```lua
number
```

## z


```lua
number
```


---

# BlockSlot


```lua
BlockSlot
```


---

# BlockSlot

## default


```lua
BlockSlot
```

static readonly

## new


```lua
function BlockSlot.new(x: number, y: number, z: number)
  -> BlockSlot
```

## position


```lua
Vector3
```

readonly

## translate


```lua
(method) BlockSlot:translate(dx: number, dy: number, dz: number)
  -> BlockSlot
```

## translateFromBasis


```lua
(method) BlockSlot:translateFromBasis(basis: Basis, dx: number, dy: number, dz: number)
  -> BlockSlot
```

## x


```lua
number
```

readonly

## y


```lua
number
```

readonly

## z


```lua
number
```

readonly


---

# BlockSlot.new


```lua
function BlockSlot.new(x: number, y: number, z: number)
  -> BlockSlot
```


---

# BlockSlot.translate


```lua
(method) BlockSlot:translate(dx: number, dy: number, dz: number)
  -> BlockSlot
```


---

# BlockSlot.translateFromBasis


```lua
(method) BlockSlot:translateFromBasis(basis: Basis, dx: number, dy: number, dz: number)
  -> BlockSlot
```


---

# BlockToggle


```lua
BlockToggle
```


---

# BlockToggle

## activate


```lua
(method) BlockToggle:activate()
  -> any
```

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## color


```lua
LevelColor
```

readonly

## deactivate


```lua
(method) BlockToggle:deactivate()
  -> any
```

## disable


```lua
(method) BlockToggle:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) BlockToggle:enable()
  -> any
```

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) BlockToggle:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## intangible


```lua
boolean
```

## isActivated


```lua
boolean
```

## isInMovingRest


```lua
boolean
```

readonly

## isMoving


```lua
boolean
```

readonly

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## markAsVisited


```lua
(method) BlockToggle:markAsVisited()
  -> any
```

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# BlockToggle.activate


```lua
(method) BlockToggle:activate()
  -> any
```


---

# BlockToggle.deactivate


```lua
(method) BlockToggle:deactivate()
  -> any
```


---

# BlockToggle.disable


```lua
(method) BlockToggle:disable()
  -> any
```


---

# BlockToggle.enable


```lua
(method) BlockToggle:enable()
  -> any
```


---

# BlockToggle.getSide


```lua
(method) BlockToggle:getSide(face: Face)
  -> Side
```


---

# BlockToggle.markAsVisited


```lua
(method) BlockToggle:markAsVisited()
  -> any
```


---

# BlockTrigger

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## disable


```lua
(method) BlockTrigger:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) BlockTrigger:enable()
  -> any
```

## fire


```lua
(method) BlockTrigger:fire(ball: Ball)
  -> boolean
```

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) BlockTrigger:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## intangible


```lua
boolean
```

## isInMovingRest


```lua
boolean
```

readonly

## isMoving


```lua
boolean
```

readonly

## isOneShot


```lua
boolean
```

readonly

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## markAsVisited


```lua
(method) BlockTrigger:markAsVisited()
  -> any
```

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## triggerCount


```lua
number
```

readonly

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# BlockTrigger


```lua
BlockTrigger
```


---

# BlockTrigger.disable


```lua
(method) BlockTrigger:disable()
  -> any
```


---

# BlockTrigger.enable


```lua
(method) BlockTrigger:enable()
  -> any
```


---

# BlockTrigger.fire


```lua
(method) BlockTrigger:fire(ball: Ball)
  -> boolean
```


---

# BlockTrigger.getSide


```lua
(method) BlockTrigger:getSide(face: Face)
  -> Side
```


---

# BlockTrigger.markAsVisited


```lua
(method) BlockTrigger:markAsVisited()
  -> any
```


---

# BlockWarp

## activate


```lua
(method) BlockWarp:activate()
  -> any
```

## adjacent


```lua
Block[]
```

readonly

## backNeighbor


```lua
Block
```

readonly

## backSide


```lua
Side
```

readonly

## deactivate


```lua
(method) BlockWarp:deactivate()
  -> any
```

## disable


```lua
(method) BlockWarp:disable()
  -> any
```

## downNeighbor


```lua
Block
```

readonly

## downSide


```lua
Side
```

readonly

## enable


```lua
(method) BlockWarp:enable()
  -> any
```

## frontNeighbor


```lua
Block
```

readonly

## frontSide


```lua
Side
```

readonly

## getSide


```lua
(method) BlockWarp:getSide(face: Face)
  -> Side
```

## id


```lua
number
```

readonly

## intangible


```lua
boolean
```

## isActivated


```lua
boolean
```

readonly

## isInMovingRest


```lua
boolean
```

readonly

## isMoving


```lua
boolean
```

readonly

## isVisited


```lua
boolean
```

readonly

## leftNeighbor


```lua
Block
```

readonly

## leftSide


```lua
Side
```

readonly

## localData


```lua
LocalData
```

readonly

## markAsVisited


```lua
(method) BlockWarp:markAsVisited()
  -> any
```

## movingDirection


```lua
Vector3
```

readonly

## movingSpeed


```lua
number
```

readonly

## name


```lua
string
```

readonly

## neighbors


```lua
Block[]
```

readonly

## nextLevel


```lua
string
```

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## requiredAllKeys


```lua
boolean
```

## rightNeighbor


```lua
Block
```

readonly

## rightSide


```lua
Side
```

readonly

## rotation


```lua
Quaternion
```

readonly

## sides


```lua
Side[]
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## upNeighbor


```lua
Block
```

readonly

## upSide


```lua
Side
```

readonly


---

# BlockWarp


```lua
BlockWarp
```


---

# BlockWarp.activate


```lua
(method) BlockWarp:activate()
  -> any
```


---

# BlockWarp.deactivate


```lua
(method) BlockWarp:deactivate()
  -> any
```


---

# BlockWarp.disable


```lua
(method) BlockWarp:disable()
  -> any
```


---

# BlockWarp.enable


```lua
(method) BlockWarp:enable()
  -> any
```


---

# BlockWarp.getSide


```lua
(method) BlockWarp:getSide(face: Face)
  -> Side
```


---

# BlockWarp.markAsVisited


```lua
(method) BlockWarp:markAsVisited()
  -> any
```


---

# CameraLookPosition


```lua
enum CameraLookPosition
```


---

# Campaign

## episodeCount


```lua
number
```

static readonly

## episodes


```lua
CampaignEpisode[]
```

static readonly

## firstNormalLevel


```lua
CampaignLevel
```

static readonly

## getEpisode


```lua
function Campaign.getEpisode(index: number)
  -> CampaignEpisode
```

## getNormalLevelByNumber


```lua
function Campaign.getNormalLevelByNumber(number: number)
  -> CampaignLevel
```

## globalData


```lua
CampaignLocalData
```

static readonly

## hasEpisode


```lua
function Campaign.hasEpisode(name: string)
  -> boolean
```

## isLoopModeEnabled


```lua
boolean
```

static readonly

## isNormalSaveGameEnabled


```lua
boolean
```

static readonly

## levelsUntilSaveGame


```lua
number
```

static readonly

## name


```lua
string
```

static readonly

## normalLevelsCount


```lua
number
```

static readonly

## randomBonusBallsCount


```lua
number
```

static readonly

## randomBonusMusic


```lua
string[]
```

static readonly

## randomBonusMusicCount


```lua
number
```

static readonly

## requiredFruitsToBonus


```lua
number
```

static readonly


---

# Campaign


```lua
Campaign
```


---

# Campaign.getEpisode


```lua
function Campaign.getEpisode(index: number)
  -> CampaignEpisode
```


---

# Campaign.getNormalLevelByNumber


```lua
function Campaign.getNormalLevelByNumber(number: number)
  -> CampaignLevel
```


---

# Campaign.hasEpisode


```lua
function Campaign.hasEpisode(name: string)
  -> boolean
```


---

# CampaignCompletionState


```lua
CampaignCompletionState
```


---

# CampaignCompletionState

## applyUpdateLevelRequest


```lua
(method) CampaignCompletionState:applyUpdateLevelRequest(request: UpdateLevelRequest)
  -> any
```

## createUpdateLevelRequest


```lua
(method) CampaignCompletionState:createUpdateLevelRequest(level: CampaignLevel)
  -> UpdateLevelRequest
```

## getEpisodeState


```lua
(method) CampaignCompletionState:getEpisodeState(episode: CampaignEpisode)
  -> EpisodeCompletionState
```

## getLevelState


```lua
(method) CampaignCompletionState:getLevelState(level: CampaignLevel)
  -> EpisodeCompletionState
```

## hasAllFruitsCollected


```lua
(method) CampaignCompletionState:hasAllFruitsCollected(campaign: Campaign)
  -> boolean
```

## isLevelCompleted


```lua
(method) CampaignCompletionState:isLevelCompleted(level: CampaignLevel)
  -> boolean
```

## setLevelBestLevelTime


```lua
(method) CampaignCompletionState:setLevelBestLevelTime(level: CampaignLevel, bestLevelTime: number)
  -> any
```

## setLevelBestScoreLevel


```lua
(method) CampaignCompletionState:setLevelBestScoreLevel(level: CampaignLevel, bestScoreLevel: number)
  -> any
```

## setLevelIsCompleted


```lua
(method) CampaignCompletionState:setLevelIsCompleted(level: CampaignLevel, isCompleted: boolean)
  -> any
```

## setLevelIsCompletedWithinHourglassTime


```lua
(method) CampaignCompletionState:setLevelIsCompletedWithinHourglassTime(level: CampaignLevel, isCompletedWithinHourglassTime: boolean)
  -> any
```

## setLevelIsDiscovered


```lua
(method) CampaignCompletionState:setLevelIsDiscovered(level: CampaignLevel, isDiscovered: boolean)
  -> any
```

## setLevelIsFruitCollected


```lua
(method) CampaignCompletionState:setLevelIsFruitCollected(level: CampaignLevel, isFruitCollected: boolean)
  -> any
```

## setLevelIsTreasureCollected


```lua
(method) CampaignCompletionState:setLevelIsTreasureCollected(level: CampaignLevel, isTreasureCollected: boolean)
  -> any
```

## updateLevelState


```lua
(method) CampaignCompletionState:updateLevelState(level: CampaignLevel, isDiscovered?: boolean, isCompleted?: boolean, isTreasureCollected?: boolean, isFruitCollected?: boolean, isCompletedWithinHourglassTime?: boolean, bestScoreLevel?: number, bestLevelTime?: number)
  -> any
```


---

# CampaignCompletionState.applyUpdateLevelRequest


```lua
(method) CampaignCompletionState:applyUpdateLevelRequest(request: UpdateLevelRequest)
  -> any
```


---

# CampaignCompletionState.createUpdateLevelRequest


```lua
(method) CampaignCompletionState:createUpdateLevelRequest(level: CampaignLevel)
  -> UpdateLevelRequest
```


---

# CampaignCompletionState.getEpisodeState


```lua
(method) CampaignCompletionState:getEpisodeState(episode: CampaignEpisode)
  -> EpisodeCompletionState
```


---

# CampaignCompletionState.getLevelState


```lua
(method) CampaignCompletionState:getLevelState(level: CampaignLevel)
  -> EpisodeCompletionState
```


---

# CampaignCompletionState.hasAllFruitsCollected


```lua
(method) CampaignCompletionState:hasAllFruitsCollected(campaign: Campaign)
  -> boolean
```


---

# CampaignCompletionState.isLevelCompleted


```lua
(method) CampaignCompletionState:isLevelCompleted(level: CampaignLevel)
  -> boolean
```


---

# CampaignCompletionState.setLevelBestLevelTime


```lua
(method) CampaignCompletionState:setLevelBestLevelTime(level: CampaignLevel, bestLevelTime: number)
  -> any
```


---

# CampaignCompletionState.setLevelBestScoreLevel


```lua
(method) CampaignCompletionState:setLevelBestScoreLevel(level: CampaignLevel, bestScoreLevel: number)
  -> any
```


---

# CampaignCompletionState.setLevelIsCompleted


```lua
(method) CampaignCompletionState:setLevelIsCompleted(level: CampaignLevel, isCompleted: boolean)
  -> any
```


---

# CampaignCompletionState.setLevelIsCompletedWithinHourglassTime


```lua
(method) CampaignCompletionState:setLevelIsCompletedWithinHourglassTime(level: CampaignLevel, isCompletedWithinHourglassTime: boolean)
  -> any
```


---

# CampaignCompletionState.setLevelIsDiscovered


```lua
(method) CampaignCompletionState:setLevelIsDiscovered(level: CampaignLevel, isDiscovered: boolean)
  -> any
```


---

# CampaignCompletionState.setLevelIsFruitCollected


```lua
(method) CampaignCompletionState:setLevelIsFruitCollected(level: CampaignLevel, isFruitCollected: boolean)
  -> any
```


---

# CampaignCompletionState.setLevelIsTreasureCollected


```lua
(method) CampaignCompletionState:setLevelIsTreasureCollected(level: CampaignLevel, isTreasureCollected: boolean)
  -> any
```


---

# CampaignCompletionState.updateLevelState


```lua
(method) CampaignCompletionState:updateLevelState(level: CampaignLevel, isDiscovered?: boolean, isCompleted?: boolean, isTreasureCollected?: boolean, isFruitCollected?: boolean, isCompletedWithinHourglassTime?: boolean, bestScoreLevel?: number, bestLevelTime?: number)
  -> any
```


---

# CampaignEpisode

## bonusLevels


```lua
CampaignLevel[]
```

readonly

## bonusLevelsCount


```lua
number
```

readonly

## campaign


```lua
Campaign
```

readonly

## getBonusLevel


```lua
(method) CampaignEpisode:getBonusLevel(index: number)
  -> CampaignLevel
```

## getBonusLevelByNormalLevelIndex


```lua
(method) CampaignEpisode:getBonusLevelByNormalLevelIndex(normalLevelIndex: number)
  -> CampaignLevel
```

## getNormalLevel


```lua
(method) CampaignEpisode:getNormalLevel(index: number)
  -> CampaignLevel
```

## getSecretLevel


```lua
(method) CampaignEpisode:getSecretLevel(name: string)
  -> CampaignLevel
```

## hasSecretLevel


```lua
(method) CampaignEpisode:hasSecretLevel(name: string)
  -> boolean
```

## index


```lua
number
```

readonly

## isLocked


```lua
boolean
```

readonly

## isUnlocked


```lua
boolean
```

readonly

## name


```lua
string
```

readonly

## normalLevels


```lua
CampaignLevel[]
```

readonly

## normalLevelsCount


```lua
number
```

readonly

## overrideMusic


```lua
string
```

readonly

## overrideTheme


```lua
string
```

readonly

## overrideThemeMode


```lua
ThemeMode?
```

readonly

## requiredFruitsToBonus


```lua
number
```

readonly

## secretLevels


```lua
CampaignLevel[]
```

readonly

## secretLevelsCount


```lua
number
```

readonly

## selectableBallsCount


```lua
number
```

readonly

## unlockedNormalLevels


```lua
number
```

readonly


---

# CampaignEpisode


```lua
CampaignEpisode
```


---

# CampaignEpisode.getBonusLevel


```lua
(method) CampaignEpisode:getBonusLevel(index: number)
  -> CampaignLevel
```


---

# CampaignEpisode.getBonusLevelByNormalLevelIndex


```lua
(method) CampaignEpisode:getBonusLevelByNormalLevelIndex(normalLevelIndex: number)
  -> CampaignLevel
```


---

# CampaignEpisode.getNormalLevel


```lua
(method) CampaignEpisode:getNormalLevel(index: number)
  -> CampaignLevel
```


---

# CampaignEpisode.getSecretLevel


```lua
(method) CampaignEpisode:getSecretLevel(name: string)
  -> CampaignLevel
```


---

# CampaignEpisode.hasSecretLevel


```lua
(method) CampaignEpisode:hasSecretLevel(name: string)
  -> boolean
```


---

# CampaignLevel

## alias


```lua
string
```

readonly

## associatedBonusLevel


```lua
CampaignLevel
```

readonly

## campaign


```lua
Campaign
```

readonly

## episode


```lua
CampaignEpisode
```

readonly

## explorationName


```lua
string
```

readonly

## hasAssociatedBonusLevel


```lua
boolean
```

readonly

## hasNextNormalLevel


```lua
boolean
```

readonly

## hasValidNumber


```lua
boolean
```

readonly

## index


```lua
number
```

readonly

## isBonus


```lua
boolean
```

readonly

## isCompleted


```lua
boolean
```

readonly

## isCompletedWithinHourglassTime


```lua
boolean
```

readonly

## isFruitCollected


```lua
boolean
```

readonly

## isHidden


```lua
boolean
```

readonly

## isLocked


```lua
boolean
```

readonly

## isNormal


```lua
boolean
```

readonly

## isPenaltyEnabled


```lua
boolean
```

readonly

## isSecret


```lua
boolean
```

readonly

## isTreasureCollected


```lua
boolean
```

readonly

## isUnlocked


```lua
boolean
```

readonly

## name


```lua
string
```

readonly

## nextNormalLevel


```lua
CampaignLevel
```

readonly

## number


```lua
number
```

readonly

## overrideMusic


```lua
string
```

readonly

## overrideTheme


```lua
string
```

readonly

## overrideThemeMode


```lua
ThemeMode?
```

readonly

## useRandomBonusBall


```lua
boolean
```

readonly

## useRandomBonusMusic


```lua
boolean
```

readonly


---

# CampaignLevel


```lua
CampaignLevel
```


---

# CampaignLocalData


```lua
CampaignLocalData
```


---

# CampaignLocalData


---

# Color


```lua
Color
```


---

# Color

## black


```lua
Color
```

static readonly

## blue


```lua
Color
```

static readonly

## clear


```lua
Color
```

static readonly

## cyan


```lua
Color
```

static readonly

## gamma


```lua
Color
```

readonly

## gray


```lua
Color
```

static readonly

## grayscale


```lua
number
```

readonly

## green


```lua
Color
```

static readonly

## grey


```lua
Color
```

static readonly

## item


```lua
number
```

## lerp


```lua
function Color.lerp(a: Color, b: Color, t: number)
  -> Color
```

## lerpUnclamped


```lua
function Color.lerpUnclamped(a: Color, b: Color, t: number)
  -> Color
```

## linear


```lua
Color
```

readonly

## magenta


```lua
Color
```

static readonly

## maxColorComponent


```lua
number
```

readonly

## new


```lua
function Color.new()
  -> Color
```

## red


```lua
Color
```

static readonly

## white


```lua
Color
```

static readonly

## yellow


```lua
Color
```

static readonly


---

# Color.lerp


```lua
function Color.lerp(a: Color, b: Color, t: number)
  -> Color
```


---

# Color.lerpUnclamped


```lua
function Color.lerpUnclamped(a: Color, b: Color, t: number)
  -> Color
```


---

# Color.new


```lua
function Color.new()
  -> Color
```


---

# Decoration

## basis


```lua
Basis
```

readonly

## disable


```lua
(method) Decoration:disable()
  -> any
```

## enable


```lua
(method) Decoration:enable()
  -> any
```

## isEnabled


```lua
boolean
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly


---

# Decoration


```lua
Decoration
```


---

# Decoration.disable


```lua
(method) Decoration:disable()
  -> any
```


---

# Decoration.enable


```lua
(method) Decoration:enable()
  -> any
```


---

# DecorationData


```lua
DecorationData
```


---

# DecorationData

## direction


```lua
Orientation
```

## elem


```lua
DecorationData
```

readonly

## properties


```lua
ElementPropertiesData
```

readonly

## scriptRef


```lua
string
```

## scriptTag


```lua
string
```

## scriptVars


```lua
ScriptVariables
```

readonly

## template


```lua
string
```


---

# Dialog


```lua
Dialog
```


---

# Dialog

## createCloseable


```lua
function Dialog.createCloseable(message: string, backgroundColor: Color)
  -> any
```

## createManual


```lua
function Dialog.createManual(dialogId: string, message: string, backgroundColor: Color)
  -> any
```

## createTemporary


```lua
function Dialog.createTemporary(message: string, duration: number, backgroundColor: Color)
  -> any
```

## destroyManual


```lua
function Dialog.destroyManual(dialogId: string)
  -> any
```

## existsManual


```lua
function Dialog.existsManual(dialogId: string)
  -> boolean
```

## openCloseable


```lua
function Dialog.openCloseable(messageId: string, backgroundColor: Color)
  -> any
```

## openManual


```lua
function Dialog.openManual(dialogId: string, messageId: string, backgroundColor: Color)
  -> any
```

## openTemporary


```lua
function Dialog.openTemporary(messageId: string, duration: number, backgroundColor: Color)
  -> any
```


---

# Dialog.createCloseable


```lua
function Dialog.createCloseable(message: string, backgroundColor: Color)
  -> any
```


---

# Dialog.createManual


```lua
function Dialog.createManual(dialogId: string, message: string, backgroundColor: Color)
  -> any
```


---

# Dialog.createTemporary


```lua
function Dialog.createTemporary(message: string, duration: number, backgroundColor: Color)
  -> any
```


---

# Dialog.destroyManual


```lua
function Dialog.destroyManual(dialogId: string)
  -> any
```


---

# Dialog.existsManual


```lua
function Dialog.existsManual(dialogId: string)
  -> boolean
```


---

# Dialog.openCloseable


```lua
function Dialog.openCloseable(messageId: string, backgroundColor: Color)
  -> any
```


---

# Dialog.openManual


```lua
function Dialog.openManual(dialogId: string, messageId: string, backgroundColor: Color)
  -> any
```


---

# Dialog.openTemporary


```lua
function Dialog.openTemporary(messageId: string, duration: number, backgroundColor: Color)
  -> any
```


---

# ElementPropertiesData

## getBooleanProperty


```lua
(method) ElementPropertiesData:getBooleanProperty(name: string)
  -> boolean
```

## getEnumOrdinalProperty


```lua
(method) ElementPropertiesData:getEnumOrdinalProperty(name: string)
  -> number
```

## getEnumProperty


```lua
(method) ElementPropertiesData:getEnumProperty(name: string)
  -> string
```

## getFloatProperty


```lua
(method) ElementPropertiesData:getFloatProperty(name: string)
  -> number
```

## getIntegerProperty


```lua
(method) ElementPropertiesData:getIntegerProperty(name: string)
  -> number
```

## getStringProperty


```lua
(method) ElementPropertiesData:getStringProperty(name: string)
  -> string
```

## setBooleanProperty


```lua
(method) ElementPropertiesData:setBooleanProperty(name: string, value: boolean)
  -> any
```

## setEnumOrdinalProperty


```lua
(method) ElementPropertiesData:setEnumOrdinalProperty(name: string, value: number)
  -> any
```

## setEnumProperty


```lua
(method) ElementPropertiesData:setEnumProperty(name: string, value: string)
  -> any
```

## setFloatProperty


```lua
(method) ElementPropertiesData:setFloatProperty(name: string, value: number)
  -> any
```

## setIntegerProperty


```lua
(method) ElementPropertiesData:setIntegerProperty(name: string, value: number)
  -> any
```

## setStringProperty


```lua
(method) ElementPropertiesData:setStringProperty(name: string, value: string)
  -> any
```


---

# ElementPropertiesData


```lua
ElementPropertiesData
```


---

# ElementPropertiesData.getBooleanProperty


```lua
(method) ElementPropertiesData:getBooleanProperty(name: string)
  -> boolean
```


---

# ElementPropertiesData.getEnumOrdinalProperty


```lua
(method) ElementPropertiesData:getEnumOrdinalProperty(name: string)
  -> number
```


---

# ElementPropertiesData.getEnumProperty


```lua
(method) ElementPropertiesData:getEnumProperty(name: string)
  -> string
```


---

# ElementPropertiesData.getFloatProperty


```lua
(method) ElementPropertiesData:getFloatProperty(name: string)
  -> number
```


---

# ElementPropertiesData.getIntegerProperty


```lua
(method) ElementPropertiesData:getIntegerProperty(name: string)
  -> number
```


---

# ElementPropertiesData.getStringProperty


```lua
(method) ElementPropertiesData:getStringProperty(name: string)
  -> string
```


---

# ElementPropertiesData.setBooleanProperty


```lua
(method) ElementPropertiesData:setBooleanProperty(name: string, value: boolean)
  -> any
```


---

# ElementPropertiesData.setEnumOrdinalProperty


```lua
(method) ElementPropertiesData:setEnumOrdinalProperty(name: string, value: number)
  -> any
```


---

# ElementPropertiesData.setEnumProperty


```lua
(method) ElementPropertiesData:setEnumProperty(name: string, value: string)
  -> any
```


---

# ElementPropertiesData.setFloatProperty


```lua
(method) ElementPropertiesData:setFloatProperty(name: string, value: number)
  -> any
```


---

# ElementPropertiesData.setIntegerProperty


```lua
(method) ElementPropertiesData:setIntegerProperty(name: string, value: number)
  -> any
```


---

# ElementPropertiesData.setStringProperty


```lua
(method) ElementPropertiesData:setStringProperty(name: string, value: string)
  -> any
```


---

# ElementPropertyInfo

## defaultValue


```lua
any
```

readonly

## description


```lua
string
```

readonly

## enumValues


```lua
any[]
```

readonly

## isHidden


```lua
boolean
```

readonly

## name


```lua
string
```

readonly

## type


```lua
string
```

readonly


---

# ElementPropertyInfo


```lua
ElementPropertyInfo
```


---

# Elements

## tagged


```lua
TaggedElementsTable
```

static readonly


---

# Elements


```lua
Elements
```


---

# Enemy


```lua
Enemy
```


---

# Enemy

## basis


```lua
Basis
```

readonly

## currentGroundSide


```lua
Side
```

readonly

## disable


```lua
(method) Enemy:disable()
  -> any
```

## disableInteraction


```lua
(method) Enemy:disableInteraction(interaction: EnemyInteraction)
  -> any
```

## enable


```lua
(method) Enemy:enable()
  -> any
```

## enableInteraction


```lua
(method) Enemy:enableInteraction(interaction: EnemyInteraction)
  -> any
```

## isInteractionEnabled


```lua
(method) Enemy:isInteractionEnabled(interaction: EnemyInteraction)
  -> boolean
```

## kill


```lua
(method) Enemy:kill()
  -> any
```

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## setInteractionEnabled


```lua
(method) Enemy:setInteractionEnabled(interaction: EnemyInteraction, enabled: boolean)
  -> any
```

## tag


```lua
string
```

readonly


---

# Enemy.disable


```lua
(method) Enemy:disable()
  -> any
```


---

# Enemy.disableInteraction


```lua
(method) Enemy:disableInteraction(interaction: EnemyInteraction)
  -> any
```


---

# Enemy.enable


```lua
(method) Enemy:enable()
  -> any
```


---

# Enemy.enableInteraction


```lua
(method) Enemy:enableInteraction(interaction: EnemyInteraction)
  -> any
```


---

# Enemy.isInteractionEnabled


```lua
(method) Enemy:isInteractionEnabled(interaction: EnemyInteraction)
  -> boolean
```


---

# Enemy.kill


```lua
(method) Enemy:kill()
  -> any
```


---

# Enemy.setInteractionEnabled


```lua
(method) Enemy:setInteractionEnabled(interaction: EnemyInteraction, enabled: boolean)
  -> any
```


---

# EnemyData

## disableInteraction


```lua
(method) EnemyData:disableInteraction(interaction: EnemyInteraction)
  -> any
```

## elem


```lua
EnemyData
```

readonly

## enableInteraction


```lua
(method) EnemyData:enableInteraction(interaction: EnemyInteraction)
  -> any
```

## initialPosition


```lua
BlockLocation
```

readonly

## interactions


```lua
EnemyInteraction[]
```

readonly

## isInteractionEnabled


```lua
(method) EnemyData:isInteractionEnabled(interaction: EnemyInteraction)
  -> boolean
```

## properties


```lua
ElementPropertiesData
```

readonly

## scriptRef


```lua
string
```

## scriptTag


```lua
string
```

## scriptVars


```lua
ScriptVariables
```

readonly

## setInteractionEnabled


```lua
(method) EnemyData:setInteractionEnabled(interaction: EnemyInteraction, enabled: boolean)
  -> any
```

## template


```lua
string
```


---

# EnemyData


```lua
EnemyData
```


---

# EnemyData.disableInteraction


```lua
(method) EnemyData:disableInteraction(interaction: EnemyInteraction)
  -> any
```


---

# EnemyData.enableInteraction


```lua
(method) EnemyData:enableInteraction(interaction: EnemyInteraction)
  -> any
```


---

# EnemyData.isInteractionEnabled


```lua
(method) EnemyData:isInteractionEnabled(interaction: EnemyInteraction)
  -> boolean
```


---

# EnemyData.setInteractionEnabled


```lua
(method) EnemyData:setInteractionEnabled(interaction: EnemyInteraction, enabled: boolean)
  -> any
```


---

# EnemyInteraction


```lua
enum EnemyInteraction
```


---

# EntityMoveType


```lua
enum EntityMoveType
```


---

# EpisodeCompletionState

## bestLevelTime


```lua
number
```

readonly

## bestScoreLevel


```lua
number
```

readonly

## getBonusCompletedCount


```lua
(method) EpisodeCompletionState:getBonusCompletedCount(episode: CampaignEpisode)
  -> number
```

## getCollectedFruitsCount


```lua
(method) EpisodeCompletionState:getCollectedFruitsCount(episode: CampaignEpisode)
  -> number
```

## getLevelState


```lua
(method) EpisodeCompletionState:getLevelState(level: CampaignLevel)
  -> EpisodeCompletionState
```

## getNormalCompletedCount


```lua
(method) EpisodeCompletionState:getNormalCompletedCount(episode: CampaignEpisode)
  -> number
```

## getSecretCompletedCount


```lua
(method) EpisodeCompletionState:getSecretCompletedCount(episode: CampaignEpisode)
  -> number
```

## hasAllBonusCompleted


```lua
(method) EpisodeCompletionState:hasAllBonusCompleted(episode: CampaignEpisode)
  -> boolean
```

## hasAllFruitsCollected


```lua
(method) EpisodeCompletionState:hasAllFruitsCollected(episode: CampaignEpisode)
  -> boolean
```

## hasAllNormalCompleted


```lua
(method) EpisodeCompletionState:hasAllNormalCompleted(episode: CampaignEpisode)
  -> boolean
```

## hasAllSecretCompleted


```lua
(method) EpisodeCompletionState:hasAllSecretCompleted(episode: CampaignEpisode)
  -> boolean
```

## hasAnyBonusCompleted


```lua
(method) EpisodeCompletionState:hasAnyBonusCompleted(episode: CampaignEpisode)
  -> boolean
```

## hasAnyNormalCompleted


```lua
(method) EpisodeCompletionState:hasAnyNormalCompleted(episode: CampaignEpisode)
  -> boolean
```

## hasAnySecretCompleted


```lua
(method) EpisodeCompletionState:hasAnySecretCompleted(episode: CampaignEpisode)
  -> boolean
```

## isCompleted


```lua
boolean
```

readonly

## isCompletedWithinHourglassTime


```lua
boolean
```

readonly

## isDiscovered


```lua
boolean
```

readonly

## isFruitCollected


```lua
boolean
```

readonly

## isLevelCompleted


```lua
(method) EpisodeCompletionState:isLevelCompleted(level: CampaignLevel)
  -> boolean
```

## isTreasureCollected


```lua
boolean
```

readonly


---

# EpisodeCompletionState


```lua
EpisodeCompletionState
```


```lua
EpisodeCompletionState
```


---

# EpisodeCompletionState.getBonusCompletedCount


```lua
(method) EpisodeCompletionState:getBonusCompletedCount(episode: CampaignEpisode)
  -> number
```


---

# EpisodeCompletionState.getCollectedFruitsCount


```lua
(method) EpisodeCompletionState:getCollectedFruitsCount(episode: CampaignEpisode)
  -> number
```


---

# EpisodeCompletionState.getLevelState


```lua
(method) EpisodeCompletionState:getLevelState(level: CampaignLevel)
  -> EpisodeCompletionState
```


---

# EpisodeCompletionState.getNormalCompletedCount


```lua
(method) EpisodeCompletionState:getNormalCompletedCount(episode: CampaignEpisode)
  -> number
```


---

# EpisodeCompletionState.getSecretCompletedCount


```lua
(method) EpisodeCompletionState:getSecretCompletedCount(episode: CampaignEpisode)
  -> number
```


---

# EpisodeCompletionState.hasAllBonusCompleted


```lua
(method) EpisodeCompletionState:hasAllBonusCompleted(episode: CampaignEpisode)
  -> boolean
```


---

# EpisodeCompletionState.hasAllFruitsCollected


```lua
(method) EpisodeCompletionState:hasAllFruitsCollected(episode: CampaignEpisode)
  -> boolean
```


---

# EpisodeCompletionState.hasAllNormalCompleted


```lua
(method) EpisodeCompletionState:hasAllNormalCompleted(episode: CampaignEpisode)
  -> boolean
```


---

# EpisodeCompletionState.hasAllSecretCompleted


```lua
(method) EpisodeCompletionState:hasAllSecretCompleted(episode: CampaignEpisode)
  -> boolean
```


---

# EpisodeCompletionState.hasAnyBonusCompleted


```lua
(method) EpisodeCompletionState:hasAnyBonusCompleted(episode: CampaignEpisode)
  -> boolean
```


---

# EpisodeCompletionState.hasAnyNormalCompleted


```lua
(method) EpisodeCompletionState:hasAnyNormalCompleted(episode: CampaignEpisode)
  -> boolean
```


---

# EpisodeCompletionState.hasAnySecretCompleted


```lua
(method) EpisodeCompletionState:hasAnySecretCompleted(episode: CampaignEpisode)
  -> boolean
```


---

# EpisodeCompletionState.isLevelCompleted


```lua
(method) EpisodeCompletionState:isLevelCompleted(level: CampaignLevel)
  -> boolean
```


---

# Event

## name


```lua
string
```

readonly

## parameters


```lua
table
```

readonly

## params


```lua
table
```

readonly


---

# Event


```lua
Event
```


---

# Face


```lua
enum Face
```


---

# Flyby

## start


```lua
function Flyby.start(events: FlybyEvent[])
  -> any
```

## startZoomAt


```lua
function Flyby.startZoomAt(slot: BlockSlot, face: Face, orientation: Orientation, look: CameraLookPosition, goingDuration: number, waitDuration: number, returnDuration: number)
  -> any
```


---

# Flyby


```lua
Flyby
```


---

# Flyby.start


```lua
function Flyby.start(events: FlybyEvent[])
  -> any
```


---

# Flyby.startZoomAt


```lua
function Flyby.startZoomAt(slot: BlockSlot, face: Face, orientation: Orientation, look: CameraLookPosition, goingDuration: number, waitDuration: number, returnDuration: number)
  -> any
```


---

# FlybyEvent

## isFinished


```lua
boolean
```

readonly

## message


```lua
function FlybyEvent.message(message: string, backgroundColor: Color)
  -> FlybyEvent
```

## moveTo


```lua
function FlybyEvent.moveTo(slot: BlockSlot, face: Face, orientation: Orientation, look: CameraLookPosition, duration: number)
  -> FlybyEvent
```

## moveToBall


```lua
function FlybyEvent.moveToBall(look: CameraLookPosition, duration: number)
  -> FlybyEvent
```

## rawMoveTo


```lua
function FlybyEvent.rawMoveTo(position: Vector3, rotation: Quaternion, look: CameraLookPosition, duration: number)
  -> FlybyEvent
```

## script


```lua
function FlybyEvent.script(closure: function)
  -> FlybyEvent
```

## toFlybyEvent


```lua
(method) FlybyEvent:toFlybyEvent()
  -> FlybyEvent
```

## type


```lua
number
```

readonly

## wait


```lua
function FlybyEvent.wait(duration: number)
  -> FlybyEvent
```


---

# FlybyEvent


```lua
FlybyEvent
```


---

# FlybyEvent.message


```lua
function FlybyEvent.message(message: string, backgroundColor: Color)
  -> FlybyEvent
```


---

# FlybyEvent.moveTo


```lua
function FlybyEvent.moveTo(slot: BlockSlot, face: Face, orientation: Orientation, look: CameraLookPosition, duration: number)
  -> FlybyEvent
```


---

# FlybyEvent.moveToBall


```lua
function FlybyEvent.moveToBall(look: CameraLookPosition, duration: number)
  -> FlybyEvent
```


---

# FlybyEvent.rawMoveTo


```lua
function FlybyEvent.rawMoveTo(position: Vector3, rotation: Quaternion, look: CameraLookPosition, duration: number)
  -> FlybyEvent
```


---

# FlybyEvent.script


```lua
function FlybyEvent.script(closure: function)
  -> FlybyEvent
```


---

# FlybyEvent.toFlybyEvent


```lua
(method) FlybyEvent:toFlybyEvent()
  -> FlybyEvent
```


---

# FlybyEvent.wait


```lua
function FlybyEvent.wait(duration: number)
  -> FlybyEvent
```


---

# GameState

## arcadeCollectedFruits


```lua
number
```

## arcadeLevelNumber


```lua
number
```

## arcadeScore


```lua
number
```

## completionState


```lua
CampaignCompletionState
```

readonly

## isArcadeGameMode


```lua
boolean
```

readonly

## isExplorationGameMode


```lua
boolean
```

readonly

## localData


```lua
CampaignLocalData
```

readonly


---

# GameState


```lua
GameState
```


---

# Item

## basis


```lua
Basis
```

readonly

## developerModeOnly


```lua
boolean
```

readonly

## disable


```lua
(method) Item:disable()
  -> any
```

## enable


```lua
(method) Item:enable()
  -> any
```

## isEnabled


```lua
boolean
```

readonly

## isFruit


```lua
boolean
```

readonly

## isKey


```lua
boolean
```

readonly

## isTreasure


```lua
boolean
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## slot


```lua
BlockSlot
```

readonly

## tag


```lua
string
```

readonly

## treasureScore


```lua
number
```

readonly


---

# Item


```lua
Item
```


---

# Item.disable


```lua
(method) Item:disable()
  -> any
```


---

# Item.enable


```lua
(method) Item:enable()
  -> any
```


---

# ItemData

## elem


```lua
ItemData
```

readonly

## isRespawnEnabled


```lua
boolean
```

## properties


```lua
ElementPropertiesData
```

readonly

## respawnTime


```lua
number
```

## scriptRef


```lua
string
```

## scriptTag


```lua
string
```

## scriptVars


```lua
ScriptVariables
```

readonly

## template


```lua
string
```


---

# ItemData


```lua
ItemData
```


---

# Level


```lua
Level
```


---

# Level

## activateDarkMode


```lua
function Level.activateDarkMode()
  -> any
```

## activateSleepingPillEffect


```lua
function Level.activateSleepingPillEffect(seconds: number)
  -> any
```

## areAllFruitsCollected


```lua
boolean
```

static readonly

## areAllKeysCollected


```lua
boolean
```

static readonly

## areAllRequiredFruitsToBonusCollected


```lua
boolean
```

static readonly

## areFruitsEnabled


```lua
boolean
```

static readonly

## balls


```lua
Ball[]
```

static readonly

## blocks


```lua
Block[]
```

static readonly

## campaign


```lua
string
```

static readonly

## campaignEpisode


```lua
string
```

static readonly

## campaignEpisodeIndex


```lua
number
```

static readonly

## campaignLevelIndex


```lua
number
```

static readonly

## campaignLevelName


```lua
string
```

static readonly

## campaignLocalData


```lua
CampaignLocalData
```

static readonly

## campaignNormalLevelNumber


```lua
number
```

static readonly

## collectedKeys


```lua
number
```

static readonly

## currentBall


```lua
Ball
```

static readonly

## currentFruitIndex


```lua
number
```

static readonly

## currentLives


```lua
number
```

static readonly

## deactivateDarkMode


```lua
function Level.deactivateDarkMode()
  -> any
```

## deactivateSleepingPillEffect


```lua
function Level.deactivateSleepingPillEffect()
  -> any
```

## decreaseHourglassTime


```lua
function Level.decreaseHourglassTime(amount: number)
  -> any
```

## delayAction


```lua
function Level.delayAction(delayTime: number, action: function)
  -> any
```

## elapsedTime


```lua
number
```

static readonly

## enemies


```lua
Enemy[]
```

static readonly

## getBlock


```lua
function Level.getBlock(x: number, y: number, z: number)
  -> Block
```

## getNextTeleportTarget


```lua
function Level.getNextTeleportTarget(origin: Side)
  -> Side
```

## getPortalSide


```lua
function Level.getPortalSide(color: LevelColor)
  -> Side
```

## giveLives


```lua
function Level.giveLives(amount: number)
  -> any
```

## giveScore


```lua
function Level.giveScore(score: number)
  -> any
```

## glassesTime


```lua
number
```

static

## hasBlock


```lua
function Level.hasBlock(x: number, y: number, z: number)
  -> boolean
```

## hasFruit


```lua
boolean
```

static readonly

## hasInfiniteLives


```lua
boolean
```

static

## hourglassEndsCausesLoseLevel


```lua
boolean
```

static readonly

## increaseHourglassTime


```lua
function Level.increaseHourglassTime(amount: number)
  -> any
```

## initialTime


```lua
number
```

static readonly

## invertHourglass


```lua
function Level.invertHourglass()
  -> any
```

## isCampaignBonusLevel


```lua
boolean
```

static readonly

## isCampaignNormalLevel


```lua
boolean
```

static readonly

## isCampaignSecretLevel


```lua
boolean
```

static readonly

## isDarkModeEnabled


```lua
boolean
```

static readonly

## isElapsedTimeEnabled


```lua
boolean
```

static readonly

## isFruitCollected


```lua
function Level.isFruitCollected(fruitIndex: number)
  -> boolean
```

## isFruitEnabled


```lua
function Level.isFruitEnabled(fruitIndex: number)
  -> boolean
```

## isHourglassBlocked


```lua
boolean
```

static readonly

## isHourglassEnabled


```lua
boolean
```

static

## isLevelScoreEnabled


```lua
boolean
```

static readonly

## isPlayerScoreEnabled


```lua
boolean
```

static readonly

## isSleepingPillEffectActive


```lua
boolean
```

static readonly

## keysCount


```lua
number
```

static readonly

## levelLosePenalty


```lua
number
```

static readonly

## levelRestartPenalty


```lua
number
```

static readonly

## levelScore


```lua
number
```

static readonly

## localData


```lua
LocalData
```

static readonly

## loseLives


```lua
function Level.loseLives(amount: number)
  -> any
```

## maxTime


```lua
number
```

static readonly

## playerScore


```lua
number
```

static readonly

## remainingKeys


```lua
number
```

static readonly

## remainingTime


```lua
number
```

static readonly

## saveCheckpoint


```lua
function Level.saveCheckpoint()
  -> any
```

## tag


```lua
string
```

static readonly

## timer


```lua
Timer
```

static readonly

## treasureCollected


```lua
number
```

static readonly

## treasureCollectedPercentage


```lua
number
```

static readonly

## treasureCount


```lua
number
```

static readonly

## treasureScoreCollected


```lua
number
```

static readonly

## treasureScoreCount


```lua
number
```

static readonly

## treasureTotalScore


```lua
number
```

static readonly

## visitableBlocksCount


```lua
number
```

static readonly


---

# Level.activateDarkMode


```lua
function Level.activateDarkMode()
  -> any
```


---

# Level.activateSleepingPillEffect


```lua
function Level.activateSleepingPillEffect(seconds: number)
  -> any
```


---

# Level.deactivateDarkMode


```lua
function Level.deactivateDarkMode()
  -> any
```


---

# Level.deactivateSleepingPillEffect


```lua
function Level.deactivateSleepingPillEffect()
  -> any
```


---

# Level.decreaseHourglassTime


```lua
function Level.decreaseHourglassTime(amount: number)
  -> any
```


---

# Level.delayAction


```lua
function Level.delayAction(delayTime: number, action: function)
  -> any
```


---

# Level.getBlock


```lua
function Level.getBlock(x: number, y: number, z: number)
  -> Block
```


---

# Level.getNextTeleportTarget


```lua
function Level.getNextTeleportTarget(origin: Side)
  -> Side
```


---

# Level.getPortalSide


```lua
function Level.getPortalSide(color: LevelColor)
  -> Side
```


---

# Level.giveLives


```lua
function Level.giveLives(amount: number)
  -> any
```


---

# Level.giveScore


```lua
function Level.giveScore(score: number)
  -> any
```


---

# Level.hasBlock


```lua
function Level.hasBlock(x: number, y: number, z: number)
  -> boolean
```


---

# Level.increaseHourglassTime


```lua
function Level.increaseHourglassTime(amount: number)
  -> any
```


---

# Level.invertHourglass


```lua
function Level.invertHourglass()
  -> any
```


---

# Level.isFruitCollected


```lua
function Level.isFruitCollected(fruitIndex: number)
  -> boolean
```


---

# Level.isFruitEnabled


```lua
function Level.isFruitEnabled(fruitIndex: number)
  -> boolean
```


---

# Level.loseLives


```lua
function Level.loseLives(amount: number)
  -> any
```


---

# Level.saveCheckpoint


```lua
function Level.saveCheckpoint()
  -> any
```


---

# LevelColor


```lua
enum LevelColor
```


---

# LevelData


```lua
LevelData
```


---

# LevelData

## balls


```lua
BallData[]
```

readonly

## blocks


```lua
BlockData[]
```

readonly

## createNewBall


```lua
(method) LevelData:createNewBall(template: string)
  -> BallData
```

## createNewBlock


```lua
(method) LevelData:createNewBlock(slot: BlockSlot, template: string)
  -> BlockData
```

## createNewEnemy


```lua
(method) LevelData:createNewEnemy(template: string)
  -> EnemyData
```

## createNewMessage


```lua
(method) LevelData:createNewMessage(message: string)
  -> MessageData
```

## createNewScript


```lua
(method) LevelData:createNewScript(name: string)
  -> ScriptData
```

## darkMode


```lua
boolean
```

## enemies


```lua
EnemyData[]
```

readonly

## getBlock


```lua
(method) LevelData:getBlock(slot: BlockSlot)
  -> BlockData
```

## getMessage


```lua
(method) LevelData:getMessage(name: string)
  -> MessageData
```

## getScript


```lua
(method) LevelData:getScript(name: string)
  -> ScriptData
```

## hasBlock


```lua
(method) LevelData:hasBlock(slot: BlockSlot)
  -> boolean
```

## hasMessage


```lua
(method) LevelData:hasMessage(name: string)
  -> boolean
```

## hasScript


```lua
(method) LevelData:hasScript(name: string)
  -> boolean
```

## hourglass


```lua
boolean
```

## infiniteLives


```lua
boolean
```

## initialTime


```lua
number
```

## lives


```lua
number
```

## maxTime


```lua
number
```

## messages


```lua
MessageData[]
```

readonly

## music


```lua
string
```

## removeBall


```lua
(method) LevelData:removeBall(ball: BallData)
  -> boolean
```

## removeBlock


```lua
(method) LevelData:removeBlock(slot: BlockSlot)
  -> boolean
```

## removeEnemy


```lua
(method) LevelData:removeEnemy(enemy: EnemyData)
  -> boolean
```

## removeMessage


```lua
(method) LevelData:removeMessage(name: string)
  -> boolean
```

## removeScript


```lua
(method) LevelData:removeScript(name: string)
  -> boolean
```

## scriptRef


```lua
string
```

## scriptTag


```lua
string
```

## scriptVars


```lua
ScriptVariables
```

readonly

## scripts


```lua
ScriptData[]
```

readonly

## theme


```lua
string
```

## themeMode


```lua
ThemeMode
```


---

# LevelData.createNewBall


```lua
(method) LevelData:createNewBall(template: string)
  -> BallData
```


---

# LevelData.createNewBlock


```lua
(method) LevelData:createNewBlock(slot: BlockSlot, template: string)
  -> BlockData
```


---

# LevelData.createNewEnemy


```lua
(method) LevelData:createNewEnemy(template: string)
  -> EnemyData
```


---

# LevelData.createNewMessage


```lua
(method) LevelData:createNewMessage(message: string)
  -> MessageData
```


---

# LevelData.createNewScript


```lua
(method) LevelData:createNewScript(name: string)
  -> ScriptData
```


---

# LevelData.getBlock


```lua
(method) LevelData:getBlock(slot: BlockSlot)
  -> BlockData
```


---

# LevelData.getMessage


```lua
(method) LevelData:getMessage(name: string)
  -> MessageData
```


---

# LevelData.getScript


```lua
(method) LevelData:getScript(name: string)
  -> ScriptData
```


---

# LevelData.hasBlock


```lua
(method) LevelData:hasBlock(slot: BlockSlot)
  -> boolean
```


---

# LevelData.hasMessage


```lua
(method) LevelData:hasMessage(name: string)
  -> boolean
```


---

# LevelData.hasScript


```lua
(method) LevelData:hasScript(name: string)
  -> boolean
```


---

# LevelData.removeBall


```lua
(method) LevelData:removeBall(ball: BallData)
  -> boolean
```


---

# LevelData.removeBlock


```lua
(method) LevelData:removeBlock(slot: BlockSlot)
  -> boolean
```


---

# LevelData.removeEnemy


```lua
(method) LevelData:removeEnemy(enemy: EnemyData)
  -> boolean
```


---

# LevelData.removeMessage


```lua
(method) LevelData:removeMessage(name: string)
  -> boolean
```


---

# LevelData.removeScript


```lua
(method) LevelData:removeScript(name: string)
  -> boolean
```


---

# LocalData


```lua
LocalData
```


---

# LocalData


---

# LostLevelCause


```lua
enum LostLevelCause
```


---

# LuaLS


---

# MessageData


```lua
MessageData
```


---

# MessageData

## clearTexts


```lua
(method) MessageData:clearTexts()
  -> any
```

## getText


```lua
(method) MessageData:getText(language: string)
  -> string
```

## languages


```lua
string[]
```

readonly

## name


```lua
string
```

readonly

## removeText


```lua
(method) MessageData:removeText(language: string)
  -> any
```

## setText


```lua
(method) MessageData:setText(language: string, text: string)
  -> any
```


---

# MessageData.clearTexts


```lua
(method) MessageData:clearTexts()
  -> any
```


---

# MessageData.getText


```lua
(method) MessageData:getText(language: string)
  -> string
```


---

# MessageData.removeText


```lua
(method) MessageData:removeText(language: string)
  -> any
```


---

# MessageData.setText


```lua
(method) MessageData:setText(language: string, text: string)
  -> any
```


---

# Orientation


```lua
enum Orientation
```


---

# Quaternion

## angle


```lua
function Quaternion.angle(a: Quaternion, b: Quaternion)
  -> number
```

## angleAxis


```lua
function Quaternion.angleAxis(angle: number, axis: Vector3)
  -> Quaternion
```

## copy


```lua
(method) Quaternion:copy()
  -> Quaternion
```

## dot


```lua
function Quaternion.dot(a: Quaternion, b: Quaternion)
  -> number
```

## euler


```lua
function Quaternion.euler(x: number, y: number, z: number)
  -> Quaternion
```

## eulerAngles


```lua
Vector3
```

## fromToRotation


```lua
function Quaternion.fromToRotation(fromDirection: Vector3, toDirection: Vector3)
  -> Quaternion
```

## identity


```lua
Quaternion
```

static readonly

## inverse


```lua
Quaternion
```

readonly

## item


```lua
number
```

## lerp


```lua
function Quaternion.lerp(a: Quaternion, b: Quaternion, t: number)
  -> Quaternion
```

## lerpUnclamped


```lua
function Quaternion.lerpUnclamped(a: Quaternion, b: Quaternion, t: number)
  -> Quaternion
```

## lookRotation


```lua
function Quaternion.lookRotation(forward: Vector3, upwards: Vector3)
  -> Quaternion
```

## new


```lua
function Quaternion.new(x: number, y: number, z: number, w: number)
  -> Quaternion
```

## normalize


```lua
(method) Quaternion:normalize()
  -> any
```

## normalized


```lua
Quaternion
```

readonly

## rotateTowards


```lua
function Quaternion.rotateTowards(from: Quaternion, to: Quaternion, maxDegreesDelta: number)
  -> Quaternion
```

## set


```lua
(method) Quaternion:set(x: number, y: number, z: number, w: number)
  -> any
```

## setFromToRotation


```lua
(method) Quaternion:setFromToRotation(fromDirection: Vector3, toDirection: Vector3)
  -> any
```

## setLookRotation


```lua
(method) Quaternion:setLookRotation(view: Vector3)
  -> any
```

## slerp


```lua
function Quaternion.slerp(a: Quaternion, b: Quaternion, t: number)
  -> Quaternion
```

## slerpUnclamped


```lua
function Quaternion.slerpUnclamped(a: Quaternion, b: Quaternion, t: number)
  -> Quaternion
```

## w


```lua
number
```

## x


```lua
number
```

## y


```lua
number
```

## z


```lua
number
```


---

# Quaternion


```lua
Quaternion
```


---

# Quaternion.angle


```lua
function Quaternion.angle(a: Quaternion, b: Quaternion)
  -> number
```


---

# Quaternion.angleAxis


```lua
function Quaternion.angleAxis(angle: number, axis: Vector3)
  -> Quaternion
```


---

# Quaternion.copy


```lua
(method) Quaternion:copy()
  -> Quaternion
```


---

# Quaternion.dot


```lua
function Quaternion.dot(a: Quaternion, b: Quaternion)
  -> number
```


---

# Quaternion.euler


```lua
function Quaternion.euler(x: number, y: number, z: number)
  -> Quaternion
```


---

# Quaternion.fromToRotation


```lua
function Quaternion.fromToRotation(fromDirection: Vector3, toDirection: Vector3)
  -> Quaternion
```


---

# Quaternion.lerp


```lua
function Quaternion.lerp(a: Quaternion, b: Quaternion, t: number)
  -> Quaternion
```


---

# Quaternion.lerpUnclamped


```lua
function Quaternion.lerpUnclamped(a: Quaternion, b: Quaternion, t: number)
  -> Quaternion
```


---

# Quaternion.lookRotation


```lua
function Quaternion.lookRotation(forward: Vector3, upwards: Vector3)
  -> Quaternion
```


---

# Quaternion.new


```lua
function Quaternion.new(x: number, y: number, z: number, w: number)
  -> Quaternion
```


---

# Quaternion.normalize


```lua
(method) Quaternion:normalize()
  -> any
```


---

# Quaternion.rotateTowards


```lua
function Quaternion.rotateTowards(from: Quaternion, to: Quaternion, maxDegreesDelta: number)
  -> Quaternion
```


---

# Quaternion.set


```lua
(method) Quaternion:set(x: number, y: number, z: number, w: number)
  -> any
```


---

# Quaternion.setFromToRotation


```lua
(method) Quaternion:setFromToRotation(fromDirection: Vector3, toDirection: Vector3)
  -> any
```


---

# Quaternion.setLookRotation


```lua
(method) Quaternion:setLookRotation(view: Vector3)
  -> any
```


---

# Quaternion.slerp


```lua
function Quaternion.slerp(a: Quaternion, b: Quaternion, t: number)
  -> Quaternion
```


---

# Quaternion.slerpUnclamped


```lua
function Quaternion.slerpUnclamped(a: Quaternion, b: Quaternion, t: number)
  -> Quaternion
```


---

# ScriptData


```lua
ScriptData
```


---

# ScriptData

## name


```lua
string
```

readonly

## sourceCode


```lua
string
```


---

# ScriptVariables


```lua
ScriptVariables
```


---

# ScriptVariables


---

# Side

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) Side:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) Side:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# Side


```lua
Side
```


---

# Side.getAssociatedBasis


```lua
(method) Side:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# Side.isDirectionBlocked


```lua
(method) Side:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideBurned


```lua
SideBurned
```


---

# SideBurned

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideBurned:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideBurned:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideBurned.getAssociatedBasis


```lua
(method) SideBurned:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideBurned.isDirectionBlocked


```lua
(method) SideBurned:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideButton

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideButton:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideButton:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## isPressed


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## press


```lua
(method) SideButton:press()
  -> any
```

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideButton


```lua
SideButton
```


---

# SideButton.getAssociatedBasis


```lua
(method) SideButton:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideButton.isDirectionBlocked


```lua
(method) SideButton:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideButton.press


```lua
(method) SideButton:press()
  -> any
```


---

# SideCheckpoint

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideCheckpoint:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isActivated


```lua
boolean
```

readonly

## isDirectionBlocked


```lua
(method) SideCheckpoint:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideCheckpoint


```lua
SideCheckpoint
```


---

# SideCheckpoint.getAssociatedBasis


```lua
(method) SideCheckpoint:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideCheckpoint.isDirectionBlocked


```lua
(method) SideCheckpoint:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideData


```lua
SideData
```


---

# SideData

## decoration


```lua
DecorationData
```

readonly

## elem


```lua
SideData
```

readonly

## hasOwnTemplate


```lua
boolean
```

readonly

## hasValidDecoration


```lua
boolean
```

readonly

## hasValidItem


```lua
boolean
```

readonly

## invalidate


```lua
(method) SideData:invalidate()
  -> any
```

## invalidateDecoration


```lua
(method) SideData:invalidateDecoration()
  -> any
```

## invalidateItem


```lua
(method) SideData:invalidateItem()
  -> any
```

## item


```lua
ItemData
```

readonly

## properties


```lua
ElementPropertiesData
```

readonly

## scriptRef


```lua
string
```

## scriptTag


```lua
string
```

## scriptVars


```lua
ScriptVariables
```

readonly

## template


```lua
string
```


---

# SideData.invalidate


```lua
(method) SideData:invalidate()
  -> any
```


---

# SideData.invalidateDecoration


```lua
(method) SideData:invalidateDecoration()
  -> any
```


---

# SideData.invalidateItem


```lua
(method) SideData:invalidateItem()
  -> any
```


---

# SideExit


```lua
SideExit
```


---

# SideExit

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## canOpenCollectingAllKeys


```lua
boolean
```

## centerPosition


```lua
Vector3
```

readonly

## close


```lua
(method) SideExit:close()
  -> any
```

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideExit:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isClosed


```lua
boolean
```

readonly

## isDirectionBlocked


```lua
(method) SideExit:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## isOpened


```lua
boolean
```

readonly

## isSecret


```lua
boolean
```

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## nextLevel


```lua
string
```

## open


```lua
(method) SideExit:open()
  -> any
```

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideExit.close


```lua
(method) SideExit:close()
  -> any
```


---

# SideExit.getAssociatedBasis


```lua
(method) SideExit:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideExit.isDirectionBlocked


```lua
(method) SideExit:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideExit.open


```lua
(method) SideExit:open()
  -> any
```


---

# SideFlamethrower

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## currentPatternIndex


```lua
number
```

readonly

## currentPatternSymbol


```lua
string
```

readonly

## decoration


```lua
Decoration
```

readonly

## distance


```lua
number
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideFlamethrower:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## initialPatternIndex


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideFlamethrower:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## pattern


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## speed


```lua
number
```

readonly

## tag


```lua
string
```

readonly


---

# SideFlamethrower


```lua
SideFlamethrower
```


---

# SideFlamethrower.getAssociatedBasis


```lua
(method) SideFlamethrower:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideFlamethrower.isDirectionBlocked


```lua
(method) SideFlamethrower:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideIcy

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideIcy:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideIcy:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## isPressed


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## press


```lua
(method) SideIcy:press()
  -> any
```

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideIcy


```lua
SideIcy
```


---

# SideIcy.getAssociatedBasis


```lua
(method) SideIcy:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideIcy.isDirectionBlocked


```lua
(method) SideIcy:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideIcy.press


```lua
(method) SideIcy:press()
  -> any
```


---

# SideJumpPad

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideJumpPad:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideJumpPad:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideJumpPad


```lua
SideJumpPad
```


---

# SideJumpPad.getAssociatedBasis


```lua
(method) SideJumpPad:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideJumpPad.isDirectionBlocked


```lua
(method) SideJumpPad:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideLaser


```lua
SideLaser
```


---

# SideLaser

## activate


```lua
(method) SideLaser:activate()
  -> any
```

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## color


```lua
LevelColor
```

readonly

## deactivate


```lua
(method) SideLaser:deactivate()
  -> any
```

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideLaser:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasFiveBeams


```lua
boolean
```

readonly

## hasFourBeams


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isActivated


```lua
boolean
```

## isDirectionBlocked


```lua
(method) SideLaser:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideLaser.activate


```lua
(method) SideLaser:activate()
  -> any
```


---

# SideLaser.deactivate


```lua
(method) SideLaser:deactivate()
  -> any
```


---

# SideLaser.getAssociatedBasis


```lua
(method) SideLaser:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideLaser.isDirectionBlocked


```lua
(method) SideLaser:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideLightSensor

## activate


```lua
(method) SideLightSensor:activate()
  -> any
```

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## color


```lua
LevelColor
```

readonly

## deactivate


```lua
(method) SideLightSensor:deactivate()
  -> any
```

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideLightSensor:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## hasOneActivation


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isActivated


```lua
boolean
```

## isDirectionBlocked


```lua
(method) SideLightSensor:isDirectionBlocked(orientation: number)
  -> boolean
```

## isEmitter


```lua
boolean
```

readonly

## isHorizontal


```lua
boolean
```

readonly

## isHorizontalAndVertical


```lua
boolean
```

readonly

## isIntangible


```lua
boolean
```

readonly

## isVertical


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideLightSensor


```lua
SideLightSensor
```


---

# SideLightSensor.activate


```lua
(method) SideLightSensor:activate()
  -> any
```


---

# SideLightSensor.deactivate


```lua
(method) SideLightSensor:deactivate()
  -> any
```


---

# SideLightSensor.getAssociatedBasis


```lua
(method) SideLightSensor:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideLightSensor.isDirectionBlocked


```lua
(method) SideLightSensor:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideMagnet

## beamChangeTime


```lua
number
```

## beamDistance


```lua
number
```

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## changeToNextState


```lua
(method) SideMagnet:changeToNextState()
  -> any
```

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideMagnet:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideMagnet:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## mode


```lua
number
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## state


```lua
number
```

readonly

## tag


```lua
string
```

readonly


---

# SideMagnet


```lua
SideMagnet
```


---

# SideMagnet.changeToNextState


```lua
(method) SideMagnet:changeToNextState()
  -> any
```


---

# SideMagnet.getAssociatedBasis


```lua
(method) SideMagnet:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideMagnet.isDirectionBlocked


```lua
(method) SideMagnet:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideMultiWay


```lua
SideMultiWay
```


---

# SideMultiWay

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideMultiWay:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideMultiWay:isDirectionBlocked(orientation: number)
  -> boolean
```

## isEastActivated


```lua
boolean
```

## isIntangible


```lua
boolean
```

readonly

## isNorthActivated


```lua
boolean
```

## isOrientationActivated


```lua
(method) SideMultiWay:isOrientationActivated(orientation: Orientation)
  -> boolean
```

## isSouthActivated


```lua
boolean
```

## isWestActivated


```lua
boolean
```

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## setOrientationActivated


```lua
(method) SideMultiWay:setOrientationActivated(orientation: Orientation, activated: boolean)
  -> any
```

## tag


```lua
string
```

readonly


---

# SideMultiWay.getAssociatedBasis


```lua
(method) SideMultiWay:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideMultiWay.isDirectionBlocked


```lua
(method) SideMultiWay:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideMultiWay.isOrientationActivated


```lua
(method) SideMultiWay:isOrientationActivated(orientation: Orientation)
  -> boolean
```


---

# SideMultiWay.setOrientationActivated


```lua
(method) SideMultiWay:setOrientationActivated(orientation: Orientation, activated: boolean)
  -> any
```


---

# SideNormal

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideNormal:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideNormal:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideNormal


```lua
SideNormal
```


---

# SideNormal.getAssociatedBasis


```lua
(method) SideNormal:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideNormal.isDirectionBlocked


```lua
(method) SideNormal:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideOil

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideOil:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideOil:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideOil


```lua
SideOil
```


---

# SideOil.getAssociatedBasis


```lua
(method) SideOil:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideOil.isDirectionBlocked


```lua
(method) SideOil:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideOneWay


```lua
SideOneWay
```


---

# SideOneWay

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## direction


```lua
Orientation
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideOneWay:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideOneWay:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideOneWay.getAssociatedBasis


```lua
(method) SideOneWay:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideOneWay.isDirectionBlocked


```lua
(method) SideOneWay:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SidePatternSpike


```lua
SidePatternSpike
```


---

# SidePatternSpike

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## currentPatternIndex


```lua
number
```

readonly

## currentPatternSymbol


```lua
string
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SidePatternSpike:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## initialPatternIndex


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SidePatternSpike:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## pattern


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## speed


```lua
number
```

readonly

## tag


```lua
string
```

readonly


---

# SidePatternSpike.getAssociatedBasis


```lua
(method) SidePatternSpike:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SidePatternSpike.isDirectionBlocked


```lua
(method) SidePatternSpike:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SidePlasma


```lua
SidePlasma
```


---

# SidePlasma

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SidePlasma:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SidePlasma:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SidePlasma.getAssociatedBasis


```lua
(method) SidePlasma:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SidePlasma.isDirectionBlocked


```lua
(method) SidePlasma:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SidePortalExit

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## color


```lua
LevelColor
```

readonly

## decoration


```lua
Decoration
```

readonly

## direction


```lua
Orientation
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SidePortalExit:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SidePortalExit:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SidePortalExit


```lua
SidePortalExit
```


---

# SidePortalExit.getAssociatedBasis


```lua
(method) SidePortalExit:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SidePortalExit.isDirectionBlocked


```lua
(method) SidePortalExit:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SidePressurePlate

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## color


```lua
LevelColor
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SidePressurePlate:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isActivated


```lua
boolean
```

readonly

## isDirectionBlocked


```lua
(method) SidePressurePlate:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SidePressurePlate


```lua
SidePressurePlate
```


---

# SidePressurePlate.getAssociatedBasis


```lua
(method) SidePressurePlate:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SidePressurePlate.isDirectionBlocked


```lua
(method) SidePressurePlate:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideRetractableSpike

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideRetractableSpike:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideRetractableSpike:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## phase


```lua
number
```

readonly

## position


```lua
Vector3
```

readonly

## progress


```lua
number
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## speed


```lua
number
```

readonly

## tag


```lua
string
```

readonly


---

# SideRetractableSpike


```lua
SideRetractableSpike
```


---

# SideRetractableSpike.getAssociatedBasis


```lua
(method) SideRetractableSpike:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideRetractableSpike.isDirectionBlocked


```lua
(method) SideRetractableSpike:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideRotator


```lua
SideRotator
```


---

# SideRotator

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## canChange


```lua
boolean
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideRotator:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## invertRotation


```lua
(method) SideRotator:invertRotation()
  -> any
```

## isDirectionBlocked


```lua
(method) SideRotator:isDirectionBlocked(orientation: number)
  -> boolean
```

## isInChange


```lua
boolean
```

readonly

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotateToLeft


```lua
boolean
```

readonly

## rotateToRight


```lua
boolean
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly

## timeToChange


```lua
number
```

readonly


---

# SideRotator.getAssociatedBasis


```lua
(method) SideRotator:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideRotator.invertRotation


```lua
(method) SideRotator:invertRotation()
  -> any
```


---

# SideRotator.isDirectionBlocked


```lua
(method) SideRotator:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideSand


```lua
SideSand
```


---

# SideSand

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideSand:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideSand:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideSand.getAssociatedBasis


```lua
(method) SideSand:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideSand.isDirectionBlocked


```lua
(method) SideSand:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideSawblades

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## color


```lua
LevelColor
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideSawblades:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isActivated


```lua
boolean
```

## isClockwiseDirection


```lua
boolean
```

readonly

## isDirectionBlocked


```lua
(method) SideSawblades:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## numOfBlades


```lua
number
```

readonly

## phase


```lua
number
```

readonly

## position


```lua
Vector3
```

readonly

## progress


```lua
number
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## speed


```lua
number
```

readonly

## tag


```lua
string
```

readonly


---

# SideSawblades


```lua
SideSawblades
```


---

# SideSawblades.getAssociatedBasis


```lua
(method) SideSawblades:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideSawblades.isDirectionBlocked


```lua
(method) SideSawblades:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideSensorSpikes


```lua
SideSensorSpikes
```


---

# SideSensorSpikes

## activate


```lua
(method) SideSensorSpikes:activate()
  -> any
```

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## deactivate


```lua
(method) SideSensorSpikes:deactivate()
  -> any
```

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideSensorSpikes:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isActivated


```lua
boolean
```

readonly

## isDirectionBlocked


```lua
(method) SideSensorSpikes:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## isSensorEnabled


```lua
boolean
```

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideSensorSpikes.activate


```lua
(method) SideSensorSpikes:activate()
  -> any
```


---

# SideSensorSpikes.deactivate


```lua
(method) SideSensorSpikes:deactivate()
  -> any
```


---

# SideSensorSpikes.getAssociatedBasis


```lua
(method) SideSensorSpikes:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideSensorSpikes.isDirectionBlocked


```lua
(method) SideSensorSpikes:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideStaticSpikes

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideStaticSpikes:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideStaticSpikes:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideStaticSpikes


```lua
SideStaticSpikes
```


---

# SideStaticSpikes.getAssociatedBasis


```lua
(method) SideStaticSpikes:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideStaticSpikes.isDirectionBlocked


```lua
(method) SideStaticSpikes:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideSwitch


```lua
SideSwitch
```


---

# SideSwitch

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## color


```lua
LevelColor
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideSwitch:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isActivated


```lua
boolean
```

readonly

## isDirectionBlocked


```lua
(method) SideSwitch:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## switch


```lua
(method) SideSwitch:switch()
  -> any
```

## tag


```lua
string
```

readonly


---

# SideSwitch.getAssociatedBasis


```lua
(method) SideSwitch:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideSwitch.isDirectionBlocked


```lua
(method) SideSwitch:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideSwitch.switch


```lua
(method) SideSwitch:switch()
  -> any
```


---

# SideTeleport


```lua
SideTeleport
```


---

# SideTeleport

## activate


```lua
(method) SideTeleport:activate()
  -> any
```

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## color


```lua
LevelColor
```

readonly

## customTeleportTarget


```lua
Side
```

## deactivate


```lua
(method) SideTeleport:deactivate()
  -> any
```

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideTeleport:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasCustomTeleportTarget


```lua
boolean
```

readonly

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isActivated


```lua
boolean
```

## isDirectionBlocked


```lua
(method) SideTeleport:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly

## teleportTarget


```lua
Side
```

readonly


---

# SideTeleport.activate


```lua
(method) SideTeleport:activate()
  -> any
```


---

# SideTeleport.deactivate


```lua
(method) SideTeleport:deactivate()
  -> any
```


---

# SideTeleport.getAssociatedBasis


```lua
(method) SideTeleport:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideTeleport.isDirectionBlocked


```lua
(method) SideTeleport:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideTimeStop

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideTimeStop:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideTimeStop:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideTimeStop


```lua
SideTimeStop
```


---

# SideTimeStop.getAssociatedBasis


```lua
(method) SideTimeStop:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideTimeStop.isDirectionBlocked


```lua
(method) SideTimeStop:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideTrampoline

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideTrampoline:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideTrampoline:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideTrampoline


```lua
SideTrampoline
```


---

# SideTrampoline.getAssociatedBasis


```lua
(method) SideTrampoline:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideTrampoline.isDirectionBlocked


```lua
(method) SideTrampoline:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# SideVent


```lua
SideVent
```


---

# SideVent

## block


```lua
Block
```

readonly

## blockSlot


```lua
BlockSlot
```

readonly

## centerPosition


```lua
Vector3
```

readonly

## decoration


```lua
Decoration
```

readonly

## face


```lua
Face
```

readonly

## faceName


```lua
string
```

readonly

## getAssociatedBasis


```lua
(method) SideVent:getAssociatedBasis(orientation: number)
  -> Basis
```

## hasDecoration


```lua
boolean
```

readonly

## hasItem


```lua
boolean
```

readonly

## hasJumpBan


```lua
boolean
```

readonly

## hasMoveBan


```lua
boolean
```

readonly

## id


```lua
number
```

readonly

## isDirectionBlocked


```lua
(method) SideVent:isDirectionBlocked(orientation: number)
  -> boolean
```

## isIntangible


```lua
boolean
```

readonly

## item


```lua
Item
```

readonly

## localData


```lua
LocalData
```

readonly

## name


```lua
string
```

readonly

## position


```lua
Vector3
```

readonly

## properties


```lua
any[]
```

readonly

## rotation


```lua
Quaternion
```

readonly

## tag


```lua
string
```

readonly


---

# SideVent.getAssociatedBasis


```lua
(method) SideVent:getAssociatedBasis(orientation: number)
  -> Basis
```


---

# SideVent.isDirectionBlocked


```lua
(method) SideVent:isDirectionBlocked(orientation: number)
  -> boolean
```


---

# TaggedElementsTable


```lua
TaggedElementsTable
```


---

# TaggedElementsTable


---

# ThemeMode


```lua
enum ThemeMode
```


---

# Timer

## addTime


```lua
(method) Timer:addTime(time: number)
  -> any
```

## isRunning


```lua
boolean
```

readonly

## isStopped


```lua
boolean
```

readonly

## maxTime


```lua
number
```

readonly

## remainingTime


```lua
number
```

readonly

## start


```lua
(method) Timer:start(time: number)
  -> any
```

## stop


```lua
(method) Timer:stop()
  -> any
```

## subtractTime


```lua
(method) Timer:subtractTime(time: number)
  -> any
```


---

# Timer


```lua
Timer
```


---

# Timer.addTime


```lua
(method) Timer:addTime(time: number)
  -> any
```


---

# Timer.start


```lua
(method) Timer:start(time: number)
  -> any
```


---

# Timer.stop


```lua
(method) Timer:stop()
  -> any
```


---

# Timer.subtractTime


```lua
(method) Timer:subtractTime(time: number)
  -> any
```


---

# UpdateLevelRequest

## apply


```lua
(method) UpdateLevelRequest:apply()
  -> any
```

## bestLevelTime


```lua
number?
```

## bestScoreLevel


```lua
number?
```

## isCompleted


```lua
boolean?
```

## isCompletedWithinHourglassTime


```lua
boolean?
```

## isDiscovered


```lua
boolean?
```

## isFruitCollected


```lua
boolean?
```

## isTreasureCollected


```lua
boolean?
```


---

# UpdateLevelRequest


```lua
UpdateLevelRequest
```


---

# UpdateLevelRequest.apply


```lua
(method) UpdateLevelRequest:apply()
  -> any
```


---

# Vector3


```lua
Vector3
```


---

# Vector3

## angle


```lua
function Vector3.angle(from: Vector3, to: Vector3)
  -> number
```

## back


```lua
Vector3
```

static readonly

## clampMagnitude


```lua
function Vector3.clampMagnitude(vector: Vector3, maxLength: number)
  -> Vector3
```

## copy


```lua
(method) Vector3:copy()
  -> Vector3
```

## cross


```lua
function Vector3.cross(lhs: Vector3, rhs: Vector3)
  -> Vector3
```

## distance


```lua
function Vector3.distance(a: Vector3, b: Vector3)
  -> number
```

## dot


```lua
function Vector3.dot(lhs: Vector3, rhs: Vector3)
  -> number
```

## down


```lua
Vector3
```

static readonly

## forward


```lua
Vector3
```

static readonly

## item


```lua
number
```

## left


```lua
Vector3
```

static readonly

## lerp


```lua
function Vector3.lerp(a: Vector3, b: Vector3, t: number)
  -> Vector3
```

## lerpUnclamped


```lua
function Vector3.lerpUnclamped(a: Vector3, b: Vector3, t: number)
  -> Vector3
```

## magnitude


```lua
number
```

readonly

## max


```lua
function Vector3.max(lhs: Vector3, rhs: Vector3)
  -> Vector3
```

## min


```lua
function Vector3.min(lhs: Vector3, rhs: Vector3)
  -> Vector3
```

## moveTowards


```lua
function Vector3.moveTowards(current: Vector3, target: Vector3, maxDistanceDelta: number)
  -> Vector3
```

## negativeInfinity


```lua
Vector3
```

static readonly

## new


```lua
function Vector3.new(x: number, y: number, z: number)
  -> Vector3
```

## normalize


```lua
(method) Vector3:normalize()
  -> any
```

## normalized


```lua
Vector3
```

readonly

## one


```lua
Vector3
```

static readonly

## orthoNormalize


```lua
function Vector3.orthoNormalize(normal: Vector3, tangent: Vector3)
  -> any
```

## positiveInfinity


```lua
Vector3
```

static readonly

## project


```lua
function Vector3.project(vector: Vector3, onNormal: Vector3)
  -> Vector3
```

## projectOnPlane


```lua
function Vector3.projectOnPlane(vector: Vector3, planeNormal: Vector3)
  -> Vector3
```

## reflect


```lua
function Vector3.reflect(inDirection: Vector3, inNormal: Vector3)
  -> Vector3
```

## right


```lua
Vector3
```

static readonly

## rotateTowards


```lua
function Vector3.rotateTowards(current: Vector3, target: Vector3, maxRadiansDelta: number, maxMagnitudeDelta: number)
  -> Vector3
```

## scale


```lua
(method) Vector3:scale(scale: Vector3)
  -> any
```

## set


```lua
(method) Vector3:set(x: number, y: number, z: number)
  -> any
```

## signedAngle


```lua
function Vector3.signedAngle(from: Vector3, to: Vector3, axis: Vector3)
  -> number
```

## slerp


```lua
function Vector3.slerp(a: Vector3, b: Vector3, t: number)
  -> Vector3
```

## slerpUnclamped


```lua
function Vector3.slerpUnclamped(a: Vector3, b: Vector3, t: number)
  -> Vector3
```

## smoothDamp


```lua
function Vector3.smoothDamp(current: Vector3, target: Vector3, currentVelocity: Vector3, smoothTime: number, maxSpeed: number, deltaTime: number)
  -> Vector3
```

## sqrMagnitude


```lua
number
```

readonly

## up


```lua
Vector3
```

static readonly

## x


```lua
number
```

## y


```lua
number
```

## z


```lua
number
```

## zero


```lua
Vector3
```

static readonly


---

# Vector3.angle


```lua
function Vector3.angle(from: Vector3, to: Vector3)
  -> number
```


---

# Vector3.clampMagnitude


```lua
function Vector3.clampMagnitude(vector: Vector3, maxLength: number)
  -> Vector3
```


---

# Vector3.copy


```lua
(method) Vector3:copy()
  -> Vector3
```


---

# Vector3.cross


```lua
function Vector3.cross(lhs: Vector3, rhs: Vector3)
  -> Vector3
```


---

# Vector3.distance


```lua
function Vector3.distance(a: Vector3, b: Vector3)
  -> number
```


---

# Vector3.dot


```lua
function Vector3.dot(lhs: Vector3, rhs: Vector3)
  -> number
```


---

# Vector3.lerp


```lua
function Vector3.lerp(a: Vector3, b: Vector3, t: number)
  -> Vector3
```


---

# Vector3.lerpUnclamped


```lua
function Vector3.lerpUnclamped(a: Vector3, b: Vector3, t: number)
  -> Vector3
```


---

# Vector3.max


```lua
function Vector3.max(lhs: Vector3, rhs: Vector3)
  -> Vector3
```


---

# Vector3.min


```lua
function Vector3.min(lhs: Vector3, rhs: Vector3)
  -> Vector3
```


---

# Vector3.moveTowards


```lua
function Vector3.moveTowards(current: Vector3, target: Vector3, maxDistanceDelta: number)
  -> Vector3
```


---

# Vector3.new


```lua
function Vector3.new(x: number, y: number, z: number)
  -> Vector3
```


---

# Vector3.normalize


```lua
(method) Vector3:normalize()
  -> any
```


---

# Vector3.orthoNormalize


```lua
function Vector3.orthoNormalize(normal: Vector3, tangent: Vector3)
  -> any
```


---

# Vector3.project


```lua
function Vector3.project(vector: Vector3, onNormal: Vector3)
  -> Vector3
```


---

# Vector3.projectOnPlane


```lua
function Vector3.projectOnPlane(vector: Vector3, planeNormal: Vector3)
  -> Vector3
```


---

# Vector3.reflect


```lua
function Vector3.reflect(inDirection: Vector3, inNormal: Vector3)
  -> Vector3
```


---

# Vector3.rotateTowards


```lua
function Vector3.rotateTowards(current: Vector3, target: Vector3, maxRadiansDelta: number, maxMagnitudeDelta: number)
  -> Vector3
```


---

# Vector3.scale


```lua
(method) Vector3:scale(scale: Vector3)
  -> any
```


---

# Vector3.set


```lua
(method) Vector3:set(x: number, y: number, z: number)
  -> any
```


---

# Vector3.signedAngle


```lua
function Vector3.signedAngle(from: Vector3, to: Vector3, axis: Vector3)
  -> number
```


---

# Vector3.slerp


```lua
function Vector3.slerp(a: Vector3, b: Vector3, t: number)
  -> Vector3
```


---

# Vector3.slerpUnclamped


```lua
function Vector3.slerpUnclamped(a: Vector3, b: Vector3, t: number)
  -> Vector3
```


---

# Vector3.smoothDamp


```lua
function Vector3.smoothDamp(current: Vector3, target: Vector3, currentVelocity: Vector3, smoothTime: number, maxSpeed: number, deltaTime: number)
  -> Vector3
```


---

# WorldDirection


```lua
enum WorldDirection
```


---

# _G


```lua
_G
```


---

# _G


---

# _VERSION


```lua
string
```


---

# any


---

# arg


```lua
string[]
```


---

# assert


```lua
function assert(v?: <T>, message?: any, ...any)
  -> <T>
  2. ...any
```


---

# boolean


---

# collectgarbage


```lua
function collectgarbage(opt?: "collect"|"count"|"generational"|"incremental"|"isrunning"...(+3), ...any)
  -> any
```


---

# coroutine


```lua
coroutinelib
```


---

# coroutine.close


```lua
function coroutine.close(co: thread)
  -> noerror: boolean
  2. errorobject: any
```


---

# coroutine.create


```lua
function coroutine.create(f: fun(...any):...unknown)
  -> thread
```


---

# coroutine.isyieldable


```lua
function coroutine.isyieldable(co?: thread)
  -> boolean
```


---

# coroutine.resume


```lua
function coroutine.resume(co: thread, val1?: any, ...any)
  -> success: boolean
  2. ...any
```


---

# coroutine.running


```lua
function coroutine.running()
  -> running: thread
  2. ismain: boolean
```


---

# coroutine.status


```lua
function coroutine.status(co: thread)
  -> "dead"|"normal"|"running"|"suspended"
```


---

# coroutine.wrap


```lua
function coroutine.wrap(f: fun(...any):...unknown)
  -> fun(...any):...unknown
```


---

# coroutine.yield


```lua
(async) function coroutine.yield(...any)
  -> ...any
```


---

# coroutinelib

## close


```lua
function coroutine.close(co: thread)
  -> noerror: boolean
  2. errorobject: any
```


Closes coroutine `co` , closing all its pending to-be-closed variables and putting the coroutine in a dead state.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-coroutine.close"])

## create


```lua
function coroutine.create(f: fun(...any):...unknown)
  -> thread
```


Creates a new coroutine, with body `f`. `f` must be a function. Returns this new coroutine, an object with type `"thread"`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-coroutine.create"])

## isyieldable


```lua
function coroutine.isyieldable(co?: thread)
  -> boolean
```


Returns true when the coroutine `co` can yield. The default for `co` is the running coroutine.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-coroutine.isyieldable"])

## resume


```lua
function coroutine.resume(co: thread, val1?: any, ...any)
  -> success: boolean
  2. ...any
```


Starts or continues the execution of coroutine `co`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-coroutine.resume"])

## running


```lua
function coroutine.running()
  -> running: thread
  2. ismain: boolean
```


Returns the running coroutine plus a boolean, true when the running coroutine is the main one.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-coroutine.running"])

## status


```lua
function coroutine.status(co: thread)
  -> "dead"|"normal"|"running"|"suspended"
```


Returns the status of coroutine `co`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-coroutine.status"])


```lua
return #1:
    | "running" -- Is running.
    | "suspended" -- Is suspended or not started.
    | "normal" -- Is active but not running.
    | "dead" -- Has finished or stopped with an error.
```

## wrap


```lua
function coroutine.wrap(f: fun(...any):...unknown)
  -> fun(...any):...unknown
```


Creates a new coroutine, with body `f`; `f` must be a function. Returns a function that resumes the coroutine each time it is called.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-coroutine.wrap"])

## yield


```lua
(async) function coroutine.yield(...any)
  -> ...any
```


Suspends the execution of the calling coroutine.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-coroutine.yield"])


---

# debug


```lua
debuglib
```


---

# debug.debug


```lua
function debug.debug()
```


---

# debug.getfenv


```lua
function debug.getfenv(o: any)
  -> table
```


---

# debug.gethook


```lua
function debug.gethook(co?: thread)
  -> hook: function
  2. mask: string
  3. count: integer
```


---

# debug.getinfo


```lua
function debug.getinfo(thread: thread, f: integer|fun(...any):...unknown, what?: string|"L"|"S"|"f"|"l"...(+4))
  -> debuginfo
```


---

# debug.getlocal


```lua
function debug.getlocal(thread: thread, f: integer|fun(...any):...unknown, index: integer)
  -> name: string
  2. value: any
```


---

# debug.getmetatable


```lua
function debug.getmetatable(object: any)
  -> metatable: table
```


---

# debug.getregistry


```lua
function debug.getregistry()
  -> table
```


---

# debug.getupvalue


```lua
function debug.getupvalue(f: fun(...any):...unknown, up: integer)
  -> name: string
  2. value: any
```


---

# debug.getuservalue


```lua
function debug.getuservalue(u: userdata, n?: integer)
  -> any
  2. boolean
```


---

# debug.setcstacklimit


```lua
function debug.setcstacklimit(limit: integer)
  -> boolean|integer
```


---

# debug.setfenv


```lua
function debug.setfenv(object: <T>, env: table)
  -> object: <T>
```


---

# debug.sethook


```lua
function debug.sethook(thread: thread, hook: fun(...any):...unknown, mask: string|"c"|"l"|"r", count?: integer)
```


---

# debug.setlocal


```lua
function debug.setlocal(thread: thread, level: integer, index: integer, value: any)
  -> name: string
```


---

# debug.setmetatable


```lua
function debug.setmetatable(value: <T>, meta?: table)
  -> value: <T>
```


---

# debug.setupvalue


```lua
function debug.setupvalue(f: fun(...any):...unknown, up: integer, value: any)
  -> name: string
```


---

# debug.setuservalue


```lua
function debug.setuservalue(udata: userdata, value: any, n?: integer)
  -> udata: userdata
```


---

# debug.traceback


```lua
function debug.traceback(thread: thread, message?: any, level?: integer)
  -> message: string
```


---

# debug.upvalueid


```lua
function debug.upvalueid(f: fun(...any):...unknown, n: integer)
  -> id: lightuserdata
```


---

# debug.upvaluejoin


```lua
function debug.upvaluejoin(f1: fun(...any):...unknown, n1: integer, f2: fun(...any):...unknown, n2: integer)
```


---

# debuginfo

## activelines


```lua
table
```

## currentline


```lua
integer
```

## ftransfer


```lua
integer
```

## func


```lua
function
```

## istailcall


```lua
boolean
```

## isvararg


```lua
boolean
```

## lastlinedefined


```lua
integer
```

## linedefined


```lua
integer
```

## name


```lua
string
```

## namewhat


```lua
string
```

## nparams


```lua
integer
```

## ntransfer


```lua
integer
```

## nups


```lua
integer
```

## short_src


```lua
string
```

## source


```lua
string
```

## what


```lua
string
```


---

# debuglib

## debug


```lua
function debug.debug()
```


Enters an interactive mode with the user, running each string that the user enters.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.debug"])

## getfenv


```lua
function debug.getfenv(o: any)
  -> table
```


Returns the environment of object `o` .

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.getfenv"])

## gethook


```lua
function debug.gethook(co?: thread)
  -> hook: function
  2. mask: string
  3. count: integer
```


Returns the current hook settings of the thread.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.gethook"])

## getinfo


```lua
function debug.getinfo(thread: thread, f: integer|fun(...any):...unknown, what?: string|"L"|"S"|"f"|"l"...(+4))
  -> debuginfo
```


Returns a table with information about a function.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.getinfo"])


---

```lua
what:
   +> "n" -- `name` and `namewhat`
   +> "S" -- `source`, `short_src`, `linedefined`, `lastlinedefined`, and `what`
   +> "l" -- `currentline`
   +> "t" -- `istailcall`
   +> "u" -- `nups`, `nparams`, and `isvararg`
   +> "f" -- `func`
   +> "r" -- `ftransfer` and `ntransfer`
   +> "L" -- `activelines`
```

## getlocal


```lua
function debug.getlocal(thread: thread, f: integer|fun(...any):...unknown, index: integer)
  -> name: string
  2. value: any
```


Returns the name and the value of the local variable with index `local` of the function at level `f` of the stack.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.getlocal"])

## getmetatable


```lua
function debug.getmetatable(object: any)
  -> metatable: table
```


Returns the metatable of the given value.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.getmetatable"])

## getregistry


```lua
function debug.getregistry()
  -> table
```


Returns the registry table.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.getregistry"])

## getupvalue


```lua
function debug.getupvalue(f: fun(...any):...unknown, up: integer)
  -> name: string
  2. value: any
```


Returns the name and the value of the upvalue with index `up` of the function.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.getupvalue"])

## getuservalue


```lua
function debug.getuservalue(u: userdata, n?: integer)
  -> any
  2. boolean
```


Returns the `n`-th user value associated
to the userdata `u` plus a boolean,
`false` if the userdata does not have that value.


[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.getuservalue"])

## setcstacklimit


```lua
function debug.setcstacklimit(limit: integer)
  -> boolean|integer
```


### **Deprecated in `Lua 5.4.2`**

Sets a new limit for the C stack. This limit controls how deeply nested calls can go in Lua, with the intent of avoiding a stack overflow.

In case of success, this function returns the old limit. In case of error, it returns `false`.


[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.setcstacklimit"])

## setfenv


```lua
function debug.setfenv(object: <T>, env: table)
  -> object: <T>
```


Sets the environment of the given `object` to the given `table` .

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.setfenv"])

## sethook


```lua
function debug.sethook(thread: thread, hook: fun(...any):...unknown, mask: string|"c"|"l"|"r", count?: integer)
```


Sets the given function as a hook.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.sethook"])


---

```lua
mask:
   +> "c" -- Calls hook when Lua calls a function.
   +> "r" -- Calls hook when Lua returns from a function.
   +> "l" -- Calls hook when Lua enters a new line of code.
```

## setlocal


```lua
function debug.setlocal(thread: thread, level: integer, index: integer, value: any)
  -> name: string
```


Assigns the `value` to the local variable with index `local` of the function at `level` of the stack.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.setlocal"])

## setmetatable


```lua
function debug.setmetatable(value: <T>, meta?: table)
  -> value: <T>
```


Sets the metatable for the given value to the given table (which can be `nil`).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.setmetatable"])

## setupvalue


```lua
function debug.setupvalue(f: fun(...any):...unknown, up: integer, value: any)
  -> name: string
```


Assigns the `value` to the upvalue with index `up` of the function.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.setupvalue"])

## setuservalue


```lua
function debug.setuservalue(udata: userdata, value: any, n?: integer)
  -> udata: userdata
```


Sets the given `value` as
the `n`-th user value associated to the given `udata`.
`udata` must be a full userdata.


[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.setuservalue"])

## traceback


```lua
function debug.traceback(thread: thread, message?: any, level?: integer)
  -> message: string
```


Returns a string with a traceback of the call stack. The optional message string is appended at the beginning of the traceback.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.traceback"])

## upvalueid


```lua
function debug.upvalueid(f: fun(...any):...unknown, n: integer)
  -> id: lightuserdata
```


Returns a unique identifier (as a light userdata) for the upvalue numbered `n` from the given function.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.upvalueid"])

## upvaluejoin


```lua
function debug.upvaluejoin(f1: fun(...any):...unknown, n1: integer, f2: fun(...any):...unknown, n2: integer)
```


Make the `n1`-th upvalue of the Lua closure `f1` refer to the `n2`-th upvalue of the Lua closure `f2`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-debug.upvaluejoin"])


---

# dofile


```lua
function dofile(filename?: string)
  -> ...any
```


---

# error


```lua
function error(message: any, level?: integer)
```


---

# exitcode


---

# false


---

# file*

## close


```lua
(method) file*:close()
  -> suc: boolean?
  2. exitcode: ("exit"|"signal")?
  3. code: integer?
```


Close `file`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-file:close"])


```lua
exitcode:
    | "exit"
    | "signal"
```

## flush


```lua
(method) file*:flush()
```


Saves any written data to `file`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-file:flush"])

## lines


```lua
(method) file*:lines(...string|integer|"L"|"a"|"l"...(+1))
  -> fun():any, ...unknown
```


------
```lua
for c in file:lines(...) do
    body
end
```


[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-file:lines"])


```lua
...(param):
    | "n" -- Reads a numeral and returns it as number.
    | "a" -- Reads the whole file.
   -> "l" -- Reads the next line skipping the end of line.
    | "L" -- Reads the next line keeping the end of line.
```

## read


```lua
(method) file*:read(...string|integer|"L"|"a"|"l"...(+1))
  -> any
  2. ...any
```


Reads the `file`, according to the given formats, which specify what to read.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-file:read"])


```lua
...(param):
    | "n" -- Reads a numeral and returns it as number.
    | "a" -- Reads the whole file.
   -> "l" -- Reads the next line skipping the end of line.
    | "L" -- Reads the next line keeping the end of line.
```

## seek


```lua
(method) file*:seek(whence?: "cur"|"end"|"set", offset?: integer)
  -> offset: integer
  2. errmsg: string?
```


Sets and gets the file position, measured from the beginning of the file.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-file:seek"])


```lua
whence:
    | "set" -- Base is beginning of the file.
   -> "cur" -- Base is current position.
    | "end" -- Base is end of file.
```

## setvbuf


```lua
(method) file*:setvbuf(mode: "full"|"line"|"no", size?: integer)
```


Sets the buffering mode for an output file.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-file:setvbuf"])


```lua
mode:
    | "no" -- Output operation appears immediately.
    | "full" -- Performed only when the buffer is full.
    | "line" -- Buffered until a newline is output.
```

## write


```lua
(method) file*:write(...string|number)
  -> file*?
  2. errmsg: string?
```


Writes the value of each of its arguments to `file`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-file:write"])


---

# filetype


---

# function


---

# gcoptions


---

# getfenv


```lua
function getfenv(f?: integer|fun(...any):...unknown)
  -> table
```


---

# getmetatable


```lua
function getmetatable(object: any)
  -> metatable: table
```


---

# hookmask


---

# infowhat


---

# integer


---

# io


```lua
iolib
```


---

# io.close


```lua
function io.close(file?: file*)
  -> suc: boolean?
  2. exitcode: ("exit"|"signal")?
  3. code: integer?
```


---

# io.flush


```lua
function io.flush()
```


---

# io.input


```lua
function io.input(file: string|file*)
```


---

# io.lines


```lua
function io.lines(filename?: string, ...string|integer|"L"|"a"|"l"...(+1))
  -> fun():any, ...unknown
```


---

# io.open


```lua
function io.open(filename: string, mode?: "a"|"a+"|"a+b"|"ab"|"r"...(+7))
  -> file*?
  2. errmsg: string?
```


---

# io.output


```lua
function io.output(file: string|file*)
```


---

# io.popen


```lua
function io.popen(prog: string, mode?: "r"|"w")
  -> file*?
  2. errmsg: string?
```


---

# io.read


```lua
function io.read(...string|integer|"L"|"a"|"l"...(+1))
  -> any
  2. ...any
```


---

# io.tmpfile


```lua
function io.tmpfile()
  -> file*
```


---

# io.type


```lua
function io.type(file: file*)
  -> "closed file"|"file"|`nil`
```


---

# io.write


```lua
function io.write(...any)
  -> file*
  2. errmsg: string?
```


---

# iolib

## close


```lua
function io.close(file?: file*)
  -> suc: boolean?
  2. exitcode: ("exit"|"signal")?
  3. code: integer?
```


Close `file` or default output file.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.close"])


```lua
exitcode:
    | "exit"
    | "signal"
```

## flush


```lua
function io.flush()
```


Saves any written data to default output file.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.flush"])

## input


```lua
function io.input(file: string|file*)
```


Sets `file` as the default input file.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.input"])

## lines


```lua
function io.lines(filename?: string, ...string|integer|"L"|"a"|"l"...(+1))
  -> fun():any, ...unknown
```


------
```lua
for c in io.lines(filename, ...) do
    body
end
```


[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.lines"])


```lua
...(param):
    | "n" -- Reads a numeral and returns it as number.
    | "a" -- Reads the whole file.
   -> "l" -- Reads the next line skipping the end of line.
    | "L" -- Reads the next line keeping the end of line.
```

## open


```lua
function io.open(filename: string, mode?: "a"|"a+"|"a+b"|"ab"|"r"...(+7))
  -> file*?
  2. errmsg: string?
```


Opens a file, in the mode specified in the string `mode`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.open"])


```lua
mode:
   -> "r" -- Read mode.
    | "w" -- Write mode.
    | "a" -- Append mode.
    | "r+" -- Update mode, all previous data is preserved.
    | "w+" -- Update mode, all previous data is erased.
    | "a+" -- Append update mode, previous data is preserved, writing is only allowed at the end of file.
    | "rb" -- Read mode. (in binary mode.)
    | "wb" -- Write mode. (in binary mode.)
    | "ab" -- Append mode. (in binary mode.)
    | "r+b" -- Update mode, all previous data is preserved. (in binary mode.)
    | "w+b" -- Update mode, all previous data is erased. (in binary mode.)
    | "a+b" -- Append update mode, previous data is preserved, writing is only allowed at the end of file. (in binary mode.)
```

## output


```lua
function io.output(file: string|file*)
```


Sets `file` as the default output file.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.output"])

## popen


```lua
function io.popen(prog: string, mode?: "r"|"w")
  -> file*?
  2. errmsg: string?
```


Starts program prog in a separated process.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.popen"])


```lua
mode:
    | "r" -- Read data from this program by `file`.
    | "w" -- Write data to this program by `file`.
```

## read


```lua
function io.read(...string|integer|"L"|"a"|"l"...(+1))
  -> any
  2. ...any
```


Reads the `file`, according to the given formats, which specify what to read.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.read"])


```lua
...(param):
    | "n" -- Reads a numeral and returns it as number.
    | "a" -- Reads the whole file.
   -> "l" -- Reads the next line skipping the end of line.
    | "L" -- Reads the next line keeping the end of line.
```

## stderr


```lua
file*
```


standard error.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.stderr"])


## stdin


```lua
file*
```


standard input.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.stdin"])


## stdout


```lua
file*
```


standard output.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.stdout"])


## tmpfile


```lua
function io.tmpfile()
  -> file*
```


In case of success, returns a handle for a temporary file.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.tmpfile"])

## type


```lua
function io.type(file: file*)
  -> "closed file"|"file"|`nil`
```


Checks whether `obj` is a valid file handle.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.type"])


```lua
return #1:
    | "file" -- Is an open file handle.
    | "closed file" -- Is a closed file handle.
    | `nil` -- Is not a file handle.
```

## write


```lua
function io.write(...any)
  -> file*
  2. errmsg: string?
```


Writes the value of each of its arguments to default output file.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-io.write"])


---

# ipairs


```lua
function ipairs(t: <T:table>)
  -> fun(table: <V>[], i?: integer):integer, <V>
  2. <T:table>
  3. i: integer
```


---

# lightuserdata


---

# load


```lua
function load(chunk: string|function, chunkname?: string, mode?: "b"|"bt"|"t", env?: table)
  -> function?
  2. error_message: string?
```


---

# loadfile


```lua
function loadfile(filename?: string, mode?: "b"|"bt"|"t", env?: table)
  -> function?
  2. error_message: string?
```


---

# loadmode


---

# loadstring


```lua
function loadstring(text: string, chunkname?: string)
  -> function?
  2. error_message: string?
```


---

# localecategory


---

# math


```lua
mathlib
```


---

# math.abs


```lua
function math.abs(x: <Number:number>)
  -> <Number:number>
```


---

# math.acos


```lua
function math.acos(x: number)
  -> number
```


---

# math.asin


```lua
function math.asin(x: number)
  -> number
```


---

# math.atan


```lua
function math.atan(y: number, x?: number)
  -> number
```


---

# math.atan2


```lua
function math.atan2(y: number, x: number)
  -> number
```


---

# math.ceil


```lua
function math.ceil(x: number)
  -> integer
```


---

# math.cos


```lua
function math.cos(x: number)
  -> number
```


---

# math.cosh


```lua
function math.cosh(x: number)
  -> number
```


---

# math.deg


```lua
function math.deg(x: number)
  -> number
```


---

# math.exp


```lua
function math.exp(x: number)
  -> number
```


---

# math.floor


```lua
function math.floor(x: number)
  -> integer
```


---

# math.fmod


```lua
function math.fmod(x: number, y: number)
  -> number
```


---

# math.frexp


```lua
function math.frexp(x: number)
  -> m: number
  2. e: number
```


---

# math.ldexp


```lua
function math.ldexp(m: number, e: number)
  -> number
```


---

# math.log


```lua
function math.log(x: number, base?: integer)
  -> number
```


---

# math.log10


```lua
function math.log10(x: number)
  -> number
```


---

# math.max


```lua
function math.max(x: <Number:number>, ...<Number:number>)
  -> <Number:number>
```


---

# math.min


```lua
function math.min(x: <Number:number>, ...<Number:number>)
  -> <Number:number>
```


---

# math.modf


```lua
function math.modf(x: number)
  -> integer
  2. number
```


---

# math.pow


```lua
function math.pow(x: number, y: number)
  -> number
```


---

# math.rad


```lua
function math.rad(x: number)
  -> number
```


---

# math.random


```lua
function math.random(m: integer, n: integer)
  -> integer
```


---

# math.randomseed


```lua
function math.randomseed(x?: integer, y?: integer)
```


---

# math.sin


```lua
function math.sin(x: number)
  -> number
```


---

# math.sinh


```lua
function math.sinh(x: number)
  -> number
```


---

# math.sqrt


```lua
function math.sqrt(x: number)
  -> number
```


---

# math.tan


```lua
function math.tan(x: number)
  -> number
```


---

# math.tanh


```lua
function math.tanh(x: number)
  -> number
```


---

# math.tointeger


```lua
function math.tointeger(x: any)
  -> integer?
```


---

# math.type


```lua
function math.type(x: any)
  -> "float"|"integer"|'nil'
```


---

# math.ult


```lua
function math.ult(m: integer, n: integer)
  -> boolean
```


---

# mathlib

## abs


```lua
function math.abs(x: <Number:number>)
  -> <Number:number>
```


Returns the absolute value of `x`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.abs"])

## acos


```lua
function math.acos(x: number)
  -> number
```


Returns the arc cosine of `x` (in radians).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.acos"])

## asin


```lua
function math.asin(x: number)
  -> number
```


Returns the arc sine of `x` (in radians).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.asin"])

## atan


```lua
function math.atan(y: number, x?: number)
  -> number
```


Returns the arc tangent of `y/x` (in radians).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.atan"])

## atan2


```lua
function math.atan2(y: number, x: number)
  -> number
```


Returns the arc tangent of `y/x` (in radians).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.atan2"])

## ceil


```lua
function math.ceil(x: number)
  -> integer
```


Returns the smallest integral value larger than or equal to `x`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.ceil"])

## cos


```lua
function math.cos(x: number)
  -> number
```


Returns the cosine of `x` (assumed to be in radians).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.cos"])

## cosh


```lua
function math.cosh(x: number)
  -> number
```


Returns the hyperbolic cosine of `x` (assumed to be in radians).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.cosh"])

## deg


```lua
function math.deg(x: number)
  -> number
```


Converts the angle `x` from radians to degrees.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.deg"])

## exp


```lua
function math.exp(x: number)
  -> number
```


Returns the value `e^x` (where `e` is the base of natural logarithms).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.exp"])

## floor


```lua
function math.floor(x: number)
  -> integer
```


Returns the largest integral value smaller than or equal to `x`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.floor"])

## fmod


```lua
function math.fmod(x: number, y: number)
  -> number
```


Returns the remainder of the division of `x` by `y` that rounds the quotient towards zero.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.fmod"])

## frexp


```lua
function math.frexp(x: number)
  -> m: number
  2. e: number
```


Decompose `x` into tails and exponents. Returns `m` and `e` such that `x = m * (2 ^ e)`, `e` is an integer and the absolute value of `m` is in the range [0.5, 1) (or zero when `x` is zero).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.frexp"])

## huge


```lua
number
```


A value larger than any other numeric value.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.huge"])


## ldexp


```lua
function math.ldexp(m: number, e: number)
  -> number
```


Returns `m * (2 ^ e)` .

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.ldexp"])

## log


```lua
function math.log(x: number, base?: integer)
  -> number
```


Returns the logarithm of `x` in the given base.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.log"])

## log10


```lua
function math.log10(x: number)
  -> number
```


Returns the base-10 logarithm of x.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.log10"])

## max


```lua
function math.max(x: <Number:number>, ...<Number:number>)
  -> <Number:number>
```


Returns the argument with the maximum value, according to the Lua operator `<`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.max"])

## maxinteger


```lua
integer
```


Miss locale <math.maxinteger>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.maxinteger"])


## min


```lua
function math.min(x: <Number:number>, ...<Number:number>)
  -> <Number:number>
```


Returns the argument with the minimum value, according to the Lua operator `<`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.min"])

## mininteger


```lua
integer
```


Miss locale <math.mininteger>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.mininteger"])


## modf


```lua
function math.modf(x: number)
  -> integer
  2. number
```


Returns the integral part of `x` and the fractional part of `x`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.modf"])

## pi


```lua
number
```


The value of *π*.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.pi"])


## pow


```lua
function math.pow(x: number, y: number)
  -> number
```


Returns `x ^ y` .

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.pow"])

## rad


```lua
function math.rad(x: number)
  -> number
```


Converts the angle `x` from degrees to radians.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.rad"])

## random


```lua
function math.random(m: integer, n: integer)
  -> integer
```


* `math.random()`: Returns a float in the range [0,1).
* `math.random(n)`: Returns a integer in the range [1, n].
* `math.random(m, n)`: Returns a integer in the range [m, n].


[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.random"])

## randomseed


```lua
function math.randomseed(x?: integer, y?: integer)
```


* `math.randomseed(x, y)`: Concatenate `x` and `y` into a 128-bit `seed` to reinitialize the pseudo-random generator.
* `math.randomseed(x)`: Equate to `math.randomseed(x, 0)` .
* `math.randomseed()`: Generates a seed with a weak attempt for randomness.


[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.randomseed"])

## sin


```lua
function math.sin(x: number)
  -> number
```


Returns the sine of `x` (assumed to be in radians).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.sin"])

## sinh


```lua
function math.sinh(x: number)
  -> number
```


Returns the hyperbolic sine of `x` (assumed to be in radians).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.sinh"])

## sqrt


```lua
function math.sqrt(x: number)
  -> number
```


Returns the square root of `x`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.sqrt"])

## tan


```lua
function math.tan(x: number)
  -> number
```


Returns the tangent of `x` (assumed to be in radians).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.tan"])

## tanh


```lua
function math.tanh(x: number)
  -> number
```


Returns the hyperbolic tangent of `x` (assumed to be in radians).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.tanh"])

## tointeger


```lua
function math.tointeger(x: any)
  -> integer?
```


Miss locale <math.tointeger>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.tointeger"])

## type


```lua
function math.type(x: any)
  -> "float"|"integer"|'nil'
```


Miss locale <math.type>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.type"])


```lua
return #1:
    | "integer"
    | "float"
    | 'nil'
```

## ult


```lua
function math.ult(m: integer, n: integer)
  -> boolean
```


Miss locale <math.ult>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-math.ult"])


---

# metatable

## __add


```lua
fun(t1: any, t2: any):any|nil
```

## __band


```lua
fun(t1: any, t2: any):any|nil
```

## __bnot


```lua
fun(t: any):any|nil
```

## __bor


```lua
fun(t1: any, t2: any):any|nil
```

## __bxor


```lua
fun(t1: any, t2: any):any|nil
```

## __call


```lua
fun(t: any, ...any):...unknown|nil
```

## __close


```lua
fun(t: any, errobj: any):any|nil
```

## __concat


```lua
fun(t1: any, t2: any):any|nil
```

## __div


```lua
fun(t1: any, t2: any):any|nil
```

## __eq


```lua
fun(t1: any, t2: any):boolean|nil
```

## __gc


```lua
fun(t: any)|nil
```

## __idiv


```lua
fun(t1: any, t2: any):any|nil
```

## __index


```lua
table|fun(t: any, k: any):any|nil
```

## __le


```lua
fun(t1: any, t2: any):boolean|nil
```

## __len


```lua
fun(t: any):integer|nil
```

## __lt


```lua
fun(t1: any, t2: any):boolean|nil
```

## __metatable


```lua
any
```

## __mod


```lua
fun(t1: any, t2: any):any|nil
```

## __mode


```lua
'k'|'kv'|'v'|nil
```

## __mul


```lua
fun(t1: any, t2: any):any|nil
```

## __newindex


```lua
table|fun(t: any, k: any, v: any)|nil
```

## __pairs


```lua
fun(t: any):fun(t: any, k: any, v: any):any, any, any, any|nil
```

## __pow


```lua
fun(t1: any, t2: any):any|nil
```

## __shl


```lua
fun(t1: any, t2: any):any|nil
```

## __shr


```lua
fun(t1: any, t2: any):any|nil
```

## __sub


```lua
fun(t1: any, t2: any):any|nil
```

## __tostring


```lua
fun(t: any):string|nil
```

## __unm


```lua
fun(t: any):any|nil
```


---

# module


```lua
function module(name: string, ...any)
```


---

# newproxy


```lua
function newproxy(proxy: boolean|table|userdata)
  -> userdata
```


---

# next


```lua
function next(table: table<<K>, <V>>, index?: <K>)
  -> <K>?
  2. <V>?
```


---

# nil


---

# number


---

# openmode


---

# os


```lua
oslib
```


---

# os.clock


```lua
function os.clock()
  -> number
```


---

# os.date


```lua
function os.date(format?: string, time?: integer)
  -> string|osdate
```


---

# os.difftime


```lua
function os.difftime(t2: integer, t1: integer)
  -> integer
```


---

# os.execute


```lua
function os.execute(command?: string)
  -> suc: boolean?
  2. exitcode: ("exit"|"signal")?
  3. code: integer?
```


---

# os.exit


```lua
function os.exit(code?: boolean|integer, close?: boolean)
```


---

# os.getenv


```lua
function os.getenv(varname: string)
  -> string?
```


---

# os.remove


```lua
function os.remove(filename: string)
  -> suc: boolean
  2. errmsg: string?
```


---

# os.rename


```lua
function os.rename(oldname: string, newname: string)
  -> suc: boolean
  2. errmsg: string?
```


---

# os.setlocale


```lua
function os.setlocale(locale: string|nil, category?: "all"|"collate"|"ctype"|"monetary"|"numeric"...(+1))
  -> localecategory: string
```


---

# os.time


```lua
function os.time(date?: osdateparam)
  -> integer
```


---

# os.tmpname


```lua
function os.tmpname()
  -> string
```


---

# osdate

## day


```lua
string|integer
```


1-31

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.day"])


## hour


```lua
string|integer
```


0-23

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.hour"])


## isdst


```lua
boolean
```


daylight saving flag, a boolean

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.isdst"])


## min


```lua
string|integer
```


0-59

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.min"])


## month


```lua
string|integer
```


1-12

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.month"])


## sec


```lua
string|integer
```


0-61

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.sec"])


## wday


```lua
string|integer
```


weekday, 1–7, Sunday is 1

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.wday"])


## yday


```lua
string|integer
```


day of the year, 1–366

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.yday"])


## year


```lua
string|integer
```


four digits

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.year"])



---

# osdateparam

## day


```lua
string|integer
```


1-31

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.day"])


## hour


```lua
(string|integer)?
```


0-23

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.hour"])


## isdst


```lua
boolean?
```


daylight saving flag, a boolean

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.isdst"])


## min


```lua
(string|integer)?
```


0-59

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.min"])


## month


```lua
string|integer
```


1-12

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.month"])


## sec


```lua
(string|integer)?
```


0-61

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.sec"])


## wday


```lua
(string|integer)?
```


weekday, 1–7, Sunday is 1

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.wday"])


## yday


```lua
(string|integer)?
```


day of the year, 1–366

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.yday"])


## year


```lua
string|integer
```


four digits

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-osdate.year"])



---

# oslib

## clock


```lua
function os.clock()
  -> number
```


Returns an approximation of the amount in seconds of CPU time used by the program.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.clock"])

## date


```lua
function os.date(format?: string, time?: integer)
  -> string|osdate
```


Returns a string or a table containing date and time, formatted according to the given string `format`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.date"])

## difftime


```lua
function os.difftime(t2: integer, t1: integer)
  -> integer
```


Returns the difference, in seconds, from time `t1` to time `t2`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.difftime"])

## execute


```lua
function os.execute(command?: string)
  -> suc: boolean?
  2. exitcode: ("exit"|"signal")?
  3. code: integer?
```


Passes `command` to be executed by an operating system shell.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.execute"])


```lua
exitcode:
    | "exit"
    | "signal"
```

## exit


```lua
function os.exit(code?: boolean|integer, close?: boolean)
```


Calls the ISO C function `exit` to terminate the host program.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.exit"])

## getenv


```lua
function os.getenv(varname: string)
  -> string?
```


Returns the value of the process environment variable `varname`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.getenv"])

## remove


```lua
function os.remove(filename: string)
  -> suc: boolean
  2. errmsg: string?
```


Deletes the file with the given name.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.remove"])

## rename


```lua
function os.rename(oldname: string, newname: string)
  -> suc: boolean
  2. errmsg: string?
```


Renames the file or directory named `oldname` to `newname`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.rename"])

## setlocale


```lua
function os.setlocale(locale: string|nil, category?: "all"|"collate"|"ctype"|"monetary"|"numeric"...(+1))
  -> localecategory: string
```


Sets the current locale of the program.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.setlocale"])


```lua
category:
   -> "all"
    | "collate"
    | "ctype"
    | "monetary"
    | "numeric"
    | "time"
```

## time


```lua
function os.time(date?: osdateparam)
  -> integer
```


Returns the current time when called without arguments, or a time representing the local date and time specified by the given table.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.time"])

## tmpname


```lua
function os.tmpname()
  -> string
```


Returns a string with a file name that can be used for a temporary file.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-os.tmpname"])


---

# package


```lua
packagelib
```


---

# package.config


```lua
string
```


---

# package.loaders


```lua
table
```


---

# package.loadlib


```lua
function package.loadlib(libname: string, funcname: string)
  -> any
```


---

# package.searchers


```lua
table
```


---

# package.searchpath


```lua
function package.searchpath(name: string, path: string, sep?: string, rep?: string)
  -> filename: string?
  2. errmsg: string?
```


---

# package.seeall


```lua
function package.seeall(module: table)
```


---

# packagelib

## config


```lua
string
```


A string describing some compile-time configurations for packages.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-package.config"])


## cpath


```lua
string
```


The path used by `require` to search for a C loader.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-package.cpath"])


## loaded


```lua
table
```


A table used by `require` to control which modules are already loaded.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-package.loaded"])


## loaders


```lua
table
```


A table used by `require` to control how to load modules.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-package.loaders"])


## loadlib


```lua
function package.loadlib(libname: string, funcname: string)
  -> any
```


Dynamically links the host program with the C library `libname`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-package.loadlib"])

## path


```lua
string
```


The path used by `require` to search for a Lua loader.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-package.path"])


## preload


```lua
table
```


A table to store loaders for specific modules.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-package.preload"])


## searchers


```lua
table
```


A table used by `require` to control how to load modules.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-package.searchers"])


## searchpath


```lua
function package.searchpath(name: string, path: string, sep?: string, rep?: string)
  -> filename: string?
  2. errmsg: string?
```


Searches for the given `name` in the given `path`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-package.searchpath"])

## seeall


```lua
function package.seeall(module: table)
```


Sets a metatable for `module` with its `__index` field referring to the global environment, so that this module inherits values from the global environment. To be used as an option to function `module` .

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-package.seeall"])


---

# pairs


```lua
function pairs(t: <T:table>)
  -> fun(table: table<<K>, <V>>, index?: <K>):<K>, <V>
  2. <T:table>
```


---

# pcall


```lua
function pcall(f: fun(...any):...unknown, arg1?: any, ...any)
  -> success: boolean
  2. result: any
  3. ...any
```


---

# popenmode


---

# print


```lua
function print(...any)
```


---

# rawequal


```lua
function rawequal(v1: any, v2: any)
  -> boolean
```


---

# rawget


```lua
function rawget(table: table, index: any)
  -> any
```


---

# rawlen


```lua
function rawlen(v: string|table)
  -> len: integer
```


---

# rawset


```lua
function rawset(table: table, index: any, value: any)
  -> table
```


---

# readmode


---

# require


```lua
function require(modname: string)
  -> unknown
  2. loaderdata: unknown
```


---

# seekwhence


---

# select


```lua
function select(index: integer|"#", ...any)
  -> any
```


---

# setfenv


```lua
function setfenv(f: integer|fun(...any):...unknown, table: table)
  -> function
```


---

# setmetatable


```lua
function setmetatable(table: table, metatable?: table|metatable)
  -> table
```


---

# string

## byte


```lua
function string.byte(s: string|number, i?: integer, j?: integer)
  -> ...integer
```


Returns the internal numeric codes of the characters `s[i], s[i+1], ..., s[j]`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.byte"])

## char


```lua
function string.char(byte: integer, ...integer)
  -> string
```


Returns a string with length equal to the number of arguments, in which each character has the internal numeric code equal to its corresponding argument.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.char"])

## dump


```lua
function string.dump(f: fun(...any):...unknown, strip?: boolean)
  -> string
```


Returns a string containing a binary representation (a *binary chunk*) of the given function.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.dump"])

## find


```lua
function string.find(s: string|number, pattern: string|number, init?: integer, plain?: boolean)
  -> start: integer|nil
  2. end: integer|nil
  3. ...any
```


Miss locale <string.find>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.find"])

@*return* `start`

@*return* `end`

@*return* `...` — captured

## format


```lua
function string.format(s: string|number, ...any)
  -> string
```


Returns a formatted version of its variable number of arguments following the description given in its first argument.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.format"])

## gmatch


```lua
function string.gmatch(s: string|number, pattern: string|number, init?: integer)
  -> fun():string, ...unknown
```


Miss locale <string.gmatch>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.gmatch"])

## gsub


```lua
function string.gsub(s: string|number, pattern: string|number, repl: string|number|function|table, n?: integer)
  -> string
  2. count: integer
```


Miss locale <string.gsub>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.gsub"])

## len


```lua
function string.len(s: string|number)
  -> integer
```


Returns its length.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.len"])

## lower


```lua
function string.lower(s: string|number)
  -> string
```


Returns a copy of this string with all uppercase letters changed to lowercase.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.lower"])

## match


```lua
function string.match(s: string|number, pattern: string|number, init?: integer)
  -> ...any
```


Miss locale <string.match>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.match"])

## pack


```lua
function string.pack(fmt: string, v1: string|number, v2?: string|number, ...string|number)
  -> binary: string
```


Miss locale <string.pack>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.pack"])

## packsize


```lua
function string.packsize(fmt: string)
  -> integer
```


Miss locale <string.packsize>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.packsize"])

## rep


```lua
function string.rep(s: string|number, n: integer, sep?: string|number)
  -> string
```


Returns a string that is the concatenation of `n` copies of the string `s` separated by the string `sep`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.rep"])

## reverse


```lua
function string.reverse(s: string|number)
  -> string
```


Returns a string that is the string `s` reversed.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.reverse"])

## sub


```lua
function string.sub(s: string|number, i: integer, j?: integer)
  -> string
```


Returns the substring of the string that starts at `i` and continues until `j`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.sub"])

## unpack


```lua
function string.unpack(fmt: string, s: string, pos?: integer)
  -> ...any
  2. offset: integer
```


Returns the values packed in string according to the format string `fmt` (see [§6.4.2](command:extension.lua.doc?["en-us/54/manual.html/6.4.2"])) .

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.unpack"])

## upper


```lua
function string.upper(s: string|number)
  -> string
```


Returns a copy of this string with all lowercase letters changed to uppercase.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.upper"])


---

# string


```lua
stringlib
```


---

# string.byte


```lua
function string.byte(s: string|number, i?: integer, j?: integer)
  -> ...integer
```


---

# string.char


```lua
function string.char(byte: integer, ...integer)
  -> string
```


---

# string.dump


```lua
function string.dump(f: fun(...any):...unknown, strip?: boolean)
  -> string
```


---

# string.find


```lua
function string.find(s: string|number, pattern: string|number, init?: integer, plain?: boolean)
  -> start: integer|nil
  2. end: integer|nil
  3. ...any
```


---

# string.format


```lua
function string.format(s: string|number, ...any)
  -> string
```


---

# string.gmatch


```lua
function string.gmatch(s: string|number, pattern: string|number, init?: integer)
  -> fun():string, ...unknown
```


---

# string.gsub


```lua
function string.gsub(s: string|number, pattern: string|number, repl: string|number|function|table, n?: integer)
  -> string
  2. count: integer
```


---

# string.len


```lua
function string.len(s: string|number)
  -> integer
```


---

# string.lower


```lua
function string.lower(s: string|number)
  -> string
```


---

# string.match


```lua
function string.match(s: string|number, pattern: string|number, init?: integer)
  -> ...any
```


---

# string.pack


```lua
function string.pack(fmt: string, v1: string|number, v2?: string|number, ...string|number)
  -> binary: string
```


---

# string.packsize


```lua
function string.packsize(fmt: string)
  -> integer
```


---

# string.rep


```lua
function string.rep(s: string|number, n: integer, sep?: string|number)
  -> string
```


---

# string.reverse


```lua
function string.reverse(s: string|number)
  -> string
```


---

# string.sub


```lua
function string.sub(s: string|number, i: integer, j?: integer)
  -> string
```


---

# string.unpack


```lua
function string.unpack(fmt: string, s: string, pos?: integer)
  -> ...any
  2. offset: integer
```


---

# string.upper


```lua
function string.upper(s: string|number)
  -> string
```


---

# stringlib

## byte


```lua
function string.byte(s: string|number, i?: integer, j?: integer)
  -> ...integer
```


Returns the internal numeric codes of the characters `s[i], s[i+1], ..., s[j]`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.byte"])

## char


```lua
function string.char(byte: integer, ...integer)
  -> string
```


Returns a string with length equal to the number of arguments, in which each character has the internal numeric code equal to its corresponding argument.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.char"])

## dump


```lua
function string.dump(f: fun(...any):...unknown, strip?: boolean)
  -> string
```


Returns a string containing a binary representation (a *binary chunk*) of the given function.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.dump"])

## find


```lua
function string.find(s: string|number, pattern: string|number, init?: integer, plain?: boolean)
  -> start: integer|nil
  2. end: integer|nil
  3. ...any
```


Miss locale <string.find>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.find"])

@*return* `start`

@*return* `end`

@*return* `...` — captured

## format


```lua
function string.format(s: string|number, ...any)
  -> string
```


Returns a formatted version of its variable number of arguments following the description given in its first argument.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.format"])

## gmatch


```lua
function string.gmatch(s: string|number, pattern: string|number, init?: integer)
  -> fun():string, ...unknown
```


Miss locale <string.gmatch>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.gmatch"])

## gsub


```lua
function string.gsub(s: string|number, pattern: string|number, repl: string|number|function|table, n?: integer)
  -> string
  2. count: integer
```


Miss locale <string.gsub>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.gsub"])

## len


```lua
function string.len(s: string|number)
  -> integer
```


Returns its length.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.len"])

## lower


```lua
function string.lower(s: string|number)
  -> string
```


Returns a copy of this string with all uppercase letters changed to lowercase.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.lower"])

## match


```lua
function string.match(s: string|number, pattern: string|number, init?: integer)
  -> ...any
```


Miss locale <string.match>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.match"])

## pack


```lua
function string.pack(fmt: string, v1: string|number, v2?: string|number, ...string|number)
  -> binary: string
```


Miss locale <string.pack>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.pack"])

## packsize


```lua
function string.packsize(fmt: string)
  -> integer
```


Miss locale <string.packsize>

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.packsize"])

## rep


```lua
function string.rep(s: string|number, n: integer, sep?: string|number)
  -> string
```


Returns a string that is the concatenation of `n` copies of the string `s` separated by the string `sep`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.rep"])

## reverse


```lua
function string.reverse(s: string|number)
  -> string
```


Returns a string that is the string `s` reversed.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.reverse"])

## sub


```lua
function string.sub(s: string|number, i: integer, j?: integer)
  -> string
```


Returns the substring of the string that starts at `i` and continues until `j`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.sub"])

## unpack


```lua
function string.unpack(fmt: string, s: string, pos?: integer)
  -> ...any
  2. offset: integer
```


Returns the values packed in string according to the format string `fmt` (see [§6.4.2](command:extension.lua.doc?["en-us/54/manual.html/6.4.2"])) .

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.unpack"])

## upper


```lua
function string.upper(s: string|number)
  -> string
```


Returns a copy of this string with all lowercase letters changed to uppercase.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-string.upper"])


---

# table


---

# table


```lua
tablelib
```


---

# table.concat


```lua
function table.concat(list: table, sep?: string, i?: integer, j?: integer)
  -> string
```


---

# table.foreach


```lua
function table.foreach(list: any, callback: fun(key: string, value: any):<T>|nil)
  -> <T>|nil
```


---

# table.foreachi


```lua
function table.foreachi(list: any, callback: fun(key: string, value: any):<T>|nil)
  -> <T>|nil
```


---

# table.getn


```lua
function table.getn(list: <T>[])
  -> integer
```


---

# table.insert


```lua
function table.insert(list: table, pos: integer, value: any)
```


---

# table.maxn


```lua
function table.maxn(table: table)
  -> integer
```


---

# table.move


```lua
function table.move(a1: table, f: integer, e: integer, t: integer, a2?: table)
  -> a2: table
```


---

# table.pack


```lua
function table.pack(...any)
  -> table
```


---

# table.remove


```lua
function table.remove(list: table, pos?: integer)
  -> any
```


---

# table.sort


```lua
function table.sort(list: <T>[], comp?: fun(a: <T>, b: <T>):boolean)
```


---

# table.unpack


```lua
function table.unpack(list: { [1]: <T1>, [2]: <T2>, [3]: <T3>, [4]: <T4>, [5]: <T5>, [6]: <T6>, [7]: <T7>, [8]: <T8>, [9]: <T9>, [10]: <T10> }, i?: integer, j?: integer)
  -> <T1>
  2. <T2>
  3. <T3>
  4. <T4>
  5. <T5>
  6. <T6>
  7. <T7>
  8. <T8>
  9. <T9>
 10. <T10>
```


---

# tablelib

## concat


```lua
function table.concat(list: table, sep?: string, i?: integer, j?: integer)
  -> string
```


Given a list where all elements are strings or numbers, returns the string `list[i]..sep..list[i+1] ··· sep..list[j]`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.concat"])

## foreach


```lua
function table.foreach(list: any, callback: fun(key: string, value: any):<T>|nil)
  -> <T>|nil
```


Executes the given f over all elements of table. For each element, f is called with the index and respective value as arguments. If f returns a non-nil value, then the loop is broken, and this value is returned as the final value of foreach.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.foreach"])

## foreachi


```lua
function table.foreachi(list: any, callback: fun(key: string, value: any):<T>|nil)
  -> <T>|nil
```


Executes the given f over the numerical indices of table. For each index, f is called with the index and respective value as arguments. Indices are visited in sequential order, from 1 to n, where n is the size of the table. If f returns a non-nil value, then the loop is broken and this value is returned as the result of foreachi.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.foreachi"])

## getn


```lua
function table.getn(list: <T>[])
  -> integer
```


Returns the number of elements in the table. This function is equivalent to `#list`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.getn"])

## insert


```lua
function table.insert(list: table, pos: integer, value: any)
```


Inserts element `value` at position `pos` in `list`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.insert"])

## maxn


```lua
function table.maxn(table: table)
  -> integer
```


Returns the largest positive numerical index of the given table, or zero if the table has no positive numerical indices.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.maxn"])

## move


```lua
function table.move(a1: table, f: integer, e: integer, t: integer, a2?: table)
  -> a2: table
```


Moves elements from table `a1` to table `a2`.
```lua
a2[t],··· =
a1[f],···,a1[e]
return a2
```


[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.move"])

## pack


```lua
function table.pack(...any)
  -> table
```


Returns a new table with all arguments stored into keys `1`, `2`, etc. and with a field `"n"` with the total number of arguments.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.pack"])

## remove


```lua
function table.remove(list: table, pos?: integer)
  -> any
```


Removes from `list` the element at position `pos`, returning the value of the removed element.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.remove"])

## sort


```lua
function table.sort(list: <T>[], comp?: fun(a: <T>, b: <T>):boolean)
```


Sorts list elements in a given order, *in-place*, from `list[1]` to `list[#list]`.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.sort"])

## unpack


```lua
function table.unpack(list: { [1]: <T1>, [2]: <T2>, [3]: <T3>, [4]: <T4>, [5]: <T5>, [6]: <T6>, [7]: <T7>, [8]: <T8>, [9]: <T9>, [10]: <T10> }, i?: integer, j?: integer)
  -> <T1>
  2. <T2>
  3. <T3>
  4. <T4>
  5. <T5>
  6. <T6>
  7. <T7>
  8. <T8>
  9. <T9>
 10. <T10>
```


Returns the elements from the given list. This function is equivalent to
```lua
    return list[i], list[i+1], ···, list[j]
```
By default, `i` is `1` and `j` is `#list`.


[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-table.unpack"])


---

# thread


---

# tonumber


```lua
function tonumber(e: any)
  -> number?
```


---

# tostring


```lua
function tostring(v: any)
  -> string
```


---

# true


---

# type


```lua
function type(v: any)
  -> type: "boolean"|"function"|"nil"|"number"|"string"...(+3)
```


---

# type


---

# unknown


---

# unpack


```lua
function unpack(list: { [1]: <T1>, [2]: <T2>, [3]: <T3>, [4]: <T4>, [5]: <T5>, [6]: <T6>, [7]: <T7>, [8]: <T8>, [9]: <T9>, [10]: <T10> }, i?: integer, j?: integer)
  -> <T1>
  2. <T2>
  3. <T3>
  4. <T4>
  5. <T5>
  6. <T6>
  7. <T7>
  8. <T8>
  9. <T9>
 10. <T10>
```


```lua
function unpack(list: { [1]: <T1>, [2]: <T2>, [3]: <T3>, [4]: <T4>, [5]: <T5>, [6]: <T6>, [7]: <T7>, [8]: <T8>, [9]: <T9> })
  -> <T1>
  2. <T2>
  3. <T3>
  4. <T4>
  5. <T5>
  6. <T6>
  7. <T7>
  8. <T8>
  9. <T9>
```


---

# userdata


---

# utf8


```lua
utf8lib
```


---

# utf8.char


```lua
function utf8.char(code: integer, ...integer)
  -> string
```


---

# utf8.codepoint


```lua
function utf8.codepoint(s: string, i?: integer, j?: integer, lax?: boolean)
  -> code: integer
  2. ...integer
```


---

# utf8.codes


```lua
function utf8.codes(s: string, lax?: boolean)
  -> fun(s: string, p: integer):integer, integer
```


---

# utf8.len


```lua
function utf8.len(s: string, i?: integer, j?: integer, lax?: boolean)
  -> integer?
  2. errpos: integer?
```


---

# utf8.offset


```lua
function utf8.offset(s: string, n: integer, i?: integer)
  -> p: integer
```


---

# utf8lib

## char


```lua
function utf8.char(code: integer, ...integer)
  -> string
```


Receives zero or more integers, converts each one to its corresponding UTF-8 byte sequence and returns a string with the concatenation of all these sequences.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-utf8.char"])

## charpattern


```lua
string
```


The pattern which matches exactly one UTF-8 byte sequence, assuming that the subject is a valid UTF-8 string.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-utf8.charpattern"])


## codepoint


```lua
function utf8.codepoint(s: string, i?: integer, j?: integer, lax?: boolean)
  -> code: integer
  2. ...integer
```


Returns the codepoints (as integers) from all characters in `s` that start between byte position `i` and `j` (both included).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-utf8.codepoint"])

## codes


```lua
function utf8.codes(s: string, lax?: boolean)
  -> fun(s: string, p: integer):integer, integer
```


Returns values so that the construction
```lua
for p, c in utf8.codes(s) do
    body
end
```
will iterate over all UTF-8 characters in string s, with p being the position (in bytes) and c the code point of each character. It raises an error if it meets any invalid byte sequence.


[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-utf8.codes"])

## len


```lua
function utf8.len(s: string, i?: integer, j?: integer, lax?: boolean)
  -> integer?
  2. errpos: integer?
```


Returns the number of UTF-8 characters in string `s` that start between positions `i` and `j` (both inclusive).

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-utf8.len"])

## offset


```lua
function utf8.offset(s: string, n: integer, i?: integer)
  -> p: integer
```


Returns the position (in bytes) where the encoding of the `n`-th character of `s` (counting from position `i`) starts.

[View documents](command:extension.lua.doc?["en-us/54/manual.html/pdf-utf8.offset"])


---

# vbuf


---

# warn


```lua
function warn(message: string, ...any)
```


---

# xpcall


```lua
function xpcall(f: fun(...any):...unknown, msgh: function, arg1?: any, ...any)
  -> success: boolean
  2. result: any
  3. ...any
```
