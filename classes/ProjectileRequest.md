# Class `ProjectileRequest`

## Properties

### `skin`

```lua
---@type string
skin
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

### `origin`

```lua
---@type Vector3
origin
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

### `tag`

```lua
---@type string
tag
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

### `power`

```lua
---@type integer
power
```

- **Type:** `integer`
- **Read\-only:** No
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

### `autoFire`

```lua
---@type boolean
autoFire
```

- **Type:** `boolean`
- **Read\-only:** No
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

### `explodeOnCollideWithProjectiles`

```lua
---@type boolean
explodeOnCollideWithProjectiles
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `onFire`

```lua
---@type function
onFire
```

- **Type:** `function`
- **Read\-only:** No
- **Static:** No

### `onExplode`

```lua
---@type function
onExplode
```

- **Type:** `function`
- **Read\-only:** No
- **Static:** No

### `onUpdate`

```lua
---@type function
onUpdate
```

- **Type:** `function`
- **Read\-only:** No
- **Static:** No

___
___
___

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

```lua
--- @param skin string
--- @return ProjectileRequest
function ProjectileRequest.new(skin)
```

- **Static:** Yes
- #### Parameters:
  - **skin:** `string`
- **Returns:** `ProjectileRequest`

```lua
--- @return ProjectileRequest
function ProjectileRequest.new()
```

- **Static:** Yes
- **Returns:** `ProjectileRequest`
