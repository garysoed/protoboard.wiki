# region.Bank


**Extends**: [[<code>region.Region</code>|region.Region]]



A generic collection of items. To use this, create a `pb-r-bank` element. Set the size of the 
element by CSS selector: `pb-r-bank::shadow #root`. Any children of this element are considered 
in the bank.

Only the last child will be visible.

## Constructor
#### region.Bank()





## Methods
### distribute

```javascript
distribute()
```

Begins the distribute process.




---
### next

```javascript
Element next()
```





**returns** <code>Element</code>: The first child of the element.

---
### register

```javascript
static register(!Document currentDoc, !Element bankTemplate)
```

Registers `pb-r-bank` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr>
<tr><td colspan="1">bankTemplate</td><td>!<code>Element</code></td><td>The template for the `pb-r-bank`'s element shadow DOM.</td></tr></table>


---
