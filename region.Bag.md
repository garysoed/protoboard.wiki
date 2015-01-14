# region.Bag


**extends**: [[<code>region.Region</code>|region.Region]]



A collection of components. You cannot see the component until you drag one out of it.

To make a bag, create a `pb-r-bag` element. You can override the content of the placeholder by
creating a child element with a `pb-placeholder-content` attribute. This element will be used for
the placeholder content.

```html
<!-- Example: Create a bag with a place holder token displaying "SECRET!!" -->
<pb-r-bag>
  <div pb-placeholder-content>SECRET!!</div>
</pb-r-bag>
```

Supported abilitie:
- [[Droppable|ability.Droppable]]: Default enabled.

```javascript
new region.Bag()
```





## Methods
### createdCallback

```javascript
createdCallback()
```

Called when the element is created.




---
### attachedCallback

```javascript
attachedCallback()
```

Called when the element is attached to the document.




---
### detachedCallback

```javascript
detachedCallback()
```

Called when the element is detached from the document.




---
### attributeChangedCallback

```javascript
attributeChangedCallback(String name, String oldValue, String newValue)
```

Called when the element's attribute has changed

<table><tr><td colspan="1">name</td><td><code>String</code></td><td>The name of the changed attribute.</td></tr><tr><td colspan="1">oldValue</td><td><code>String</code></td><td>The old value of the attribute.</td></tr><tr><td colspan="1">newValue</td><td><code>String</code></td><td>The new value of the attribute.</td></tr></table>


---
### register

```javascript
static register(!Document currentDoc, !Element bagTemplate)
```

Registers `pb-r-bag` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr><tr><td colspan="1">bagTemplate</td><td>!<code>Element</code></td><td>The template for the <code>pb-r-bag</code>'s element DOM.</td></tr></table>


---
