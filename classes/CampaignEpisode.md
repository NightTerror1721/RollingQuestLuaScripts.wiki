# Class `CampaignEpisode`

## Properties

### `campaign`

```lua
---@type Campaign
campaign
```

- **Type:** `Campaign`
- **Read\-only:** Yes
- **Static:** No

### `name`

```lua
---@type string
name
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `index`

```lua
---@type integer
index
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `requiredFruitsToBonus`

```lua
---@type integer
requiredFruitsToBonus
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `overrideMusic`

```lua
---@type string
overrideMusic
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `overrideTheme`

```lua
---@type string
overrideTheme
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `overrideThemeMode`

```lua
---@type ThemeMode?
overrideThemeMode
```

- **Type:** `ThemeMode?`
- **Read\-only:** Yes
- **Static:** No

### `selectableBallsCount`

```lua
---@type integer
selectableBallsCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `unlockedNormalLevels`

```lua
---@type integer
unlockedNormalLevels
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `normalLevelsCount`

```lua
---@type integer
normalLevelsCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `bonusLevelsCount`

```lua
---@type integer
bonusLevelsCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `secretLevelsCount`

```lua
---@type integer
secretLevelsCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `normalLevels`

```lua
---@type CampaignLevel[]
normalLevels
```

- **Type:** `CampaignLevel[]`
- **Read\-only:** Yes
- **Static:** No

### `bonusLevels`

```lua
---@type CampaignLevel[]
bonusLevels
```

- **Type:** `CampaignLevel[]`
- **Read\-only:** Yes
- **Static:** No

### `secretLevels`

```lua
---@type CampaignLevel[]
secretLevels
```

- **Type:** `CampaignLevel[]`
- **Read\-only:** Yes
- **Static:** No

### `isUnlocked`

```lua
---@type boolean
isUnlocked
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `isLocked`

```lua
---@type boolean
isLocked
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

## Methods

### `getNormalLevel`

```lua
--- @param index integer
--- @return CampaignLevel
function CampaignEpisode:getNormalLevel(index)
```

- **Static:** No
- #### Parameters:
  - **index:** `integer`
- **Returns:** `CampaignLevel`

### `getBonusLevel`

```lua
--- @param index integer
--- @return CampaignLevel
function CampaignEpisode:getBonusLevel(index)
```

- **Static:** No
- #### Parameters:
  - **index:** `integer`
- **Returns:** `CampaignLevel`

### `getSecretLevel`

```lua
--- @param name string
--- @return CampaignLevel
function CampaignEpisode:getSecretLevel(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `CampaignLevel`

### `hasSecretLevel`

```lua
--- @param name string
--- @return boolean
function CampaignEpisode:hasSecretLevel(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `boolean`

### `getBonusLevelByNormalLevelIndex`

```lua
--- @param normalLevelIndex integer
--- @return CampaignLevel
function CampaignEpisode:getBonusLevelByNormalLevelIndex(normalLevelIndex)
```

- **Static:** No
- #### Parameters:
  - **normalLevelIndex:** `integer`
- **Returns:** `CampaignLevel`

___
___
