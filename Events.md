# Events
**static**





Utility class to register / unregister events easily.


<table><tr><td colspan="1">element</td><td>!<code>Element</code></td><td>Element to operate on.</td></tr>
<tr><td colspan="1">scope</td><td>!<code>Object</code></td><td>Scope of the registered events.</td></tr></table>



## Methods
### isRegistered

```javascript
Boolean isRegistered(String eventName, Function= handler)
```



<table><tr><td colspan="1">eventName</td><td><code>String</code></td><td>Name of the event to be checked.</td></tr>
<tr><td colspan="1">handler</td><td><code>Function</code>=</td><td>The function to be checked.</td></tr></table>

**returns** <code>Boolean</code>: If handler is given, true iff the handler is registered to the given event
    name. Otherwise, true iff there is a handler registered to the event.

---
### register

```javascript
Events register(String eventName, !Function handler)
```

Registers the given handler to the given event.

<table><tr><td colspan="1">eventName</td><td><code>String</code></td><td>Name of event to listen to.</td></tr>
<tr><td colspan="1">handler</td><td>!<code>Function</code></td><td>Handler to be called for the given event.</td></tr></table>

**returns** [[<code>Events</code>|Events]]: The Events object for chaining.

---
### of

```javascript
static !Events of(!Element element, !Object scope)
```

Creates an Events object that operates on the given element with the given scope.

<table><tr><td colspan="1">element</td><td>!<code>Element</code></td><td>The element to operate on.</td></tr>
<tr><td colspan="1">scope</td><td>!<code>Object</code></td><td>Scope of the registered events.</td></tr></table>

**returns** ![[<code>Events</code>|Events]]: Chainable Events object.

---
