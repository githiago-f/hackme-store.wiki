Usar um web crawler para buscar outros endpoints e páginas "restritas" na aplicação.

Esta aplicação possui uma versão frágil de autenticação "local" por sessão.

Existem algumas formas de autenticação online hoje em dia e boa parte dos apps implementam uma "lista de controle de acesso". Não é o caso desse. Enquanto atacante, você deve invadir partes restritas da aplicação e obter acesso a informações sensíveis.

## Ideia de LAB

### Explorar vulnerabilidade

Utilizar um app de web crawling (indico [gospider](https://www.kali.org/tools/gospider/), feito em GO, extremamente rápido) para buscar endpoints na URL que possam ter vulnerabilidades de controle de acesso.

### Implementar o controle de acesso

Em node, utilizando express, podemos utilizar um framework chamado ["ACL.js"](https://www.npmjs.com/package/acl) que produz "middlewares" para o express.
