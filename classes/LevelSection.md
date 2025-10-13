# Class `LevelSection`

## Properties

### `isMainSection`

```lua
---@type boolean
LevelSection.isMainSection
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `sectionId`

```lua
---@type string
LevelSection.sectionId
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `theme`

```lua
---@type string
LevelSection.theme
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `themeMode`

```lua
---@type ThemeMode
LevelSection.themeMode
```

- **Type:** `ThemeMode`
- **Read\-only:** Yes
- **Static:** No

___

### `visitableBlocksCount`

```lua
---@type integer
LevelSection.visitableBlocksCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

### `keysCount`

```lua
---@type integer
LevelSection.keysCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

### `treasureCount`

```lua
---@type integer
LevelSection.treasureCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

### `hasFruit`

```lua
---@type boolean
LevelSection.hasFruit
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `treasureTotalScore`

```lua
---@type integer
LevelSection.treasureTotalScore
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

## Methods

### `getBlocksIterator`

```lua
--- @return Block[]
function LevelSection:getBlocksIterator()
```

- **Static:** No
- **Returns:** `Block[]`

___

### `getEnemiesIterator`

```lua
--- @return Enemy[]
function LevelSection:getEnemiesIterator()
```

- **Static:** No
- **Returns:** `Enemy[]`

___

### `getBallsIterator`

```lua
--- @return Ball[]
function LevelSection:getBallsIterator()
```

- **Static:** No
- **Returns:** `Ball[]`

___

### `getItemsIterator`

```lua
--- @return Item[]
function LevelSection:getItemsIterator()
```

- **Static:** No
- **Returns:** `Item[]`

___

### `getDecorationsIterator`

```lua
--- @return Decoration[]
function LevelSection:getDecorationsIterator()
```

- **Static:** No
- **Returns:** `Decoration[]`

___

### `getBlocks`

```lua
--- @return table
function LevelSection:getBlocks()
```

- **Static:** No
- **Returns:** `table`

___

### `getEnemies`

```lua
--- @return table
function LevelSection:getEnemies()
```

- **Static:** No
- **Returns:** `table`

___

### `getBalls`

```lua
--- @return table
function LevelSection:getBalls()
```

- **Static:** No
- **Returns:** `table`

___

### `getItems`

```lua
--- @return table
function LevelSection:getItems()
```

- **Static:** No
- **Returns:** `table`

___

### `getDecorations`

```lua
--- @return table
function LevelSection:getDecorations()
```

- **Static:** No
- **Returns:** `table`

___

### `getAvailableProjectileSkins`

```lua
--- @return table
function LevelSection:getAvailableProjectileSkins()
```

- **Static:** No
- **Returns:** `table`

___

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

___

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

___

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

___
```lua
--- @param slot BlockSlot
--- @return Block
function LevelSection:getBlock(slot)
```

- **Static:** No
- #### Parameters:
  - **slot:** `BlockSlot`
- **Returns:** `Block`

___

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

___
```lua
--- @param slot BlockSlot
--- @return boolean
function LevelSection:hasBlock(slot)
```

- **Static:** No
- #### Parameters:
  - **slot:** `BlockSlot`
- **Returns:** `boolean`

___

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

___
```lua
--- @param request ProjectileRequest
--- @return Projectile
function LevelSection:createProjectile(request)
```

- **Static:** No
- #### Parameters:
  - **request:** `ProjectileRequest`
- **Returns:** `Projectile`
