# Class `Basis`

## Properties

### `face`

```lua
---@type Face
Basis.face
```

- **Type:** `Face`
- **Read\-only:** Yes
- **Static:** No

___

### `faceName`

```lua
---@type string
Basis.faceName
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `orientation`

```lua
---@type Orientation
Basis.orientation
```

- **Type:** `Orientation`
- **Read\-only:** Yes
- **Static:** No

___

### `orientationName`

```lua
---@type string
Basis.orientationName
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

___

### `turnUp`

```lua
---@type Basis
Basis.turnUp
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

___

### `turnDown`

```lua
---@type Basis
Basis.turnDown
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

___

### `turnLeft`

```lua
---@type Basis
Basis.turnLeft
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

___

### `turnRight`

```lua
---@type Basis
Basis.turnRight
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

___

### `turnBack`

```lua
---@type Basis
Basis.turnBack
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

___

### `front`

```lua
---@type Vector3
Basis.front
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

### `back`

```lua
---@type Vector3
Basis.back
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

### `right`

```lua
---@type Vector3
Basis.right
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

### `left`

```lua
---@type Vector3
Basis.left
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

### `up`

```lua
---@type Vector3
Basis.up
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

### `down`

```lua
---@type Vector3
Basis.down
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

## Methods

### `withFace`

```lua
--- @param face Face
--- @return Basis
function Basis:withFace(face)
```

- **Static:** No
- #### Parameters:
  - **face:** `Face`
- **Returns:** `Basis`

___

### `withOrientation`

```lua
--- @param orientation Orientation
--- @return Basis
function Basis:withOrientation(orientation)
```

- **Static:** No
- #### Parameters:
  - **orientation:** `Orientation`
- **Returns:** `Basis`

## Static Methods

### `new`

```lua
--- @return Basis
function Basis.new()
```

- **Static:** Yes
- **Returns:** `Basis`

___
```lua
--- @param face Face
--- @return Basis
function Basis.new(face)
```

- **Static:** Yes
- #### Parameters:
  - **face:** `Face`
- **Returns:** `Basis`

___
```lua
--- @param face Face
--- @param orientation Orientation
--- @return Basis
function Basis.new(face, orientation)
```

- **Static:** Yes
- #### Parameters:
  - **face:** `Face`
  - **orientation:** `Orientation`
- **Returns:** `Basis`
