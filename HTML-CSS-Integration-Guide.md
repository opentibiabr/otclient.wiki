# HTML/CSS Properties and Events Documentation for the Widget System

This system interprets HTML/CSS and converts them into **widgets**.  
It is inspired by browser behavior but includes simplifications and custom extensions for integration with **Lua scripts** and **OTML styles**.

---

## 📐 Standard Structure for Screens

Every HTML file used in the engine must have its content wrapped inside the **root `<html>` tag**.  
This defines the widget tree root for that screen/module.

### Example
```html
<style>
    .content {
        background-color: rgb(84, 36, 36);
        width: 200px;
        height: 200px;
        text-align: center;
        align-items: center;
        font-size: 15;
        border: 1 chocolate;
    }
</style>

<script type="text">
  self.welcomeMsg = 'Welcome to OTC'
</script>

<html>
<div class="content">{{self.welcomeMsg}}</div>

</html>
```

### Preview
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/a06a7f21-e05c-4b8e-b946-f9d3dfba5e8b" />


### Notes
- Use `<style>` for CSS definitions specific to the screen.  
- Use `<script>` only for **temporary inline Lua logic** (best practice is to keep logic in the controller).  
- The `<html>` root is **mandatory**, everything rendered must be placed inside it.  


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
- **Supported:** `block`, `inline`, `inline-block`, `none`.
- **Behavior:** Controls line breaking, full-width blocks, and layout containers.

### `visibility`
- **Supported:** `visible`, `hidden`
- **Behavior:**
  - `visible`: the element appears normally.
  - `hidden`: the element **becomes invisible**, but **still takes up layout space**.

⚠️ **Difference vs. `display: none;`**  
- `visibility: hidden` → the element still **exists in the layout tree** and **reserves its space**, it is only not rendered.  
- `display: none` → the element is **completely removed from the flow/layout**, as if it does not exist, reserving no space.

### `position`
- **Supported:** `static`, `relative`, `absolute`.
- **Behavior:**
  - `static`: default, the element follows the normal flow.
  - `relative`: offsets the element relative to its original position, without removing it from the flow.
  - `absolute`: positions the element relative to the nearest positioned ancestor (or the root).
- ⚠️ **Limitation:** Values like `fixed` and `sticky` are **not supported**.

### `float`
- **Supported:** `left`, `right`, `none`.
- **Behavior:** Floats left/right; siblings wrap accordingly.
- ⚠️ **Difference:** Ignored inside `flex`, `grid`, and `table`.

### `clear`
- **Supported:** `left`, `right`, `both`, `none`.
- **Behavior:** Forces element below preceding floats.

### `width` and `height`
- **Units:** `px`, `%`, `auto`, `fit-content`.
- **Behavior:**
  - `px`: fixed sizes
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

### `overflow`
- **Supported:** `visible`, `hidden`, `clip`, `scroll`
- **Behavior:**
  - `visible`: Draws all children, even if they overflow the parent borders.
  - `hidden`, `clip`: Children that overflow the parent borders are cut off and not displayed.
  - `scroll`: Same as `hidden/clip`, but also shows a **vertical scrollbar** so the user can scroll to see the rest of the children.
- ⚠️ **Current limitation:** Only **vertical scroll** is supported.

### `pointer-events`
- **Supported:** `none`, `auto` (or any value other than `none`)
- **Behavior (standard CSS):**
  - Controls how the element responds to pointer events (mouse, touch, pen).
  - In browsers, it can affect both SVG and HTML elements.  
  - In our engine, we focus on the practical use case: **allowing or blocking mouse interactions**.

---
### 🧭 `placement` (HTML-only)
- **Supported Values:**  
  `auto` *(default)*,  
  `top-left`, `top-right`, `bottom-left`, `bottom-right`,  
  `left-center` / `center-left`,  
  `right-center` / `center-right`,  
  `top-center` / `center-top`,  
  `bottom-center` / `center-bottom`,  
  `center` / `middle`.

- **Behavior:**  
  Defines how the element is positioned relative to its parent container, similar to
  how HTML/CSS handle alignment and positioning.  
  Each value automatically applies anchors to align the element to the corresponding
  side or center of the parent.

- **Examples:**
  ```html
  <div placement="auto"></div>
  <div placement="top-left"></div>
  <div placement="bottom-center"></div>
  <div placement="center"></div>

#### 📝 Notes
- The default `auto` value follows standard HTML/CSS positioning logic for absolute or relative layouts.  
- Other values explicitly anchor the element inside the parent container.  
- This attribute is **exclusive to HTML** — it **cannot be defined or overridden in CSS**.  

---

### 🧱 Table Layout Support

The engine now supports full **HTML table layout**, including proper alignment between `<th>` and `<td>` across header and body sections.

<details>
<summary>View table layout reference</summary>

#### Supported Elements and Display Types
| Element | Display Type |
|----------|---------------|
| `<table>` | `table` |
| `<thead>` | `table-header-group` |
| `<tbody>` | `table-row-group` |
| `<tfoot>` | `table-footer-group` |
| `<tr>` | `table-row` |
| `<td>` | `table-cell` |
| `<th>` | `table-cell` |
| `<colgroup>` | `table-column-group` |
| `<col>` | `table-column` |
| `<caption>` | `table-caption` |

#### Supported CSS and Attributes
- `text-align`, `vertical-align`  
- `width`, `height`, `min-width`, `max-width`  
- `padding`, `margin`, `border`  
- Automatic **fit-content** sizing for rows, columns, and cells  

#### Example
```html
<table>
  <thead>
    <tr><th>Item</th><th>Qty</th><th>Price</th></tr>
  </thead>
  <tbody>
    <tr><td>Sword</td><td>1</td><td>150 gp</td></tr>
    <tr><td>Shield</td><td>1</td><td>120 gp</td></tr>
  </tbody>
