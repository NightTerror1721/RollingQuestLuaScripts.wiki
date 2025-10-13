# Class `Projectile`

## Properties

### `skin`

```lua
---@type string
Projectile.skin
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `isActive`

```lua
---@type boolean
Projectile.isActive
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `section`

```lua
---@type string
Projectile.section
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `lifetime`

```lua
---@type number
Projectile.lifetime
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `speed`

```lua
---@type number
Projectile.speed
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `acceleration`

```lua
---@type number
Projectile.acceleration
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `angularSpeed`

```lua
---@type number
Projectile.angularSpeed
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `angularAcceleration`

```lua
---@type number
Projectile.angularAcceleration
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `angularLocalAxisRotation`

```lua
---@type Vector3
Projectile.angularLocalAxisRotation
```

- **Type:** `Vector3`
- **Read\-only:** No
- **Static:** No

___

### `homingStrength`

```lua
---@type number
Projectile.homingStrength
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `maxHomingRange`

```lua
---@type number
Projectile.maxHomingRange
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `isHoming`

```lua
---@type boolean
Projectile.isHoming
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `position`

```lua
---@type Vector3
Projectile.position
```

- **Type:** `Vector3`
- **Read\-only:** No
- **Static:** No

___

### `rotation`

```lua
---@type Quaternion
Projectile.rotation
```

- **Type:** `Quaternion`
- **Read\-only:** No
- **Static:** No

___

### `forward`

```lua
---@type Vector3
Projectile.forward
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

### `velocity`

```lua
---@type Vector3
Projectile.velocity
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

### `angularVelocity`

```lua
---@type number
Projectile.angularVelocity
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

___

### `explodeOnCollideWithBlocks`

```lua
---@type boolean
Projectile.explodeOnCollideWithBlocks
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `explodeOnCollideWithItems`

```lua
---@type boolean
Projectile.explodeOnCollideWithItems
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `explodeOnCollideWithEnemies`

```lua
---@type boolean
Projectile.explodeOnCollideWithEnemies
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `explodeOnCollideWithBalls`

```lua
---@type boolean
Projectile.explodeOnCollideWithBalls
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `explodeOnCollideWithDecorations`

```lua
---@type boolean
Projectile.explodeOnCollideWithDecorations
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

## Methods

### `fire`

```lua
--- @return any
function Projectile:fire()
```

- **Static:** No
- **Returns:** `any`

___
```lua
--- @param initialSpeed number
--- @return any
function Projectile:fire(initialSpeed)
```

- **Static:** No
- #### Parameters:
  - **initialSpeed:** `number`
- **Returns:** `any`

___
```lua
--- @param position Vector3
--- @return any
function Projectile:fire(position)
```

- **Static:** No
- #### Parameters:
  - **position:** `Vector3`
- **Returns:** `any`

___
```lua
--- @param rotation Quaternion
--- @return any
function Projectile:fire(rotation)
```

- **Static:** No
- #### Parameters:
  - **rotation:** `Quaternion`
- **Returns:** `any`

___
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

___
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

___

### `explode`

```lua
--- @return any
function Projectile:explode()
```

- **Static:** No
- **Returns:** `any`

___
```lua
--- @param rotation Quaternion
--- @return any
function Projectile:explode(rotation)
```

- **Static:** No
- #### Parameters:
  - **rotation:** `Quaternion`
- **Returns:** `any`

___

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

___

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

___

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
