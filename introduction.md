# RollingQuest Lua Scripting — Complete Educational Guide

Welcome to the **RollingQuest Lua Scripting Guide**.  
This document teaches you how to use **Lua** to bring life to your levels — making them dynamic, reactive, and fun.  
It assumes **no previous programming experience**, guiding you step by step from the very basics to more advanced logic.

---

## Table of Contents

- [Part 0 — Introduction: Thinking Like a Programmer](#part-0--introduction-thinking-like-a-programmer)
- [Part I — Learning Lua from Scratch](#part-i--learning-lua-from-scratch)
  - [1. What Is Lua?](#1-what-is-lua)
  - [2. Writing and Running Lua Code](#2-writing-and-running-lua-code)
  - [3. Comments and Code Formatting](#3-comments-and-code-formatting)
  - [4. Values and Data Types](#4-values-and-data-types)
  - [5. Variables and Scope](#5-variables-and-scope)
  - [6. Operators](#6-operators)
  - [7. Control Flow](#7-control-flow)
  - [8. Tables (Arrays and Dictionaries)](#8-tables-arrays-and-dictionaries)
  - [9. Functions](#9-functions)
  - [10. Modules and Reuse](#10-modules-and-reuse)
- [Part II — Lua in RollingQuest](#part-ii--lua-in-rollingquest)
  - [1. How Scripting Works in the Level Editor](#1-how-scripting-works-in-the-level-editor)
  - [2. Hooks per Entity](#2-hooks-per-entity)
  - [3. Your First Script](#3-your-first-script)
  - [4. Practical Examples](#4-practical-examples)
- [Part III — Debugging and Best Practices](#part-iii--debugging-and-best-practices)
- [Part IV — Growing Beyond the Basics](#part-iv--growing-beyond-the-basics)
- [Conclusion](#conclusion)

---

## Part 0 — Introduction: Thinking Like a Programmer

Before we write code, let’s talk about what programming really means.

Programming is about **giving clear instructions** to a computer or game engine.  
In RollingQuest, Lua lets you describe what should happen during gameplay.

For example:

> “If the ball touches this block, make it disappear.”

In Lua, that idea looks like this:

```lua
function OnBallRoll(self, rollIn, side, ball)
  print("Ball touched the block!")
  self:disable()
end
```

When you play your level and the ball rolls on that block — the code runs!

---

## Part I — Learning Lua from Scratch

### 1. What Is Lua?

**Lua** is a lightweight programming language often used in games.  
It’s easy to read, easy to write, and perfect for beginners.

Lua is used in games like *World of Warcraft*, *Roblox*, and now, **RollingQuest**.

It’s designed to be simple but powerful: you can start with two lines of code, and eventually make full systems.

---

### 2. Writing and Running Lua Code

In RollingQuest, you don’t need to install anything — scripts are written directly **inside the Level Editor**.

- Open your level in the editor.
- Go to **Script Editor**.
- Create a new script.
- Attach it to an entity (a Block, Item, Enemy, etc.) through **Properties → Script**.

When the level runs, the engine automatically calls your functions (called **hooks**).

---

### 3. Comments and Code Formatting

Comments are text that the game ignores — they help you explain your code.

```lua
-- This is a comment
-- The game will skip this line
```

You can also write multi-line comments:

```lua
--[[
This text
is ignored by the game.
]]
```

**Tips for clean code:**
- Use two spaces for indentation.
- Keep lines short.
- Add comments to explain *why* something happens.

---

### 4. Values and Data Types

Lua works with **values** of different **types**.

| Type | Example | Description |
|------|----------|-------------|
| number | `42`, `3.14` | Numbers for math and measurements |
| string | `"Hello"`, `'World'` | Text values |
| boolean | `true`, `false` | Logical values |
| nil | `nil` | Represents “nothing” |
| table | `{}` | Stores groups of data |
| function | `function() end` | Reusable blocks of code |

You can check a value’s type:

```lua
print(type(42))      --> number
print(type("hi"))    --> string
print(type({}))      --> table
```

---

### 5. Variables and Scope

Variables are like boxes that hold values.

```lua
local score = 10
print(score)
```

`local` means the variable exists only inside the current block or function.  
If you omit `local`, the variable becomes **global**, visible to the whole script.

Use `local` whenever possible — it keeps your code safe and faster.

---

### 6. Operators

Lua can do math and comparisons easily.

```lua
-- Math
local x = 5 + 2   -- 7
local y = 5 * 2   -- 10
local z = 5 ^ 2   -- 25

-- Comparisons
print(5 > 3)      -- true
print(5 == 5)     -- true
print(5 ~= 3)     -- true

-- Logic
local doorOpen = true
local keyFound = false
if doorOpen and not keyFound then
  print("Find the key first!")
end
```

---

### 7. Control Flow

You can control when things happen with **if**, **while**, **for**, or **repeat**.

```lua
-- Condition
if score > 10 then
  print("You win!")
else
  print("Try again.")
end

-- Loop
for i = 1, 5 do
  print("Count:", i)
end

-- Repeat until
local time = 0
repeat
  time = time + 1
until time == 5
```

---

### 8. Tables (Arrays and Dictionaries)

**Tables** are Lua’s main data structure — they store lists, settings, or objects.

#### As a list (array)
```lua
local colors = {"red", "green", "blue"}
print(colors[1])  -- "red"
```

#### As a dictionary (key-value pairs)
```lua
local player = {name = "Alex", coins = 5}
print(player.name)  -- "Alex"
player.coins = player.coins + 1
```

#### Looping through a table
```lua
for key, value in pairs(player) do
  print(key, value)
end
```

---

### 9. Functions

Functions are reusable blocks of code.

```lua
local function greet(name)
  print("Hello, " .. name .. "!")
end

greet("Player") -- Hello, Player!
```

They can also return values:

```lua
local function add(a, b)
  return a + b
end

print(add(2, 3)) -- 5
```

---

### 10. Modules and Reuse

You can write helper scripts (modules) and reuse them in other scripts.

```lua
-- Script name: utils
local M = {}

function M.clamp(x, min, max)
  if x < min then return min end
  if x > max then return max end
  return x
end

return M
```

Now in another script:

```lua
local utils = require("utils")
print(utils.clamp(15, 0, 10)) -- 10
```

---

## Part II — Lua in RollingQuest

### 1. How Scripting Works in the Level Editor

Each entity (Block, Ball, Item, Enemy, etc.) can have a script attached.  
Scripts are saved inside the level and executed during gameplay.

When something happens, the engine calls special functions in your script — these are called **hooks**.

---

### 2. Hooks per Entity

| Entity | Example Hooks |
|---------|----------------|
| Level | `OnStart`, `OnUpdate(dt)`, `OnWon`, `OnLost`, `OnSignal` |
| Ball | `OnSpawn`, `OnUpdate(dt)`, `OnBallRoll(rollIn, side)`, `OnDeath` |
| Block | `SpawnCondition`, `OnBallRoll(rollIn, side, ball)`, `OnUpdate(dt)` |
| Item | `OnCollect(ball)` |
| Enemy | `OnUpdate(dt)`, `OnDeath()`, `OnSignal(event)` |

Each hook runs automatically when the event happens.

---

### 3. Your First Script

Let’s make a simple script for a **Block**.

```lua
function OnBallRoll(self, rollIn, side, ball)
  print("Ball touched the block!")
  self:disable()
end
```

**How it works:**
- `OnBallRoll` is called when the ball rolls over this block.
- `self` refers to the block itself.
- `self:disable()` hides or deactivates the block.

Attach this script to a block in your level.  
Now when you play, the block disappears on touch.

---

### 4. Practical Examples

#### Example 1 — Make a Platform Blink
```lua
local time = 0

function OnUpdate(self, dt)
  time = time + dt
  if math.floor(time) % 2 == 0 then
    self:enable()
  else
    self:disable()
  end
end
```

#### Example 2 — Respawn Point
```lua
function OnBallRoll(self, rollIn, side, ball)
  ball:setRespawnLocation(self.blockSlot, self.currentGroundSide.face, self.rotation)
  print("Respawn updated!")
end
```

#### Example 3 — Simple Timer
```lua
local timer = 0

function OnUpdate(self, dt)
  timer = timer + dt
  if timer >= 5 then
    print("5 seconds passed!")
    timer = 0
  end
end
```

#### Example 4 — Winning Condition
```lua
function OnCollect(self, ball)
  if Level:GetRemainingKeys() == 0 then
    print("All keys collected!")
    Level:Win()
  end
end
```

---

## Part III — Debugging and Best Practices

### Debugging Tips
- Use `print()` often to understand what’s happening.
- If nothing works, add a `print("Reached this point")` line to confirm flow.
- Check if your hook name matches exactly (case-sensitive).

### Common Mistakes

| Problem | Cause | Solution |
|----------|--------|-----------|
| `attempt to index a nil value` | You used a variable before giving it a value | Check variable names and order |
| `unexpected symbol near` | Missing `end` or `)` | Count your `if` and `for` blocks |
| Script not running | Wrong hook name or not attached | Verify `Properties → Script` |
| Nothing printed | `print()` missing or not called | Add debug messages |

### Best Practices
- Always use `local` for variables.
- Keep your scripts short and clear.
- Comment your logic for readability.
- Reuse functions to avoid repetition.

---

## Part IV — Growing Beyond the Basics

Once you’re comfortable, you can explore advanced Lua topics:

- **Metatables:** customize how tables behave (object-oriented style).  
- **Coroutines:** pause and resume functions (for animations or sequences).  
- **Error Handling:** use `pcall()` to safely run risky code.  
- **Modules:** organize big projects into reusable files.

These are optional — learn them later as you get confident.

---

## Conclusion

You’ve learned:
- What Lua is and how it works in RollingQuest  
- How to write, attach, and test scripts  
- How to debug and organize your code  
- How to extend your gameplay with creative logic  

Now experiment! Combine ideas, create puzzles, moving blocks, or chain events — Lua is your toolbox to make levels come alive.

**Happy scripting!**

---
