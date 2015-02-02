# ability.Shuffleable


**extends**: [[<code>ability.Ability</code>|ability.Ability]]



Provides decorator to make the component be able to shuffle the child elements.

```javascript
new ability.Shuffleable()
```



## Attributes
<table>
<tr>
<td><code>pb-shuffleable</code></td>
<td>Set to true to enable this element to be shuffleable.</td>
</tr>
</table>


## Methods
### setDefaultValue

```javascript
setDefaultValue(!Element el)
```

Sets the default value of the given element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element whose default value should be set.</td></tr></table>


---
### trigger

```javascript
trigger(!Element el)
```

Shuffles the children of the given element.

<table><tr><td colspan="1">el</td><td>!<code>Element</code></td><td>The element whose children should be shuffled.</td></tr></table>


---
