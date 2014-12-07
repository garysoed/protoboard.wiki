# region.Deck


**Extends**: [[<code>region.Region</code>|region.Region]]



Represents a collection of items that can be sorted. To use this, create a `pb-r-deck` element.
Any child elements of this class are considered to be in the deck.

## Constructor
#### region.Deck()





## Methods
### shuffle

```javascript
shuffle()
```

Shuffles the children of this element.




---
### register

```javascript
static register(!Document currentDoc, !Element deckTemplate)
```

Registers `pb-r-deck` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr>
<tr><td colspan="1">deckTemplate</td><td>!<code>Element</code></td><td>The template for the `pb-r-deck`'s element shadow DOM.</td></tr></table>


---
