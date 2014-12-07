# Utils
**Static**





Various miscellaneous utilities.






## Methods
### extractTemplate

```javascript
!Node extractTemplate(String templateQuery, !Document doc)
```

Extracts the given template from the given document.

<table><tr><td colspan="1">templateQuery</td><td><code>String</code></td><td>The query used to obtain the template.</td></tr>
<tr><td colspan="1">doc</td><td>!<code>Document</code></td><td>The document object to obtain the template from.</td></tr></table>

**returns** !<code>Node</code>: The node in the template.

---
### nonNullFn

```javascript
!Function nonNullFn(!Object scope, String name)
```

Returns the referenced function, or noop function if the referenced function does not exist.

<table><tr><td colspan="1">scope</td><td>!<code>Object</code></td><td>Object containing the referenced function.</td></tr>
<tr><td colspan="1">name</td><td><code>String</code></td><td>Name of the function to return.</td></tr></table>

**returns** !<code>Function</code>: The referenced function, or noop function if the referenced function does
    not exist.

---
### observe

```javascript
Function observe(!Object object, String|null property, Function handler)
```

Observes the given property on the given object.

<table><tr><td colspan="1">object</td><td>!<code>Object</code></td><td>Object to observe changes to.</td></tr>
<tr><td colspan="1">property</td><td><code>String</code>|<code>null</code></td><td>The property name to listen to, or null to listen to all 
    properties.</td></tr>
<tr><td colspan="1">handler</td><td><code>Function</code></td><td>Handler called when a property has changed. The handler accepts 3
    arguments: property name, change type, and the old value of the property.</td></tr></table>

**returns** <code>Function</code>: The handler used to unobserve the object.

---
### waitFor

```javascript
waitFor(!Object object, String property, * condition)
```

Returns a Promise that waits for the given property of the given object to fulfill the given 
condition.

<table><tr><td colspan="1">object</td><td>!<code>Object</code></td><td>Object containing the property to wait for.</td></tr>
<tr><td colspan="1">property</td><td><code>String</code></td><td>The name of the property to wait for.</td></tr>
<tr><td colspan="1">condition</td><td><code>*</code></td><td>If Function, this method will call the function with the property value
    and will wait for the function to return true. Otherwise, this will wait for the property
    to match this.</td></tr></table>


---
### makeGlobal

```javascript
makeGlobal(String namespace, Object= target)
```

Makes the given target to be globally available.

<table><tr><td colspan="1">namespace</td><td><code>String</code></td><td>The namespace of the target. This should be separated by '.'.</td></tr>
<tr><td colspan="1">target</td><td><code>Object</code>=</td><td>The target object to be made globally available.</td></tr></table>


---
