# ui.Preview


**extends**: [[<code>PbElement</code>|PbElement]]



Class that contains a preview if the mouse enters the parent element. This will display
the children element as preview.

```html
<!-- Hover over the div to show "DETAILS" -->
<div id="hover_over_me">
  <pb-u-preview>
    <div>DETAILS</div>
  </pb-u-preview>
</div>
```

```javascript
new ui.Preview()
```





## Methods
### createdCallback

```javascript
createdCallback()
```

Called when the element is created




---
### attachedCallback

```javascript
attachedCallback()
```

Called when the element is attached to the document.




---
### attachedCallback

```javascript
attachedCallback()
```

Called when the element is detached from the document.




---
### register

```javascript
static register()
```

Registers `pb-u-preview` to the document.




---
