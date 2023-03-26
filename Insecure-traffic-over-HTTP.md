## The problem

This project has no SSL certificate and no active encryption to prevent attacks like "man-in-the-middle" and proxies from accessing
messages between client and server.

## 🖱️ Hands-on

### Attack

Research and use a tool that can make it easier for a hacker on the network to access packages destined to the application's IP.

- [ARP Spoofing](https://en.wikipedia.org/wiki/ARP_spoofing)
- [Wireshark](https://www.kali.org/tools/wireshark/)
- [ARPwatch](https://www.kali.org/tools/arpwatch/)
- [ARPing](https://www.kali.org/tools/arping/)

### 🔐 Solve it

Use `node:https` as https server for project.

Command to generate the public key and a self-signed certificate that we will use for the encryption.
```bash
$ openssl req -newkey rsa:2048 -nodes -keyout key.pem -x509 -days 365 -out certificate.pem
```

We can update the `app.js` file to look something like this (just an example):

```js
import { createServer } from 'node:https';
import { readFileSync } from 'node:fs';
const app = express();

const PORT = 443;

const options = {
  key: readFileSync('path/to/key.pem'),
  cert: readFileSync('path/to/cert.cert')
};

const httpsServer = createServer(options, app);

httpsServer.listen(PORT, () => {
    let { address, family, port } = httpsServer.address();
    if(family === 'IPv6' && address === '::') {
        address = 'localhost';
    }
    app.set('address', address);
    rootLogger.info(`Listening on http://${address}:${port}`);
});
```

## Referencies
- [Generate self-signed certificate](https://www.ibm.com/docs/en/api-connect/10.0.1.x?topic=overview-generating-self-signed-certificate-using-openssl)
- [StackOverflow - how to create a https server in node](https://stackoverflow.com/questions/5998694/how-to-create-an-https-server-in-node-js)