## #UC01 : Cadastrar usuário

**Descrição:** Este caso de uso permite ao usuário se cadastrar na aplicação. Esse cadastro poderá ser feito na própria aplicação utilizando contas do Facebook ou Google.

**Ator principal:** Usuário que ainda não possui cadastro.

**Pré-requisitos:** O usuário deve estar desconectado de uma conta. 

**Fluxo principal:**

1. O usuário seleciona a opção de cadastrar. 
2. O sistema disponibiliza uma tela com os campos que precisam ser inseridos.
3. O usuário preenche os campos com as informações necessárias. 
4. O usuário seleciona a opção de salvar.
5. O sistema exibe uma mensagem de cadastro efetuado com sucesso.
6. O usuário é redirecionado para a tela de Login
7. O caso de uso é encerrado.

**Regras de negócio 01: Campos a serem preenchidos:**

Campo | Formato|Obrigatoriedade|Valor
:---:|:------:|:-----:|:------:
E-mail|String de até 150 caracteres|Sim|O email não pode ser igual a um e-mail já registrado e deve estar em um formato aceito
Nome|String de até 150 caracteres|Sim
Senha|String de até 16 caracteres|Sim|Não poderá conter caracteres especiais

**Fluxo alternativo:**
1. O usuário seleciona a opção de cadastrar. 
2. O sistema disponibiliza uma tela com os campos que precisam ser inseridos.
3. O usuário escolhe a opção cancelar cadastro.
4. O usuário é redirecionado para a tela de Login
5. O caso de uso é encerrado.

**Fluxo de exceção 01 - Dados inválidos :**
1. O usuário seleciona a opção de cadastrar. 
2. O sistema disponibiliza uma tela com os campos que precisam ser inseridos.
3. O usuário preenche os campos com as informações necessárias. 
4. O usuário seleciona a opção de salvar cadastro.
5. O sistema identifica campos preenchidos incorretamente
6. O sistema retorna ao passo 2 do fluxo principal
7. O sistema indica os campos que foram preenchidos incorretamente

**Pós condições:** Ao final do caso de uso, o usuário possuirá um cadastro no sistema.
