# Class `LevelSectionData`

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
- **Read\-only:** No
- **Static:** No

### `music`

```lua
---@type string
music
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

### `darkMode`

```lua
---@type boolean
darkMode
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `skyboxGridEnabled`

```lua
---@type boolean
skyboxGridEnabled
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `themeMode`

```lua
---@type ThemeMode
themeMode
```

- **Type:** `ThemeMode`
- **Read\-only:** No
- **Static:** No

### `blocksCount`

```lua
---@type integer
blocksCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `enemiesCount`

```lua
---@type integer
enemiesCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `ballsCount`

```lua
---@type integer
ballsCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

## Methods

### `createNewBlock`

```lua
--- @param slot BlockSlot
--- @param template string
--- @return BlockData
function LevelSectionData:createNewBlock(slot, template)
```

- **Static:** No
- #### Parameters:
  - **slot:** `BlockSlot`
  - **template:** `string`
- **Returns:** `BlockData`

```lua
--- @param x integer
--- @param y integer
--- @param z integer
--- @param template string
--- @return BlockData
function LevelSectionData:createNewBlock(x, y, z, template)
```

- **Static:** No
- #### Parameters:
  - **x:** `integer`
  - **y:** `integer`
  - **z:** `integer`
  - **template:** `string`
- **Returns:** `BlockData`

### `hasBlock`

```lua
--- @param slot BlockSlot
--- @return boolean
function LevelSectionData:hasBlock(slot)
```

- **Static:** No
- #### Parameters:
  - **slot:** `BlockSlot`
- **Returns:** `boolean`

```lua
--- @param x integer
--- @param y integer
--- @param z integer
--- @return boolean
function LevelSectionData:hasBlock(x, y, z)
```

- **Static:** No
- #### Parameters:
  - **x:** `integer`
  - **y:** `integer`
  - **z:** `integer`
- **Returns:** `boolean`

### `getBlock`

```lua
--- @param slot BlockSlot
--- @return BlockData
function LevelSectionData:getBlock(slot)
```

- **Static:** No
- #### Parameters:
  - **slot:** `BlockSlot`
- **Returns:** `BlockData`

```lua
--- @param x integer
--- @param y integer
--- @param z integer
--- @return BlockData
function LevelSectionData:getBlock(x, y, z)
```

- **Static:** No
- #### Parameters:
  - **x:** `integer`
  - **y:** `integer`
  - **z:** `integer`
- **Returns:** `BlockData`

### `getAllBlocksIterator`

```lua
--- @return BlockData[]
function LevelSectionData:getAllBlocksIterator()
```

- **Static:** No
- **Returns:** `BlockData[]`

### `getAllBlocks`

```lua
--- @return BlockData[]
function LevelSectionData:getAllBlocks()
```

- **Static:** No
- **Returns:** `BlockData[]`

### `removeBlock`

```lua
--- @param slot BlockSlot
--- @return boolean
function LevelSectionData:removeBlock(slot)
```

- **Static:** No
- #### Parameters:
  - **slot:** `BlockSlot`
- **Returns:** `boolean`

```lua
--- @param x integer
--- @param y integer
--- @param z integer
--- @return boolean
function LevelSectionData:removeBlock(x, y, z)
```

- **Static:** No
- #### Parameters:
  - **x:** `integer`
  - **y:** `integer`
  - **z:** `integer`
- **Returns:** `boolean`

### `createNewEnemy`

```lua
--- @param template string
--- @return EnemyData
function LevelSectionData:createNewEnemy(template)
```

- **Static:** No
- #### Parameters:
  - **template:** `string`
- **Returns:** `EnemyData`

### `getEnemy`

```lua
--- @param index integer
--- @return EnemyData
function LevelSectionData:getEnemy(index)
```

- **Static:** No
- #### Parameters:
  - **index:** `integer`
- **Returns:** `EnemyData`

### `getAllEnemiesIterator`

```lua
--- @return EnemyData[]
function LevelSectionData:getAllEnemiesIterator()
```

- **Static:** No
- **Returns:** `EnemyData[]`

### `getAllEnemies`

```lua
--- @return EnemyData[]
function LevelSectionData:getAllEnemies()
```

- **Static:** No
- **Returns:** `EnemyData[]`

### `removeEnemy`

```lua
--- @param enemy EnemyData
--- @return boolean
function LevelSectionData:removeEnemy(enemy)
```

- **Static:** No
- #### Parameters:
  - **enemy:** `EnemyData`
- **Returns:** `boolean`

```lua
--- @param index integer
--- @return boolean
function LevelSectionData:removeEnemy(index)
```

- **Static:** No
- #### Parameters:
  - **index:** `integer`
- **Returns:** `boolean`

### `createNewBall`

```lua
--- @param template string
--- @param order integer
--- @return BallData
function LevelSectionData:createNewBall(template, order)
```

- **Static:** No
- #### Parameters:
  - **template:** `string`
  - **order:** `integer`
- **Returns:** `BallData`

### `getBall`

```lua
--- @param index integer
--- @return BallData
function LevelSectionData:getBall(index)
```

- **Static:** No
- #### Parameters:
  - **index:** `integer`
- **Returns:** `BallData`

### `getAllBallsIterator`

```lua
--- @return BallData[]
function LevelSectionData:getAllBallsIterator()
```

- **Static:** No
- **Returns:** `BallData[]`

### `getAllBalls`

```lua
--- @return BallData[]
function LevelSectionData:getAllBalls()
```

- **Static:** No
- **Returns:** `BallData[]`

### `removeBall`

```lua
--- @param ball BallData
--- @return boolean
function LevelSectionData:removeBall(ball)
```

- **Static:** No
- #### Parameters:
  - **ball:** `BallData`
- **Returns:** `boolean`

```lua
--- @param index integer
--- @return boolean
function LevelSectionData:removeBall(index)
```

- **Static:** No
- #### Parameters:
  - **index:** `integer`
- **Returns:** `boolean`

___
___
