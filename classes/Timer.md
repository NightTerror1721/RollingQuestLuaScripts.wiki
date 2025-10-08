# Class `Timer`

## Properties

### `isRunning`

```lua
---@type boolean
isRunning
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `isStopped`

```lua
---@type boolean
isStopped
```

- **Type:** `boolean`
- **Read\-only:** Yes
- **Static:** No

### `maxTime`

```lua
---@type number
maxTime
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

### `remainingTime`

```lua
---@type number
remainingTime
```

- **Type:** `number`
- **Read\-only:** Yes
- **Static:** No

___

## Methods

### `start`

```lua
--- @param time number
--- @return any
function Timer:start(time)
```

- **Static:** No
- #### Parameters:
  - **time:** `number`
- **Returns:** `any`

```lua
--- @param time number
--- @param onFinish function
--- @return any
function Timer:start(time, onFinish)
```

- **Static:** No
- #### Parameters:
  - **time:** `number`
  - **onFinish:** `function`
- **Returns:** `any`

```lua
--- @param time number
--- @param onFinish function
--- @param onTick function
--- @return any
function Timer:start(time, onFinish, onTick)
```

- **Static:** No
- #### Parameters:
  - **time:** `number`
  - **onFinish:** `function`
  - **onTick:** `function`
- **Returns:** `any`

```lua
--- @param time number
--- @param onFinish function
--- @param onTick function
--- @param initialTime number
--- @return any
function Timer:start(time, onFinish, onTick, initialTime)
```

- **Static:** No
- #### Parameters:
  - **time:** `number`
  - **onFinish:** `function`
  - **onTick:** `function`
  - **initialTime:** `number`
- **Returns:** `any`

### `stop`

```lua
--- @return any
function Timer:stop()
```

- **Static:** No
- **Returns:** `any`

```lua
--- @param callOnFinishCallback boolean
--- @return any
function Timer:stop(callOnFinishCallback)
```

- **Static:** No
- #### Parameters:
  - **callOnFinishCallback:** `boolean`
- **Returns:** `any`

### `addTime`

```lua
--- @param time number
--- @return any
function Timer:addTime(time)
```

- **Static:** No
- #### Parameters:
  - **time:** `number`
- **Returns:** `any`

```lua
--- @param time number
--- @param updateMaxTimeIfItIsNeeded boolean
--- @return any
function Timer:addTime(time, updateMaxTimeIfItIsNeeded)
```

- **Static:** No
- #### Parameters:
  - **time:** `number`
  - **updateMaxTimeIfItIsNeeded:** `boolean`
- **Returns:** `any`

### `subtractTime`

```lua
--- @param time number
--- @return any
function Timer:subtractTime(time)
```

- **Static:** No
- #### Parameters:
  - **time:** `number`
- **Returns:** `any`

___
___
