## #UC14: Acessar dados das votações

**Descrição:** Os atores irão acessar dados referentes às votações nos Dados Abertos do governo.

**Ator principal:** Sistema e usuário.

**Pré-requisitos:** O sistema deverá estar conectado a internet.

**Fluxo principal:**
1. O sistema acessa os dados das votações nos Dados Abertos do governo.
2. O sistema filtra essas informações.
O sistema guarda em um banco de dados local as informações filtradas.
3. O caso de uso é encerrado.

**Fluxo Alternativo 01:** 
1. O usuário acessa os dados das votações
2. O usuário acessa a opção de questões.
3. O sistema abre o banco de dados local com as questões.
4. O sistema disponibiliza o link para o Dados Abertos no banco de dados da aplicação.
5. O usuário acessa o link.
6. O sistema abre uma nova janela com o site do Dados Abertos.
7. O caso de uso é encerrado.

**Pós-condição:** Os dados das votações terão sido acessadas pelos diferentes atores.
