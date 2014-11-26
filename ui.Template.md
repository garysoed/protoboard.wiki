# ui.Template






Contains a handlebars js template. When this element is created, it will process the handlebars
js template within it and replace itself with the processed templates. To pass in variables into
the template, add `data-<name>="<var>"` attributes to the element, where `name` is the key to be
used in the template, and var is the property name accessible globally.

This class also registers a `{{#pb-copy <n>}}` block helper. This copies the inner block n times.

## Constructor
#### ui.Template()




## Methods
### register

```javascript
static register(!Document currentDoc, !Handlebars handlebars_ref)
```

Registers `pb-u-template` to the document.

<table><tr><td colspan="1">currentDoc</td><td>!<code>Document</code></td><td>The document object to register the element to.</td></tr>
<tr><td colspan="1">handlebars_ref</td><td>!<code>Handlebars</code></td><td>Reference to the Handlebars library.</td></tr></table>


---
