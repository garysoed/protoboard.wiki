# surface.RectGrid


**extends**: [[<code>PbElement</code>|PbElement]]



A surface that lays out its components in a grid. To use this, add attributes `pb-row` and
`pb-col` to the element `pb-s-rectgrid`. These are the number of rows and columns in the grid.

Add the contents of the grid as children of this element. Use `pb-row` and `pb-col` attributes on
them to indicate their positions in the grid.

```javascript
new surface.RectGrid()
```





## Methods
### createdCallback

```javascript
createdCallback()
```

Called when the element is created




---
### attachedCallback

```javascript
attachedCallback()
```

Called when the element is attached to the document.




---
### get

```javascript
HTMLElement|null get(Number row, Number col)
```

Returns the element at the given row and column, or null if not found.

<table><tr><td colspan="1">row</td><td><code>Number</code></td><td>The row index of the element to be returned.</td></tr><tr><td colspan="1">col</td><td><code>Number</code></td><td>The col index of the element to be returned.</td></tr></table>

**returns** <code>HTMLElement</code>|<code>null</code>: The HTML element at the given row and col, or null if not
    found.

---
### register

```javascript
static register(!Document currentDoc, !Object gridTemplates)
```

Registers `pb-s-rectgrid` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr><tr><td colspan="2">gridTemplates</td><td>!<code>Object</code></td><td>Object containing template for the `pb-s-rectgrid`'s element     shadow DOM.</td></tr><tr><td></td><td colspan="1">main</td><td>!<code>Element</code></td><td>The main template for the element.</td></tr><tr><td></td><td colspan="1">row</td><td>!<code>Element</code></td><td>The template for every row in the grid.</td></tr><tr><td></td><td colspan="1">col</td><td>!<code>Element</code></td><td>The template for every column in the grid.</td></tr></table>


---
