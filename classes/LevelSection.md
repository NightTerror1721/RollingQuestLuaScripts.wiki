# Class `LevelSection`

## Properties

### `isMainSection`

```lua
---@type boolean
isMainSection
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `sectionId`

```lua
---@type string
sectionId
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `theme`

```lua
---@type string
theme
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `themeMode`

```lua
---@type ThemeMode
themeMode
```

- **Type:** `ThemeMode`
- **Read\-only:** Yes
- **Static:** No

### `visitableBlocksCount`

```lua
---@type integer
visitableBlocksCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `keysCount`

```lua
---@type integer
keysCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `treasureCount`

```lua
---@type integer
treasureCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `hasFruit`

```lua
---@type boolean
hasFruit
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `treasureTotalScore`

```lua
---@type integer
treasureTotalScore
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

## Methods

### `getBlocksIterator`

```lua
--- @return Block[]
function LevelSection:getBlocksIterator()
```

- **Static:** No
- **Returns:** `Block[]`

### `getEnemiesIterator`

```lua
--- @return Enemy[]
function LevelSection:getEnemiesIterator()
```

- **Static:** No
- **Returns:** `Enemy[]`

### `getBallsIterator`

```lua
--- @return Ball[]
function LevelSection:getBallsIterator()
```

- **Static:** No
- **Returns:** `Ball[]`

### `getItemsIterator`

```lua
--- @return Item[]
function LevelSection:getItemsIterator()
```

- **Static:** No
- **Returns:** `Item[]`

### `getDecorationsIterator`

```lua
--- @return Decoration[]
function LevelSection:getDecorationsIterator()
```

- **Static:** No
- **Returns:** `Decoration[]`

### `getBlocks`

```lua
--- @return table
function LevelSection:getBlocks()
```

- **Static:** No
- **Returns:** `table`

### `getEnemies`

```lua
--- @return table
function LevelSection:getEnemies()
```

- **Static:** No
- **Returns:** `table`

### `getBalls`

```lua
--- @return table
function LevelSection:getBalls()
```

- **Static:** No
- **Returns:** `table`

### `getItems`

```lua
--- @return table
function LevelSection:getItems()
```

- **Static:** No
- **Returns:** `table`

### `getDecorations`

```lua
--- @return table
function LevelSection:getDecorations()
```

- **Static:** No
- **Returns:** `table`

### `getAvailableProjectileSkins`

```lua
--- @return table
function LevelSection:getAvailableProjectileSkins()
```

- **Static:** No
- **Returns:** `table`

### `getNextTeleportTarget`

```lua
--- @param origin Side
--- @return Side
function LevelSection:getNextTeleportTarget(origin)
```

- **Static:** No
- #### Parameters:
  - **origin:** `Side`
- **Returns:** `Side`

### `getPortalSide`

```lua
--- @param color LevelColor
--- @return Side
function LevelSection:getPortalSide(color)
```

- **Static:** No
- #### Parameters:
  - **color:** `LevelColor`
- **Returns:** `Side`

### `getBlock`

```lua
--- @param x integer
--- @param y integer
--- @param z integer
--- @return Block
function LevelSection:getBlock(x, y, z)
```

- **Static:** No
- #### Parameters:
  - **x:** `integer`
  - **y:** `integer`
  - **z:** `integer`
- **Returns:** `Block`

```lua
--- @param slot BlockSlot
--- @return Block
function LevelSection:getBlock(slot)
```

- **Static:** No
- #### Parameters:
  - **slot:** `BlockSlot`
- **Returns:** `Block`

### `hasBlock`

```lua
--- @param x integer
--- @param y integer
--- @param z integer
--- @return boolean
function LevelSection:hasBlock(x, y, z)
```

- **Static:** No
- #### Parameters:
  - **x:** `integer`
  - **y:** `integer`
  - **z:** `integer`
- **Returns:** `boolean`

```lua
--- @param slot BlockSlot
--- @return boolean
function LevelSection:hasBlock(slot)
```

- **Static:** No
- #### Parameters:
  - **slot:** `BlockSlot`
- **Returns:** `boolean`

### `createProjectile`

```lua
--- @param projectileProperties { skin: string, origin: Vector3, rotation: Quaternion, tag: string?, power: number?, lifetime: number?, speed: number?, acceleration: number?, angularSpeed: number?, angularAcceleration: number?, angularLocalAxisRotation: Vector3, homingStrength: number?, maxHomingRange: number?, autoFire: boolean?, explodeOnCollideWithBlocks: boolean?, explodeOnCollideWithItems: boolean?, explodeOnCollideWithEnemies: boolean?, explodeOnCollideWithBalls: boolean?, explodeOnCollideWithDecorations: boolean?, explodeOnCollideWithProjectiles: boolean?, onFire: function?, onExplode: function?, onUpdate: function? }
--- @return Projectile
function LevelSection:createProjectile(projectileProperties)
```

- **Static:** No
- #### Parameters:
  - **projectileProperties:** `{ skin: string, origin: Vector3, rotation: Quaternion, tag: string?, power: number?, lifetime: number?, speed: number?, acceleration: number?, angularSpeed: number?, angularAcceleration: number?, angularLocalAxisRotation: Vector3, homingStrength: number?, maxHomingRange: number?, autoFire: boolean?, explodeOnCollideWithBlocks: boolean?, explodeOnCollideWithItems: boolean?, explodeOnCollideWithEnemies: boolean?, explodeOnCollideWithBalls: boolean?, explodeOnCollideWithDecorations: boolean?, explodeOnCollideWithProjectiles: boolean?, onFire: function?, onExplode: function?, onUpdate: function? }`
- **Returns:** `Projectile`

```lua
--- @param request ProjectileRequest
--- @return Projectile
function LevelSection:createProjectile(request)
```

- **Static:** No
- #### Parameters:
  - **request:** `ProjectileRequest`
- **Returns:** `Projectile`

___
___
