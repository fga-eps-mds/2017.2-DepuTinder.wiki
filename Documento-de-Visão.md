# Documento de Visão

#MeRepresenta

#### Histórico de Versão

Data|Versão|Descrição|Autores
:---:|:------:|:-----:|:------:
18/08/2017|0.0|Criação do Documento|Vítor Cardoso, Amanda Menezes, Luciana Albuquerque, Byron Kamal, Calebe Rios
19/08/2017|0.1|Seção 1 feita|Gustavo Inácio
19/08/2017|0.2|Seções 1.1 e 2.2 feitas|Luciana Ribeiro
19/08/2017|0.3|Seções 1.3 e 2.1 feitas|Byron Kamal
19/08/2017|0.4|Seções 1.4, 3.1 e 3.2 feitas|Calebe Rios
22/08/2017|0.5|Revisão e ajustes do item 1 ao item 3.2|Amanda Muniz
23/08/2017|0.6|Revisão, ajustes e criação dos itens 1.1, 3.3, 3.5|Amanda Muniz, Byron Kamal, Calebe Rios, Gustavo Inácio, Luciana Ribeiro, Vítor Cardoso


## Sumário

1. [Introdução]()  
  1.1. [Escopo]()  
  1.2. [Definições, Acrônimos e Abreviações]()  
  1.3. [Visão Geral do Documento]()  
2. [Posicionamento]()  
  2.1. [Descrição do Problema]()  
  2.2. [Sentença de Posição do Produto]()  
3. [Descrições do Envolvidos e dos Usuários]()  
  3.1. [Resumo dos Envolvidos]()  
  3.2. [Resumo dos Usuários]()  
  3.3. [Ambiente do Usuário]()  
  3.4. [Principais Necessidades dos Usuários ou dos Envolvidos]()  
  3.5. [Alternativas e Concorrência]()  
    3.5.1. [Voto x Veto]()  
    3.5.2. [Govern App]()  
    3.5.3. [Candidaturas]()  
4. [Visão Geral do Produto]()  
  4.1. [Perspective do Produto]()  
  4.2. [Resumo dos Recursos]()  
  4.3. [Suposicões e Dependências]()  
  4.4. [Licenciamento e Instalação]()  
5. [Requisitos]()  
6. [Restrições]()  
7. [Intervalos de Qualidade]()  
  7.1. [Padrões Aplicáveis]()  
  7.2. [Requisitos do Sistema]()  
  7.3. [Requisitos de Desempenho]()  
8. [Precedência e Prioridade]()  
9 . [Bibliografia]()  

### 1. Introdução
----
O seguinte documento especifica de maneira geral as características da aplicação Web Me Representa. De forma a definir o escopo e os aspectos do projeto, tais como, a justificativa, o público alvo, as tecnologias e os problemas que a aplicação deve solucionar.

### 1.1 Escopo
O projeto tem como finalidade suprir a falta de representatividade política com a qual a população brasileira vem sofrendo, auxiliando, de forma reflexiva, os eleitores em futuras votações do poder legislativo. O software deve ser capaz de sistematizar as votações realizadas na Câmara e no Senado Federal para traçar o perfil dos candidatos, de forma que o usuário possa encontrar o representante governamental que melhor se assemelha ao seu posicionamento político. O aplicativo deve ainda exibir uma lista com informações sobres esses candidatos, visando ser totalmente imparcial.

### 1.2 Definições, Acrônimos e Abreviações

ABREVIAÇÃO|DEFINIÇÃO
:--------:|:-------:
Web App| Página da web que funciona apenas online. Pode ser acessado de qualquer navegador e funciona nas plataformas mobile e computador.
RUP| É um framework iterativo e incremental de desenvolvimento de software. Será o modelo de desenvolvimento usado na primeira parte da disciplina.
GPP| Gestão de Portfólio e Projeto de software. Os alunos de GPP são responsáveis pela gestão do projeto de software baseado nos princípios do PMBOK.
MDS| Métodos de Desenvolvimento de Software. Os alunos de MDS são responsáveis pelo desenvolvimentos do projeto de software.
PMBOK| Guia do PMI (Project Management Institute - em português: Instituto do Gerenciamento de Projetos) no qual há um compilado de princípios de gerenciamento de projetos. Este guia é dividido em três partes principais conceitos: o ciclo de vida do projeto, o processo administrativo do projeto e as áreas de conhecimento.

