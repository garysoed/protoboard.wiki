# ability.Ability




**subclasses**: [[<code>ability.Contextable</code>|ability.Contextable]] [[<code>ability.Draggable</code>|ability.Draggable]] [[<code>ability.Droppable</code>|ability.Droppable]] [[<code>ability.Rotateable</code>|ability.Rotateable]] [[<code>ability.Shuffleable</code>|ability.Shuffleable]] [[<code>ability.Toggleable</code>|ability.Toggleable]] [[<code>ability.Triggerable</code>|ability.Triggerable]]

Base class for all abilities. Any abilities must extend this class and implement the methods
in this class.

```javascript
new ability.Ability()
```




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
attributeChangedCallback(!Element el, String name, Object oldValue, Object newValue)
```

Called when an attribute was changed.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element whose attribute was changed.</td></tr><tr><td colspan="1">name</td><td><code>String</code></td><td>The name of the attribute that was changed.</td></tr><tr><td colspan="1">oldValue</td><td><code>Object</code></td><td>The old value of the attribute.</td></tr><tr><td colspan="1">newValue</td><td><code>Object</code></td><td>The new value of the attribute.</td></tr></table>


---
### attachedCallback

```javascript
attachedCallback(!Element el)
```

Called when the element is attached to the document.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element that was attached.</td></tr></table>


---
### detachedCallback

```javascript
detachedCallback(!Element el)
```

Called when the element is detached from the document.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element that was detached.</td></tr></table>


---
### trigger

```javascript
trigger(!Element el)
```

Triggers the effect of the ability on the given element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to trigger the ability on.</td></tr></table>


---
