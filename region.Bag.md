# region.Bag


**Extends**: [[<code>region.Region</code>|region.Region]]



A generic collection of items. To use this, create a `pb-r-bag` element. Set the size of the 
element by CSS selector: `pb-r-bag::shadow #root`. Any children of this element are considered in
the bag.

## Constructor
#### region.Bag()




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
static register(!Document currentDoc, !Element bagTemplate)
```

Registers `pb-r-bag` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr>
<tr><td colspan="1">bagTemplate</td><td>!<code>Element</code></td><td>The template for the `pb-r-bag`'s element shadow DOM.</td></tr></table>


---
