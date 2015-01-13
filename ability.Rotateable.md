# ability.Rotateable


**extends**: [[<code>ability.Ability</code>|ability.Ability]]



Makes the component rotateable. This adds a transform rotateZ CSS rule to the component.

```javascript
new ability.Rotateable(Array.<number> defaultOrientations, Number defaultIndex)
```

<table><tr><td colspan="1">defaultOrientations</td><td><code>Array.</code>&lt;<code>number</code&gt;></td><td>Array of default orientations, in degrees.</td></tr><tr><td colspan="1">defaultIndex</td><td><code>Number</code></td><td>The index of the default orientation.</td></tr></table>

## Attributes
<table>
<tr>
<td><code>pb-rotateable</code></td>
<td>Set to space separated numbers indicating the orientations, in degrees, that this element can 
take. You can also set this to "true" to use the default set of orientations.</td>
</tr>
<tr>
<td><code>pb-rotateable</code></td>
<td>This is the initial orientation index of the element. Set it to the index of the orientation 
specified in pb-rotateable attribute.</td>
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
### trigger

```javascript
trigger(!Element el)
```

Change the orientation of the element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to trigger the ability on.</td></tr></table>


---
