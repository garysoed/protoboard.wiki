# Utils
**Static**





Various miscellaneous utilities.





## Methods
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
