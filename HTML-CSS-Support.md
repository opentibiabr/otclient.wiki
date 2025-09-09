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

### `display`
- **Supported:** `block`, `inline`, `inline-block`, `flex`, `inline-flex`, `grid`, `inline-grid`, `table` (and variants), `none`.
- **Behavior:** Controls whether the element breaks line, takes the full width, or creates a layout container (flex, grid, table).
- ⚠️ **Difference:** Simplified behavior compared to browsers; flex, grid, and table are limited.

### `float`
- **Supported:** `left`, `right`, `none`.
- **Behavior:** Makes the element float left or right; other elements wrap around it.
- ⚠️ **Difference:** Ignored inside `flex`, `grid`, and `table` containers.

### `clear`
- **Supported:** `left`, `right`, `both`, `none`.
- **Behavior:** Forces the element to appear below floated elements.

### `width` and `height`
- **Units supported:** `px`, `em`, `%`, `auto`, `fit-content`.
- **Behavior:**
  - `px` / `em`: fixed values.
  - `%`: relative to parent size.
  - `auto`: expands or adjusts to content depending on display type.
  - `fit-content`: measures internal content and adjusts size.
- ⚠️ **Difference:** `%` and `fit-content` calculations are simplified.

### `text-align`
- **Supported:** `left`, `right`, `center`, `justify`.
- **Behavior:** Aligns inline children horizontally.
- ⚠️ **Difference:** Alignment and justification may not replicate all browser details.

### `justify-items`
- **Supported:** `left`, `right`, `center`.
- **Behavior:** Defines how children align inside the parent.
- ⚠️ **Difference:** Reduced to basic alignment; does not cover all advanced grid/flex cases.

### `align-items`
- **Supported:** `center`.
- **Behavior:** Vertically centers children inside the parent.

---

## ⭐ Special Attributes with `*` (Lua Bind)

The system supports extensions to bind HTML directly to **Lua scripts**.

### `*value`
- **Without `*`:** value is treated as literal text.
  ```html
  <div value="Hello World"></div>
  ```
- **With `*`:** value is interpreted as Lua code.
  ```html
  <div *value="self.value = 'test'"></div>
  ```

### `*if`
- **Shows or hides** the element depending on a condition.  
- Internally uses `setVisible(true/false)`.
  ```html
  <div *if="self.clientName == 'OTClient'">
    Welcome to OTClient!
  </div>
  ```

### Script Context
- `self` → controller (manages the interface).  
- `target` → target widget (the element where the attribute was defined).  

---

## 🖱️ Events (no `*` required)

Events are declared normally, without `*`.

Example:
```html
<input onChange="print(self, target, event.value)">
```

### Calling Lua methods from events

You can also call **controller methods** directly from events:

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
- `self` → controller.  
- `target` → target widget.  
- `event` → event object.  

### `event` structure
- `event.name` → event name.  
- `event.value` → main value (when applicable).  

### `onChange` behavior by widget type
The fields available in the `event` object depend on the **widget class**:  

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
  - `event.checked` → boolean indicating checked state  

- **UIScrollBar**  
  - `event.name = 'onValueChange'`  
  - `event.value` → current scroll value  
  - `event.delta` → amount of change  

- **Widgets with `setValue`**  
  - `event.name = 'onValueChange'`  
  - `event.value` → updated value  

- **Other widgets (default)**  
  - `event.name = 'onTextChange'`  
  - `event.value` → updated text  

---

## 📋 Supported Events

