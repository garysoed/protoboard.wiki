# component.Token


**extends**: [[<code>component.Component</code>|component.Component]]



A simple movable component with only one state. Examples of token:
- Chess piece
- Cubes
- Damage marker

To use this, create a `pb-c-token` element with one child element. This child element will be
displayed as the token.

```javascript
new component.Token()
```





## Methods
### register

```javascript
static register(!Document currentDoc, !Element tokenTemplate)
```

Registers `pb-c-token` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr><tr><td colspan="1">tokenTemplate</td><td>!<code>Element</code></td><td>The template for the `pb-c-token`'s shadow DOM.</td></tr></table>


---
