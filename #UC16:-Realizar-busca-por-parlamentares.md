## #UC16: Realizar busca por parlamentares

**Descrição:** Os atores poderão realizar busca pelos deputados.

**Ator principal:** Sistema e usuário.

**Pré-requisitos:** É necessário que o usuário esteja logado em sua conta e que o sistema esteja conectado à internet.

**Fluxo principal:**
1. O sistema acessa o banco de dados local.
2. O sistema acessa as informações dos deputados.
3. O sistema busca o deputado que tem informações iguais às utilizadas nos filtros da busca.
4. O sistema exibe na tela o deputado.
5. O caso de uso é encerrado.

**Regras de negócio 01: Dado que será utilizado para realizar a pesquisa**

Nome|Formato|Obrigatoriedade|Valor
:--:|:--:|:--:|:--:
Nome|String de até 150 caracteres|Sim|Para a pesquisa ser realizada o nome inserido deve ser igual ao nome presente no banco de dados

**Fluxo alternativo: O usuário busca por deputados**
1. O usuário seleciona a opção de busca.
2. O usuário insere o nome do deputado a ser pesquisado.
3. O sistema retorna ao passo 1 do fluxo principal.
4. O caso de uso é encerrado.

**Fluxo de exceção: Dados inválidos**
1. O usuário seleciona a opção de busca.
2. O usuário insere o nome do deputado a ser pesquisado.
3. O sistema identifica que o nome fornecido pelo usuário não existe no banco de dados local.
4. O sistema exibe na tela uma mensagem de erro.
5. O caso de uso é encerrado.

**Pós-condição:** Um deputado terá sido pesquisado e suas informações estarão sendo exibidas na tela.
