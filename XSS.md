# Cross-site scripting
Take a look at this wikipedia article: https://en.wikipedia.org/wiki/Cross-site_scripting

## How to explore

### Manual

Go to `/products/create` and on the product description write: 

```html
<script>alert('xss');</script>
```

This is usefull if the field appears to be formatted. Usually this kind of field is not verified for `script` tags and can contain HTML of any kind.

### Automated

Feel free to add here the [BeEF](https://www.kali.org/tools/beef-xss/) use for this problem.


## How to fix it?

[TODO] Feel free to describe how to fix this kind of problem :)