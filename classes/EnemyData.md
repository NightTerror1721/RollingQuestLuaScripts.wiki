# Class `EnemyData`

## Properties

### `interactions`

```lua
---@type EnemyInteraction[]
interactions
```

- **Type:** `EnemyInteraction[]`
- **Read\-only:** Yes
- **Static:** No

### `initialPosition`

```lua
---@type BlockLocation
initialPosition
```

- **Type:** `BlockLocation`
- **Read\-only:** Yes
- **Static:** No

### `elem`

```lua
---@type EnemyData
elem
```

- **Type:** `EnemyData`
- **Read\-only:** Yes
- **Static:** No

### `template`

```lua
---@type string
template
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

### `scriptRef`

```lua
---@type string
scriptRef
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

### `scriptTag`

```lua
---@type string
scriptTag
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

### `scriptVars`

```lua
---@type ScriptVariables
scriptVars
```

- **Type:** `ScriptVariables`
- **Read\-only:** Yes
- **Static:** No

### `properties`

```lua
---@type ElementPropertiesData
properties
```

- **Type:** `ElementPropertiesData`
- **Read\-only:** Yes
- **Static:** No

___

## Methods

### `enableInteraction`

```lua
--- @param interaction EnemyInteraction
--- @return any
function EnemyData:enableInteraction(interaction)
```

- **Static:** No
- #### Parameters:
  - **interaction:** `EnemyInteraction`
- **Returns:** `any`

### `disableInteraction`

```lua
--- @param interaction EnemyInteraction
--- @return any
function EnemyData:disableInteraction(interaction)
```

- **Static:** No
- #### Parameters:
  - **interaction:** `EnemyInteraction`
- **Returns:** `any`

### `setInteractionEnabled`

```lua
--- @param interaction EnemyInteraction
--- @param enabled boolean
--- @return any
function EnemyData:setInteractionEnabled(interaction, enabled)
```

- **Static:** No
- #### Parameters:
  - **interaction:** `EnemyInteraction`
  - **enabled:** `boolean`
- **Returns:** `any`

### `isInteractionEnabled`

```lua
--- @param interaction EnemyInteraction
--- @return boolean
function EnemyData:isInteractionEnabled(interaction)
```

- **Static:** No
- #### Parameters:
  - **interaction:** `EnemyInteraction`
- **Returns:** `boolean`

___
___
