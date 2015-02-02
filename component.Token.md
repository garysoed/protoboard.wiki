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
