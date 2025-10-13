# Class `BlockSlot`

## Properties

### `x`

```lua
---@type integer
BlockSlot.x
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

### `y`

```lua
---@type integer
BlockSlot.y
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

### `z`

```lua
---@type integer
BlockSlot.z
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

___

### `position`

```lua
---@type Vector3
BlockSlot.position
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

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

___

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

## Static Properties

### `default`

```lua
--- static
---@type BlockSlot
BlockSlot.default
```

- **Type:** `BlockSlot`
- **Read\-only:** Yes
- **Static:** Yes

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
