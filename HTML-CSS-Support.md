# HTML/CSS Properties and Events Documentation for the Widget System

This system interprets HTML/CSS and converts them into **widgets**.  
It is inspired by browser behavior but includes simplifications and custom extensions for integration with **Lua scripts**.

---

## 🎨 Supported CSS Properties

### `display`
- **Supported:** `block`, `inline`, `inline-block`, `flex`, `inline-flex`, `grid`, `inline-grid`, `table` (and variants), `none`.
- **Behavior:** Controls whether the element breaks line, takes the full width, or creates a layout container (flex, grid, table).
- ⚠️ **Difference:** Simplified behavior compared to browsers; flex, grid, and table are limited.

### `float`
- **Supported:** `left`, `right`, `none`.
- **Behavior:** Makes the element float left or right, other elements wrap around it.
- ⚠️ **Difference:** Ignored inside `flex`, `grid`, and `table`.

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
- ⚠️ **Difference:** Reduced to basic alignment, not covering all advanced grid/flex cases.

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

### Script context
- `self` → controller (manages the interface).  
- `target` → target widget (the element where the attribute was defined).  

---

## 🖱️ Events (no `*` required)

Events are declared normally, without `*`.

Example:
```html
<input onChange="print(self, target, event.value)">
```

### Available variables
- `self` → controller.  
- `target` → target widget.  
- `event` → event object.  

### `event` structure
- `event.name` → event name.  
- `event.value` → main value (when applicable).  
- Some widgets provide extra fields (`text`, `data`, `checked`, `delta`, etc.).  

---

## 📋 Supported Events

| Event              | Description                                |
|--------------------|--------------------------------------------|
| **Style & Lifecycle** || 
| `onStyleApply`     | Triggered when a style is applied.         |
| `onDestroy`        | Triggered when a widget is destroyed.      |
| `onIdChange`       | When the widget ID changes.                |
| `onWidthChange`    | When width changes.                        |
| `onHeightChange`   | When height changes.                       |
| `onResize`         | When the widget is resized.                |
| `onEnabled`        | When the enabled state changes.            |
| `onPropertyChange` | When a property changes.                   |
| `onGeometryChange` | When geometry (size/position) changes.     |
| `onLayoutUpdate`   | When the layout is updated.                |
| `onCreate`         | When the widget is created.                |
| `onSetup`          | When the widget is set up.                 |
| **Focus & Visibility** || 
| `onFocusChange`    | When focus is gained or lost.              |
| `onChildFocusChange` | When a child gains/loses focus.          |
| `onHoverChange`    | When hover state changes.                  |
| `onVisibilityChange` | When visibility changes.                 |
| **Drag & Drop** || 
| `onDragEnter`      | When an object is dragged into the widget. |
| `onDragLeave`      | When an object leaves the widget.          |
| `onDragMove`       | While dragging inside the widget.          |
| `onDrop`           | When an object is dropped.                 |
| **Keyboard** || 
| `onKeyText`        | When text input occurs.                    |
| `onKeyDown`        | When a key is pressed.                     |
| `onKeyPress`       | When a key is held.                        |
| `onKeyUp`          | When a key is released.                    |
| `onEscape`         | When Escape is pressed.                    |
| **Mouse** || 
| `onMousePress`     | When a mouse button is pressed.            |
| `onMouseRelease`   | When a mouse button is released.           |
| `onMouseMove`      | When the mouse moves.                      |
| `onMouseWheel`     | When the mouse wheel scrolls.              |
| `onClick`          | When the widget is clicked.                |
| `onDoubleClick`    | When the widget is double-clicked.         |
| **Text & Fonts** || 
| `onTextAreaUpdate` | When a text area updates.                  |
| `onFontChange`     | When the font changes.                     |
| `onTextChange`     | When the text changes.                     |

---

## ⚠️ Notes
- The system is **inspired by CSS/HTML** but does not replicate browsers 1:1.  
- Some properties have simplified calculations.  
- Attributes with `*` (`*value`, `*if`) and the event system are **custom extensions** for Lua integration.  