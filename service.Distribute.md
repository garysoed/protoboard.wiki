# service.Distribute
**static**





Service that manages the distributing action.





## Properties
<table>
<tr>
<td>EventType.BEGIN</td>
<td><code>string</code></td>
<td>Event type dispatched when the distribution is starting.</td>
</tr>
<tr>
<td>EventType.END</td>
<td><code>string</code></td>
<td>Event type dispatched when the distribution is ending.</td>
</tr>
</table>

## Methods
### begin

```javascript
begin(!Element distributeSource)
```

Starts the distribution action.

<table><tr><td colspan="1">distributeSource</td><td>!<code>Element</code></td><td>Source to distribute the elements from.</td></tr></table>


---
### end

```javascript
end()
```

Ends the distribution process.




---
### isActive

```javascript
Boolean isActive()
```





**returns** <code>Boolean</code>: True iff the distribution is active.

---
### next

```javascript
Element next()
```





**returns** <code>Element</code>: The first child of the distribution source.

---
