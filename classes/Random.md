# Class `Random`

## Methods

### `nextInteger`

```lua
--- @return integer
function Random:nextInteger()
```

- **Static:** No
- **Returns:** `integer`

___
```lua
--- @param minInclusive integer
--- @param maxInclusive integer
--- @return integer
function Random:nextInteger(minInclusive, maxInclusive)
```

- **Static:** No
- #### Parameters:
  - **minInclusive:** `integer`
  - **maxInclusive:** `integer`
- **Returns:** `integer`

___
```lua
--- @param maxInclusive integer
--- @return integer
function Random:nextInteger(maxInclusive)
```

- **Static:** No
- #### Parameters:
  - **maxInclusive:** `integer`
- **Returns:** `integer`

___

### `nextNumber`

```lua
--- @return number
function Random:nextNumber()
```

- **Static:** No
- **Returns:** `number`

___
```lua
--- @param minInclusive number
--- @param maxExclusive number
--- @return number
function Random:nextNumber(minInclusive, maxExclusive)
```

- **Static:** No
- #### Parameters:
  - **minInclusive:** `number`
  - **maxExclusive:** `number`
- **Returns:** `number`

___
```lua
--- @param maxExclusive number
--- @return number
function Random:nextNumber(maxExclusive)
```

- **Static:** No
- #### Parameters:
  - **maxExclusive:** `number`
- **Returns:** `number`

___

### `nextGaussian`

```lua
--- @return number
function Random:nextGaussian()
```

- **Static:** No
- **Returns:** `number`

___

### `nextBoolean`

```lua
--- @return boolean
function Random:nextBoolean()
```

- **Static:** No
- **Returns:** `boolean`

___

### `shuffle`

```lua
--- @param table table
--- @return any
function Random:shuffle(table)
```

- **Static:** No
- #### Parameters:
  - **table:** `table`
- **Returns:** `any`

___

### `nextElement`

```lua
--- @param table table
--- @return any
function Random:nextElement(table)
```

- **Static:** No
- #### Parameters:
  - **table:** `table`
- **Returns:** `any`

___

### `nextIndex`

```lua
--- @param table table
--- @return integer
function Random:nextIndex(table)
```

- **Static:** No
- #### Parameters:
  - **table:** `table`
- **Returns:** `integer`

___

### `serializeToTable`

```lua
--- @return table
function Random:serializeToTable()
```

- **Static:** No
- **Returns:** `table`

___

### `serialize`

```lua
--- @return LocalObject
function Random:serialize()
```

- **Static:** No
- **Returns:** `LocalObject`

## Static Methods

### `new`

```lua
--- @return Random
function Random.new()
```

- **Static:** Yes
- **Returns:** `Random`

___
```lua
--- @param seed integer
--- @return Random
function Random.new(seed)
```

- **Static:** Yes
- #### Parameters:
  - **seed:** `integer`
- **Returns:** `Random`

___
```lua
--- @param seed string
--- @return Random
function Random.new(seed)
```

- **Static:** Yes
- #### Parameters:
  - **seed:** `string`
- **Returns:** `Random`

___

### `deserializeFromTable`

```lua
--- @param table table
--- @return Random
function Random.deserializeFromTable(table)
```

- **Static:** Yes
- #### Parameters:
  - **table:** `table`
- **Returns:** `Random`

___

### `deserialize`

```lua
--- @param obj LocalObject
--- @return Random
function Random.deserialize(obj)
```

- **Static:** Yes
- #### Parameters:
  - **obj:** `LocalObject`
- **Returns:** `Random`

___

### `randomSeed`

```lua
--- @return integer
function Random.randomSeed()
```

- **Static:** Yes
- **Returns:** `integer`

___

### `randomStringSeed`

```lua
--- @return string
function Random.randomStringSeed()
```

- **Static:** Yes
- **Returns:** `string`
