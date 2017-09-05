## #UC02: Acessar cadastro

**Descrição:** O usuário poderá acessar seu cadastro na aplicação.

**Ator principal:** Usuário.

**Pré-requisitos:** O usuário precisa já ter uma conta na aplicação.

**Fluxo Principal:**
1. O usuário acessa a opção de entrar.
2. O sistema disponibiliza os campos que precisam ser inseridos.
3. O usuário preenche seu email e senha.
4. O usuário seleciona a opção para entrar.
5. O usuário é redirecionado para a tela de início.
6. O caso de uso é encerrado.

**Regras de negócio 01: Campos a serem preenchidos**

|Nome|Formato|Obrigatoriedade|Valor
:---:|:------:|:-----:|:------:
E-mail|String de até 150 caracteres|Sim|O e-mail deve ser igual a um e-mail já registrado
Senha|String de até 150 caracteres|Sim|A senha deve ser igual a senha fornecida no cadastro


**Fluxo Alternativo 01: E-mail não cadastrado**

1. O usuário acessa a opção de entrar.
2. O sistema disponibiliza os campos que precisam ser inseridos.
3. O usuário preenche seu email e senha.
4. O usuário seleciona a opção para entrar.
5. O sistema identifica que o e-mail não é igual a um dos registrados.
6. O sistema exibe uma mensagem para e-mail não cadastrado.
7. O caso de uso é encerrado. 

**Fluxo Alternativo 02: Login com conta Facebook**
1. O usuário acessa a opção de entrar com conta do Facebook.
2. O sistema abre uma janela com a página inicial do Facebook.
3. O usuário acessa sua conta do Facebook.
4. O sistema pede autorização do usuário para utilizar sua conta do Facebook.
5. O usuário autoriza o uso da sua conta.
6. O sistema fecha a janela do Facebook.
7. O sistema exibe a tela inicial com a conta do usuário logada.
8. O caso de uso é encerrado.

**Fluxo Alternativo 03: Login com conta Google**
1. O usuário acessa a opção de entrar com a conta do Google.
2. O sistema abre uma janela com a página inicial do Google.
3. O usuário acessa sua conta do Google.
4. O sistema pede autorização do usuário para utilizar sua conta do Google.
5. O usuário autoriza o usa da sua conta.
6. O sistema fecha a janela do Google.
7. O sistema exibe a tela inicial com a conta do usuário logada.
8. O caso de uso é encerrado.

**Fluxo de exceção 01: E-mail inválido**
1. O usuário acessa a opção de entrar.
2. O sistema disponibiliza os campos que precisam ser inseridos.
3. O usuário preenche seu e-mail e senha.
4. O usuário seleciona a opção para entrar.
5. O sistema identifica que o e-mail inserido não atende ao padrão esperado.
6. O sistema volta para o passo 2 do fluxo principal.
7. O caso de uso é encerrado.

**Fluxo de exceção 02: Senha inválida**
1. O usuário acessa a opção de entrar.
2. O sistema disponibiliza os campos que precisam ser inseridos.
3. O usuário preenche seu e-mail e senha.
4. O usuário seleciona a opção para entrar.
5. O sistema identifica que a senha inserida é inválida.
6. O sistema volta para o passo 2 do fluxo principal.
7. O caso de uso é encerrado.

**Pós-condições:** Ao final do caso de uso, o usuário estará logado ao sistema.
