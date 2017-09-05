## #UC03 : Alterar cadastro

**Descrição:** O usuário poderá alterar alguma informação fornecida no cadastro anteriormente.

**Ator principal:** Usuário.

**Pré-requisitos:** É preciso que o usuário já possua um cadastro no sistema e esteja logado em sua conta.

**Fluxo Principal:**
1. O usuário, logado em sua conta, seleciona a opção de alterar cadastro.
2. O sistema disponibiliza uma tela com campos com os dados do usuário de forma editável.
3. O usuário seleciona e edita o dado desejado.
4. O usuário salva as alterações.
5. O caso de uso é encerrado.

**Regras de negócio 01: Dados que poderão ser alterados**

Campo|Formato|Obrigatoriedade|Valor
:---:|:-----:|:-------------:|:--:|
Nome|String de até 150 caracteres.|Sim|O nome ṕoderá ser alterado, porém continua sendo obrigatório.
Senha|String de até 16 caracteres|Sim|O usuário deve informar a senha atual e a nova senha.


**Fluxo alternativo:**
1. O usuário seleciona a opção de alterar cadastro.
2. O sistema disponibiliza uma tela com campos com os dados do usuário de forma editável.
3. O usuário seleciona e edita o dado desejado.
4. O usuário cancela a alteração.
5. O usuário volta a tela inicial.
6. O caso de uso é encerrado.

**Pós condições:** As informações do usuários terão sido alteradas.
