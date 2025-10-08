# Class `FlybyEvent`

## Properties

### `type`

```lua
---@type integer
type
```

- **Type:** `integer`
- **Read\-only:** Yes
- **Static:** No

### `isFinished`

```lua
---@type boolean
isFinished
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

___

## Methods

### `toFlybyEvent`

```lua
--- @return FlybyEvent
function FlybyEvent:toFlybyEvent()
```

- **Static:** No
- **Returns:** `FlybyEvent`

___
___

## Static Methods

### `rawMoveTo`

```lua
--- @param position Vector3
--- @param rotation Quaternion
--- @param look CameraLookPosition
--- @param duration number
--- @return FlybyEvent
function FlybyEvent.rawMoveTo(position, rotation, look, duration)
```

- **Static:** Yes
- #### Parameters:
  - **position:** `Vector3`
  - **rotation:** `Quaternion`
  - **look:** `CameraLookPosition`
  - **duration:** `number`
- **Returns:** `FlybyEvent`

### `moveTo`

```lua
--- @param slot BlockSlot
--- @param face Face
--- @param orientation Orientation
--- @param look CameraLookPosition
--- @param duration number
--- @return FlybyEvent
function FlybyEvent.moveTo(slot, face, orientation, look, duration)
```

- **Static:** Yes
- #### Parameters:
  - **slot:** `BlockSlot`
  - **face:** `Face`
  - **orientation:** `Orientation`
  - **look:** `CameraLookPosition`
  - **duration:** `number`
- **Returns:** `FlybyEvent`

```lua
--- @param x integer
--- @param y integer
--- @param z integer
--- @param face Face
--- @param orientation Orientation
--- @param look CameraLookPosition
--- @param duration number
--- @return FlybyEvent
function FlybyEvent.moveTo(x, y, z, face, orientation, look, duration)
```

- **Static:** Yes
- #### Parameters:
  - **x:** `integer`
  - **y:** `integer`
  - **z:** `integer`
  - **face:** `Face`
  - **orientation:** `Orientation`
  - **look:** `CameraLookPosition`
  - **duration:** `number`
- **Returns:** `FlybyEvent`

### `moveToBall`

```lua
--- @param look CameraLookPosition
--- @param duration number
--- @return FlybyEvent
function FlybyEvent.moveToBall(look, duration)
```

- **Static:** Yes
- #### Parameters:
  - **look:** `CameraLookPosition`
  - **duration:** `number`
- **Returns:** `FlybyEvent`

### `wait`

```lua
--- @param duration number
--- @return FlybyEvent
function FlybyEvent.wait(duration)
```

- **Static:** Yes
- #### Parameters:
  - **duration:** `number`
- **Returns:** `FlybyEvent`

### `message`

```lua
--- @param message string
--- @param backgroundColor Color
--- @return FlybyEvent
function FlybyEvent.message(message, backgroundColor)
```

- **Static:** Yes
- #### Parameters:
  - **message:** `string`
  - **backgroundColor:** `Color`
- **Returns:** `FlybyEvent`

```lua
--- @param message string
--- @return FlybyEvent
function FlybyEvent.message(message)
```

- **Static:** Yes
- #### Parameters:
  - **message:** `string`
- **Returns:** `FlybyEvent`

### `script`

```lua
--- @param closure function
--- @return FlybyEvent
function FlybyEvent.script(closure)
```

- **Static:** Yes
- #### Parameters:
  - **closure:** `function`
- **Returns:** `FlybyEvent`
