# HTML/CSS Properties and Events Documentation for the Widget System

This system interprets HTML/CSS and converts them into **widgets**.  
It is inspired by browser behavior but includes simplifications and custom extensions for integration with **Lua scripts** and **OTML styles**.

---

## ✅ Best Practices for Loading Modules with HTML

Efficiently managing when and how HTML is loaded in modules is essential for **performance** and **resource usage**.  

### 1. Avoid loading HTML in `onInit` for non-core modules
It may be tempting to always call:
```lua
self:loadHtml("<html>")
```
inside the `onInit` of every module.  
However, if you do this for all modules, **every HTML layout will be loaded into memory at game startup**.  

- ❌ This leads to unnecessary memory consumption.  
- ❌ Increases the game’s initial load time.  
- ❌ Keeps modules in memory that the player may never actually open.  

**Rule:**  
- Only load HTML in `onInit` if the module is **core/essential** for the game (e.g., main HUD).  

---

### 2. Use `onGameStart` for modules that should load when entering the game
Some modules are not part of the launcher/startup, but must be ready as soon as the player enters the game world.  
For these cases, use the `onGameStart` event:

```lua
function Controller:onGameStart()
    self:loadHtml("<html>")
end
```

This ensures:
- The HTML is only loaded **after the game has started**.  
- When you leave the game screen, the module is automatically destroyed, freeing resources.  

---

### 3. Modules opened on demand (e.g., Quest Log)
For optional modules, such as **Quest Log**, **Settings**, or similar:  

- Provide a button or action to open the module.  
- When opening:
  ```lua
  self:loadHtml("<html>")
  ```
- When closing:
  ```lua
  self:unloadHtml()
  ```

This pattern ensures the module’s UI is **only in memory when needed**.  

---

### 4. Summary of best practices
- ✅ **Core modules** (HUD, status bars): load HTML in `onInit`.  
- ✅ **Modules tied to gameplay start** (chat, inventory): load HTML in `onGameStart`.  
- ✅ **Optional modules** (quest log, settings): load on demand with `loadHtml` when opening, and release memory with `unloadHtml` when closing.  

---

## Table of Contents
- [Supported CSS Properties](#-supported-css-properties)
- [Special Attributes with `*` (Lua Bind)](#-special-attributes-with--lua-bind)
- [Events (no `*` required)](#-events-no--required)
- [Supported Events](#-supported-events)
- [Query Selector Support](#-query-selector-support)
- [OTML Integration](#-otml-integration)
- [New Methods](#-new-methods)
- [Notes](#-notes)
- [Summary](#-summary)

---

## 🎨 Supported CSS Properties

(... same as previous full document ...)

---

## 🆕 New Methods

### Controller
- **`controller:createWidgetFromHTML(html, parent)`**  
  Creates a new widget from an HTML string.  
  - `html`: string containing the HTML markup.  
  - `parent`: optional widget to attach the new widget into. If `nil`, it will be created at the root level.  

**Example**
```lua
local html = [[
  <button onclick="self:onClick()">Click Me</button>
]]
local button = controller:createWidgetFromHTML(html, parentWidget)
```

### UIWidget
Methods to insert and manage new widgets directly inside an existing widget:

- **`widget:append(html)`**  
  Inserts new children from the given HTML string at the **end** of the widget’s children list.

- **`widget:prepend(html)`**  
  Inserts new children from the given HTML string at the **start** of the widget’s children list.

- **`widget:insert(index, html)`**  
  Inserts new children from the given HTML string at the **specified position** (`index`) inside the widget’s children list.  
  - `index` is **1-based** (1 = first child, 2 = second, etc.).

- **`widget:remove(queryString)`**  
  Removes all child elements that match the given **CSS query selector**.  
  - `queryString` → a valid CSS query (ID, class, type, etc.).  
  - All matching widgets will be destroyed.

**Example**
```lua
local container = controller:findWidget("#content")

-- Append to the end
container:append("<label>New Label at the End</label>")

-- Prepend to the beginning
container:prepend("<label>New Label at the Top</label>")

-- Insert at a specific position
container:insert(2, "<label>Inserted at position 2</label>")

-- Remove all labels inside the container
container:remove("label")
```

---

## ⚠️ Notes
- The system is **inspired by CSS/HTML** but does not replicate browsers 1:1.  
- Some properties have simplified calculations.  
- Attributes with `*` (`*value`, `*if`), the event system, `querySelector`, and OTML integration are **custom extensions** for Lua and this UI framework.  