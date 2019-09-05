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
    el.value = el.value.match(/^\d*(\.|,)\d*/)[0];
}
```