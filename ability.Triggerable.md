# ability.Triggerable


**extends**: [[<code>ability.Ability</code>|ability.Ability]]



Provides triggers to abilities supported by the app. Normally you don't need to register this to
the app. [[ability.Abilities|ability.Abilities]] should do this for you.

To use this class, add the trigger as an attribute name, and the name of the ability as its 
value.

Supported triggers:
- `pb-click`: Triggers when the element is clicked.
- `pb-dblclick`: Triggers when the element is double clicked.

```javascript
new ability.Triggerable(Object= defaultValue, Array.<ability.Ability>= knownAbilities)
```

<table><tr><td colspan="1">defaultValue</td><td><code>Object</code>=</td><td>An object with the triggerable type string as the key, and     the triggered ability's name as the value. These keys correspond to the element's     attributes. Defaults to empty object.</td></tr><tr><td colspan="1">knownAbilities</td><td><code>Array.</code>&lt;[[<code>ability.Ability</code>|ability.Ability]]&gt;=</td><td>A list of known abilities. This is used     when the element's attribute value is changed. Defaults to empty array.</td></tr></table>

## Attributes
<table>
<tr>
<td><code>pb-click</code></td>
<td>Triggers when the element is clicked.</td>
</tr>
<tr>
<td><code>pb-dblclick</code></td>
<td>Triggers when the element is double clicked.</td>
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
