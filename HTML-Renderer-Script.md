This takes in a HTML-String with variables and produces a new HTML-String with the correct values for the variables.

- [Features](#features)
- [Functions](#functions)
- [Data Format](#data%20format)
- [Settings](#settings)
- [Formatters](#formatters)
- [Code](https://github.com/Sm3xx/JS-Snippets/blob/master/HTML-Renderer.js)

<br>

## Features

- Value Coloring (different colors for negative, neutral and positive numbers)
- Replacing Booleans
- Replacing empty values

<br>

## Functions


### `WRITER.renderHTML(obj)`
Replaces all given variables in a html-string with the given data and puts the string into the HTML-Element defined by the **targetid**.

```js
WRITER.renderHTML({
    targetid: 'timesTable',
    html: htmlTemplate,
    data: dataSet,
    tableHdr: table,
    settings: {
        formatter: {}
    }
});
```

- **targetid**: The ID of the HTML-Element where the HTML should be rendered into
- **html**: HTML-Template with variables in it
- **data**: Single JSON-Object or an Array with JSON-Objects in it with equal propertynames like the variable names in the HTML-Template
- **tableHdr**: Table Header if the rendered HTML is content of a table - Optional
- **settings**: some settings for the earlier mentioned features - Optional
- **formatter**: Custom functions to format values specificly - Optional

<br>

### `WRITER.getHtmlString(template, data, beginning, ending)`
Returns a HTML String with the replaced variables of the string.

```js
WRITER.getHtmlString(html, data, '{{', '}}');
```

- **html**: HTML-Template with variables in it
- **data**: Single JSON-Object or an Array with JSON-Objects in it with equal propertynames like the variable names in the HTML-Template
- **beginning**: Characters that mark a beginning of a variable in the string
- **ending**: Characters that mark the ending of a variable in the string

<br>

## Data Format
As mentioned earlier the format for the data that is given to those functions has to be a JSON-Object or an Array of JSON-Objects.

```js
var htmlTemplate = "<p>{{name}}</p>";

var dataObject = {name: "Max Mustermann"};

var dataArray = [
  {name: "Max Mustermann"},
  {name: "Maxime Musterfrau"}
]
```

<br>

## Settings

### `noEmpty`
This setting will replace every emtpy string with the given string of the setting

```js
settings: {
  noEmpty: "-"
}
```

### `valueColoring`
This setting will change the color of the value in the HTML string to the defined colors.

```js
settings: {
  valueColoring: {
    colors: ["negativ-Color", "neutral-Color", "positive-Color"],
    elements: []
  }
}
```

- **colors**: Enter the color code for the values - neutral color is optional
- **elements**: Enter the id of every element that should have value coloring

### `replaceBool`
Replaces the values **true** or **false** with the given characters.

```js
settings: {
  replaceBool: ["true", "false"]
}
```

The first element of the array is the character for the **true** value and the second for the **false** value.

<br>

## Formatters
To format a specific value in a special way, you can add a formatter function. The JSON-Property name needs to be the same as the variable name in the HTML String. Furthermore the function needs to accept a variable and at the end it has to return the final value that should be put into the HTML String.

```js
settings: {
  formatter: {
    name: (value) => value.toLowerCase();
  }
}
```

<br>

# Code
```js
String.prototype.splice = function(idx, rem, str) {
  return this.slice(0, idx) + str + this.slice(idx + Math.abs(rem));
};

const WRITER = {
  string:"",
  formatter:{},
  sub1:"{{",
  sub2:"}}",
  result:"",
  settings: {},

  getHtmlString: function (string, data, sub1,sub2) {
    if (Array.isArray(data)) {
      for (let i=0; i<data.length; i++) {
        this.checkForVariables(string, data[i]);
      }
    } else {
      this.checkForVariables(string, data);
    }
    return this.result;
  },

  replaceVariable:function (string, dataSet) {
      let replace = "";
      if (string.indexOf(this.sub1) < 0 || string.indexOf(this.sub2) < 0) return false;
      const SP = string.indexOf(this.sub1)+this.sub1.length;
      let string1 = string.substr(0,SP);
      let string2 = string.substr(SP);
      const TP = string1.length + string2.indexOf(this.sub2);
      const varName = string.substring(SP,TP);

      if (dataSet[varName] != undefined) {
        replace = dataSet[varName];
      } else {
        console.warn("HTML-Renderer: No data provided to replace {{"+varName+"}}");
      }
      replace = this.checkSettings(replace, varName);
      replace = this.checkForOptions(varName, dataSet, replace);

      return string.splice(string.indexOf(this.sub1), this.getCutOffLength(string, SP, TP), replace);
  },

  checkForVariables:function (string ,dataSet) {
      // first check to see if we do have both substrings
      if(string.indexOf(this.sub1) < 0 || string.indexOf(this.sub2) < 0) return;

      // find one result
      let output = this.replaceVariable(string, dataSet);

      // if there's more substrings
      if(output.indexOf(this.sub1) > -1 && output.indexOf(this.sub2) > -1) {
          this.checkForVariables(output, dataSet);
      } else {
        this.result = this.result + output;
      }
  },

  checkSettings: function(replace, varName) {
    if (this.settings) {
      let s = this.settings
      let output = "";

      if (s.replaceBool) {
        if (replace === true || replace == "true") {
          replace = s.replaceBool[0];
        } else if (replace === false || replace == "false") {
          replace = s.replaceBool[1];
        }
      }

      if (s.noEmpty) {
        if (Number.isNaN(parseFloat(replace)) && replace == "") {
          replace = s.noEmpty;
        } else if (replace == "" || replace == undefined) {
          replace = 0;
        }
      }
      
      if(s.valueColoring) {
        let color = "";
        if (!Number.isNaN(parseFloat(replace)) && s.valueColoring.elements.includes(varName)) {
          let number = parseFloat(replace);
          if (s.valueColoring.colors.length === 3) {
            if (number < 0) {
              color = s.valueColoring.colors[0];
            } else if (number == 0) {
              color = s.valueColoring.colors[1];
            } else {
              color = s.valueColoring.colors[2];
            }
          } else if (s.valueColoring.colors.length === 2) {
            if (number < 0) {
              color = s.valueColoring.colors[0];
            } else {
              color = s.valueColoring.colors[1];
            }
          } else {
            console.error("HTML-Renderer: Provide at least two and not more than three colors for the Value Coloring!");
          }
          replace = `<span style="color: ${color}">${replace}</span>`;
        }
      }
    }
    return replace;
  },

  getCutOffLength: function(string, SP, TP) {
    return string.substring(SP, TP).length + this.sub1.length + this.sub2.length;
  },

  checkForOptions: function(varName, dataSet, replace) {
    let op = this.settings.formatter
    if (op) {
      if (op[varName]) {
        if (typeof(op[varName]) != "function") {
          return op[varName];
        } else {
          return op[varName](dataSet[varName]);
        }
      }
    }

    return replace;
  },

  renderHTML: function(obj) {
    let target = document.getElementById(obj.targetid);
    let tableHdr = obj.tableHdr;
    this.formatter = obj.formatter;

    if (obj.settings) {
      this.settings = obj.settings;
    } else {
      this.settings = {}
    }

    if (!obj.data) {
      target.innerHTML = obj.html;
    } else {
      target.innerHTML = (tableHdr != undefined ? tableHdr : "") + this.getHtmlString(obj.html, obj.data);
    }
  }
};
```