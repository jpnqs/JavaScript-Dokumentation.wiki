Input validation that lets you only enter numbers 0-9, dots and comas.
<br>
<br>
## Usage:

### `HTML File`

```html
<input id="input" oninput="numericValidation(this)">
```
<br>

### `JavaScript Function`

```js
numericValidtation = (el) => {
    /*var output = Array.isArray(el.value.match(/[0-9,.]/g)) ? el.value.match(/[0-9,.]/g).join("") : "";

    var matches = output.match(/([0-9]*[.,])?/g);
    if (matches[0] && matches[1]) {
        output = matches[0] + matches[1].substring(0, matches[1].length - 1);
    }

    el.value = output.replace(/,/g, ".");*/
    el.value = el.value.match(/^([0-9])+(,|\.)?([0-9]+)?$/)[0];
}
```