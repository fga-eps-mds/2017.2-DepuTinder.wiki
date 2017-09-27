#meRepresenta

#### Histórico de Versão

Data|Versão|Descrição|Autores
:---:|:------:|:-----:|:------:
18/08/2017|1.0|Criação do Documento|Vítor Cardoso, Amanda Menezes, Luciana Albuquerque, Byron Kamal, Calebe Rios
19/08/2017|1.1|Seções 1.2, 1.3, 1.4, 2.1, 2.2, 3.1 e 3.2 feitas|Gustavo Inácio, Luciana Ribeiro, Byron Kamal, Calebe Rios
22/08/2017|1.2|Revisão e ajustes do item 1 ao item 3.2|Amanda Muniz
23/08/2017|1.3|Revisão, ajustes e criação dos itens 1.1, 3.3, 3.5|Amanda Muniz, Byron Kamal, Calebe Rios, Gustavo Inácio, Luciana Ribeiro, Vítor Cardoso
24/08/2017|1.4|Revisão, ajustes e criação dos itens 4 ao 8|Amanda Muniz, Byron Kamal, Calebe Rios, Gustavo Inácio, Luciana Ribeiro e Vítor Cardoso
26/08/2017|1.5|Seção 4.3 feita|Calebe Rios
27/08/2017|1.6|Revisão e ajustes|Amanda Muniz
28/08/2017|1.7|Revisão e ajustes dos itens 7 e 8|Amanda Muniz, Byron Kamal, Calebe Rios e Vitor Cardoso
28/08/2017|2.0|Liberação de Baseline|Amanda Muniz, Calebe Rios e Gustavo Inácio
01/09/2017|2.1|Revisão e Ajuste do item 8|Amanda Muniz, Byron Kamal, Calebe Rios e Vitor Cardoso
27/09/2017|2.2|Revisão geral|Amanda Muniz e Calebe Rios

## Sumário

