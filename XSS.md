# Cross-site scripting
Take a look at this wikipedia article: https://en.wikipedia.org/wiki/Cross-site_scripting

This application is vunerable to a specific type of XSS: DOM-Based.
It means that the attacker can force the application to show specific DOM tags on the victims browser.

Take a look at this [historic twitter attack](https://www.theguardian.com/technology/2014/jun/11/twitter-tweetdeck-xss-flaw-users-vulnerable) (the guardian 2014)

## How to explore

### Manual

Go to `/products/create` and on the product description write: 

```html
<script>alert(document.cookies); /// can show the user's session cookie for example 'connect.sid'</script>
```

This is usefull if the field appears to be formatted. Usually this kind of field is not verified for `script` tags and can contain HTML of any kind.

### Automated

Feel free to add here the [BeEF](https://www.kali.org/tools/beef-xss/) use for this problem.


## How to fix it?

Feel free to describe how to fix this kind of problem on an issue (will be inserted here) :)

## Referencies
- [Security in nodejs](https://dev.to/demetrakopetros/security-in-node-js-and-express-the-bare-minimum-part-2-ll4)
