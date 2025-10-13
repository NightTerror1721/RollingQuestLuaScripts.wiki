# Class `SideData`

## Properties

### `hasOwnTemplate`

```lua
---@type boolean
SideData.hasOwnTemplate
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `hasValidItem`

```lua
---@type boolean
SideData.hasValidItem
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `item`

```lua
---@type ItemData
SideData.item
```

- **Type:** `ItemData`
- **Read\-only:** Yes
- **Static:** No

___

### `hasValidDecoration`

```lua
---@type boolean
SideData.hasValidDecoration
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

### `decoration`

```lua
---@type DecorationData
SideData.decoration
```

- **Type:** `DecorationData`
- **Read\-only:** Yes
- **Static:** No

___

### `elem`

```lua
---@type SideData
SideData.elem
```

- **Type:** `SideData`
- **Read\-only:** Yes
- **Static:** No

___

### `template`

```lua
---@type string
SideData.template
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

___

### `scriptRef`

```lua
---@type string
SideData.scriptRef
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

___

### `scriptTag`

```lua
---@type string
SideData.scriptTag
```

- **Type:** `string`
- **Read\-only:** No
- **Static:** No

___

### `scriptVars`

```lua
---@type ScriptVariables
SideData.scriptVars
```

- **Type:** `ScriptVariables`
- **Read\-only:** Yes
- **Static:** No

___

### `properties`

```lua
---@type ElementPropertiesData
SideData.properties
```

- **Type:** `ElementPropertiesData`
- **Read\-only:** Yes
- **Static:** No

## Methods

### `invalidateItem`

```lua
--- @return any
function SideData:invalidateItem()
```

- **Static:** No
- **Returns:** `any`

___

### `invalidateDecoration`

```lua
--- @return any
function SideData:invalidateDecoration()
```

- **Static:** No
- **Returns:** `any`

___

### `invalidate`

```lua
--- @return any
function SideData:invalidate()
```

- **Static:** No
- **Returns:** `any`
