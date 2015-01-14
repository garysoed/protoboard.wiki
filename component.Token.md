# component.Token


**extends**: [[<code>component.Component</code>|component.Component]]



A simple movable component with only one state. Examples of token:
- Chess piece
- Cubes
- Damage marker

To use this, create a `pb-c-token` element with one child element. This child element will be
displayed as the token.

```html
<!-- Example: A square token -->
<pb-c-token>
  <div style="background: red; width: 50px; height: 50px;"></div>
<pb-c-token>
```

Supported abilities:
- [[Draggable|ability.Draggable]]: Default enabled.

```javascript
new component.Token()
```





## Methods
### createdCallback

```javascript
createdCallback()
```

Called when the element is created.




---
### register

```javascript
static register(!Document currentDoc, !Element tokenTemplate)
```

Registers `pb-c-token` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr><tr><td colspan="1">tokenTemplate</td><td>!<code>Element</code></td><td>The template for the <code>pb-c-token</code>'s shadow DOM.</td></tr></table>


---
