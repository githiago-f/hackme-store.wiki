## Descrição do problema

Este projeto não possui certificado SSL e não há encriptação ativa para evitar ataques como "man-in-the-middle" e proxies de acessarem
mensagens entre cliente e servidor.

## Ideias para fazer como "Lab" em aula

### Atacar

Pesquisar e utilizar ferramenta que possa facilitar para um hacker na rede acessar os pacotes destinados ao IP da aplicação.

- [ARP Spoofing](https://en.wikipedia.org/wiki/ARP_spoofing)
- [Wireshark](https://www.kali.org/tools/wireshark/)
- [ARPwatch](https://www.kali.org/tools/arpwatch/)
- [ARPing](https://www.kali.org/tools/arping/)

### Como corrigir?

Utilizar `node:https` como servidor https para o projeto.

Comando para gerar a chave publica e um certificado auto-assinado que iremos usar para a criptografia.
```bash
$ openssl req -newkey rsa:2048 -nodes -keyout key.pem -x509 -days 365 -out certificate.pem
```

Podemos atualizar o arquivo `app.js` para ser parecido com isso (apenas um exemplo): 

```js
import { createServer } from 'node:https';
import { readFileSync } from 'node:fs';
const app = express();

const PORT = 443;

const options = {
  key: readFileSync('caminho/para/key.pem'),
  cert: readFileSync('caminho/para/cert.cert')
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

## Referencias
- [Gerando certificado auto-assinado](https://www.ibm.com/docs/en/api-connect/10.0.1.x?topic=overview-generating-self-signed-certificate-using-openssl)
- [StackOverflow - how to create an https server in node](https://stackoverflow.com/questions/5998694/how-to-create-an-https-server-in-node-js)