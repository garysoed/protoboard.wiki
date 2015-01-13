# ability.Shuffleable


**extends**: [[<code>ability.Ability</code>|ability.Ability]]



Provides decorator to make the component be able to shuffle the child elements.

```javascript
new ability.Shuffleable(Boolean= defaultEnabled)
```

<table><tr><td colspan="1">defaultEnabled</td><td><code>Boolean</code>=</td><td>True iff this ability should be enabled by default. Defaults    to true.</td></tr></table>

## Attributes
<table>
<tr>
<td><code>pb-shuffleable</code></td>
<td>Set to true to enable this element to be shuffleable.</td>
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

Shuffles the children of the given element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element whose children should be shuffled.</td></tr></table>


---
