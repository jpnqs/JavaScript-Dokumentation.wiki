Input validation that lets you only enter numbers 0-9, dots and comas.
<br>
<br>
## Usage:

### `HTML File`

```html
<input id="input" oninput="onInput(this.id, this.value)">
```
<br>

### `JavaScript Function`

```js
function onInput(id, input) {
    let key = input.slice(input.length-1, input.length);

    if (key.match(/[a-z]/i) && key.length === 1) {
        input = input.slice(0, input.length-1);
    } else if (key == "."|| key == ","){
        let commaFound = 0;
        for (let i = 0; i < input.length; i++) {
        if (input.substring(i, i+1) == "," || input.substring(i, i+1) == ".") {
            commaFound++;
            if (commaFound > 1) {
            input = input.slice(0, input.length-1);
            }
        }
        }
    }

    document.getElementById(id).value = input;
}
```