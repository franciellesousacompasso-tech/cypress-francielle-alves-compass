## Automação Web

Este teste automatiza o fluxo de login na aplicação **SauceDemo** utilizando o Cypress.

### Etapas executadas

- Acessa a página inicial da aplicação.
- Preenche o campo de usuário com um usuário válido (`standard_user`).
- Valida se o usuário foi digitado corretamente no campo de entrada.
- Preenche o campo de senha com uma senha válida (`secret_sauce`).
- Clica no botão **Login**.
- Verifica se o login foi realizado com sucesso, validando que a URL foi redirecionada para a página de produtos (/inventory.html).