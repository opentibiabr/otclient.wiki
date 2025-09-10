# HTML/CSS Properties and Events Documentation for the Widget System

This system interprets HTML/CSS and converts them into **widgets**.  
It is inspired by browser behavior but includes simplifications and custom extensions for integration with **Lua scripts** and **OTML styles**.

---

## ✅ Best Practices for Loading Modules with HTML

Efficiently managing when and how HTML is loaded in modules is essential for **performance** and **resource usage**.

### 1) Avoid loading HTML in `onInit` for non-core modules
It may be tempting to always call:
```lua
self:loadHtml("<path>")
```
inside the `onInit` of every module. However, if you do this for all modules, **every HTML layout will be loaded into memory at game startup**.

- ❌ Unnecessary memory consumption  
- ❌ Longer startup times  
- ❌ Keeps UI that the player may never open

**Rule:** Only load HTML in `onInit` if the module is **core/essential** (e.g., HUD).

### 2) Use `onGameStart` for modules that should load when entering the game
Some modules must be ready as soon as the player enters the game world:

```lua
function Controller:onGameStart()
    self:loadHtml("inventory.html")
end
```

This loads only **after the game has started**. When you leave the game screen, the module is **automatically destroyed**.

### 3) On-demand modules (e.g., Quest Log)
For optional modules like Quest Log / Settings:

```lua
-- Open
self:loadHtml("questlog.html")

-- Close
self:unloadHtml()
```

This keeps the UI **in memory only when needed**.

### 4) Use `<link>` to separate CSS
The engine supports the standard HTML `<link>` tag to load **CSS files** from your module:

```html
<link href="questlog.css" />
```

- `href` points to the **CSS file inside the same module**
- Keeps HTML clean, avoids huge inline `<style>` blocks or long meta sections
- Improves readability and maintainability

### 5) Summary
- ✅ **Core**: load in `onInit`  
- ✅ **In-game start**: load in `onGameStart`  
- ✅ **On-demand**: `loadHtml("<path>")` to open, `unloadHtml()` to close  
- ✅ **CSS separation**: `<link href="file.css" />`

---

