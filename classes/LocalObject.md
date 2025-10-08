# Class `LocalObject`

## Properties

### `count`

```lua
---@type integer
count
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `[][string]: nil|number|string|boolean|LocalArray|LocalObject`

```lua
---@param index string
---@return nil|number|string|boolean|LocalArray|LocalObject
function __index(index)

---@param index string
---@param value nil|number|string|boolean|LocalArray|LocalObject
function __newindex(index, value)
```

- **Type:** `nil|number|string|boolean|LocalArray|LocalObject`
- **Read\-only:** No

___

## Methods

### `add`

```lua
--- @param key string
--- @param value nil|number|string|boolean|LocalArray|LocalObject
--- @return any
function LocalObject:add(key, value)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
  - **value:** `nil|number|string|boolean|LocalArray|LocalObject`
- **Returns:** `any`

### `get`

```lua
--- @param key string
--- @return nil|number|string|boolean|LocalArray|LocalObject
function LocalObject:get(key)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
- **Returns:** `nil|number|string|boolean|LocalArray|LocalObject`

### `hasKey`

```lua
--- @param key string
--- @return boolean
function LocalObject:hasKey(key)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
- **Returns:** `boolean`

### `remove`

```lua
--- @param key string
--- @return boolean
function LocalObject:remove(key)
```

- **Static:** No
- #### Parameters:
  - **key:** `string`
- **Returns:** `boolean`

### `clear`

```lua
--- @return any
function LocalObject:clear()
```

- **Static:** No
- **Returns:** `any`

### `clone`

```lua
--- @return nil|number|string|boolean|LocalArray|LocalObject
function LocalObject:clone()
```

- **Static:** No
- **Returns:** `nil|number|string|boolean|LocalArray|LocalObject`

___
___

## Static Methods

### `new`

```lua
--- @return LocalObject
function LocalObject.new()
```

- **Static:** Yes
- **Returns:** `LocalObject`

### `newFrom`

```lua
--- @param obj LocalObject
--- @return LocalObject
function LocalObject.newFrom(obj)
```

- **Static:** Yes
- #### Parameters:
  - **obj:** `LocalObject`
- **Returns:** `LocalObject`

```lua
--- @param table table
--- @return LocalObject
function LocalObject.newFrom(table)
```

- **Static:** Yes
- #### Parameters:
  - **table:** `table`
- **Returns:** `LocalObject`
