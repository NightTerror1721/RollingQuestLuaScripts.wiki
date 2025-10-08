# Class `Vector3`

## Properties

### `x`

```lua
---@type number
x
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

### `y`

```lua
---@type number
y
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

### `z`

```lua
---@type number
z
```

- **Type:** `number`
- **Read\-only:** No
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

### `normalized`

```lua
---@type Vector3
normalized
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `magnitude`

```lua
---@type number
magnitude
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `sqrMagnitude`

```lua
---@type number
sqrMagnitude
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

___

## Methods

### `copy`

```lua
--- @return Vector3
function Vector3:copy()
```

- **Static:** No
- **Returns:** `Vector3`

### `set`

```lua
--- @param x number
--- @param y number
--- @param z number
--- @return any
function Vector3:set(x, y, z)
```

- **Static:** No
- #### Parameters:
  - **x:** `number`
  - **y:** `number`
  - **z:** `number`
- **Returns:** `any`

### `normalize`

```lua
--- @return any
function Vector3:normalize()
```

- **Static:** No
- **Returns:** `any`

___

## Static Properties

### `zero`

```lua
--- static
---@type Vector3
zero
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** Yes

### `one`

```lua
--- static
---@type Vector3
one
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** Yes

### `forward`

```lua
--- static
---@type Vector3
forward
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** Yes

### `back`

```lua
--- static
---@type Vector3
back
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** Yes

### `up`

```lua
--- static
---@type Vector3
up
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** Yes

### `down`

```lua
--- static
---@type Vector3
down
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** Yes

### `left`

```lua
--- static
---@type Vector3
left
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** Yes

### `right`

```lua
--- static
---@type Vector3
right
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** Yes

### `positiveInfinity`

```lua
--- static
---@type Vector3
positiveInfinity
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** Yes

### `negativeInfinity`

