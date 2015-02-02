# ability.Droppable


**extends**: [[<code>ability.Ability</code>|ability.Ability]]



Provides decorator to make an element be a drop target for drag and drop.

```javascript
new ability.Droppable()
```



## Attributes
<table>
<tr>
<td><code>pb-droppable</code></td>
<td>Set to true to make it possible to drop elements into this element.</td>
</tr>
</table>


## Methods
### setDefaultValue

```javascript
setDefaultValue(!Element el)
```

Sets the default value of the given element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element whose default value should be set.</td></tr></table>


---
### attributeChangedCallback

```javascript
attributeChangedCallback(!Element el, String name, String oldValue, String newValue)
```

Handles attribute change.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element whose attribute was changed.</td></tr><tr><td colspan="1">name</td><td><code>String</code></td><td>Name of the attribute that was changed.</td></tr><tr><td colspan="1">oldValue</td><td><code>String</code></td><td>Old value of the changed attribute.</td></tr><tr><td colspan="1">newValue</td><td><code>String</code></td><td>New value of the changed attribute.</td></tr></table>


---
### attachedCallback

```javascript
attachedCallback(!Element el)
```

Handles registration when the element is attached to the document.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element that was attached.</td></tr></table>


---
### detachedCallback

```javascript
detachedCallback(!Element el)
```

Handles unregistration when the element is detached from the document.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element that was detached.</td></tr></table>


---
### getMovedElement

```javascript
!Element getMovedElement(!Element el)
```

Returns the element that will be moved, if the given element were to be dragged and dropped.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element that is dragged.</td></tr></table>

**returns** !<code>Element</code>: The element that will be moved if the given element was dragged and dropped.

---
### trigger

```javascript
trigger(!Element el, !Event event)
```

Drop the last dragged element on the given element

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to drop the dragged element into.</td></tr><tr><td colspan="1">event</td><td>!<code>Event</code></td><td>Event object that triggered the call.</td></tr></table>


---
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
