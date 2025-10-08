# Namespace `Campaign`

## Variables

### `isArcadeMode`

```lua
--- static
---@type boolean
isArcadeMode
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** Yes

### `isExplorationMode`

```lua
--- static
---@type boolean
isExplorationMode
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** Yes

### `name`

```lua
--- static
---@type string
name
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** Yes

### `requiredFruitsToBonus`

```lua
--- static
---@type integer
requiredFruitsToBonus
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** Yes

### `levelsUntilSaveGame`

```lua
--- static
---@type integer
levelsUntilSaveGame
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** Yes

### `normalLevelsCount`

```lua
--- static
---@type integer
normalLevelsCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** Yes

### `firstNormalLevel`

```lua
--- static
---@type CampaignLevel
firstNormalLevel
```

- **Type:** `CampaignLevel`
- **Read\-only:** Yes
- **Static:** Yes

### `episodeCount`

```lua
--- static
---@type integer
episodeCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** Yes

### `episodes`

```lua
--- static
---@type CampaignEpisode[]
episodes
```

- **Type:** `CampaignEpisode[]`
- **Read\-only:** Yes
- **Static:** Yes

### `randomBonusMusicCount`

```lua
--- static
---@type integer
randomBonusMusicCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** Yes

### `randomBonusMusic`

```lua
--- static
---@type string[]
randomBonusMusic
```

- **Type:** `string[]`
- **Read\-only:** Yes
- **Static:** Yes

### `randomBonusBallsCount`

```lua
--- static
---@type integer
randomBonusBallsCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** Yes

### `globalData`

```lua
--- static
---@type LocalData
globalData
```

- **Type:** `LocalData`
- **Read\-only:** Yes
- **Static:** Yes

### `isNormalSaveGameEnabled`

```lua
--- static
---@type boolean
isNormalSaveGameEnabled
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** Yes

### `isLoopModeEnabled`

```lua
--- static
---@type boolean
isLoopModeEnabled
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** Yes

### `completionState`

```lua
--- static
---@type CampaignCompletionState
completionState
```

- **Type:** `CampaignCompletionState`
- **Read\-only:** Yes
- **Static:** Yes

___

## Functions

### `getNormalLevelByNumber`

```lua
--- @param number integer
--- @return CampaignLevel
function Campaign.getNormalLevelByNumber(number)
```

- **Static:** No
- #### Parameters:
  - **number:** `integer`
- **Returns:** `CampaignLevel`

### `getEpisode`

```lua
--- @param index integer
--- @return CampaignEpisode
function Campaign.getEpisode(index)
```

- **Static:** No
- #### Parameters:
  - **index:** `integer`
- **Returns:** `CampaignEpisode`

```lua
--- @param name string
--- @return CampaignEpisode
function Campaign.getEpisode(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `CampaignEpisode`

### `hasEpisode`

```lua
--- @param name string
--- @return boolean
function Campaign.hasEpisode(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `boolean`

___