</table>
```
</details> 

---

## 📝 Text Expressions (`{{ }}`)

Inside any text content, you can use **double curly braces** `{{ ... }}` to embed Lua expressions.  
When the HTML is parsed, the expression is **evaluated in the controller context** and replaced with its value.

### Example
```html
<div>Name: {{self.player.name}}, Age: {{self.player.age}}</div>
```

If in Lua you have:
```lua
self.player = { name = "Renato", age = 28 }
```

The widget will render as:
```
Name: Renato, Age: 28
```

### Notes
- Expressions are evaluated in the same **Lua context** as attributes and events (`self`, `target`, etc.).
- Useful for **dynamic text binding** without needing an explicit `*text` attribute.
- The evaluation happens at parse time or when the bound value changes.


## 📜 Script Tag Support

The engine also supports the `<script></script>` tag inside HTML files.  
This allows you to run **Lua code directly inside HTML**.

### Example
```html
<script type="text">
    self.player = {
        name = 'Renato',
        age = 37
    }
</script>
```

### Notes
- Not recommended for production code, since it **mixes Lua logic with HTML layout**.  
- Best used for **temporary tests or quick prototypes**.  
- For maintainability, prefer defining logic in your **Lua controller** instead of inline `<script>`.  

## ⭐ Special Attributes with `*` (Lua Bind)

These attributes bind HTML directly to **Lua**.

### Execution vs Assignment

Most `*` attributes (e.g., `*text`, `*if`) are **execution bindings**:  
- They **evaluate** the expression on the right-hand side  
- And **apply it to the widget** (calling setters internally)  

Example:
```html
<label *text="self.title" />
```
This executes `self.title` and sets it as label text (`setText(self.title)`).

---

### `*value` and `*checked`
These two are **assignment bindings**, not execution.  
They behave in the opposite direction: the **element’s value/state** is written back to the Lua variable.

- **`*value`**
  ```html
  <input name="text" *value="self.name" />
  ```
  If the user types **Renato**, the system assigns:
  ```lua
  self.name = "Renato"
  ```

- **`*checked`**
  ```html
  <input type="checkbox" *checked="self.isEnabled" />
  ```
  If the user checks the box, the system assigns:
  ```lua
  self.isEnabled = true
  ```

In other words:  
- `*text`, `*if`, etc. → **Lua → Widget** (execution/assignment to widget)  
- `*value`, `*checked` → **Widget → Lua** (assignment from element to variable)

### `*if`  
- Renders the element **only if the condition is true**.  
- Otherwise, the element **does not exist in the layout** (does not take up space).  

```html
<div *if="self.debugMode">
  Debug Info: {{self.debugData}}
</div>
```

### `*visible`  
- The element **always exists in the layout**.  
- If the condition is false, it becomes **invisible**, but **still takes up space**.  

```html
<!-- Keeps the table cell aligned even when empty -->
<span *visible="self.hasDiscount">
  -{{self.discount}}%
</span>
```

---

### `*for` — Reactive Loop Rendering  

Creates elements **reactively** based on a Lua list.  
When the list is modified (insertion, removal, or update), the HTML is automatically updated without reloading the entire screen.

```html
<div *for="local player in self.players">
  <div class="player-item">
    <uicreature *outfit="{type = player.lookType}" center="true"></uicreature>
    <div class="playerName">{{player.name}}</div>
    <button onclick="self:removePlayer(index)">Remove</button>
  </div>
</div>
```

#### 📘 Behavior
The expression follows this format:
```
*for="local <variable> in <table>"
```
Example:
```
*for="local player in self.players"
```

The inner content is rendered once **for each element in the list**.  
When the list changes, only the affected elements are updated — without rebuilding the entire interface.

#### 🧠 Available variables in context
Inside a `*for` block, you can access:
- `index` → zero-based index

> Variables like `first`, `last`, `even`, and `odd` are **not yet available**, but will be added in future versions.

#### 🪞Alias for index
You can create **aliases** for the index if you wish to rename it:
```html
<div *for="local player in self.players; local i = index">
  <label>Player {{i + 1}}: {{player.name}}</label>
</div>
```

#### ⚙️ Simple example
```html
<div class="list">
  <div *for="local item in self.items" onclick="print('Clicked', item)">
    {{item}}
  </div>
