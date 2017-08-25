# Documento de Visão

#MeRepresenta

#### Histórico de Versão

Data|Versão|Descrição|Autores
:---:|:------:|:-----:|:------:
18/08/2017|0.0|Criação do Documento|Vítor Cardoso, Amanda Menezes, Luciana Albuquerque, Byron Kamal, Calebe Rios
19/08/2017|1.1|Seção 1 feita|Gustavo Inácio
19/08/2017|1.2|Seções 1.1 e 2.2 feitas|Luciana Ribeiro
19/08/2017|1.3|Seções 1.3 e 2.1 feitas|Byron Kamal
19/08/2017|1.4|Seções 1.4, 3.1 e 3.2 feitas|Calebe Rios
22/08/2017|1.5|Revisão e ajustes do item 1 ao item 3.2|Amanda Muniz
23/08/2017|1.6|Revisão, ajustes e criação dos itens 1.1, 3.3, 3.5|Amanda Muniz, Byron Kamal, Calebe Rios, Gustavo Inácio, Luciana Ribeiro, Vítor Cardoso
24/08/2017|1.7|Revisão, ajustes e criação dos itens 4 ao 8|Amanda Muniz, Byron Kamal, Calebe Rios, Gustavo Inácio, Luciana Ribeiro e Vítor Cardoso

## Sumário

