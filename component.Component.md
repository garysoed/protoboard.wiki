# component.Component


**Extends**: [[<code>PbElement</code>|PbElement]]

**Subclasses**: [[<code>component.Card</code>|component.Card]] [[<code>component.Token</code>|component.Token]]

Base class for all components. Classes extending this should call 
[[#config|component.Component#config]] at the end of `createdCallback`.

## Constructor
#### component.Component()



## Attributes
### pb-draggable
Set to true to make this element draggable.

## Properties
<table>
<tr>
<td>ATTR_DRAGGABLE</td>
<td>**Static** <code>{string}</code></td>
<td>See [[pb-draggable|Component#pb-draggable]]</td>
</tr>
</table>

## Methods
### config

```javascript
config()
```

Configures the component by reading from the attributes.




---
