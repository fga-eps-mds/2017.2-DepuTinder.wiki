## #UC13 : Acessar dados das proposições

**Descrição:** Os atores irão acessar dados referentes às proposições dos Dados abertos do governo.

**Ator principal:** Sistema e usuário.

**Pré-requisitos:** O sistema deverá estar conectado a internet.

**Fluxo principal:** 
1. O sistema acessa os dados das proposições nos Dados Abertos do governo.  
2. O sistema filtra essas informações.  
3. O sistema guarda em um banco de dados local as informações filtradas.  
4. O caso de uso é encerrado.  

**Fluxo Alternativo 01: O usuário acessa os dados das proposições.**
1. O usuário acessa a opção de questões.  
2. O sistema abre o banco de dados local com as questões.  
3. O sistema disponibiliza o link para o Dados Abertos no banco de dados da aplicação.  
4. O usuário acessa o link.  
5. O sistema abre uma nova janela com o site do Dados Abertos.  
6. O caso de uso é encerrado.  

**Pós-condição:** Os dados das proposições terão sido acessadas pelos diferentes atores.
