Um zu prüfen ob ein String Numerisch ist, habe ich bereits eine Methode entwickelt.


function isNumeric(x) {

        var r = true;

        var a = Array.from(x);

        // Prüfung ob der String nur Zahlen und keine Buchstaben enthält

        for (var i = 0; i < a.length; i++) {

          var s = a[i];

          var z = parseInt(s, 10);

          if (isNaN(z)) {

            if (s !== ".") {

              r = false;

            }

          }

        }

        // Prüfung das der String nur einen Punkt bzw. Komma enthält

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