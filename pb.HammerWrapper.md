# pb.HammerWrapper
**Static**





Wrapper around Hammer JS.






## Methods
### \_\_getHammer\_\_

```javascript
!Hammer __getHammer__(!Element el)
```

Creates a new Hammer object, or return a cached one if one already exists.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element associated with the Hammer JS object.</td></tr></table>

**returns** !<code>Hammer</code>: The Hammer JS object.

---
### on

```javascript
on(!Element el, String gestureType, !Function handler)
```

Registers the given gesture to the given element and handler.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element to register.</td></tr>
<tr><td colspan="1">gestureType</td><td><code>String</code></td><td>The type of Hammer JS gesture to register.</td></tr>
<tr><td colspan="1">handler</td><td>!<code>Function</code></td><td>The handler function to register.</td></tr></table>


---
### off

```javascript
off(!Element el, String gestureType, !Function handler)
```

Unregisters the given gesture from the given element and handler.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>Element to unregister from.</td></tr>
<tr><td colspan="1">gestureType</td><td><code>String</code></td><td>Type of Hammer JS gesture to register.</td></tr>
<tr><td colspan="1">handler</td><td>!<code>Function</code></td><td>The handler function to unregister.</td></tr></table>


---
