# Class `Projectile`

## Properties

### `skin`

```lua
---@type string
skin
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `isActive`

```lua
---@type boolean
isActive
```

- **Type:** `boolean`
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

### `lifetime`

```lua
---@type number
lifetime
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

### `speed`

```lua
---@type number
speed
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

### `acceleration`

```lua
---@type number
acceleration
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

### `angularSpeed`

```lua
---@type number
angularSpeed
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

### `angularAcceleration`

```lua
---@type number
angularAcceleration
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

### `angularLocalAxisRotation`

```lua
---@type Vector3
angularLocalAxisRotation
```

- **Type:** `Vector3`
- **Read\-only:** No
- **Static:** No

### `homingStrength`

```lua
---@type number
homingStrength
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

### `maxHomingRange`

```lua
---@type number
maxHomingRange
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

### `isHoming`

```lua
---@type boolean
isHoming
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `position`

```lua
---@type Vector3
position
```

- **Type:** `Vector3`
- **Read\-only:** No
- **Static:** No

### `rotation`

```lua
---@type Quaternion
rotation
```

- **Type:** `Quaternion`
- **Read\-only:** No
- **Static:** No

### `forward`

```lua
---@type Vector3
forward
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `velocity`

```lua
---@type Vector3
velocity
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `angularVelocity`

```lua
---@type number
angularVelocity
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `explodeOnCollideWithBlocks`

```lua
---@type boolean
explodeOnCollideWithBlocks
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `explodeOnCollideWithItems`

```lua
---@type boolean
explodeOnCollideWithItems
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `explodeOnCollideWithEnemies`

```lua
---@type boolean
explodeOnCollideWithEnemies
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `explodeOnCollideWithBalls`

```lua
---@type boolean
explodeOnCollideWithBalls
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `explodeOnCollideWithDecorations`

```lua
---@type boolean
explodeOnCollideWithDecorations
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

## Methods

### `fire`

```lua
--- @return any
function Projectile:fire()
```

- **Static:** No
- **Returns:** `any`

```lua
--- @param initialSpeed number
--- @return any
function Projectile:fire(initialSpeed)
```

- **Static:** No
- #### Parameters:
  - **initialSpeed:** `number`
- **Returns:** `any`

```lua
--- @param position Vector3
--- @return any
function Projectile:fire(position)
```

- **Static:** No
- #### Parameters:
  - **position:** `Vector3`
- **Returns:** `any`

```lua
--- @param rotation Quaternion
--- @return any
function Projectile:fire(rotation)
```

- **Static:** No
- #### Parameters:
  - **rotation:** `Quaternion`
- **Returns:** `any`

```lua
--- @param position Vector3
--- @param rotation Quaternion
--- @return any
function Projectile:fire(position, rotation)
```

- **Static:** No
- #### Parameters:
  - **position:** `Vector3`
  - **rotation:** `Quaternion`
- **Returns:** `any`

```lua
--- @param position Vector3
--- @param rotation Quaternion
--- @param initialSpeed number
--- @return any
function Projectile:fire(position, rotation, initialSpeed)
```

- **Static:** No
- #### Parameters:
  - **position:** `Vector3`
  - **rotation:** `Quaternion`
  - **initialSpeed:** `number`
- **Returns:** `any`

### `explode`

```lua
--- @return any
function Projectile:explode()
```

- **Static:** No
- **Returns:** `any`

```lua
--- @param rotation Quaternion
--- @return any
function Projectile:explode(rotation)
```

- **Static:** No
- #### Parameters:
  - **rotation:** `Quaternion`
- **Returns:** `any`

### `setOnFireEvent`

```lua
--- @param event function
--- @return any
function Projectile:setOnFireEvent(event)
```

- **Static:** No
- #### Parameters:
  - **event:** `function`
- **Returns:** `any`

### `setOnExplodeEvent`

```lua
--- @param event function
--- @return any
function Projectile:setOnExplodeEvent(event)
```

- **Static:** No
- #### Parameters:
  - **event:** `function`
- **Returns:** `any`

### `setOnUpdateEvent`

```lua
--- @param event function
--- @return any
function Projectile:setOnUpdateEvent(event)
```

- **Static:** No
- #### Parameters:
  - **event:** `function`
- **Returns:** `any`

___
___
