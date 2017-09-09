##  Cenários válidos

### TC01 - Cadastro de usuário de forma correta

**Descrição:** Este caso certifica que, ao entrar na aplicação, o usuário não cadastrado consiga criar um cadastro quando todos os campos obrigatórios, nome, email e senha, estiverem preenchidos corretamente.

**Pré-condições:** Inserção correta de todos os dados requeridos.

**Pós-condições:** O sistema mostra uma mensagem de cadastro bem sucedido e o sistema guarda as informações do cadastro no banco de dados.

**Dados necessários:** Nome, e-mail e senha.

## Cenários inválidos

### TC01 - Cadastro de usuário de forma incorreta

**Descrição:** Este caso certifica que os campos preenchidos incorretamente durante o cadastro, serão destacados para que o usuário saiba que eles não se encontram no padrão exigido.

**Pré-condições:** Inserção incorreta de um ou mais dados requeridos.

**Pós-condições:** O sistema mostra uma mensagem de erro nos campos inválidos. Nenhum dado é guardado até o usuário corrigir todos os dados

**Dados necessários:** Nome, e-mail e senha.
