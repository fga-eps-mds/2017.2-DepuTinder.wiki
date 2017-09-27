## Cenários válidos

### TC01 - Filtrar dados dos candidatos

**Descrição:** Este caso certifica que o sistema consiga acessar o Dados Abertos do governo e filtrar as informações, para que somente as informações essenciais dos candidatos fiquem no banco de dados da aplicação.

**Pré-condições:** O sistema deve estar conectado à internet e precisa possuir acesso ao Dados Abertos do governo.

**Pós-condições:** As informações necessárias dos candidatos serão adicionadas ao banco de dados local.

**Dados necessários:** Sem dados necessários.

### TC02 - Acessar dados dos candidatos

**Descrição:** Este caso certifica que o usuário tenha acesso aos Dados Abertos do governo, ao entrar na opção de parlamentares.

**Pré-condições:** O usuário precisa estar logado na conta e acessar as opções de visualizar os parlamentares.

**Pós-condições:** O usuário terá acesso ao link dos Dados Abertos.

**Dados necessários:** Sem dados necessários.

## Cenários inválidos

### TC01 - Dados dos candidatos não encontrados

**Descrição:** Este caso certifica que, ao tentar acessar dados de candidatos não existentes, o sistema preencha os campos  com  valores nulos. 

**Pré-condições:** O sistema deve estar conectado à internet e precisa possuir acesso ao Dados Abertos do governo.

**Pós-condições:** O sistema terá preenchido os campos com valores nulos.

**Dados necessários:** Sem dados necessários.