</div>
```

#### 💡 Tip
Perfect for dynamic lists such as inventories, player groups, menus, or rankings.

---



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

| Event Name (HTML)      | Internal Mapping     | Description                                      |
|------------------------|----------------------|--------------------------------------------------|
| **Style & Lifecycle**  |                      |                                                  |
| `onstyleapply`         | `onStyleApply`       | A style is applied                               |
| `ondestroy`            | `onDestroy`          | Widget destroyed                                 |
| `onidchange`           | `onIdChange`         | Widget ID changed                                |
| `onwidthchange`        | `onWidthChange`      | Width changed                                    |
| `onheightchange`       | `onHeightChange`     | Height changed                                   |
| `onresize`             | `onResize`           | Widget resized                                   |
| `onenabled`            | `onEnabled`          | Enabled/disabled changed                         |
| `onpropertychange`     | `onPropertyChange`   | Any property changed                             |
| `ongeometrychange`     | `onGeometryChange`   | Size/position changed                            |
| `onlayoutupdate`       | `onLayoutUpdate`     | Layout updated                                   |
| `oncreate`             | `onCreate`           | Widget created                                   |
| `onsetup`              | `onSetup`            | Widget set up                                    |
| **Focus & Visibility** |                      |                                                  |
| `onfocus`              | `onFocusChange`      | Focus gained/lost                                |
| `onchildfocus`         | `onChildFocusChange` | Child focus changed                              |
| `onhover`              | `onHoverChange`      | Hover state changed                              |
| `onvisibility`         | `onVisibilityChange` | Visibility changed                               |
| **Drag & Drop**        |                      |                                                  |
| `ondragenter`          | `onDragEnter`        | Drag entered                                     |
| `ondragleave`          | `onDragLeave`        | Drag left                                        |
| `ondragmove`           | `onDragMove`         | Dragged over                                     |
| `ondrop`               | `onDrop`             | Dropped                                          |
| **Keyboard**           |                      |                                                  |
| `onkeytext`            | `onKeyText`          | Text input                                       |
| `onkeydown`            | `onKeyDown`          | Key pressed                                      |
| `onkeypress`           | `onKeyPress`         | Key held                                         |
| `onkeyup`              | `onKeyUp`            | Key released                                     |
| `onescape`             | `onEscape`           | Escape pressed                                   |
| **Mouse**              |                      |                                                  |
| `onmousepress`         | `onMousePress`       | Mouse button down                                |
| `onmouserelease`       | `onMouseRelease`     | Mouse button up                                  |
| `onmousemove`          | `onMouseMove`        | Mouse moved                                      |
| `onmousewheel`         | `onMouseWheel`       | Wheel scrolled                                   |
| `onclick`              | `onClick`            | Click                                            |
| `ondoubleclick`        | `onDoubleClick`      | Double click                                     |
| **Text & Fonts**       |                      |                                                  |
| `ontextareaupdate`     | `onTextAreaUpdate`   | Text area updated                                |
| `onfontchange`         | `onFontChange`       | Font changed                                     |
| `ontextchange`         | `onTextChange`       | Text changed                                     |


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
Insert and manage children using **HTML strings** or remove them via **CSS queries**:

- **`widget:append(html)`**  
  Insert children at the **end** of the widget.

- **`widget:prepend(html)`**  
  Insert children at the **start** of the widget.

- **`widget:insert(index, html)`**  
  Insert children at a **specific position** (1-based index).

- **`widget:html(html)`**  
  Sets the widget’s inner content based on an HTML string.  
  This method removes all existing children and inserts the new content, behaving the same way as assigning to `innerHTML` in a browser.

- **`widget:remove(cssQuery)`**  
  **Remove all child elements** matching the given **CSS query selector** (ID, class, type, etc.).

- **`widget:querySelector(cssQuery)`**  
  Returns the **first child widget** (recursively) that matches the given CSS selector.  
  Works exactly like `controller:findWidget`, but restricted to the subtree of the widget.

- **`widget:querySelectorAll(cssQuery)`**  
  Returns **all child widgets** (recursively) that match the given CSS selector.  
  Works exactly like `controller:findWidgets`, but restricted to the subtree of the widget.

**Example**
```lua
local container = controller:findWidget("#content")

-- Append to the end
container:append("<label class='line'>New Label</label>")

-- Find first matching child inside container
local line = container:querySelector(".line")

-- Find all matching children inside container
local allLines = container:querySelectorAll(".line")

-- Remove all <label> children
container:remove("label")
```

---

## ⚠️ Notes
- The engine is **inspired by CSS/HTML**, but not a full browser. Some behaviors are simplified.
- Attributes with `*` (`*value`, `*if`), the event system, `querySelector`, and OTML integration are **custom extensions** of this UI framework.
- Load HTML via `self:loadHtml("<path>")` where `<path>` is the **file name inside the module** (e.g., `questlog.html`).
- Link CSS via `<link href="file.css" />` inside your module HTML.

