# Simulação de Acesso

Projeto educacional que simula um sistema de controle de acesso para demonstrar na prática o funcionamento de operadores lógicos em JavaScript.

---

## Demonstração

Acesse a versão online: **https://lucas-a-oliveira.github.io/simulacao-acesso-js**

---

## Sobre

A interface apresenta três condições de acesso que o usuário pode ativar livremente:

| Variável | Descrição |
|---|---|
| `usuario_logado` | O usuário está autenticado |
| `tem_permissao` | O usuário possui permissão de acesso |
| `eh_admin` | O usuário é administrador |

Ao clicar em **Verificar Acesso**, o projeto avalia a seguinte regra:

```js
(usuario_logado && tem_permissao) || eh_admin
```

E exibe dois resultados: se o acesso foi permitido ou negado, e um painel detalhando como cada parte da expressão foi resolvida, tornando a lógica visível passo a passo.

---

## Tecnologias

- HTML5
- CSS3
- JavaScript (Vanilla)

---

## Conceitos praticados

- Operadores lógicos `&&` e `||`
- Precedência de operadores
- Manipulação do DOM
- Eventos com `addEventListener`
