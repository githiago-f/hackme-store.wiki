Our application is sending a `http` header that tells our attacker how to find vulnerabilities over any part of it.

## 🖱️ Hands on

### 🗒️ Document it

Read about the `X-Powered-by` header and search at forums how you could exploit it.

### 🔐 Solve it

Disable the following configuration:

```js
// app.js
app.disable('x-powered-by');
```
