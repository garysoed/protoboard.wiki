# ability.Abilities
**static**



Entry point to add any abilities to custom elements. Note that this only works on custom
elements.






## Methods
### config

```javascript
static config(!Function ctor, !Map.<string, ability.Ability> cfg, Array.<ability.Ability> contextual, ability.Ability ...abilities)
```

Configures the given constructor to add abilities. This only works if the constructor is used
for custom elements.

Look at other classes in ability module to see what are supported.

<table><tr><td colspan="1">ctor</td><td>!<code>Function</code></td><td>Constructor of the element to add the abilities to.</td></tr>
<tr><td colspan="1">cfg</td><td>!<code>Map.</code>&lt;<code>string</code>, [[<code>ability.Ability</code>|ability.Ability]]&gt;</td><td>Map with the trigger type as the key, and ability
   to be triggered as the value.</td></tr>
<tr><td colspan="1">contextual</td><td><code>Array.</code>&lt;[[<code>ability.Ability</code>|ability.Ability]]&gt;</td><td>Array of abilities to show on the context menu.</td></tr>
<tr><td colspan="1">...abilities</td><td>[[<code>ability.Ability</code>|ability.Ability]]</td><td>Other abilities to register.</td></tr></table>


---
