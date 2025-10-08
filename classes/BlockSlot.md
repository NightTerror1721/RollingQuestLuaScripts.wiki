# Class `BlockSlot`

## Properties

### `x`

```lua
---@type integer
x
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `y`

```lua
---@type integer
y
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `z`

```lua
---@type integer
z
```

- **Type:** `integer`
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

___

## Methods

### `translate`

```lua
--- @param dx integer
--- @param dy integer
--- @param dz integer
--- @return BlockSlot
function BlockSlot:translate(dx, dy, dz)
```

- **Static:** No
- #### Parameters:
  - **dx:** `integer`
  - **dy:** `integer`
  - **dz:** `integer`
- **Returns:** `BlockSlot`

### `translateFromBasis`

```lua
--- @param basis Basis
--- @param dx integer
--- @param dy integer
--- @param dz integer
--- @return BlockSlot
function BlockSlot:translateFromBasis(basis, dx, dy, dz)
```

- **Static:** No
- #### Parameters:
  - **basis:** `Basis`
  - **dx:** `integer`
  - **dy:** `integer`
  - **dz:** `integer`
- **Returns:** `BlockSlot`

___

## Static Properties

### `default`

```lua
--- static
---@type BlockSlot
default
```

- **Type:** `BlockSlot`
- **Read\-only:** Yes
- **Static:** Yes

___

## Static Methods

### `new`

```lua
--- @param x integer
--- @param y integer
--- @param z integer
--- @return BlockSlot
function BlockSlot.new(x, y, z)
```

- **Static:** Yes
- #### Parameters:
  - **x:** `integer`
  - **y:** `integer`
  - **z:** `integer`
- **Returns:** `BlockSlot`
