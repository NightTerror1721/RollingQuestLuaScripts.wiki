# Namespace `Dialog`

## Functions

### `createCloseable`

```lua
--- @param message string
--- @param backgroundColor Color
--- @return any
function Dialog.createCloseable(message, backgroundColor)
```

- **Static:** No
- #### Parameters:
  - **message:** `string`
  - **backgroundColor:** `Color`
- **Returns:** `any`

___
```lua
--- @param message string
--- @return any
function Dialog.createCloseable(message)
```

- **Static:** No
- #### Parameters:
  - **message:** `string`
- **Returns:** `any`

___

### `openCloseable`

```lua
--- @param messageId string
--- @param backgroundColor Color
--- @return any
function Dialog.openCloseable(messageId, backgroundColor)
```

- **Static:** No
- #### Parameters:
  - **messageId:** `string`
  - **backgroundColor:** `Color`
- **Returns:** `any`

___
```lua
--- @param messageId string
--- @return any
function Dialog.openCloseable(messageId)
```

- **Static:** No
- #### Parameters:
  - **messageId:** `string`
- **Returns:** `any`

___

### `createTemporary`

```lua
--- @param message string
--- @param duration number
--- @param backgroundColor Color
--- @return any
function Dialog.createTemporary(message, duration, backgroundColor)
```

- **Static:** No
- #### Parameters:
  - **message:** `string`
  - **duration:** `number`
  - **backgroundColor:** `Color`
- **Returns:** `any`

___
```lua
--- @param message string
--- @param duration number
--- @return any
function Dialog.createTemporary(message, duration)
```

- **Static:** No
- #### Parameters:
  - **message:** `string`
  - **duration:** `number`
- **Returns:** `any`

___

### `openTemporary`

```lua
--- @param messageId string
--- @param duration number
--- @param backgroundColor Color
--- @return any
function Dialog.openTemporary(messageId, duration, backgroundColor)
```

- **Static:** No
- #### Parameters:
  - **messageId:** `string`
  - **duration:** `number`
  - **backgroundColor:** `Color`
- **Returns:** `any`

___
```lua
--- @param messageId string
--- @param duration number
--- @return any
function Dialog.openTemporary(messageId, duration)
```

- **Static:** No
- #### Parameters:
  - **messageId:** `string`
  - **duration:** `number`
- **Returns:** `any`

___

### `createManual`

```lua
--- @param dialogId string
--- @param message string
--- @param backgroundColor Color
--- @return any
function Dialog.createManual(dialogId, message, backgroundColor)
```

- **Static:** No
- #### Parameters:
  - **dialogId:** `string`
  - **message:** `string`
  - **backgroundColor:** `Color`
- **Returns:** `any`

___
```lua
--- @param dialogId string
--- @param message string
--- @return any
function Dialog.createManual(dialogId, message)
```

- **Static:** No
- #### Parameters:
  - **dialogId:** `string`
  - **message:** `string`
- **Returns:** `any`

___

### `openManual`

```lua
--- @param dialogId string
--- @param messageId string
--- @param backgroundColor Color
--- @return any
function Dialog.openManual(dialogId, messageId, backgroundColor)
```

- **Static:** No
- #### Parameters:
  - **dialogId:** `string`
  - **messageId:** `string`
  - **backgroundColor:** `Color`
- **Returns:** `any`

___
```lua
--- @param dialogId string
--- @param messageId string
--- @return any
function Dialog.openManual(dialogId, messageId)
```

- **Static:** No
- #### Parameters:
  - **dialogId:** `string`
  - **messageId:** `string`
- **Returns:** `any`

___

### `existsManual`

```lua
--- @param dialogId string
--- @return boolean
function Dialog.existsManual(dialogId)
```

- **Static:** No
- #### Parameters:
  - **dialogId:** `string`
- **Returns:** `boolean`

___

### `destroyManual`

```lua
--- @param dialogId string
--- @return any
function Dialog.destroyManual(dialogId)
```

- **Static:** No
- #### Parameters:
  - **dialogId:** `string`
- **Returns:** `any`