1. [Introdução](#1-introdução)  
  1.1. [Escopo](#11-escopo)  
  1.2. [Definições, Acrônimos e Abreviações](#12-definições-acrônimos-e-abreviações)  
  1.3. [Visão Geral do Documento](#13-visão-geral-do-documento)  
2. [Posicionamento](#2-posicionamento)  
  2.1. [Descrição do Problema](#21-1descrição-do-problema)  
  2.2. [Sentença de Posição do Produto](#22-sentença-de-posição-do-produto)  
3. [Descrições do Envolvidos e dos Usuários](#3-descrições-do-envolvidos-e-dos-usuários)  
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
  4.2. [Resumo dos Recursos](#42-resumo-dos-recursos)  
  4.3. [Licenciamento e Instalação](#44-licenciamento-e-instalação)  
5. [Requisitos](#5-requisitos)  
  5.1. [Login integrado ao Google e Facebook](#51-login-integrado-ao-google-e-facebook)  
  5.2. [Questionário para definição de perfil do eleitor](#52-questionário-para-definição-de-perfil-do-eleitor)  
  5.3. [Lista com ranking de candidatos](#53-lista-com-ranking-de-candidatos)  
  5.4. [Link para informações sobre as votações](#54-link-para-informações-sobre-as-votações)  
  5.5. [Segurança e privacidade](#55-segurança-e-privacidade)  
6. [Restrições](#6-restrições)  
  6.1. [Restrições de escopo](#61-restrições-de-escopo)  
  6.2. [Restrições do sistema](#62-restrições-do-sistema)  
7. [Intervalos de Qualidade](#7-intervalos-de-qualidade)  
  7.1. [Padrões Aplicáveis](#71-padrões-aplicáveis)  
  7.2. [Requisitos do Sistema](#72-requisitos-do-sistema)  
  7.3. [Requisitos de Desempenho](#73-requisitos-de-desempenho)  
8. [Precedência e Prioridade](#8-precedência-e-prioridade)  
9. [Bibliografia](#9-bibliografia)  

### 1. Introdução
----
<p align="justify">&emsp;&emsp;O seguinte documento especifica de maneira geral as características da aplicação Web Me Representa. De forma a definir o escopo e os aspectos do projeto, tais como, a justificativa, o público alvo, as tecnologias e os problemas que a aplicação deve solucionar.</p>

### 1.1 Escopo
<p align="justify">&emsp;&emsp;O projeto tem como finalidade suprir a falta de representatividade política com a qual a população brasileira vem sofrendo, auxiliando, de forma reflexiva, os eleitores em futuras votações do poder legislativo. O software deve ser capaz de sistematizar as votações realizadas na Câmara e no Senado Federal para traçar o perfil dos candidatos, de forma que o usuário possa encontrar o representante governamental que melhor se assemelha ao seu posicionamento político. O aplicativo deve ainda exibir uma lista com informações sobres esses candidatos, visando ser totalmente imparcial.
</p>

### 1.2 Definições, Acrônimos e Abreviações

ABREVIAÇÃO|DEFINIÇÃO
:--------:|:-------
Web App| Página da web que funciona apenas online. Pode ser acessado de qualquer navegador e funciona nas plataformas mobile e computador.
RUP| É um framework iterativo e incremental de desenvolvimento de software. Será o modelo de desenvolvimento usado na primeira parte da disciplina.
GPP| Gestão de Portfólio e Projeto de software. Os alunos de GPP são responsáveis pela gestão do projeto de software baseado nos princípios do PMBOK.
MDS| Métodos de Desenvolvimento de Software. Os alunos de MDS são responsáveis pelo desenvolvimentos do projeto de software.
PMBOK| Guia do PMI (Project Management Institute - em português: Instituto do Gerenciamento de Projetos) no qual há um compilado de princípios de gerenciamento de projetos. Este guia é dividido em três partes principais conceitos: o ciclo de vida do projeto, o processo administrativo do projeto e as áreas de conhecimento.

### 1.3 Visão Geral do Documento
<p align="justify">&emsp;&emsp;Este documento explica detalhes da aplicação Me Representa, de forma a esclarecer suas características. Exibe, ainda, uma visão geral do projeto a fim de elucidar sucintamente todos os requisitos e funcionalidades do sistema. Inclusive, serão abordados os problemas a serem resolvidos pela aplicação e a forma de sua solução. Sendo assim um documento de apoio para futuras implementações e dúvidas.</p>

### 2. Posicionamento
---
### 2.1 Descrição do Problema

<table class="tg">
  <tr>
    <td class="tg-s6z2"><b>O problema de</b></td>
    <td class="tg-031e">Ausência de representatividade e informações acessíveis sobre candidatos do poder legislativo para os eleitores brasileiros e/ou naturalizados.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Afeta</b></td>
    <td class="tg-031e">Eleitores brasileiros.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Cujo impacto é</b></td>
    <td class="tg-031e">A insatisfação do eleitor diante do atual cenário político.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Uma boa solução seria</b></td>
    <td class="tg-031e">Um ambiente web na qual os eleitores possam ter acesso às informações sobre candidatos do poder legislativo de forma acessível e imparcial.</td>
  </tr>
</table>

### 2.2 Sentença de Posição do Produto

<table class="tg">
  <tr>
    <td class="tg-s6z2"><b>Para</b></td>
    <td class="tg-031e">Os eleitores e candidatos do poder legislativo.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Que</b></td>
    <td class="tg-031e">Queiram consultar dados sobre o posicionamento dos candidatos a fim de encontrar os que mais os representam. No caso do usuário ser o próprio candidato, analisar seu perfil.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>O MeRepresenta</b></td>
    <td class="tg-031e">É um Web App.</td>
  </tr>
  <tr>
    <td class="tg-s6z2"><b>Que</b></td>
    <td class="tg-031e">Permite aos eleitores realizarem consultas e traçarem o perfil dos candidatos que mais se adequem aos pensamentos e ideologias do usuário.</td>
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
Eleitor Brasileiro|Usuário principal capaz de ver informações dos políticos e interagir com o aplicativo de forma a traçar um perfil de candidato que o represente.
Administrador do aplicativo|Selecionar as votações nominais a serem utilizadas pelos eleitores para que possam encontrar e interagir com dados dessas votações.


### 3.3 Ambiente do Usuário
<p align="justify">&emsp;&emsp;O software terá como ambiente de uso a plataforma web, que poderá ser acessada por computadores ou smartphones que possuam acesso a internet e um navegador web compatível. O ambiente tem integração com o Facebook e Google, de forma que exista mais de uma forma de login além do cadastro no aplicativo. </p>

### 3.4 Principais Necessidades dos Usuários ou dos Envolvidos


<table class="tg">
  <tr>
    <td class="tg-s6z2"><b>Necessidade</b></td>
    <td class="tg-031e">Dos eleitores encontrarem representantes políticos que melhor representem seus posicionamentos.</td>
    <td class="tg-031e">Ter informações sobre o comportamento de seus candidatos durante seus mandatos .</td>
    <td class="tg-031e">Imparcialidade do aplicativo.</td>

  </tr>
  <tr>
    <td class="tg-s6z2"><b>Prioridade</b></td>
    <td class="tg-031e">Alta.</td>
    <td class="tg-031e">Alta.</td>
    <td class="tg-031e">Alta.</td>

  </tr>
  <tr>
    <td class="tg-s6z2"><b>Preocupações</b></td>
    <td class="tg-031e">A sensação de falta de representatividade provoca um aumento de votos brancos e nulos.</td>
    <td class="tg-031e">A falta de informação acessível impossibilita o avanço positivo da política.</td>
    <td class="tg-031e">O aplicativo não pode pender para nenhum lado ideológico, pois o objetivo não é induzir ninguém, e sim conseguir mostrar todos os candidatos de forma imparcial.</td>

  </tr>
  <tr>
    <td class="tg-s6z2"><b>Solução Atual</b></td>
    <td class="tg-031e">--</td>
    <td class="tg-031e">--</td>
    <td class="tg-031e">--</td>

  </tr>
  <tr>
    <td class="tg-s6z2"><b>Soluções Propostas</b></td>
    <td class="tg-031e">Uma plataforma que permita ao eleitor encontrar um candidato que o represente.</td>
    <td class="tg-031e">Uma plataforma web que permita que aos eleitores maior acesso à informações de candidatos de forma intuitiva.</td>
    <td class="tg-031e">O aplicativo contará com dois cientistas políticos para validar quais informações são mais importantes, sendo que cada cientista defenderá um lado ideológico.</td>

  </tr>   
</table>

### 3.5 Alternativas e Concorrência
<p align="justify">&emsp;&emsp;Após pesquisas sobre concorrência, não foi encontrado nenhuma aplicação web que se assemelha ao software proposto, por isso é apresentado somente aplicativos mobile como concorrentes.</p>

#### 3.5.1 Voto x Veto

![3](https://user-images.githubusercontent.com/1852287/29688009-a832ed08-88f4-11e7-9b05-4bfc57f3a2a8.PNG)

<br>
<p align="justify">&emsp;&emsp;O Voto x Veto possui mais de 50 mil downloads e é popularmente conhecido como o “Tinder das eleições”. Ele ganhou esse nome pois sua inspiração veio através dos aplicativos Tinder e Lulu, onde você pode dar match com outras pessoas de seu interesse.</p>
<p align="justify">&emsp;&emsp;No aplicativo, o usuário responde um questionário com Voto ou com Veto e com essas respostas o aplicativo traça um ranking com o candidato a presidente que tem um pensamento parecido com o seu.</p>


#### 3.5.2 Govern App

![capturar7](https://user-images.githubusercontent.com/1852287/29688036-ba013b8e-88f4-11e7-8375-ba66ce469e51.PNG)

<br>
<p align="justify">&emsp;&emsp;O Govern possui mais de 1000 downloads na Google Play. Feito para dar suporte aos eleitores nas eleições 2016, o app foi reformado para ser uma rede social de acompanhamento político. A função mais importante do aplicativo é o mural, onde os usuários podem fazer postagens e comentários sobre os políticos da sua região. O usuário também pode acessar um banco de dados dos políticos da região com suas informações como partido, bens declarados, a nota atingida em pesquisas de opinião, entre outras. O software está disponível para Android e iOS.</p>

#### 3.5.3 Candidaturas

![capturar2](https://user-images.githubusercontent.com/1852287/29687949-7e5f84aa-88f4-11e7-892f-ef37e8b91152.PNG)

<br>
<p align="justify">&emsp;&emsp;O software Candidaturas pertence ao Tribunal Superior Eleitoral (TSE) e atualmente possui duas versões disponíveis, Candidaturas 2014 e Candidaturas 2016, para iOS e Android. Tem  cerca de 100.000 mil downloads e 79 avaliações. O aplicativo oferece um lista de candidatos para a eleição do ano correspondente e um ficha com as informações políticas e pessoais de cada concorrente a posição política escolhida. As informações contidas no software também estão contidas no site do Tribunal Superior Eleitoral (TSE).</p>

### 4. Visão Geral do Produto
---
### 4.1 Perspectiva do Produto

<p align="justify">&emsp;&emsp;A aplicação Web irá oferecer uma plataforma para acompanhamento das principais votações que ocorreram na Câmara dos deputados e no Senado Federal. De forma que o usuário possa ter uma visão imparcial desses resultados e consiga identificar os candidatos que melhor se adequem a sua ideologia política. O software é dependente de um Big Data que contém as informações sobre os votos. Essa informação será retirada a partir de dados abertos do Senado Federal e da Câmara dos Deputados e será filtrada para que possa ser utilizada na aplicação.  O ambiente necessário para o funcionamento do sistema é um navegador web e conexão com a internet.</p>

### 4.2 Resumo dos Recursos

Benefício para o Cliente|Recursos de Suporte
:----------------------:|:-----------------:
|
### 4.3 Licenciamento e Instalação

### 5. Requisitos
---

#### 5.1. Login integrado ao Google e Facebook

<p align="justify">&emsp;&emsp;O software deverá ser integrado com o Google e Facebook, de forma que o login dos usuários possa ser feito rapidamente através destas plataformas.</p>

#### 5.2. Questionário para definição de perfil do eleitor

<p align="justify">&emsp;&emsp;Deverão ser apresentadas ao usuário entre 20 e 25 questões relativas às votações nominais mais relevantes ocorridas atualmente. O usuário terá opções simples e curtas de resposta, como: “A favor”, “Contra”, “Abstenção”, para o sistema possa colher dados sobre seu perfil político.</p>

#### 5.3. Lista com ranking de candidatos

<p align="justify">&emsp;&emsp;Será apresentada, aos usuários que já tenham o questionário respondido, uma lista com cerca de 5 à 10 candidatos que se posicionaram nas votações nominais de forma mais semelhante as opiniões do usuário. Esta lista de candidatos compatíveis deverá ser apresentada como um ranking, e deverá conter informações básicas sobre os candidatos como: partido e situação eleitoral.</p>

#### 5.4. Link para informações sobre as votações

<p align="justify">&emsp;&emsp;O sistema deverá disponibilizar links para o conteúdo oficial das votações, a fim de permitir que usuários se informem de maneira imparcial.</p>

#### 5.5. Segurança e privacidade

<p align="justify">&emsp;&emsp;O aplicativo deve contar com um sistema de segurança de dados rígido e eficiente para que não haja distorção nos dados apresentados sobre candidatos e para que informações sobre o posicionamento político dos eleitores sejam protegidas.</p>

### 6. Restrições
---

#### 6.1. Restrições de escopo

<p align="justify">&emsp;&emsp;O projeto faz parte de uma disciplina do curso de Engenharia de Software da UnB, como a disciplina tem uma vida útil de 4 meses o escopo fica restrito para que a  implementação dos principais requisitos possa ser realizada.</p>

#### 6.2. Restrições do Sistema

<p align="justify">&emsp;&emsp;O software não deve promover candidatos, partidos e/ou propostas eleitorais e não deverá apresentar opiniões pessoais dos candidatos.</p>

### 7. Intervalos de Qualidade
---
### 7.1 Padrões Aplicáveis

<p align="justify">&emsp;&emsp;</p>

### 7.2 Requisitos do Sistema

<p align="justify">&emsp;&emsp;</p>

### 7.3 Requisitos de Desempenho

<p align="justify">&emsp;&emsp;</p>

### 8. Precedência e Prioridade
---
|Requisitos|Prioridade|
|:---------|:--------:|
|Login integrado ao Google e Facebook|Alto|
|Questionário para a definição do perfil do eleitor|Alto|
|Lista com ranking dos candidatos|Alto|
|Link para informações sobre a votação|Alto|
|Segurança e privacidade|Alto|

### 9. Bibliografia
---
>Ramires, Thammy. **Fabrica de Aplicativos**: Qual a diferença entre web app, app nativo e app híbrido? Disponivel em: http://fabricadeaplicativos.com.br/aprender/qual-diferenca-entre-web-app-app-nativo-e-aplicativo-hibrido/. Acessado em: 19 ago. 2017;

>Curto, Hayala. **O que é pmbok**; Disponível em: http://netproject.com.br/blog/o-que-e-pmbok/; Acesso em 19 de agosto de 2017;

>**Govern - Rede social política**; Disponível em: https://play.google.com/store/apps/details?id=br.com.digisystem.govern; Acesso em 23 de agosto de 2017;

>**Cinco aplicativos que ajudam você a fazer política**; Disponível em: http://portal.aprendiz.uol.com.br/2014/09/19/eleicoes-2-0-cinco-aplicativos-que-ajudam-voce-a-fazer-politica/; Acesso em 23 de agosto de 2017;

>**TSE lança aplicativo para divulgação de candidaturas**; Disponível em: http://www.tse.jus.br/imprensa/noticias-tse/2014/Julho/justica-eleitoral-lanca-aplicativo-para-divulgacao-de-candidaturas; Acesso em 23 de agosto de 2017;

>**Candidaturas**; Disponível em: https://itunes.apple.com/br/app/candidaturas/id898364507; Acesso em 23 de agosto de 2017;