### 1.3 Visão Geral do Documento
Este documento explica detalhes da aplicação Me Representa, de forma a esclarecer suas características. Exibe, ainda, uma visão geral do projeto a fim de elucidar sucintamente todos os requisitos e funcionalidades do sistema. Inclusive, serão abordados os problemas a serem resolvidos pela aplicação e a forma de sua solução. Sendo assim um documento de apoio para futuras implementações e dúvidas.

### 2. Posicionamento
---
### 2.1 Descrição do Problema
O problema de|Afeta|Cujo impacto é|Uma boa solução seria
:-----------:|:---:|:------------:|:-------------------:
Ausência de representatividade e informações acessíveis sobre candidatos do poder legislativo para os eleitores brasileiros e/ou naturalizados.|Eleitores brasileiros.|A insatisfação do eleitor diante do atual cenário político.|Um ambiente web na qual os eleitores possam ter acesso às informações sobre candidatos do poder legislativo de forma acessível e imparcial.

### 2.2               Sentença de Posição do Produto
Para|Que|O|Que|Diferente dos|Nosso Produto
:---:|:--:|:------------------:|:-:|:----------:|:-----:
Os eleitores e candidatos do poder legislativo|Queiram consultar dados sobre o posicionamento dos candidatos a fim de encontrar os que mais os representam. No caso do usuário ser o próprio candidato, analisar seu perfil.|Me Representa é um Web App|Permite aos eleitores realizarem consultas e traçarem o perfil dos candidatos que mais se adequem aos pensamentos e ideologias do usuário|Meios comuns para adquirir informações a respeito dos candidatos, como televisão, jornais impressos e sites, que não são totalmente imparciais e que facilmente podem influenciar os usuários, principalmente aqueles que não possuem facilidade ao acesso à informação|Tem como objetivo principal ser imparcial e fornecer o máximo de informações a respeito dos candidatos, permitindo assim, que o eleitor tenha sua própria visão a respeito da sua votação.

### 3. Descrições dos Envolvidos e dos Usuários
---
#### 3.1 Resumo dos Envolvidos
Nome|Descrição|Responsabilidades
:--:|:-------:|:---------------:
Carla Silva Rocha Aguiar|Orientadora e avaliadora do Projeto e do Produto|Acompanhar e supervisionar o projeto e o produto
Elida|Cliente|Apontar os principais requisitos do projeto e validá-los
Marcela|Cliente|Apontar os principais requisitos do projeto e validá-los
Silvia|Cliente|Apontar os principais requisitos do projeto e validá-los
Julliana do Couto Almeida|Membro do grupo de gestão|Gerir o projeto com o propósito de que o produto final seja conforme os requisitos do cliente
Tulio Coelho|Membro do grupo de gestão|Gerir o projeto com o propósito de que o produto final seja conforme os requisitos do cliente
Gustavo Braz|Membro do grupo de gestão|Gerir o projeto com o propósito de que o produto final seja conforme os requisitos do cliente
Ricardo Canela|Membro do grupo de gestão|Gerir o projeto com o propósito de que o produto final seja conforme os requisitos do cliente
Augusto Moreno Vilarins|Membro do grupo de gestão|Gerir o projeto com o propósito de que o produto final seja conforme os requisitos do cliente
Calebe Rios|Membro do grupo de desenvolvimento|Desenvolver e manter o projeto desde a documentação até o software
Amanda Muniz|Membro do grupo de desenvolvimento|Desenvolver e manter o projeto desde a documentação até o software
Luciana Albuquerque|Membro do grupo de desenvolvimento|Desenvolver e manter o projeto desde a documentação até o software
Gustavo Inácio|Membro do grupo de desenvolvimento|Desenvolver e manter o projeto desde a documentação até o software
Byron Kamal|Membro do grupo de desenvolvimento|Desenvolver e manter o projeto desde a documentação até o software
Vitor Cardoso|Membro do grupo de desenvolvimento|Desenvolver e manter o projeto desde a documentação até o software
Pedro Daniel|Membro do grupo de desenvolvimento|Desenvolver e manter o projeto desde a documentação até o software

### 3.2 Resumo dos Usuários
Nome|Descrição/Responsabilidades
:--:|:-------------------------:
Eleitor Brasileiro|Usuário principal capaz de ver informações dos políticos e interagir com o aplicativo de forma a traçar um perfil de candidato que o represente.
Administrador do aplicativo|Selecionar as votações nominais a serem utilizadas pelos eleitores para que possam encontrar e interagir com dados dessas votações.


