# Class `MessageData`

## Properties

### `name`

```lua
---@type string
MessageData.name
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `languages`

```lua
---@type string[]
MessageData.languages
```

- **Type:** `string[]`
- **Read\-only:** Yes
- **Static:** No

## Methods

### `setText`

```lua
--- @param language string
--- @param text string
--- @return any
function MessageData:setText(language, text)
```

- **Static:** No
- #### Parameters:
  - **language:** `string`
  - **text:** `string`
- **Returns:** `any`

___

### `getText`

```lua
--- @param language string
--- @return string
function MessageData:getText(language)
```

- **Static:** No
- #### Parameters:
  - **language:** `string`
- **Returns:** `string`

___

### `removeText`

```lua
--- @param language string
--- @return any
function MessageData:removeText(language)
```

- **Static:** No
- #### Parameters:
  - **language:** `string`
- **Returns:** `any`

___

### `clearTexts`

```lua
--- @return any
function MessageData:clearTexts()
```

- **Static:** No
- **Returns:** `any`
