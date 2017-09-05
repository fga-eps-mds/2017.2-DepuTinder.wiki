## ## #UC15: Acessar dados dos candidatos 

**Descrição:** Os atores poderão acessar os dados principais dos candidatos.

**Ator principal:** Sistema e usuário.

**Pré-requisitos:** É necessário que o usuário esteja logado em sua conta e que o sistema esteja conectado à internet.

**Fluxo principal:**
1. O sistema acessa os dados dos parlamentares nos Dados Abertos do governo.
2. O sistema filtra essas informações.
3. O sistema guarda em um banco de dados local as informações filtradas.
4. O caso de uso é encerrado.


**Fluxo alternativo:**
1. O usuário acessa a opção de parlamentares.
2. O sistema abre o banco de dados local com as informações dos parlamentares.
3. O caso de uso é encerrado.

**Fluxo de exceção 01 - Dados não encontrados:**
1. O sistema tenta acessar dados dos candidato.
2. O sistema preenche esses dados com valores padrão que não pertencem ao conjunto de valores reais.
3. O caso de uso é encerrado. 

**Pós-condição:** A base de dados do sistema possui os dados dos candidatos.