### 3.3 Ambiente do Usuário
O software será uma aplicação web, portanto o usuário não terá muitas restrições enquanto a seu acesso, sendo necessário somente um navegador web compatível e acesso a internet.
Também será feita a interação com o Facebook e Google, de forma que o login na plataforma seja feito de forma mais simples e atrativa ao usuário. Para isso será necessário que o usuário possua uma conta no Facebook ou Google.

### 3.4 Principais Necessidades dos Usuários ou dos Envolvidos
Necessidade|Prioridade|Preocupações|Solução Atual|Soluções Propostas
:---------:|:--------:|:----------:|:----------:|:-----:
||||

### 3.5 Alternativas e Concorrência

#### 3.5.1 Voto x Veto
O software será uma aplicação web, portanto o usuário não terá muitas restrições enquanto a seu acesso, sendo necessário somente um navegador web compatível e acesso a internet.
Também será feita a interação com o Facebook e Google, de forma que o login na plataforma seja feito de forma mais simples e atrativa ao usuário. Para isso será necessário que o usuário possua uma conta no Facebook ou Google.


#### 3.5.2 Govern App
O Govern possui mais de 1000 downloads na Google Play. Feito para dar suporte aos eleitores nas eleições 2016, o app foi reformado para ser uma rede social de acompanhamento político.
A função mais importante do app é o mural, onde os usuários podem fazer posts e comentários sobre os políticos da sua região. O usuário também pode acessar um banco de dados dos políticos da região com suas informações como partido, bens declarados, a nota atingida em pesquisas de opinião, entre outras.
O app está disponível para Android e iOS.

#### 3.5.3 Candidaturas
O software Candidaturas pertence ao Tribunal Superior Eleitoral (TSE) e atualmente possui duas versões disponíveis, Candidaturas 2014 e Candidaturas 2016, para iOS e Android. Tem  cerca de 100.000 mil downloads e 79 avaliações. O aplicativo oferece um lista de candidatos para a eleição do ano correspondente e um ficha com as informações políticas e pessoais de cada concorrente a posição política escolhida. As informações contidas no software também estão contidas no site do Tribunal Superior Eleitoral (TSE).

### 4. Visão Geral do Produto
---
### 4.1 Perspectiva do Produto

### 4.2 Resumo dos Recursos

Sistema de Suporte ao Cliente Benefício para o Cliente|Recursos de Suporte
:----------------------:|:-----------------:
||

### 4.3 Suposições e Dependências

### 4.4 Licenciamento e Instalação

### 5. Requisitos
---
### 6. Restrições
---
### 7. Intervalos de Qualidade
---
### 7.1 Padrões Aplicáveis

### 7.2 Requisitos do Sistema

### 7.3 Requisitos de Desempenho

### 8. Precedência e Prioridade
---
### 9. Bibliografia
---
>Ramires, Thammy. **Fabrica de Aplicativos**: Qual a diferença entre web app, app nativo e app híbrido? Disponivel em: http://fabricadeaplicativos.com.br/aprender/qual-diferenca-entre-web-app-app-nativo-e-aplicativo-hibrido/. Acessado em: 19 ago. 2017;

>Curto, Hayala. **O que é pmbok**; Disponível em: http://netproject.com.br/blog/o-que-e-pmbok/; Acesso em 19 de agosto de 2017;

>**Govern - Rede social política**; Disponível em: https://play.google.com/store/apps/details?id=br.com.digisystem.govern; Acesso em 23 de agosto de 2017;

>**Cinco aplicativos que ajudam você a fazer política**; Disponível em: http://portal.aprendiz.uol.com.br/2014/09/19/eleicoes-2-0-cinco-aplicativos-que-ajudam-voce-a-fazer-politica/; Acesso em 23 de agosto de 2017;

>**TSE lança aplicativo para divulgação de candidaturas**; Disponível em: http://www.tse.jus.br/imprensa/noticias-tse/2014/Julho/justica-eleitoral-lanca-aplicativo-para-divulgacao-de-candidaturas; Acesso em 23 de agosto de 2017;

>**Candidaturas**; Disponível em: https://itunes.apple.com/br/app/candidaturas/id898364507; Acesso em 23 de agosto de 2017;
