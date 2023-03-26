Take a look at [XSS](https://github.com/githiago-f/sql-injection/wiki/XSS) first.

Now that you have the understanding of what is a XSS DOM-based attack, we are gonna discuss cookies vulnerabilities.

The fact is: our cookies are vunerable. We send it to the browser and then the application saves it at the `document.cookies` dom element. 

It can be accessed by attackers and exploited to clone our client's card data for example.


