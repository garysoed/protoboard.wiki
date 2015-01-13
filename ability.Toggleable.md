# ability.Toggleable


**extends**: [[<code>ability.Ability</code>|ability.Ability]]



Provides decorator to make an element toggleable between two states.

```javascript
new ability.Toggleable(Boolean defaultEnabled, Boolean defaultShowFront)
```

<table><tr><td colspan="1">defaultEnabled</td><td><code>Boolean</code></td><td>True iff the element registered to this ability will have    this ability enabled by default.</td></tr><tr><td colspan="1">defaultShowFront</td><td><code>Boolean</code></td><td>True iff the element registered to this ability will    show the front side by default.</td></tr></table>

## Attributes
<table>
<tr>
<td><code>pb-toggleable</code></td>
<td>Set to true to make this element toggleable.</td>
</tr>
<tr>
<td><code>pb-showfront</code></td>
<td>Set to true to show the front side of the element, however front is defined.</td>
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
### trigger

```javascript
trigger(!Element el)
```

Toggles the state of the element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>Element to toggle the state of.</td></tr></table>


---