## Table of Contents
- [Supported CSS Properties](#-supported-css-properties)
- [Special Attributes with `*` (Lua Bind)](#-special-attributes-with--lua-bind)
- [Events (no `*` required)](#-events-no--required)
  - [Calling Lua methods from events](#calling-lua-methods-from-events)
  - [Available variables](#available-variables)
  - [`event` structure & onChange variations](#event-structure--onchange-variations)
  - [Supported Events](#-supported-events)
- [Query Selector Support](#-query-selector-support)
- [OTML Integration](#-otml-integration)
- [New Methods](#-new-methods)
- [Notes](#-notes)

---

## 🎨 Supported CSS Properties

### `display`
- **Supported:** `block`, `inline`, `inline-block`, `flex`, `inline-flex`, `grid`, `inline-grid`, `table` (and variants), `none`.
- **Behavior:** Controls line breaking, full-width blocks, and layout containers (flex, grid, table).
- ⚠️ **Difference:** Flex, grid and table are simplified vs. browsers.

### `float`
- **Supported:** `left`, `right`, `none`.
- **Behavior:** Floats left/right; siblings wrap accordingly.
- ⚠️ **Difference:** Ignored inside `flex`, `grid`, and `table`.

### `clear`
- **Supported:** `left`, `right`, `both`, `none`.
- **Behavior:** Forces element below preceding floats.

### `width` and `height`
- **Units:** `px`, `em`, `%`, `auto`, `fit-content`.
- **Behavior:**
  - `px`/`em`: fixed sizes
  - `%`: relative to parent
  - `auto`: expands/uses content depending on display
  - `fit-content`: sizes to content
- ⚠️ **Difference:** `%` and `fit-content` calculations are simplified.

### `text-align`
- **Supported:** `left`, `right`, `center`, `justify`.
- **Behavior:** Aligns inline children horizontally.
- ⚠️ **Difference:** May not reproduce all browser nuances.

### `justify-items`
- **Supported:** `left`, `right`, `center`.
- **Behavior:** Basic child alignment inside the parent (reduced vs. full CSS).

### `align-items`
- **Supported:** `center`.
- **Behavior:** Vertical centering of children.

---

## ⭐ Special Attributes with `*` (Lua Bind)

These attributes bind HTML directly to **Lua**.

### `*value`
- **Without `*`:** value is treated as literal text
  ```html
  <div value="Hello World"></div>
  ```
- **With `*`:** value is Lua code
  ```html
  <div *value="self.value = 'test'"></div>
  ```

### `*if`
Shows or hides the element based on a condition (internally uses `setVisible(true/false)`):
```html
<div *if="self.clientName == 'OTClient'">
  Welcome to OTClient!
</div>
```

### Script context
- `self` → controller  
- `target` → the widget where the attribute is set

> Events themselves do **not** require `*`.

---

## 🖱️ Events (no `*` required)

Declare events as standard HTML attributes:

```html
<input onchange="print(self, target, event.value)">
```

### Calling Lua methods from events

You can call controller methods directly:

**HTML**
```html
<button onclick="self:close()">Close</button>
```

**Lua controller**
```lua
ModuleController = Controller:new()
function ModuleController:close()
    self:unloadHtml()
end
```

### Available variables
- `self` → controller  
- `target` → widget that triggered the event  
- `event` → event object

### `event` structure & `onChange` variations
Base fields:
- `event.name` → event name  
- `event.value` → main value (when applicable)

For `onChange`, fields **depend on the widget class**:

- **UIComboBox**  
  - `event.name = 'onOptionChange'`  
  - `event.text` → selected option text  
  - `event.data` → selected option data

- **UIRadioGroup**  
  - `event.name = 'onSelectionChange'`  
  - `event.selectedWidget` → newly selected widget  
  - `event.previousSelectedWidget` → previously selected widget

- **UICheckBox**  
  - `event.name = 'onCheckChange'`  
  - `event.checked` → boolean checked state

- **UIScrollBar**  
  - `event.name = 'onValueChange'`  
  - `event.value` → current value  
  - `event.delta` → amount of change

- **Widgets with `setValue`**  
  - `event.name = 'onValueChange'`  
  - `event.value` → updated value

- **Other widgets (default)**  
  - `event.name = 'onTextChange'`  
  - `event.value` → updated text

---

## 📋 Supported Events

| Category               | Event               | Description                                      |
|------------------------|---------------------|--------------------------------------------------|
| **Style & Lifecycle**  | `onStyleApply`      | A style is applied                               |
|                        | `onDestroy`         | Widget destroyed                                 |
|                        | `onIdChange`        | Widget ID changed                                |
|                        | `onWidthChange`     | Width changed                                    |
|                        | `onHeightChange`    | Height changed                                   |
|                        | `onResize`          | Widget resized                                   |
|                        | `onEnabled`         | Enabled/disabled changed                         |
|                        | `onPropertyChange`  | Any property changed                             |
|                        | `onGeometryChange`  | Size/position changed                            |
|                        | `onLayoutUpdate`    | Layout updated                                   |
|                        | `onCreate`          | Widget created                                   |
|                        | `onSetup`           | Widget set up                                    |
| **Focus & Visibility** | `onFocusChange`     | Focus gained/lost                                |
|                        | `onChildFocusChange`| Child focus changed                              |
|                        | `onHoverChange`     | Hover state changed                              |
|                        | `onVisibilityChange`| Visibility changed                               |
| **Drag & Drop**        | `onDragEnter`       | Drag entered                                     |
|                        | `onDragLeave`       | Drag left                                        |
|                        | `onDragMove`        | Dragged over                                     |
|                        | `onDrop`            | Dropped                                          |
| **Keyboard**           | `onKeyText`         | Text input                                       |
|                        | `onKeyDown`         | Key pressed                                      |
|                        | `onKeyPress`        | Key held                                         |
|                        | `onKeyUp`           | Key released                                     |
|                        | `onEscape`          | Escape pressed                                   |
| **Mouse**              | `onMousePress`      | Mouse button down                                |
|                        | `onMouseRelease`    | Mouse button up                                  |
|                        | `onMouseMove`       | Mouse moved                                      |
|                        | `onMouseWheel`      | Wheel scrolled                                   |
|                        | `onClick`           | Click                                            |
|                        | `onDoubleClick`     | Double click                                     |
| **Text & Fonts**       | `onTextAreaUpdate`  | Text area updated                                |
|                        | `onFontChange`      | Font changed                                     |
|                        | `onTextChange`      | Text changed                                     |

---

## 🔍 Query Selector Support

The engine supports **CSS query selectors** (almost full coverage), similar to browsers.

### Usage in controller
```lua
controller:findWidget("css-query")   -- first match
controller:findWidgets("css-query")  -- all matches
```

Examples:
```lua
controller:findWidget("#loginButton")
controller:findWidgets("div.content")
```

### Pseudo-classes in stylesheets
`:hover` works like in browsers and is treated as an event selector:

```css
button:hover {
  background-color: red;
}
```

When the user hovers a button, the style is applied dynamically.

---

## 🧩 OTML Integration

Beyond CSS properties, the system supports **OTML properties and styles**.

### OTML properties in CSS
- If a property exists in **both CSS and OTML** (e.g., `width`, `margin`, `padding`), use it **as-is** (no prefix).
- If a property exists **only in OTML**, prefix it with `--` to mark it as a custom OTML property (recognized by IDEs).

```css
/* Shared CSS/OTML property */
div { width: 200px; }

/* OTML-only property */
div { --text-auto-resize: true; }
```

### OTML styles as Tag and Class
Use OTML styles either as **tags** or **classes**:

```html
<window></window>                <!-- as tag -->
<div class="window"></div>       <!-- as class -->
<div class="window dark-theme bordered"></div>  <!-- mix multiple OTML/CSS styles -->
```

### `set` methods as properties
Widget methods starting with `set` map to **kebab-case** properties:

- `setFixedSize` → `fixed-size`  
  ```html
  <div fixed-size="true"></div>
  ```
- `setTextAutoResize` → `text-auto-resize`  
  ```html
  <div text-auto-resize="true"></div>
  ```

---

## 🆕 New Methods

### Controller
- **`controller:createWidgetFromHTML(html, parent)`**  
  Creates a new widget from an **HTML string**.  
  - `html`: string with HTML markup  
  - `parent`: optional parent widget; if `nil`, creates at root

**Example**
```lua
local html = [[
  <button onclick="self:onClick()">Click Me</button>
]]
local btn = controller:createWidgetFromHTML(html, parentWidget)
```

### UIWidget
When you load an HTML file with `self:loadHtml("<path>")`, the **root widget** created can be accessed from the controller using the property **`self.ui`**.  

This allows you to manipulate the loaded HTML directly:
```lua
self.ui:append("<label>Hello Mehah</label>")
```

Insert and manage children using **HTML strings** or remove them via **CSS queries**:

- **`widget:append(html)`**  
  Insert children at the **end** of the widget.

- **`widget:prepend(html)`**  
  Insert children at the **start** of the widget.

- **`widget:insert(index, html)`**  
  Insert children at a **specific position** (1-based index).

- **`widget:remove(queryString)`**  
  **Remove all child elements** matching the given **CSS query selector** (ID, class, type, etc.).

**Example**
```lua
local container = controller:findWidget("#content")

-- Append to the end
container:append("<label>New Label at the End</label>")

-- Prepend to the beginning
container:prepend("<label>New Label at the Top</label>")

-- Insert at position 2
container:insert(2, "<label>Inserted at position 2</label>")

-- Remove all <label> children
container:remove("label")
```

---

## ⚠️ Notes
- The engine is **inspired by CSS/HTML**, but not a full browser. Some behaviors are simplified.
- Attributes with `*` (`*value`, `*if`), the event system, `querySelector`, and OTML integration are **custom extensions** of this UI framework.
- Load HTML via `self:loadHtml("<path>")` where `<path>` is the **file name inside the module** (e.g., `questlog.html`).
- Link CSS via `<link href="file.css" />` inside your module HTML.
