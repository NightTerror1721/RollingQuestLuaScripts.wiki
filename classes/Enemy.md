# Class `Enemy`

## Properties

### `name`

```lua
---@type string
name
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `tag`

```lua
---@type string
tag
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `position`

```lua
---@type Vector3
position
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `rotation`

```lua
---@type Quaternion
rotation
```

- **Type:** `Quaternion`
- **Read\-only:** Yes
- **Static:** No

### `basis`

```lua
---@type Basis
basis
```

- **Type:** `Basis`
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

### `currentGroundSide`

```lua
---@type Side
currentGroundSide
```

- **Type:** `Side`
- **Read\-only:** Yes
- **Static:** No

### `properties`

```lua
---@type any[]
properties
```

- **Type:** `any[]`
- **Read\-only:** Yes
- **Static:** No

### `localData`

```lua
---@type RawLocalData
localData
```

- **Type:** `RawLocalData`
- **Read\-only:** Yes
- **Static:** No

___

## Methods

### `enable`

```lua
--- @return any
function Enemy:enable()
```

- **Static:** No
- **Returns:** `any`

### `disable`

```lua
--- @return any
function Enemy:disable()
```

- **Static:** No
- **Returns:** `any`

### `kill`

```lua
--- @return any
function Enemy:kill()
```

- **Static:** No
- **Returns:** `any`

### `enableInteraction`

```lua
--- @param interaction EnemyInteraction
--- @return any
function Enemy:enableInteraction(interaction)
```

- **Static:** No
- #### Parameters:
  - **interaction:** `EnemyInteraction`
- **Returns:** `any`

### `disableInteraction`

```lua
--- @param interaction EnemyInteraction
--- @return any
function Enemy:disableInteraction(interaction)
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
function Enemy:setInteractionEnabled(interaction, enabled)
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
function Enemy:isInteractionEnabled(interaction)
```

- **Static:** No
- #### Parameters:
  - **interaction:** `EnemyInteraction`
- **Returns:** `boolean`

___
___
