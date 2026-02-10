# Dynamic Island Lua Plugin Engine

Welcome to the **Dynamic Island Lua Plugin System**. This engine allows you to create fully functional, interactive plugins for the Dynamic Island using standard Lua scripts.

Unlike simple widget systems, this engine runs in **"God Mode"**. It gives your scripts direct access to the Android Framework (Java classes) while rendering native, high-performance Jetpack Compose UI components.

---

## 📂 Installation

Scripts are loaded from the app's external files directory. You do not need root access to add scripts.

**Script Location:**
`Internal Storage > Android > data > fr.julespvx.dynamicisland > files > scripts >`

**How to Install:**
1. Write your script and save it with a `.lua` extension (e.g., `my_plugin.lua`).
2. Connect your phone to a PC or use a file manager that can access `Android/data`.
3. Copy your file into the folder above.
4. **Force Stop** and restart the Dynamic Island app to load the new plugin.

---

## ⚡ Quick Start

Create a file named `hello.lua` and paste the following:

```lua
function getConfig()
    return {
        name = "Hello World",
        priority = 10,
        description = "My first script"
    }
end

function onUpdate()
    return {
        type = "row",
        children = {
            { type = "icon", icon = "star", color = "yellow" },
            { type = "text", text = "Hello from Lua!" }
        }
    }
end
```

---

## 🏗 Structure of a Plugin

A plugin consists of specific lifecycle functions that the app calls.

### 1. `getConfig()`
Called once on startup. Defines metadata and user settings.

**Returns:** A table with the following properties:
| Property | Type | Description |
| :--- | :--- | :--- |
| `name` | String | Display name in the dashboard. |
| `author` | String | Your name. |
| `description` | String | Short description of what the plugin does. |
| `priority` | Int | Sort order (higher = visible over others). |
| `settings` | Table | (Optional) List of user-configurable settings. |

### 2. `onUpdate()`
Called repeatedly or after an event. This is where you define your UI.

**Returns:** A **UI Tree Table** (see [UI Components](#-ui-components)) describing what to render.
* **Note:** You can include `updateInterval` in the returned table (in milliseconds) to tell the app how long to sleep before calling `onUpdate` again (e.g., `updateInterval = 60000`).

### 3. `getTestActivities()` (Optional)
Called by the App Studio to generate previews.

**Returns:** A table where Keys are "Scenario Names" and Values are UI Tables.

---

## 🎨 UI Components

The app renders your Lua table into native Jetpack Compose views.

### Common Properties
All components support these properties:
* `padding` (int): Padding in dp.
* `onClick` (string): Name of the Lua function to call when tapped.
* `arg` (string): Optional string argument to pass to the `onClick` function.

### Containers

#### `row` / `column`
Arranges children horizontally or vertically.
* `children`: List of components.
* `align` (string): Cross-axis alignment (`start`, `center`, `end`).
* `justify` (string): Main-axis arrangement (`start`, `center`, `end`, `between`, `around`).
* `gap` (int): Space between items in dp.

```lua
{
    type = "row",
    align = "center",
    gap = 10,
    children = { ... }
}
```

#### `box`
Stacks children on top of each other (Z-axis).
* `children`: List of components.

### Widgets

#### `text`
* `text` (string): The string to display.
* `color` (string): Color name (`red`, `blue`, etc.) or Hex (`#FF0000`).
* `size` (int): Font size in sp.
* `bold` (bool): True for bold text.

#### `icon`
* `icon` (string): Icon name.
    * *Supported:* `flashlight`, `wifi`, `battery`, `play`, `pause`, `stop`, `timer`, `settings`, `home`, `star`, `music`, `mic`, `phone`, `refresh`, `close`.
* `color` (string): Tint color.
* `size` (int): Size in dp.

#### `image`
Loads an image from a URL.
* `url` (string): Direct link to the image.
* `size` (int): Size in dp.

#### `slider`
Interactive vertical slider (like the Flashlight UI).
* `value` (float): Current progress (0.0 to 1.0).
* `onValueChange` (string): Function name to call while dragging.
* `color` (string): Fill color.
* `icon` (string): Optional icon to show inside the slider.

```lua
{
    type = "slider",
    value = 0.5,
    onValueChange = "onSlide",
    color = "white"
}
```

---

## 🛠 God Mode (Android API Access)

Your script has direct access to Android Java classes via `luajava`.

### Importing Classes
Use `luajava.bindClass` to load any Android class.

```lua
local BatteryManager = luajava.bindClass("android.os.BatteryManager")
local Intent = luajava.bindClass("android.content.Intent")
local Settings = luajava.bindClass("android.provider.Settings")
```

### The `context` Object
The app injects the Android Application Context as a global variable named `context`.

```lua
-- Example: Get a System Service
local vibrator = context:getSystemService("vibrator")
vibrator:vibrate(50)

-- Example: Start an Activity
local intent = luajava.newInstance("android.content.Intent", Settings.ACTION_SETTINGS)
intent:addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
context:startActivity(intent)
```

---

## 📡 Event System

Instead of polling, you can listen for Android Broadcasts to wake up your plugin instantly.

### `listen(action, callback)`
Registers a BroadcastReceiver.

```lua
function getConfig()
    -- Wake up when battery state changes
    listen("android.intent.action.BATTERY_CHANGED", onBattery)
    return { name = "Battery Monitor" }
end

function onBattery(intent)
    -- 'intent' is the Android Intent object
    level = intent:getIntExtra("level", 0)
end
```

---

## ⚙️ User Settings

You can define settings that users can configure in the App Studio. The values are injected into your script as a global table named `settings`.

### Defining Settings
In `getConfig`, add a `settings` list:

```lua
return {
    name = "My Plugin",
    settings = {
        {
            key = "show_icon",
            type = "boolean", -- or "string", "number"
            label = "Show Icon",
            default = true
        },
        {
            key = "refresh_rate",
            type = "number",
            label = "Refresh Rate (ms)",
            default = 1000
        }
    }
}
```

### Using Settings
Access them anywhere in your script:

```lua
function onUpdate()
    if settings.show_icon then
        -- show icon
    end
    
    return {
        updateInterval = settings.refresh_rate,
        -- ...
    }
end
```

---

## 🌉 Bridge Helpers

We provide a `bridge` global object for common tasks.

* `bridge.toast(message)`: Shows a Toast message.
* `bridge.log(message)`: Logs to Android Logcat (Tag: `LuaPlugin`).
* `bridge.httpGet(url)`: Performs a synchronous GET request and returns the body string.

```lua
function fetchData()
    local json = bridge.httpGet("https://api.example.com/data")
    bridge.log("Received: " .. json)
end
```

---

## 🧪 Studio Integration

You can define test cases so users can preview your plugin states in the App Studio.

```lua
function getTestActivities()
    return {
        ["Active State"] = {
            compactStart = { type = "icon", icon = "star", color = "green" },
            expanded = { type = "text", text = "I am active!" }
        },
        ["Idle State"] = {
            compactStart = { type = "icon", icon = "star", color = "gray" },
            expanded = { type = "text", text = "I am idle." }
        }
    }
end
```