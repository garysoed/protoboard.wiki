# region.Rect


**extends**: [[<code>region.Region</code>|region.Region]]



An arbitrary rectangular region. You can position elements anywhere in this region.

Supported abilities:
- [[Droppable|ability.Droppable]]: Default enabled. This class uses a custom droppable that 
  positions the element to the mouse's cursor.

```javascript
new region.Rect()
```





## Methods
### trigger

```javascript
trigger(!Element el, !Event event)
```

Drop the last dragged element on the given element

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to drop the dragged element into.</td></tr><tr><td colspan="1">event</td><td>!<code>Event</code></td><td>Event object that triggered the call.</td></tr></table>


---
### register

```javascript
static register(!Document currentDoc, !Element rectTemplate)
```

Registers `pb-r-rect` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr><tr><td colspan="1">rectTemplate</td><td>!<code>Element</code></td><td>The template for the <code>pb-r-rect</code>'s element shadow    DOM.</td></tr></table>


---
