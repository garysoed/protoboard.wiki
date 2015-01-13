# ability.Contextable


**extends**: [[<code>ability.Ability</code>|ability.Ability]]



Provides decorator to show context menu on an element. To use this, pass a configuration object
into the constructor. The configuration object determines the structure of the menu. The key of
the object is the label to be shown on the menu. The value can be any of the following:
- [[ability.Ability|ability.Ability]] object: This will display the label as a menu item which 
  triggers the ability when clicked.
- `undefined`: This will display a horizontal line. The label's value is ignored.
- Configuration object: This will use the label as a menu item to open a submenu specified by the
  given configuration.

TODO(gs): Maybe change the config to take an array of objects?

```javascript
new ability.Contextable(Object config)
```

<table><tr><td colspan="1">config</td><td><code>Object</code></td><td>The configuration object to describe the menu. See the class'   description for this.</td></tr></table>


## Properties
<table>
<tr>
<td>name</td>
<td><code>string</code></td>
<td><b>readonly</b> Name of the ability.</td>
</tr>
</table>

## Methods
### setDefaultValue

```javascript
setDefaultValue(!Element el)
```

Creates the context menu and append it to the element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element whose default value should be set.</td></tr></table>


---
