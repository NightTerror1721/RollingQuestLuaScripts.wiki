# Class `LocalData`

## Methods

### `delete`

```lua
--- @param key string
--- @return any
function LocalData:delete(key)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
- **Returns:** `any`

___

### `setBool`

```lua
--- @param key string
--- @param value boolean
--- @return any
function LocalData:setBool(key, value)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **value:** `boolean`
- **Returns:** `any`

___

### `setInteger`

```lua
--- @param key string
--- @param value integer
--- @return any
function LocalData:setInteger(key, value)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **value:** `integer`
- **Returns:** `any`

___

### `setNumber`

```lua
--- @param key string
--- @param value number
--- @return any
function LocalData:setNumber(key, value)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **value:** `number`
- **Returns:** `any`

___

### `setString`

```lua
--- @param key string
--- @param value string
--- @return any
function LocalData:setString(key, value)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **value:** `string`
- **Returns:** `any`

___

### `setTable`

```lua
--- @param key string
--- @param table table
--- @return any
function LocalData:setTable(key, table)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **table:** `table`
- **Returns:** `any`

___

### `exists`

```lua
--- @param key string
--- @return boolean
function LocalData:exists(key)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
- **Returns:** `boolean`

___

### `existsAsType`

```lua
--- @param key string
--- @param sType string
--- @return boolean
function LocalData:existsAsType(key, sType)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **sType:** `string`
- **Returns:** `boolean`

___

### `getBool`

```lua
--- @param key string
--- @param defaultValue boolean
--- @return boolean
function LocalData:getBool(key, defaultValue)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **defaultValue:** `boolean`
- **Returns:** `boolean`

___

### `getInteger`

```lua
--- @param key string
--- @param defaultValue integer
--- @return integer
function LocalData:getInteger(key, defaultValue)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **defaultValue:** `integer`
- **Returns:** `integer`

___

### `getNumber`

```lua
--- @param key string
--- @param defaultValue number
--- @return number
function LocalData:getNumber(key, defaultValue)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **defaultValue:** `number`
- **Returns:** `number`

___

### `getString`

```lua
--- @param key string
--- @param defaultValue string
--- @return string
function LocalData:getString(key, defaultValue)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **defaultValue:** `string`
- **Returns:** `string`

___

### `getTable`

```lua
--- @param key string
--- @param defaultValue table
--- @return table
function LocalData:getTable(key, defaultValue)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **defaultValue:** `table`
- **Returns:** `table`

___
```lua
--- @param key string
--- @return table
function LocalData:getTable(key)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
- **Returns:** `table`