1. [Introdução](#1-introdução)  
  1.1. [Escopo](#11-escopo)  
  1.2. [Definições, Acrônimos e Abreviações](#12-definições-acrônimos-e-abreviações)  
  1.3. [Visão Geral do Documento](#13-visão-geral-do-documento)  
2. [Posicionamento](#2-posicionamento)  
  2.1. [Descrição do Problema](#21-descrição-do-problema)  
  2.2. [Sentença de Posição do Produto](#22-sentença-de-posição-do-produto)  
3. [Descrições dos Envolvidos e dos Usuários](#3-descrições-dos-envolvidos-e-dos-usuários)  
  3.1. [Resumo dos Envolvidos](#31-resumo-dos-envolvidos)  
  3.2. [Resumo dos Usuários](#32-resumo-dos-usuários)  
  3.3. [Ambiente do Usuário](#33-ambiente-do-usuário)  
  3.4. [Principais Necessidades dos Usuários ou dos Envolvidos](#34-principais-necessidades-dos-usuários-ou-dos-envolvidos)  
  3.5. [Alternativas e Concorrências](#35-alternativas-e-concorrências)  
&nbsp;&nbsp;&nbsp;&nbsp;3.5.1. [Voto x Veto](#351-voto-x-veto)  
&nbsp;&nbsp;&nbsp;&nbsp;3.5.2. [Govern App](#352-govern-app)  
&nbsp;&nbsp;&nbsp;&nbsp;3.5.3. [Candidaturas](#353-candidaturas)  
4. [Visão Geral do Produto](#4-visão-geral-do-produto)  
  4.1. [Perspectiva do Produto](#41-perspectiva-do-produto)  
  4.2. [Licenciamento](#42-licenciamento)  
5. [Requisitos](#5-requisitos)  
  5.1. [Facilidade na obtenção das informações reunidas](#51-facilidade-na-obtenção-das-informações-reunidas)  
  5.2. [Imparcialidade nas informações obtidas](#52-imparcialidade-nas-informações-obtidas)  
  5.3. [Acompanhamento dos representantes escolhidos](#53-acompanhamento-dos-representantes-escolhidos)  
  5.4. [Auxílio na decisão de voto dos eleitores brasileiros](#54-auxílio-na-decisão-de-voto-dos-eleitores-brasileiros)  
6. [Restrições](#6-restrições)  
  6.1. [Restrições de escopo](#61-restrições-de-escopo)  
  6.2. [Restrições do sistema](#62-restrições-do-sistema)  
7. [Intervalos de Qualidade](#7-intervalos-de-qualidade)  
  7.1. [Requisitos do Sistema](#71-requisitos-do-sistema)  
  7.2. [Requisitos de Desempenho](#72-requisitos-de-desempenho)  
  7.3. [Requisitos de Usabilidade](#73-requisitos-de-usabilidade)  
8. [Precedência e Prioridade](#8-precedência-e-prioridade)  
9. [Bibliografia](#9-bibliografia)  

### 1. Introdução
----

<p align="justify">&emsp;&emsp;O seguinte documento especifíca de maneira geral as características da aplicação proposta, de forma a definir o escopo e os aspectos do projeto, tais como, a justificativa, o público alvo, as tecnologias e os problemas que a aplicação deverá solucionar.</p>

### 1.1 Escopo
<p align="justify">&emsp;&emsp;O projeto tem como finalidade suprir a falta de representatividade política com a qual a população brasileira vem sofrendo. O software irá auxiliar, de forma reflexiva, os eleitores em futuras votações de parlamentares. De acordo com o gráfico a seguir, podemos ver que uma significativa maioria sente essa falta.</p>
<br><br>

![Figura1](https://user-images.githubusercontent.com/1852287/29799232-9fc25f72-8c38-11e7-9b85-7cdc2f47ee96.png)

Figura 1. Tabela com resultado da pesquisa com a porcentagem de pessoas que não se sentem representadas pelos atuais políticos brasileiros.
<br><br>

<p align="justify">&emsp;&emsp;O software deve ser capaz armazenar os parlamentares e as votações realizadas na Câmara e no Senado Federal. O usuário irá responder um questionário de forma que irá cruzar os dados do próprio usuário com os dos parlamentares, para que o ele possa encontrar o representante governamental que melhor se assemelha ao seu posicionamento político. O aplicativo deve ainda exibir uma lista com informações sobres esses candidatos, visando ser totalmente imparcial. Através da sistematização das informações, o usuário poderá ter um acesso facilitado das informações, e de acordo com o gráfico abaixo, podemos ver um grande interesse nessa área.</p>
<br>

![Figura2](https://user-images.githubusercontent.com/1852287/29799229-97e2378c-8c38-11e7-9158-7db4aab3494d.png)

Figura 2. Tabela que mostra a porcentagem de pessoas que se interessam pela aplicação.
<br>

</p>

### 1.2 Definições, Acrônimos e Abreviações

ABREVIAÇÃO|DEFINIÇÃO
:--------:|:-------
Web App| Página da web que funciona apenas online. Pode ser acessado de qualquer navegador e se adapta na tela, independente do seu tamanho.
RUP| É um framework iterativo e incremental de desenvolvimento de software. Será o modelo de desenvolvimento usado na primeira parte da disciplina.
GPP| Gestão de Portfólio e Projeto de Software. Os alunos de GPP são responsáveis pela gestão baseado nos princípios do PMBOK.
MDS| Métodos de Desenvolvimento de Software. Os alunos de MDS são responsáveis pelo desenvolvimentos do projeto.
PMBOK| Guia do PMI (Project Management Institute - em português: Instituto do Gerenciamento de Projetos) no qual há um compilado de princípios de gerenciamento de projetos. Este guia é dividido em três partes principais conceitos: o ciclo de vida do projeto, o processo administrativo do projeto e as áreas de conhecimento.
GNU GPLv3| Licença Pública Geral GNU. Ela quem dita as regras sobre como poderá ser feito a distribuição e o que pode ser feito no software.
ONGS| Organizações não-governamentais.

### 1.3 Visão Geral do Documento
<p align="justify">&emsp;&emsp;Este documento explica detalhes da aplicação meRepresenta, de forma a esclarecer suas características. Exibe uma visão geral do projeto a fim de elucidar sucintamente todos os requisitos e funcionalidades do sistema. Inclusive, serão abordados os problemas a serem resolvidos pela aplicação e a forma de sua solução. Sendo assim, um documento de apoio para futuras implementações e dúvidas.</p>

### 2. Posicionamento
---
### 2.1 Descrição do Problema

<table class="tg">
  <tr>
    <td class="tg-s6z2"><b>O problema da</b></td>
    <td class="tg-031e">Ausência de representatividade e informações acessíveis sobre candidatos do poder legislativo para os eleitores brasileiros e/ou naturalizados.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Afeta</b></td>
    <td class="tg-031e">População brasileira.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Cujo impacto é</b></td>
    <td class="tg-031e">A insatisfação do eleitor diante do atual cenário político.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Uma boa solução seria</b></td>
    <td class="tg-031e">Um ambiente web na qual os eleitores possam ter acesso às informações sobre parlamentares de forma acessível e imparcial.</td>
  </tr>
</table>

### 2.2 Sentença de Posição do Produto

<table class="tg">
  <tr>
    <td class="tg-s6z2"><b>Para</b></td>
    <td class="tg-031e">Os eleitores e parlamentares.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Que</b></td>
    <td class="tg-031e">Queiram consultar dados sobre o posicionamento dos parlamentares a fim de encontrar os que mais os representam. No caso do usuário ser o próprio candidato, analisar seu perfil.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>O MeRepresenta</b></td>
    <td class="tg-031e">É um Web App.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Que</b></td>
    <td class="tg-031e">Permite aos eleitores realizarem consultas, tanto de proposições como de parlamentares, e acessar um ranking de afinidade seu com os parlamentares.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Diferente dos</b></td>
    <td class="tg-031e">Meios comuns para adquirir informações a respeito dos candidatos, como televisão, jornais impressos e sites, que não são totalmente imparciais e que facilmente podem influenciar os usuários, principalmente aqueles que não possuem facilidade ao acesso à informação.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Nosso Produto</b></td>
    <td class="tg-031e">Tem como objetivo principal ser imparcial e fornecer o máximo de informações a respeito dos candidatos, permitindo assim, que o eleitor tenha sua própria visão a respeito da sua votação.</td>
  </tr>
</table>

### 3. Descrições dos Envolvidos e dos Usuários
---
#### 3.1 Resumo dos Envolvidos
Nome|Descrição|Responsabilidades
:--:|:-------:|:---------------:
Carla Silva Rocha Aguiar|Orientadora e avaliadora do Projeto e do Produto|Acompanhar e supervisionar o projeto e o produto
João Paulo Ribeiro|Couch|Acompanha e auxilia a equipe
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
:--:|:-------------------------
Eleitor Brasileiro|Usuário principal capaz de ver informações dos parlamentares e interagir com o aplicativo de forma a criar um ranking de palamentares que o represente.
Administrador do aplicativo|Selecionar as votações nominais a serem utilizadas pelos eleitores para que possam encontrar e interagir com dados dessas votações.


### 3.3 Ambiente do Usuário
<p align="justify">&emsp;&emsp;O software terá como ambiente de uso a plataforma web, que poderá ser acessada por computadores ou smartphones que possuam acesso a internet e um navegador web compatível. O ambiente tem integração com o Facebook e Google, de forma que exista mais de uma forma de login além do cadastro no aplicativo. </p>

### 3.4 Principais Necessidades dos Usuários ou dos Envolvidos

<table class="tg">
  <tr>
    <td class="tg-s6z2"><b>Necessidade</b></td>
    <td class="tg-031e">Acompanhamento dos representantes escolhidos</td>
    <td class="tg-031e">Auxílio na decisão de voto dos eleitores brasileiros</td>
    <td class="tg-031e">Imparcialidade nas informações obtidas</td>
    <td class="tg-031e">Facilidade na obtenção das informações reunidas</td>

  </tr>
  <tr>
    <td class="tg-s6z2"><b>Prioridade</b></td>
    <td class="tg-031e">Alta</td>
    <td class="tg-031e">Alta</td>
    <td class="tg-031e">Alta</td>
    <td class="tg-031e">Alta</td>

  </tr>
  <tr>
    <td class="tg-s6z2"><b>Preocupações</b></td>
    <td class="tg-031e">Os eleitores precisam ter conhecimento sobre o mandato dos candidatos eleitos</td>
    <td class="tg-031e">A sensação de falta de representatividade provoca um aumento de votos brancos e nulos</td>
    <td class="tg-031e">O aplicativo não pode pender para nenhum lado ideológico, pois o objetivo não é induzir ninguém, e sim conseguir mostrar todos os candidatos de forma imparcial</td>
    <td class="tg-031e">A falta de informação acessível impossibilita o avanço positivo da política</td>

  </tr>
  <tr>
    <td class="tg-s6z2"><b>Solução Atual</b></td>
    <td class="tg-031e">Sites jornalísticos que mostram os resultados gerais das principais votações políticas</td>
    <td class="tg-031e">Algumas ONGS são especializadas em mostrar o comportamento dos candidatos eleitos</td>
    <td class="tg-031e">--</td>
    <td class="tg-031e">--</td>

  </tr>
  <tr>
    <td class="tg-s6z2"><b>Soluções Propostas</b></td>
    <td class="tg-031e">Uma plataforma web que permita que aos eleitores maior acesso à informações de candidatos de forma intuitiva</td>
    <td class="tg-031e">Uma plataforma que permita ao eleitor encontrar um candidato que o represente</td>
    <td class="tg-031e">O aplicativo contará com dois cientistas políticos para validar quais informações são mais importantes, sendo que cada cientista defenderá um lado ideológico</td>
    <td class="tg-031e">Uma plataforma web que permita que aos eleitores maior acesso às informações sobre as votações do legislativo</td>

  </tr>
</table>

### 3.5 Alternativas e Concorrências
<p align="justify">&emsp;&emsp;Após pesquisas sobre concorrência, não foi encontrado nenhuma aplicação web que se assemelha ao software proposto, por isso é apresentado somente aplicativos mobile como concorrentes.</p>

#### 3.5.1 Voto x Veto

![3](https://user-images.githubusercontent.com/1852287/29688009-a832ed08-88f4-11e7-9b05-4bfc57f3a2a8.PNG)<br>
Figura 3. Print da tela principal do app Voto x Veto.
<br>
<p align="justify">&emsp;&emsp;O Voto x Veto possui mais de 50 mil downloads e é popularmente conhecido como o “Tinder das eleições”. Ele ganhou esse nome pois sua inspiração veio através dos aplicativos Tinder e Lulu, onde você pode dar match com outras pessoas de seu interesse.</p>
<p align="justify">&emsp;&emsp;No aplicativo, o usuário responde um questionário com Voto ou com Veto e com essas respostas o aplicativo traça um ranking com o candidato a presidente que tem um pensamento parecido com o seu.</p>


#### 3.5.2 Govern App

![capturar7](https://user-images.githubusercontent.com/1852287/29688036-ba013b8e-88f4-11e7-8375-ba66ce469e51.PNG)<br>
Figura 4. Print da página do Govern App na Play Store.
<br>
<p align="justify">&emsp;&emsp;O Govern possui mais de 1000 downloads na Google Play. Feito para dar suporte aos eleitores nas eleições 2016, o app foi reformado para ser uma rede social de acompanhamento político. A função mais importante do aplicativo é o mural, onde os usuários podem fazer postagens e comentários sobre os políticos da sua região. O usuário também pode acessar um banco de dados dos políticos da região com suas informações como partido, bens declarados, a nota atingida em pesquisas de opinião, entre outras. O software está disponível para Android e iOS.</p>

#### 3.5.3 Candidaturas

![capturar2](https://user-images.githubusercontent.com/1852287/29687949-7e5f84aa-88f4-11e7-892f-ef37e8b91152.PNG)<br>
Figura 5. Print da tela principal do app Candidaturas.
<br>
<p align="justify">&emsp;&emsp;O software Candidaturas pertence ao Tribunal Superior Eleitoral (TSE) e atualmente possui duas versões disponíveis, Candidaturas 2014 e Candidaturas 2016, para iOS e Android. Tem  cerca de 100.000 mil downloads e 79 avaliações. O aplicativo oferece um lista de candidatos para a eleição do ano correspondente e um ficha com as informações políticas e pessoais de cada concorrente a posição política escolhida. As informações contidas no software também estão presentes no site do Tribunal Superior Eleitoral (TSE).</p>

### 4. Visão Geral do Produto
---
### 4.1 Perspectiva do Produto

<p align="justify">&emsp;&emsp;A aplicação Web irá oferecer uma plataforma para acompanhamento das principais votações que ocorreram na Câmara dos Deputados e no Senado Federal. De forma que o usuário possa ter uma visão imparcial desses resultados e consiga identificar os candidatos que melhor se adequem a sua ideologia política. O software é dependente de um Big Data que contém as informações sobre os votos. Essa informação será retirada a partir de dados abertos do Senado Federal e da Câmara dos Deputados e será filtrada para que possa ser utilizada na aplicação.  O ambiente necessário para o funcionamento do sistema é um navegador web e conexão com a internet.</p>

### 4.2 Licenciamento

<p align="justify">&emsp;&emsp;A licença escolhida para o software é a GPLv3. Que se baseia em 4 liberdades:
<p align="justify">&emsp;&emsp;&emsp;1. A liberdade de usar o software para qualquer propósito;
<p align="justify">&emsp;&emsp;&emsp;2. A liberdade de mudar o software para abordar suas necessidades;
<p align="justify">&emsp;&emsp;&emsp;3. A liberdade de poder compartilhar o software com qualquer pessoa;
<p align="justify">&emsp;&emsp;&emsp;4. A liberdade de compartilhar as suas mudanças.
<p align="justify">&emsp;&emsp;A escolha foi feita, principalmente, por se tratar de um projeto de software livre e de código aberto. E ainda, por ter a necessidade de que as distribuições feitas a partir desse projeto sejam obrigatoriamente de código aberto.</p>

### 5. Requisitos
---

#### 5.1. Facilidade na obtenção das informações reunidas

<p align="justify">&emsp;&emsp;	O software deverá ser integrado com o Google e Facebook, de forma que o login dos usuários possa ser feito rapidamente através destas plataformas. Deve, ainda, ser de fácil acesso e uso para todos os tipos de usuários.</p>

#### 5.2. Imparcialidade nas informações obtidas

<p align="justify">&emsp;&emsp;O questionário deverá ser construído com base em dois especialistas da área, com o intuito de que o sistema seja totalmente imparcial.</p>

#### 5.3. Auxílio na decisão de voto dos eleitores brasileiros

<p align="justify">&emsp;&emsp;O sistema deverá manter dados sobre os políticos e suas posições nas votações das proposições, para que possa ser gerado um ranking de parlamentares para cada usuário.</p>

#### 5.4. Auxílio na decisão de voto dos eleitores brasileiros

<p align="justify">&emsp;&emsp;O sistema deverá manter os dados dos usuários e, com o auxílio do questionário, montar um perfil político para o mesmo.</p>


### 6. Restrições
---

#### 6.1. Restrições de escopo

<p align="justify">&emsp;&emsp;O projeto faz parte de uma disciplina do curso de Engenharia de Software da UnB, como a disciplina tem uma vida útil de 4 meses o escopo fica restrito para que a  implementação dos principais requisitos possa ser realizada.</p>

#### 6.2. Restrições do Sistema

<p align="justify">&emsp;&emsp;O software não deve promover candidatos, partidos e/ou propostas eleitorais e não deverá apresentar opiniões pessoais dos candidatos.</p>

### 7. Intervalos de Qualidade
---

### 7.1 Requisitos do Sistema

<p align="justify">&emsp;&emsp;1. Apenas os usuários com permissões de administradores do sistema poderão ter acesso aos dados referentes ao perfil político dos usuários comuns.
<p align="justify">&emsp;&emsp;2. O sistema pode ser acessado completamente via navegadores HTTP/HTML.
<p align="justify">&emsp;&emsp;3. O sistema poderá ser acessado de qualquer computador com acesso à internet e que possua um browser(ex: Google Chrome, Mozilla Firefox, Safari, etc) e também através de um dispositivo móvel.
</p>

### 7.2 Requisitos de Desempenho

<p align="justify">&emsp;&emsp;O sistema deverá responder de forma estável e previsível à qualquer evento ocorrido.
</p>

### 7.3 Requisitos de Usabilidade

<p align="justify">&emsp;&emsp;1. Os questionários referentes às votações das proposições devem ser respondidos de forma simples, prática e rápida, de modo que os usuários se deparem apenas com três opções de resposta como: “Sou a favor”, “Sou contra” e “Me abstenho”.
<p align="justify">&emsp;&emsp;2. A usabilidade do software deve ser fácil para eleitores que não possuem familiaridade com tecnologia.</p>


### 8. Precedência e Prioridade
---
<p align="justify">&emsp;&emsp;O problema de falta de representatividade nos cargos eletivos (1), descrito no tópico 2.1 deste documento, possui quatro necessidades, presentes no tópico 3.4, sendo elas: acompanhamento dos representantes escolhidos (1.1), auxílio na decisão de voto dos eleitores brasileiros (1.2), imparcialidade nas informações obtidas (1.3) e facilidade na obtenção das informações reunidas (1.4). Essas necessidades se dividem em requisitos de alto nível, estes se encontram na tabela abaixo: </p>

|Requisitos|Prioridade|
|:---------|:--------:|
|1.1.1 O sistema deve ser capaz de manter dados dos parlamentares|Alto|
|1.1.2 O sistema deve ser capaz de manter dados das proposições do Congresso Nacional|Alto|
|1.1.3 O sistema deve disponibilizar link para mais informações sobre as proposições|Baixo|
|1.1.4 O sistema deve ser capaz de manter dados sobre as votações das proposições|Alto|
|1.2.1 O sistema deve ser capaz de manter dados sobre o eleitor|Alto|
|1.2.2 O sistema deve ser capaz de realizar questionários para usuários e armazenar as respostas com objetivo de comparações futuras|Alto|
|1.2.3 O sistema deve ser capaz de comparar as respostas dos usuários, obtidas por meio dos questionários, com as respostas dos parlamentares, obtidas por meio das votações das proposições.|Alto|
|1.2.4 O sistema deve ser capaz de criar um sistema de ranking de deputados, com base na porcentagem de concordância entre os usuários e os parlamentares. |Alto|
|1.2.5 O sistema deve ser capaz de realizar busca por parlamentar|Médio|
|1.3.1 O questionário do sistema deve ser construído com base em especialistas da área|Alto|
|1.3.2 A disposição das informações obtidas no sistema deve ser imparcial|Alto|
|1.4.1 O sistema deve ter integração com o facebook para registro e login de usuários|Baixo|
|1.4.2 O sistema deve ter integração com o google para registro e login de usuários|Baixo|
|1.4.3 O sistema deve ser capaz de compartilhar resultado em redes sociais|Baixo|
|1.4.4 O sistema deve ser de fácil uso e acesso para a maioria dos eleitores brasileiros|Alto|
|1.4.5 O sistema deve apontar, de forma clara e simples, quais deputados e partidos possuem maior semelhança ideológica com o eleitor|Alto|

<p align="justify">&emsp;&emsp;Observação: o código numérico presente na tabela de requisitos refere-se a rastreabilidade do mesmo. Onde, o primeiro dígito indica o problema, o segundo a necessidade e o terceiro ao requisito em si. Por exemplo, um requisito 1.1.2 indica que este é o segundo requisito, da primeira necessidade, do primeiro problema.</p>

### 9. Bibliografia
---
>Ramires, Thammy. **Fabrica de Aplicativos**: Qual a diferença entre web app, app nativo e app híbrido? Disponivel em: http://fabricadeaplicativos.com.br/aprender/qual-diferenca-entre-web-app-app-nativo-e-aplicativo-hibrido/. Acessado em: 19 ago. 2017;

>Curto, Hayala. **O que é pmbok**; Disponível em: http://netproject.com.br/blog/o-que-e-pmbok/; Acesso em 19 de agosto de 2017;

>**Govern - Rede social política**; Disponível em: https://play.google.com/store/apps/details?id=br.com.digisystem.govern; Acesso em 23 de agosto de 2017;

>**Cinco aplicativos que ajudam você a fazer política**; Disponível em: http://portal.aprendiz.uol.com.br/2014/09/19/eleicoes-2-0-cinco-aplicativos-que-ajudam-voce-a-fazer-politica/; Acesso em 23 de agosto de 2017;

>**TSE lança aplicativo para divulgação de candidaturas**; Disponível em: http://www.tse.jus.br/imprensa/noticias-tse/2014/Julho/justica-eleitoral-lanca-aplicativo-para-divulgacao-de-candidaturas; Acesso em 23 de agosto de 2017;

>**Candidaturas**; Disponível em: https://itunes.apple.com/br/app/candidaturas/id898364507; Acesso em 23 de agosto de 2017;

>Smith, Brett; **A quick guide to GPLv3**; Disponível em: <https://www.gnu.org/licenses/quick-guide-gplv3.html>; Acesso em 26 de agosto de 2017.

>**Artigo Engenharia de Software 3 - Requisitos Não Funcionais**; Disponível em:
<http://www.devmedia.com.br/artigo-engenharia-de-software-3-requisitos-nao-funcionais/9525>;Acesso em 28 de agosto de 2017.
