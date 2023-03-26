## 🖱️ Hands on

### Explain how Hydra works

Crack simple passwords with [Hydra](https://www.kali.org/tools/hydra/). This can serve as a way to demonstrate why we should use strong passwords and improve our platform security policy.

### Improve security policy file so devs know how to resolve this

> 💡 Adding time to password validation (even in the event of an error) will increase the time needed to brute force.

> 💡 Not informing whether an e-mail exists in the system can make the attacker's life more difficult: he does not know if he has entered a wrong password or e-mail.

Use "heavy" encryption algorithms to avoid brute-force (see [reference](https://security.stackexchange.com/questions/52461/how-weak-is-md5-as-a-password-hashing-function)).
