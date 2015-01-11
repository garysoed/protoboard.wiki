# ability.Rotateable


**Extends**: [[<code>ability.Ability</code>|ability.Ability]]



Makes the component rotateable. This adds a transform rotateZ CSS rule to the component.

## Constructor
#### ability.Rotateable(<code>Array.</code>&lt;<code>number</code&gt;> defaultOrientations, <code>Number</code> defaultIndex)

<table><tr><td colspan="1">defaultOrientations</td><td><code>Array.</code>&lt;<code>number</code&gt;></td><td>Array of default orientations, in degrees.</td></tr>
<tr><td colspan="1">defaultIndex</td><td><code>Number</code></td><td>The index of the default orientation.</td></tr></table>

## Attributes
<table>
<tr>
<td><code>name</code></td>
<td>The name of the ability.</td>
</tr>
</table>


## Methods
### \_\_setOrientationIndex\_\_

```javascript
__setOrientationIndex__(!Element el, Number index)
```

Sets the orientation index of the given element to the given value. This only updates
the pb-orientation-index attribute value.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The Element to set the orientation index of.</td></tr>
<tr><td colspan="1">index</td><td><code>Number</code></td><td>The orientation index to set to</td></tr></table>


---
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

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element whose attribute was changed.</td></tr>
<tr><td colspan="1">name</td><td><code>String</code></td><td>Name of the attribute that was changed.</td></tr>
<tr><td colspan="1">oldValue</td><td><code>String</code></td><td>Old value of the changed attribute.</td></tr>
<tr><td colspan="1">newValue</td><td><code>String</code></td><td>New value of the changed attribute.</td></tr></table>


---
### trigger

```javascript
trigger(!Element el)
```

Change the orientation of the element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to trigger the ability on.</td></tr></table>


---
