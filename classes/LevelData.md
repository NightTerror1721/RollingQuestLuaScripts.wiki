# Class `LevelData`

## Properties

### `mainSection`

```lua
---@type LevelSectionData
mainSection
```

- **Type:** `LevelSectionData`
- **Read\-only:** Yes
- **Static:** No

### `initialTime`

```lua
---@type integer
initialTime
```

- **Type:** `integer`
- **Read\-only:** No
- **Static:** No

### `maxTime`

```lua
---@type integer
maxTime
```

- **Type:** `integer`
- **Read\-only:** No
- **Static:** No

### `lives`

```lua
---@type integer
lives
```

- **Type:** `integer`
- **Read\-only:** No
- **Static:** No

### `hourglass`

```lua
---@type boolean
hourglass
```

- **Type:** `boolean`
- **Read\-only:** No
- **Static:** No

### `infiniteLives`

```lua
---@type boolean
infiniteLives
```

- **Type:** `boolean`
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

### `messagesCount`

```lua
---@type integer
messagesCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `scriptsCount`

```lua
---@type integer
scriptsCount
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

## Methods

### `createNewSection`

```lua
--- @param sectionId string
--- @return LevelSectionData
function LevelData:createNewSection(sectionId)
```

- **Static:** No
- #### Parameters:
  - **sectionId:** `string`
- **Returns:** `LevelSectionData`

### `hasSection`

```lua
--- @param sectionId string
--- @return boolean
function LevelData:hasSection(sectionId)
```

- **Static:** No
- #### Parameters:
  - **sectionId:** `string`
- **Returns:** `boolean`

### `getSection`

```lua
--- @param sectionId string
--- @return LevelSectionData
function LevelData:getSection(sectionId)
```

- **Static:** No
- #### Parameters:
  - **sectionId:** `string`
- **Returns:** `LevelSectionData`

### `getAllNormalSectionsIterator`

```lua
--- @return LevelSectionData[]
function LevelData:getAllNormalSectionsIterator()
```

- **Static:** No
- **Returns:** `LevelSectionData[]`

### `getMainAndAllNormalSectionsIterator`

```lua
--- @return LevelSectionData[]
function LevelData:getMainAndAllNormalSectionsIterator()
```

- **Static:** No
- **Returns:** `LevelSectionData[]`

### `getAllNormalSections`

```lua
--- @return LevelSectionData[]
function LevelData:getAllNormalSections()
```

- **Static:** No
- **Returns:** `LevelSectionData[]`

### `getMainAndAllNormalSections`

```lua
--- @return LevelSectionData[]
function LevelData:getMainAndAllNormalSections()
```

- **Static:** No
- **Returns:** `LevelSectionData[]`

### `createNewMessage`

```lua
--- @param message string
--- @return MessageData
function LevelData:createNewMessage(message)
```

- **Static:** No
- #### Parameters:
  - **message:** `string`
- **Returns:** `MessageData`

### `hasMessage`

```lua
--- @param name string
--- @return boolean
function LevelData:hasMessage(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `boolean`

### `getMessage`

```lua
--- @param name string
--- @return MessageData
function LevelData:getMessage(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `MessageData`

### `getAllMessagesIterator`

```lua
--- @return MessageData[]
function LevelData:getAllMessagesIterator()
```

- **Static:** No
- **Returns:** `MessageData[]`

### `getAllMessages`

```lua
--- @return MessageData[]
function LevelData:getAllMessages()
```

- **Static:** No
- **Returns:** `MessageData[]`

### `removeMessage`

```lua
--- @param name string
--- @return boolean
function LevelData:removeMessage(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `boolean`

### `createNewScript`

```lua
--- @param name string
--- @return ScriptData
function LevelData:createNewScript(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `ScriptData`

### `hasScript`

```lua
--- @param name string
--- @return boolean
function LevelData:hasScript(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `boolean`

### `getScript`

```lua
--- @param name string
--- @return ScriptData
function LevelData:getScript(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `ScriptData`

### `getAllScriptsIterator`

```lua
--- @return ScriptData[]
function LevelData:getAllScriptsIterator()
```

- **Static:** No
- **Returns:** `ScriptData[]`

### `getAllScripts`

```lua
--- @return ScriptData[]
function LevelData:getAllScripts()
```

- **Static:** No
- **Returns:** `ScriptData[]`

### `removeScript`

```lua
--- @param name string
--- @return boolean
function LevelData:removeScript(name)
```

- **Static:** No
- #### Parameters:
  - **name:** `string`
- **Returns:** `boolean`

___
___
