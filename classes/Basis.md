# Class `Basis`

## Properties

### `face`

```lua
---@type Face
face
```

- **Type:** `Face`
- **Read\-only:** Yes
- **Static:** No

### `faceName`

```lua
---@type string
faceName
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `orientation`

```lua
---@type Orientation
orientation
```

- **Type:** `Orientation`
- **Read\-only:** Yes
- **Static:** No

### `orientationName`

```lua
---@type string
orientationName
```

- **Type:** `string`
- **Read\-only:** Yes
- **Static:** No

### `turnUp`

```lua
---@type Basis
turnUp
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

### `turnDown`

```lua
---@type Basis
turnDown
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

### `turnLeft`

```lua
---@type Basis
turnLeft
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

### `turnRight`

```lua
---@type Basis
turnRight
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

### `turnBack`

```lua
---@type Basis
turnBack
```

- **Type:** `Basis`
- **Read\-only:** Yes
- **Static:** No

### `front`

```lua
---@type Vector3
front
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `back`

```lua
---@type Vector3
back
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `right`

```lua
---@type Vector3
right
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `left`

```lua
---@type Vector3
left
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `up`

```lua
---@type Vector3
up
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

### `down`

```lua
---@type Vector3
down
```

- **Type:** `Vector3`
- **Read\-only:** Yes
- **Static:** No

___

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

___
___

## Static Methods

### `new`

```lua
--- @return Basis
function Basis.new()
```

- **Static:** Yes
- **Returns:** `Basis`

```lua
--- @param face Face
--- @return Basis
function Basis.new(face)
```

- **Static:** Yes
- #### Parameters:
  - **face:** `Face`
- **Returns:** `Basis`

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
