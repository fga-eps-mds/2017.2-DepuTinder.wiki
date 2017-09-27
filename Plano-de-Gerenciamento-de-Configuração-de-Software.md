### 1. Introdução

O plano de gerência de configuração de software tem o objetivo de apresentar práticas e ferramentas que serão utilizadas na configuração do web/app, o processo de utilização das mesmas e os padrões de organização e nomenclatura a serem utilizados.

![ProcessoGCS](https://i.imgur.com/1ORHpYU.png)

### 2. Gerenciamento de Configuração de Software
O gerenciamento da configuração de software adotará algumas práticas que serão apresentadas neste tópico baseadas na característica do projeto de obter vários desenvolvedores com múltiplas linhas de desenvolvimento e uma integração constante de entregas para evolução do sistema.
Essa prática facilita a manutenção do software, o gerenciamento da equipe, a mesclagem das múltiplas diretrizes do projeto e a autonomia dos desenvolvedores, pois qualquer mudança que seja realizada no repositório local do desenvolvedor não interferirá sobre os demais repositórios (remotos e locais).

### 3. Ferramentas
#### Git e Github
Será utilizado o Git como ferramenta de versionamento-é o que faz com que todos os integrantes possam ter o histórico, a data, a descrição, os responsáveis e o escopo de cada versão- do código e o GitHub como repositório para hospedagem do mesmo.

### Travis
Garante que toda vez que uma nova entrega for incluída ao sistema, passe por todos os testes de forma a evitar erros no projeto.
### CodeClimate
Ferramenta responsável por incorporar dados de cobertura de testes e de manutenção configuráveis a fim de garantir a qualidade do projeto. ​​
