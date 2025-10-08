# Class `MessageData`

## Properties

### `name`

```lua
---@type string
name
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `languages`

```lua
---@type string[]
languages
```

- **Type:** `string[]`
- **Read\-only:** Yes
- **Static:** No

___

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

### `clearTexts`

```lua
--- @return any
function MessageData:clearTexts()
```

- **Static:** No
- **Returns:** `any`

___
___
