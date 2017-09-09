## Cenários Válidos

### TC01 - Login com e-mail

**Descrição:** Este caso certifica que o usuário já cadastrado consegue acessar a opção de entrar, inserir email e senha e realizar login na aplicação, sendo redirecionado para a tela de início.

**Pré-condições:** O usuário informa todos os dados para que o login seja realizado.

**Pós-condições:** O usuário é redirecionado para a tela de início.

**Dados necessários:** E-mail e senha.

### TC02 - Login com Facebook

**Descrição:** Este caso certifica que o usuário é capaz de realizar login através da opção ‘Login com Facebook’.

**Pré-condições:** O usuário autoriza a utilização da sua conta.

**Pós-condições:** O usuário é redirecionado para a tela de início.

**Dados necessários:** Conta do facebook.


### TC03 - Login com Google

**Descrição:** Este caso certifica que o usuário é capaz de realizar login através da opção ‘Login com Google’.

**Pré-condições:** O usuário autoriza a utilização da sua conta.

**Pós-condições:** O usuário é redirecionado para a tela de início.

**Dados necessários:** Conta do Google.



## Cenários Inválidos

### TC01 - E-mail não cadastrado

**Descrição:** Este caso certifica que o sistema possa identificar que o e-mail fornecido pelo usuário não foi cadastrado.

**Pré-condições:** O usuário informa todos os dados para que o login seja realizado.

**Pós-condições:** O sistema exibe uma mensagem informando que o e-mail não é cadastrado.

**Dados necessários:** E-mail e senha.

### TC02 - Valores incorretos

**Descrição:**Este caso certifica que o as informações preenchidos incorretamente durante o login, serão destacados para que o usuário saiba que eles não se encontram no padrão exigido.

**Pré-condições:** O usuário informa todos os dados para que o login seja realizado.

**Pós-condições:** O sistema destaca o campo com o dado inválido.

**Dados necessários:** E-mail e senha.
