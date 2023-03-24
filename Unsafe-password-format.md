## Ideia para LAB em aula

Quebrar senhas simples com [Hydra](https://www.kali.org/tools/hydra/). Isso pode servir como uma forma de demonstrar porque devemos usar senhas fortes e melhorar nossa politica de segurança na plataforma.


> 💡 Adicionar tempo à validação da senha (mesmo em caso de erro) vai aumentar o tempo necessário para "brute force".

> 💡 Não informar se um e-mail existe no sistema pode tornar mais dificil a vida do atacante: ele não sabe se errou senha ou e-mail de acesso.

Use algoritmos de encriptação "pesados" para evitar brute-force (veja [referencia](https://security.stackexchange.com/questions/52461/how-weak-is-md5-as-a-password-hashing-function))

## Todo list:

- [ ] Explicar como funciona o Hydra
- [ ] Melhorar o arquivo de politica de segurança para que os devs saibam como resolver isso