# service.Context
**Static**





Service that manages the context menu in the app.




## Properties
<table>
<tr>
<td>EventType</td>
<td><code>{Object}</code></td>
<td>Event types fired by the service</td>
</tr>
<tr>
<td>EventType.SWITCHED</td>
<td><code>string</code></td>
<td>Event type fired when the context menu that is opened has switched</td>
</tr>
</table>

## Methods
### setActive

```javascript
setActive(Object active)
```

Sets the given element as the currently active context menu.

<table><tr><td colspan="1">active</td><td><code>Object</code></td><td>The currently active context menu.</td></tr></table>


---
### getActive

```javascript
Object getActive()
```





**returns** <code>Object</code>: The currently active context menu, if any.

---
