# ability.Droppable


**extends**: [[<code>ability.Ability</code>|ability.Ability]]



Provides decorator to make an element be a drop target for drag and drop.

```javascript
new ability.Droppable(Boolean defaultValue)
```

<table><tr><td colspan="1">defaultValue</td><td><code>Boolean</code></td><td>True iff the ability should be enabled.</td></tr></table>

## Attributes
<table>
<tr>
<td><code>pb-droppable</code></td>
<td>Set to true to make it possible to drop elements into this element.</td>
</tr>
</table>

## Properties
<table>
<tr>
<td>name</td>
<td><code>string</code></td>
<td><b>readonly</b> The name of the ability. This is used as an ID to refer to the registered abilities.</td>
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
