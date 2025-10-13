# Class `ProjectileRequest`

## Properties

### `skin`

```lua
---@type string
ProjectileRequest.skin
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

___

### `origin`

```lua
---@type Vector3
ProjectileRequest.origin
```

- **Type:** `Vector3`
- **Read\-only:** No
- **Static:** No

___

### `rotation`

```lua
---@type Quaternion
ProjectileRequest.rotation
```

- **Type:** `Quaternion`
- **Read\-only:** No
- **Static:** No

___

### `tag`

```lua
---@type string
ProjectileRequest.tag
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

___

### `power`

```lua
---@type integer
ProjectileRequest.power
```

- **Type:** `integer`
- **Read\-only:** No
- **Static:** No

___

### `lifetime`

```lua
---@type number
ProjectileRequest.lifetime
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `speed`

```lua
---@type number
ProjectileRequest.speed
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `acceleration`

```lua
---@type number
ProjectileRequest.acceleration
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `homingStrength`

```lua
---@type number
ProjectileRequest.homingStrength
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `maxHomingRange`

```lua
---@type number
ProjectileRequest.maxHomingRange
```

- **Type:** `number`
- **Read\-only:** No
- **Static:** No

___

### `autoFire`

```lua
---@type boolean
ProjectileRequest.autoFire
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `explodeOnCollideWithBlocks`

```lua
---@type boolean
ProjectileRequest.explodeOnCollideWithBlocks
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `explodeOnCollideWithItems`

```lua
---@type boolean
ProjectileRequest.explodeOnCollideWithItems
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `explodeOnCollideWithEnemies`

```lua
---@type boolean
ProjectileRequest.explodeOnCollideWithEnemies
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `explodeOnCollideWithBalls`

```lua
---@type boolean
ProjectileRequest.explodeOnCollideWithBalls
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `explodeOnCollideWithDecorations`

```lua
---@type boolean
ProjectileRequest.explodeOnCollideWithDecorations
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `explodeOnCollideWithProjectiles`

```lua
---@type boolean
ProjectileRequest.explodeOnCollideWithProjectiles
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

___

### `onFire`

```lua
---@type function
ProjectileRequest.onFire
```

- **Type:** `function`
- **Read\-only:** No
- **Static:** No

___

### `onExplode`

```lua
---@type function
ProjectileRequest.onExplode
```

- **Type:** `function`
- **Read\-only:** No
- **Static:** No

___

### `onUpdate`

```lua
---@type function
ProjectileRequest.onUpdate
```

- **Type:** `function`
- **Read\-only:** No
- **Static:** No

## Static Methods

### `new`

```lua
--- @param skin string
--- @param origin Vector3
--- @param rotation Quaternion
--- @return ProjectileRequest
function ProjectileRequest.new(skin, origin, rotation)
```

- **Static:** Yes
- #### Parameters:
  - **skin:** `string`
  - **origin:** `Vector3`
  - **rotation:** `Quaternion`
- **Returns:** `ProjectileRequest`

___
```lua
--- @param skin string
--- @return ProjectileRequest
function ProjectileRequest.new(skin)
```

- **Static:** Yes
- #### Parameters:
  - **skin:** `string`
- **Returns:** `ProjectileRequest`

___
```lua
--- @return ProjectileRequest
function ProjectileRequest.new()
```

- **Static:** Yes
- **Returns:** `ProjectileRequest`
