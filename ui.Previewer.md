# ui.Previewer


**extends**: [[<code>PbElement</code>|PbElement]]



Element that displays the innerHTML of the `pb-u-preview` of element currently being hovered 
over. This works in tandem with [[ui.Preview|ui.Preview]] and 
[[service.Preview|service.Preview]].

```javascript
new ui.Previewer()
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
static register(!Document currentDoc, !Element previewerTemplate)
```

Registers `pb-u-previewer` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr><tr><td colspan="1">previewerTemplate</td><td>!<code>Element</code></td><td>The template for the <code>pb-u-previewer</code>'s element    shadow DOM.</td></tr></table>


---
