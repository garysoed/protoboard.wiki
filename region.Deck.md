# region.Deck


**extends**: [[<code>region.Region</code>|region.Region]]



Represents a collection of items that can be sorted. To use this, create a `pb-r-deck` element.
Any child elements of this class are considered to be in the deck.

```html
<!-- Example: Deck containing two cards -->
<pb-r-deck>
  <pb-c-card id="card1">
    <div class="pb-front">Front</div>
    <div class="pb-back">Back</div>
  </pb-c-card>
  <pb-c-card id="card2">
    <div class="pb-front">Front</div>
    <div class="pb-back">Back</div>
  </pb-c-card>
</pb-r-deck>
```

Supported abilities:
- [[Droppable|ability.Droppable]]: Default enabled.
- [[Shuffleable|ability.Shuffleable]]: Default enabled on double click.

```javascript
new region.Deck()
```





## Methods
### createdCallback

```javascript
createdCallback()
```

Called when the element is created.




---
### attachedCallback

```javascript
attachedCallback()
```

Called when the element is attached to the document.




---
### detachedCallback

```javascript
detachedCallback()
```

Called when the element is detached from the document.




---
### register

```javascript
static register(!Document currentDoc, !Element deckTemplate)
```

Registers `pb-r-deck` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr><tr><td colspan="1">deckTemplate</td><td>!<code>Element</code></td><td>The template for the <code>pb-r-deck</code>'s element shadow    DOM.</td></tr></table>


---
