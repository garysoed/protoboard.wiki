# ability.Triggerable


**Extends**: [[<code>ability.Ability</code>|ability.Ability]]



Provides triggers to abilities supported by the app. Normally you don't need to register this to
the app. [[ability.Abilities|ability.Abilities]] should do this for you.

To use this class, add the trigger as an attribute name, and the name of the ability as its 
value.

Supported triggers:
- `pb-click`: Triggers when the element is clicked.
- `pb-dblclick`: Triggers when the element is double clicked.

## Constructor
#### ability.Triggerable(<code>Object</code>= defaultValue, <code>Array.</code>&lt;[[<code>ability.Ability</code>|ability.Ability]]&gt;= knownAbilities)

<table><tr><td colspan="1">defaultValue</td><td><code>Object</code>=</td><td>An object with the triggerable type string as the key, and 
    the triggered ability's name as the value. These keys correspond to the element's 
    attributes. Defaults to empty object.</td></tr>
<tr><td colspan="1">knownAbilities</td><td><code>Array.</code>&lt;[[<code>ability.Ability</code>|ability.Ability]]&gt;=</td><td>A list of known abilities. This is used 
    when the element's attribute value is changed. Defaults to empty array.</td></tr></table>

## Attributes
<table>
<tr>
<td><code>name</code></td>
<td>The name of the ability.</td>
</tr>
<tr>
<td><code>pb-click</code></td>
<td>Triggers when the element is clicked.</td>
</tr>
<tr>
<td><code>pb-dblclick</code></td>
<td>Triggers when the element is double clicked.</td>
</tr>
</table>


## Methods
### \_\_getEvent\_\_

```javascript
String __getEvent__(ability.Triggerable.TYPES triggerType)
```

Returns the event associated with the trigger type.

<table><tr><td colspan="1">triggerType</td><td><code>ability.Triggerable.TYPES</code></td><td>The type of trigger whose event should be 
    returned.</td></tr></table>

**returns** <code>String</code>: The event related to the trigger type.

---
### \_\_getTriggers\_\_

```javascript
Object __getTriggers__(!Element el)
```

Returns the triggers registered to the given element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to return the registered triggers from.</td></tr></table>

**returns** <code>Object</code>: Object with key being the trigger type, and the value being the ability that
    is triggered by the key.

---
### \_\_isRegistered\_\_

```javascript
Boolean __isRegistered__(!Element el, !ability.Triggerable.TYPES triggerType, String abilityName)
```

Returns if the element is registered with the given ability.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to check.</td></tr>
<tr><td colspan="1">triggerType</td><td>!<code>ability.Triggerable.TYPES</code></td><td>The type of trigger to check.</td></tr>
<tr><td colspan="1">abilityName</td><td><code>String</code></td><td>The name of ability to check.</td></tr></table>

**returns** <code>Boolean</code>: True iff the element is registered to trigger the given ability name on the
    given trigger type.

---
### \_\_register\_\_

```javascript
__register__(!Element el, !ability.Triggerable.TYPES triggerType, ability.Ability ability)
```

Registers the given element to trigger the given ability.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to register.</td></tr>
<tr><td colspan="1">triggerType</td><td>!<code>ability.Triggerable.TYPES</code></td><td>The type of trigger to register.</td></tr>
<tr><td colspan="1">ability</td><td>[[<code>ability.Ability</code>|ability.Ability]]</td><td>The ability to register.</td></tr></table>


---
### \_\_unregister\_\_

```javascript
__unregister__(!Element el, !ability.Triggerable.TYPES triggerType)
```

Unregisters the given trigger type from the element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to unregister from.</td></tr>
<tr><td colspan="1">triggerType</td><td>!<code>ability.Triggerable.TYPES</code></td><td>The type of trigger to unregister.</td></tr></table>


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
