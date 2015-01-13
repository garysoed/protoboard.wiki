# region.Region


**extends**: <code>HTMLElement</code>

**subclasses**: [[<code>region.Bag</code>|region.Bag]] [[<code>region.Deck</code>|region.Deck]] [[<code>region.Rect</code>|region.Rect]]

Base class of all regions. All regions are drop targets.

```javascript
new region.Region()
```



## Attributes
<table>
<tr>
<td><code>pb-droppable</code></td>
<td>If set to true, this will be droppable for any kind of elements.
If set to false, this will not be droppable.
Otherwise, the string will be treated as a selector for elements that can be dropped into this
element.</td>
</tr>
</table>

## Properties
<table>
<tr>
<td>ATTR_DROPPABLE</td>
<td><b>static</b> <code>string</code></td>
<td>Refers to pb-droppable attribute</td>
</tr>
</table>

