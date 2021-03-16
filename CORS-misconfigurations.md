## GET-based CORS request


```html
<!DOCTYPE HTML>
<html>
<body>
<h2>CORS misconfiguration</h2>

<div id="demo">
   <button type="button" onclick="cors()">View content!</button>
   <pre><code id="contents"></code></pre>
</div>

<script>
function cors() {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("contents").innerText = this.responseText;
    }
  };
  xhttp.open("GET", "http://example.com", true);
  xhttp.withCredentials = true;
  xhttp.send();
}
</script>
</body>
</html>
```