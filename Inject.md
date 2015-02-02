# Inject
**static**





Provides dependency injection. The main way to use this is to call the #provide method.

```javascript
Inject.provide('test_Object', function(a, b) {
  return {};
});
```

Each object provided is associated with an binding key. This key is used as argument name for
providing functions. In the example above, the library will inject objects with binding key 'a'
and 'b' to the function. The function needs to return the object that should be provided.

A binding key is namespaced by underscores. This allows you to refer an binding key through
different way. For example, an object with 'a_b_c' can be referred by 'c', 'b_c', or 'a_b_c'.






## Methods
### provide

```javascript
static provide(String key, !Function providerFn)
```

Binds the result of the given function to the given key.

<table><tr><td colspan="1">key</td><td><code>String</code></td><td>The binding key.</td></tr><tr><td colspan="1">providerFn</td><td>!<code>Function</code></td><td>The function that returns the value to be bound.</td></tr></table>


---
### inject

```javascript
static inject(!Function providerFn)
```

Runs the given function with injected values.

<table><tr><td colspan="1">providerFn</td><td>!<code>Function</code></td><td>The function to run.</td></tr></table>


---
### with

```javascript
static !Object with(!Object localValues)
```

Binds additional values for providing a value. These values will only be bound for this 
instance of provider.

<table><tr><td colspan="1">localValues</td><td>!<code>Object</code></td><td>Object whose key is the binding key and value is the value to be   bound to that key.</td></tr></table>

**returns** !<code>Object</code>: Object with the provide function and with function. See documentations on
   those methods.

---
### get

```javascript
static * get(String key)
```



<table><tr><td colspan="1">key</td><td><code>String</code></td><td>The binding key of the value to return.</td></tr></table>

**returns** <code>*</code>: The bound value, or undefined if no values were bound.

---
### getProvider

```javascript
static Inject.Provider getProvider(String key)
```



<table><tr><td colspan="1">key</td><td><code>String</code></td><td>The binding key of the provider to return.</td></tr></table>

**returns** [[<code>Inject.Provider</code>|Inject.Provider]]: The bound provider object, or undefined if no providers were bound.

---
