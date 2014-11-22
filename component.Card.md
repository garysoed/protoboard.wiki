# component.Card


**Extends**: [[<code>component.Component</code>|component.Component]]



A representation of a card. To use this, create a `pb-c-card` element with two child elements:
- One must have a `pb-front` class. This is the front face of the card.
- One must have a `pb-back` class. This is the back face of the card.

By default, the card starts by showing its back. If you want to make it start by showing the 
front face, add `pb-show-front="true"` to the `pb-c-card`.

## Constructor
#### component.Card()




## Methods
### register

```javascript
static register(!Document currentDoc, !Element cardTemplate)
```

Registers `pb-c-card` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr>
<tr><td colspan="1">cardTemplate</td><td>!<code>Element</code></td><td>The template for the `pb-c-card`'s element shadow DOM.</td></tr></table>


---
