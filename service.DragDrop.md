# service.DragDrop
**static**





Service that keeps track of drag and drop.





## Properties
<table>
<tr>
<td>lastDraggedEl</td>
<td><code>Element</code></td>
<td><b>readonly</b> Last element that was dragged.</td>
</tr>
<tr>
<td>offsetX</td>
<td><code>number</code></td>
<td><b>readonly</b> The x offset from the mouse cursor to the top left edge of the element being dragged.</td>
</tr>
<tr>
<td>offsetY</td>
<td><code>number</code></td>
<td><b>readonly</b> The y offset from the mouse cursor to the top left edge of the element being dragged.</td>
</tr>
<tr>
<td>Events.LAST_DRAGGED_EL_CHANGED</td>
<td><code>string</code></td>
<td>Type of event dispatched when the last element that was dragged has changed.</td>
</tr>
</table>

## Methods
### dragStart

```javascript
dragStart(!Element draggedEl, Number offsetX, Number offsetY)
```

Start dragging the given element.

<table><tr><td colspan="1">draggedEl</td><td>!<code>Element</code></td><td>The element that is dragged.</td></tr><tr><td colspan="1">offsetX</td><td><code>Number</code></td><td>The x offset from the mouse cursor to the top left edge of the element    being dragged.</td></tr><tr><td colspan="1">offsetY</td><td><code>Number</code></td><td>The y offset from the mouse cursor to the top left edge of the element    being dragged.</td></tr></table>


---
### dragEnd

```javascript
dragEnd()
```

Ends the drag process.




---
