# Check
**static**





Utility class to check string values and parse them to different types.

```javascript
// Check that the string is a number, or throw an error if it isn't.
pb.Check('123')
    .isInt()
    .orThrows('not a number'); // returns 123 as a number

// Check that the string is a number, or a boolean, or use a default value.
pb.Check('abc')
    .isInt()
    .isBoolean()
    .orUse(false); // returns false
```






## Methods
### isInt

```javascript
Check isInt(Number= radix)
```

Try to parse the input string as an int with the given radix.

<table><tr><td colspan="1">radix</td><td><code>Number</code>=</td><td>Radix to use to parse the input string. Defaults to 10.</td></tr></table>

**returns** [[<code>Check</code>|Check]]: A new instance of the Check object used for chaining.

---
### isBoolean

```javascript
Check isBoolean()
```

Try to parse the input string as a boolean.



**returns** [[<code>Check</code>|Check]]: A new instance of the Check object used for chaining.

---
### orThrows

```javascript
* orThrows(String= msg)
```

Throws an exception if no parse has been successful.

<table><tr><td colspan="1">msg</td><td><code>String</code>=</td><td>The error message to throw. If not defined, will use an auto generated    one.</td></tr></table>

**returns** <code>*</code>: The first successful parsed value.

---
### orUse

```javascript
* orUse(* backup)
```

Use the given value if no parse attempts have been successful.

<table><tr><td colspan="1">backup</td><td><code>*</code></td><td>Value to use as backup if no parsing has been successful.</td></tr></table>

**returns** <code>*</code>: The first successful parsed value, or the given backup value if no parse attempts
   were successful.

---
