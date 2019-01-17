Input validation that lets you only enter numbers 0-9, dots and comas.
<br>
<br>
## Usage:

### `HTML File`

```html
<input id="input" oninput="numericValidation (this.id, this.value)">
```
<br>

### `JavaScript Function`

```js
numericValidation = (id, value) => {
    var output = value.match(/[0-9,.]/g).join("");

    var matches = output.match(/([0-9]*[.,])?/g);
    if (matches[0] && matches[1]) {
        output = matches[0] + matches[1].substring(0, matches[1].length - 1);
    }

    document.getElementById(id).value = output.replace(/,/g, ".");
}
```