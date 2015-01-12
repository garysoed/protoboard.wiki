# Events
**static**





Utility class to register / unregister events easily.


<table><tr><td colspan="1">element</td><td>!<code>Element</code></td><td>Element to operate on.</td></tr>
<tr><td colspan="1">scope</td><td>!<code>Object</code></td><td>Scope of the registered events.</td></tr></table>



## Methods
### listen

```javascript
Events listen(String eventName, !Function handler)
```

Calls addEventListener to the element, registering the given event name and handler.

<table><tr><td colspan="1">eventName</td><td><code>String</code></td><td>Name of the event to register the handler to.</td></tr>
<tr><td colspan="1">handler</td><td>!<code>Function</code></td><td>Handler to be called for the given event.</td></tr></table>

**returns** [[<code>Events</code>|Events]]: The Events object for chaining.

---
### unlisten

```javascript
!Events unlisten(String= eventName, Function= handler)
```

Calls removeEventListener to the element, unregistering the handlers in the scope for the 
element.

- If eventName and handler are given, only the handler listening to that event will be 
  unlistened.
- If only eventName is given, all handlers listening to that event name will be unlistened.
- If nothing is given, all handlers in the scope will be unlistened.

<table><tr><td colspan="1">eventName</td><td><code>String</code>=</td><td>If given, all handlers listening to this event will be     unlistened.</td></tr>
<tr><td colspan="1">handler</td><td><code>Function</code>=</td><td>Handler to unlisten.</td></tr></table>

**returns** ![[<code>Events</code>|Events]]: The Events object for chaining.

---
### hasListener

```javascript
Boolean hasListener(String eventName, Function= handler)
```



<table><tr><td colspan="1">eventName</td><td><code>String</code></td><td>Name of the event to be checked.</td></tr>
<tr><td colspan="1">handler</td><td><code>Function</code>=</td><td>The function to be checked.</td></tr></table>

**returns** <code>Boolean</code>: If handler is given, true iff the handler is listening to the given event
    name. Otherwise, true iff there is a handler registered to the event name.

---
### on

```javascript
Events on(String eventName, !Function handler)
```

Calls jQuery's on method on the element, registering the given event name and handler.

<table><tr><td colspan="1">eventName</td><td><code>String</code></td><td>Name of the event to register the handler to.</td></tr>
<tr><td colspan="1">handler</td><td>!<code>Function</code></td><td>Handler to be called for the given event.</td></tr></table>

**returns** [[<code>Events</code>|Events]]: The Events object for chaining.

---
### unlisten

```javascript
!Events unlisten(String= eventName, Function= handler)
```

Calls jQuery's off method on the element, unregistering the handlers in the scope for the 
element.

- If eventName and handler are given, only the handler listening to that event will be 
  unlistened.
- If only eventName is given, all handlers listening to that event name will be unlistened.
- If nothing is given, all handlers in the scope will be unlistened.

<table><tr><td colspan="1">eventName</td><td><code>String</code>=</td><td>If given, all handlers listening to this event will be     unlistened.</td></tr>
<tr><td colspan="1">handler</td><td><code>Function</code>=</td><td>Handler to unlisten.</td></tr></table>

**returns** ![[<code>Events</code>|Events]]: The Events object for chaining.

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
