# ui.Context


**Extends**: <code>HTMLElement</code>



A context menu. To use this, add `pb-u-context` as a child of the element you want to attach the
menu to. When you right click on the parent element, the context menu will open.

Each child of the context menu is a menu item.

TODO(gs): Redo this with menu polyfill.

## Constructor
#### ui.Context()





## Methods
### handleContextMenu

```javascript
handleContextMenu(!Event event)
```

Handles context menu on the parent element.

<table><tr><td colspan="1">event</td><td>!<code>Event</code></td><td>The event object.</td></tr></table>


---
### handleClick

```javascript
handleClick(!Event event)
```

Handles click event in a document.

<table><tr><td colspan="1">event</td><td>!<code>Event</code></td><td>The event object</td></tr></table>


---
### show

```javascript
show(Number mouseX, Number mouseY)
```

Displays the context menu at the specified coordinate. The menu will position its anchor so it
the menu doesn't go off screen.

<table><tr><td colspan="1">mouseX</td><td><code>Number</code></td><td>The X coordinate to display the menu on.</td></tr>
<tr><td colspan="1">mouseY</td><td><code>Number</code></td><td>The Y coordinate to display the menu on.</td></tr></table>


---
### hide

```javascript
hide()
```

Hides the context menu.




---
### register

```javascript
static register(!Document currentDoc, !Element contextTemplate)
```

Registers `pb-u-context` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr>
<tr><td colspan="1">contextTemplate</td><td>!<code>Element</code></td><td>The template for the `pb-u-context`'s element shadow DOM.</td></tr></table>


---
