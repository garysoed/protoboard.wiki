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
### register

```javascript
register(!Element el)
```

Registers the handlers for this ability to the given element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to register the ability to.</td></tr></table>


---
### \_\_unregister\_\_

```javascript
__unregister__(!Element el)
```

Unregisters the handlers for this ability from the given element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to unregister the ability from.</td></tr></table>


---
### trigger

```javascript
trigger(!Element el, !Event event)
```

Drop the last dragged element on the given element

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to drop the dragged element into.</td></tr><tr><td colspan="1">event</td><td>!<code>Event</code></td><td>Event object that triggered the call.</td></tr></table>


---
