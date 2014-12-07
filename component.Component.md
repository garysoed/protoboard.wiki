# component.Component


**Extends**: [[<code>PbElement</code>|PbElement]]

**Subclasses**: [[<code>component.Card</code>|component.Card]] [[<code>component.Token</code>|component.Token]]

Base class for all components. Classes extending this should call 
[[#config|component.Component#config]] at the end of `createdCallback`.

## Constructor
#### component.Component()



## Attributes
<table>
<tr>
<td><code>pb-draggable</code></td>
<td>Set to true to make this element draggable.</td>
</tr>
</table>

## Properties
<table>
<tr>
<td>ATTR_DRAGGABLE</td>
<td><b>Static</b> <code>{string}</code></td>
<td>Refers to pb-draggable attribute.</td>
</tr>
</table>

## Methods
### config

```javascript
config()
```

Configures the component by reading from the attributes.




---
