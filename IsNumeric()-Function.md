For directly input-validation see [this documentation](https://github.com/VG-DevMo/JavaScript-Dokumentation/wiki/Numeric-Input-Validation)
```js
function isNumeric(x) {  
        var r = true;  
        var a = Array.from(x);  
        for (var i = 0; i < a.length; i++) {  
          var s = a[i];  
          var z = parseInt(s, 10);  
          if (isNaN(z)) {  
            if (s !== ".") {  
              r = false;  
            }  
          }  
        }  
        if (r) {  
          var p = false;  
          for (var i = 0; i < a.length; i++) {  
            var s = a[i];  
            if (s == '.') {  
              if (p) {  
                r = false;  
              } else {  
                p = true;  
              }  
            }  
          }  
        }  
        return r;  
}