| Category             | Event               | Description                                         |
|----------------------|---------------------|-----------------------------------------------------|
| **Style & Lifecycle**| `onStyleApply`      | Triggered when a style is applied.                  |
|                      | `onDestroy`         | Triggered when a widget is destroyed.               |
|                      | `onIdChange`        | When the widget ID changes.                         |
|                      | `onWidthChange`     | When width changes.                                 |
|                      | `onHeightChange`    | When height changes.                                |
|                      | `onResize`          | When the widget is resized.                         |
|                      | `onEnabled`         | When the enabled/disabled state changes.            |
|                      | `onPropertyChange`  | When a property changes.                            |
|                      | `onGeometryChange`  | When geometry (size/position) changes.              |
|                      | `onLayoutUpdate`    | When the layout is updated.                         |
|                      | `onCreate`          | When the widget is created.                         |
|                      | `onSetup`           | When the widget is set up.                          |
| **Focus & Visibility**| `onFocusChange`    | When focus is gained or lost.                       |
|                      | `onChildFocusChange`| When a child gains/loses focus.                     |
|                      | `onHoverChange`     | When hover state changes.                           |
|                      | `onVisibilityChange`| When visibility changes.                            |
| **Drag & Drop**      | `onDragEnter`       | When an object is dragged into the widget.          |
|                      | `onDragLeave`       | When an object leaves the widget.                   |
|                      | `onDragMove`        | While dragging inside the widget.                   |
|                      | `onDrop`            | When an object is dropped.                          |
| **Keyboard**         | `onKeyText`         | When text input occurs.                             |
|                      | `onKeyDown`         | When a key is pressed.                              |
|                      | `onKeyPress`        | When a key is held.                                 |
|                      | `onKeyUp`           | When a key is released.                             |
|                      | `onEscape`          | When Escape is pressed.                             |
| **Mouse**            | `onMousePress`      | When a mouse button is pressed.                     |
|                      | `onMouseRelease`    | When a mouse button is released.                    |
|                      | `onMouseMove`       | When the mouse moves.                               |
|                      | `onMouseWheel`      | When the mouse wheel scrolls.                       |
|                      | `onClick`           | When the widget is clicked.                         |
|                      | `onDoubleClick`     | When the widget is double-clicked.                  |
| **Text & Fonts**     | `onTextAreaUpdate`  | When a text area updates.                           |
|                      | `onFontChange`      | When the font changes.                              |
|                      | `onTextChange`      | When the text changes.                              |

---

## 🔍 Query Selector Support

The widget system also supports **CSS query selectors**, very similar to browsers.  
It implements **almost 100%** of the conditions available in CSS `querySelector`.

### Usage in controller
You can search widgets dynamically using:

```lua
controller:findWidget("css-query")
controller:findWidgets("css-query")
```

- `findWidget` → returns the **first widget** that matches.  
- `findWidgets` → returns **all widgets** that match.  

### Examples

Select a widget by ID:
```lua
controller:findWidget("#loginButton")
```

Select all `<div>` with a class:
```lua
controller:findWidgets("div.content")
```

Use pseudo-classes like in CSS stylesheets:  
```css
button:hover {
  background-color: red;
}
```
→ Works the same as in browsers: `:hover` is recognized as an event selector, so when the user hovers a widget, the style is applied dynamically.

---

## 🧩 OTML Integration

In addition to CSS properties, the system also supports **OTML properties and styles**.

### OTML properties in CSS
- All OTML properties are supported in CSS.  
- If a property **exists in both CSS and OTML** (e.g., `width`, `margin`, `padding`), you can use it directly. **No prefix needed.**  
- If a property **only exists in OTML**, prefix it with `--` to mark it as a custom OTML property, so IDEs recognize it.

Example:
```css
/* CSS + OTML shared property */
div {
  width: 200px;
}

/* OTML-only property */
div {
  --text-auto-resize: true;
}
```

### OTML styles as Tag and Class
OTML styles can be used in two ways:

1. **As a tag**
   ```html
   <window></window>
   ```

2. **As a class**
   ```html
   <div class="window"></div>
   ```

Classes can also **combine multiple OTML styles**:
```html
<div class="window dark-theme bordered"></div>
```

### `set` methods as properties
All widget methods starting with `set` are recognized as properties.  
CamelCase names are converted to **kebab-case** (lowercase with `-`).

Examples:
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
Methods to insert new widgets directly inside an existing widget:

- **`widget:append(html)`**  
  Inserts new children from the given HTML string at the **end** of the widget’s children list.

- **`widget:prepend(html)`**  
  Inserts new children from the given HTML string at the **start** of the widget’s children list.

- **`widget:insert(index, html)`**  
  Inserts new children from the given HTML string at the **specified position** (`index`) inside the widget’s children list.  
  - `index` is **1-based** (1 = first child, 2 = second, etc.).

**Example**
```lua
local container = controller:findWidget("#content")

-- Append to the end
container:append("<label>New Label at the End</label>")

-- Prepend to the beginning
container:prepend("<label>New Label at the Top</label>")

-- Insert at a specific position
container:insert(2, "<label>Inserted at position 2</label>")
```

---

## ⚠️ Notes
- The system is **inspired by CSS/HTML** but does not replicate browsers 1:1.  
- Some properties have simplified calculations.  
- Attributes with `*` (`*value`, `*if`), the event system, `querySelector`, and OTML integration are **custom extensions** for Lua and this UI framework.  