```lua
--- static
---@type Vector3
negativeInfinity
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** Yes

___

## Static Methods

### `new`

```lua
--- @param x number
--- @param y number
--- @param z number
--- @return Vector3
function Vector3.new(x, y, z)
```

- **Static:** Yes
- #### Parameters:
  - **x:** `number`
  - **y:** `number`
  - **z:** `number`
- **Returns:** `Vector3`

```lua
--- @return Vector3
function Vector3.new()
```

- **Static:** Yes
- **Returns:** `Vector3`

### `scale`

```lua
--- @param scale Vector3
--- @return any
function Vector3.scale(scale)
```

- **Static:** No
- #### Parameters:
  - **scale:** `Vector3`
- **Returns:** `any`

```lua
--- @param a Vector3
--- @param b Vector3
--- @return Vector3
function Vector3.scale(a, b)
```

- **Static:** Yes
- #### Parameters:
  - **a:** `Vector3`
  - **b:** `Vector3`
- **Returns:** `Vector3`

### `slerp`

```lua
--- @param a Vector3
--- @param b Vector3
--- @param t number
--- @return Vector3
function Vector3.slerp(a, b, t)
```

- **Static:** Yes
- #### Parameters:
  - **a:** `Vector3`
  - **b:** `Vector3`
  - **t:** `number`
- **Returns:** `Vector3`

### `slerpUnclamped`

```lua
--- @param a Vector3
--- @param b Vector3
--- @param t number
--- @return Vector3
function Vector3.slerpUnclamped(a, b, t)
```

- **Static:** Yes
- #### Parameters:
  - **a:** `Vector3`
  - **b:** `Vector3`
  - **t:** `number`
- **Returns:** `Vector3`

### `orthoNormalize`

```lua
--- @param normal Vector3
--- @param tangent Vector3
--- @return any
function Vector3.orthoNormalize(normal, tangent)
```

- **Static:** Yes
- #### Parameters:
  - **normal:** `Vector3`
  - **tangent:** `Vector3`
- **Returns:** `any`

```lua
--- @param normal Vector3
--- @param tangent Vector3
--- @param binormal Vector3
--- @return any
function Vector3.orthoNormalize(normal, tangent, binormal)
```

- **Static:** Yes
- #### Parameters:
  - **normal:** `Vector3`
  - **tangent:** `Vector3`
  - **binormal:** `Vector3`
- **Returns:** `any`

### `rotateTowards`

```lua
--- @param current Vector3
--- @param target Vector3
--- @param maxRadiansDelta number
--- @param maxMagnitudeDelta number
--- @return Vector3
function Vector3.rotateTowards(current, target, maxRadiansDelta, maxMagnitudeDelta)
```

- **Static:** Yes
- #### Parameters:
  - **current:** `Vector3`
  - **target:** `Vector3`
  - **maxRadiansDelta:** `number`
  - **maxMagnitudeDelta:** `number`
- **Returns:** `Vector3`

### `lerp`

```lua
--- @param a Vector3
--- @param b Vector3
--- @param t number
--- @return Vector3
function Vector3.lerp(a, b, t)
```

- **Static:** Yes
- #### Parameters:
  - **a:** `Vector3`
  - **b:** `Vector3`
  - **t:** `number`
- **Returns:** `Vector3`

### `lerpUnclamped`

```lua
--- @param a Vector3
--- @param b Vector3
--- @param t number
--- @return Vector3
function Vector3.lerpUnclamped(a, b, t)
```

- **Static:** Yes
- #### Parameters:
  - **a:** `Vector3`
  - **b:** `Vector3`
  - **t:** `number`
- **Returns:** `Vector3`

### `moveTowards`

```lua
--- @param current Vector3
--- @param target Vector3
--- @param maxDistanceDelta number
--- @return Vector3
function Vector3.moveTowards(current, target, maxDistanceDelta)
```

- **Static:** Yes
- #### Parameters:
  - **current:** `Vector3`
  - **target:** `Vector3`
  - **maxDistanceDelta:** `number`
- **Returns:** `Vector3`

### `smoothDamp`

```lua
--- @param current Vector3
--- @param target Vector3
--- @param currentVelocity Vector3
--- @param smoothTime number
--- @param maxSpeed number
--- @param deltaTime number
--- @return Vector3
function Vector3.smoothDamp(current, target, currentVelocity, smoothTime, maxSpeed, deltaTime)
```

- **Static:** Yes
- #### Parameters:
  - **current:** `Vector3`
  - **target:** `Vector3`
  - **currentVelocity:** `Vector3`
  - **smoothTime:** `number`
  - **maxSpeed:** `number`
  - **deltaTime:** `number`
- **Returns:** `Vector3`

```lua
--- @param current Vector3
--- @param target Vector3
--- @param currentVelocity Vector3
--- @param smoothTime number
--- @param maxSpeed number
--- @return Vector3
function Vector3.smoothDamp(current, target, currentVelocity, smoothTime, maxSpeed)
```

- **Static:** Yes
- #### Parameters:
  - **current:** `Vector3`
  - **target:** `Vector3`
  - **currentVelocity:** `Vector3`
  - **smoothTime:** `number`
  - **maxSpeed:** `number`
- **Returns:** `Vector3`

```lua
--- @param current Vector3
--- @param target Vector3
--- @param currentVelocity Vector3
--- @param smoothTime number
--- @return Vector3
function Vector3.smoothDamp(current, target, currentVelocity, smoothTime)
```

- **Static:** Yes
- #### Parameters:
  - **current:** `Vector3`
  - **target:** `Vector3`
  - **currentVelocity:** `Vector3`
  - **smoothTime:** `number`
- **Returns:** `Vector3`

### `cross`

```lua
--- @param lhs Vector3
--- @param rhs Vector3
--- @return Vector3
function Vector3.cross(lhs, rhs)
```

- **Static:** Yes
- #### Parameters:
  - **lhs:** `Vector3`
  - **rhs:** `Vector3`
- **Returns:** `Vector3`

### `reflect`

```lua
--- @param inDirection Vector3
--- @param inNormal Vector3
--- @return Vector3
function Vector3.reflect(inDirection, inNormal)
```

- **Static:** Yes
- #### Parameters:
  - **inDirection:** `Vector3`
  - **inNormal:** `Vector3`
- **Returns:** `Vector3`

### `dot`

```lua
--- @param lhs Vector3
--- @param rhs Vector3
--- @return number
function Vector3.dot(lhs, rhs)
```

- **Static:** Yes
- #### Parameters:
  - **lhs:** `Vector3`
  - **rhs:** `Vector3`
- **Returns:** `number`

### `project`

```lua
--- @param vector Vector3
--- @param onNormal Vector3
--- @return Vector3
function Vector3.project(vector, onNormal)
```

- **Static:** Yes
- #### Parameters:
  - **vector:** `Vector3`
  - **onNormal:** `Vector3`
- **Returns:** `Vector3`

### `projectOnPlane`

```lua
--- @param vector Vector3
--- @param planeNormal Vector3
--- @return Vector3
function Vector3.projectOnPlane(vector, planeNormal)
```

- **Static:** Yes
- #### Parameters:
  - **vector:** `Vector3`
  - **planeNormal:** `Vector3`
- **Returns:** `Vector3`

### `angle`

```lua
--- @param from Vector3
--- @param to Vector3
--- @return number
function Vector3.angle(from, to)
```

- **Static:** Yes
- #### Parameters:
  - **from:** `Vector3`
  - **to:** `Vector3`
- **Returns:** `number`

### `signedAngle`

```lua
--- @param from Vector3
--- @param to Vector3
--- @param axis Vector3
--- @return number
function Vector3.signedAngle(from, to, axis)
```

- **Static:** Yes
- #### Parameters:
  - **from:** `Vector3`
  - **to:** `Vector3`
  - **axis:** `Vector3`
- **Returns:** `number`

### `distance`

```lua
--- @param a Vector3
--- @param b Vector3
--- @return number
function Vector3.distance(a, b)
```

- **Static:** Yes
- #### Parameters:
  - **a:** `Vector3`
  - **b:** `Vector3`
- **Returns:** `number`

### `clampMagnitude`

```lua
--- @param vector Vector3
--- @param maxLength number
--- @return Vector3
function Vector3.clampMagnitude(vector, maxLength)
```

- **Static:** Yes
- #### Parameters:
  - **vector:** `Vector3`
  - **maxLength:** `number`
- **Returns:** `Vector3`

### `min`

```lua
--- @param lhs Vector3
--- @param rhs Vector3
--- @return Vector3
function Vector3.min(lhs, rhs)
```

- **Static:** Yes
- #### Parameters:
  - **lhs:** `Vector3`
  - **rhs:** `Vector3`
- **Returns:** `Vector3`

### `max`

```lua
--- @param lhs Vector3
--- @param rhs Vector3
--- @return Vector3
function Vector3.max(lhs, rhs)
```

- **Static:** Yes
- #### Parameters:
  - **lhs:** `Vector3`
  - **rhs:** `Vector3`
- **Returns:** `Vector3`
