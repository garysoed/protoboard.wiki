# component.Component


**Extends**: [[<code>PbElement</code>|PbElement]]

**Subclasses**: [[<code>component.Card</code>|component.Card]] [[<code>component.Token</code>|component.Token]]

Base class for all components. Classes extending this should call 
[[#config|component.Component#config]] at the end of `createdCallback`.

To make a component draggable, user must have an HTML element with a draggable attribute set to
true as a child of this element.

## Constructor
#### component.Component()




## Methods
### config

```javascript
config(!Object config)
```

Configures the component.

<table><tr><td colspan="2">config</td><td>!<code>Object</code></td><td>Configuration used to configure the behavior of this component.</td></tr><tr><td></td><td colspan="1">draggable</td><td><code>Boolean</code></td><td>True iff the component should be draggable.</td></tr></table>


---
