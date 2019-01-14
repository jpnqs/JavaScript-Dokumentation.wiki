```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8">
<title>Mustermacher</title>
</head>
<body>
 <form action="#.ext" method="post">
  <label for="plz">PLZ: </label>
  <input required
    type="text"
    id="plz" name="plz"
    pattern="[0-9]{5}" <!-- Regex-Pattern -->
    placeholder="12345" 
    title="Bitte die 5-stellige Postleitzahl eingeben">
 </form>
</body>
</html>
```