# Documento de arquitetura

#MeRepresenta

### Histórico de versão

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|26/08/2017|1.1|Seções 1.1, 1.5, 2, 2.1 e 2.2 feitas|Amanda Muniz, Gustavo Inácio, Luciana Ribeiro e Vítor Cardoso|
|28/08/2017|1.2| Seções 1.1, 1.2, 1.3, 2, 2.1, 2.2 e 4.1 feitas ou alteradas|Amanda Muniz, Byron Kamal, Calebe Rios, Gustavo Inácio, Pedro Daniel, Vítor Cardoso|
|29/08/2017|1.3|Revisão e ajustes|Amanda Muniz, Calebe Rios, Gustavo Inácio, Vítor Cardoso|
|08/09/2017|1.4| Seções 4, 5, 6 e 7 feitas|Amanda Muniz, Byron Kamal, Calebe Rios, Gustavo Inácio e Luciana Ribeiro|

## Sumário

1. [Introdução](#1-introdução)  
  1.1. [Finalidade](#11-finalidade)  
  1.2. [Escopo](#12-escopo)  
  1.3. [Visão Geral](#13-visão-geral)  
2. [Representação da Arquitetura](#2-representação-da-arquitetura)  
3. [Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)  
4. [Visão dos Casos de Uso](#4-visão-dos-casos-de-uso)  
   4.1. [Atores](#41-atores)  
   4.2. [Diagrama dos Casos de Uso](#42-diagrama-dos-casos-de-uso)  
   4.2.1. [Descrição dos Casos de Uso](#421-descrição-dos-casos-de-uso)
5. [Visão Lógica](#5-visão-lógica)  
   5.1. [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](#51-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)  
   5.1.1. [Diagrama de classes](#511-diagrama-de-classes)  
   5.1.2. [Diagrama de pacote](#512-diagrama-de-pacote)  
   5.1.3. [Banco de Dados](#513-banco-de-dados)  
   5.1.3.1. [Conceitual](#5131-conceitual)  
   5.1.3.2. [Lógico](#5132-lógico)  
6. [Visão Lógica](#6-visão-lógica)  
7. [Referências Bibliográficas](#7-referências-bibliográficas)  


### 1. Introdução
---
### 1.1 Finalidade

<p align="justify">&emsp;&emsp;Nesse documento será apresentada a visão sobre a arquitetura da aplicação web “Me Representa”, utilizando diferentes aspectos arquiteturais para ilustrar as características do software. O documento deve esclarecer, explicar e formalizar como será modelada a arquitetura do sistema, tendo como base os requisitos do sistema.</p>

### 1.2 Escopo
<p align="justify">&emsp;&emsp;O objetivo deste documento é guiar os desenvolvedores na construção do projeto, para que todos os aspectos do desenvolvimento estejam bem definidos e que todos os envolvidos tenham onde recorrer em caso de dúvidas.</p>

### 1.3 Visão Geral
<p align="justify">&emsp;&emsp;Este documento contém os detalhes sobre as características arquiteturais escolhidas pela equipe de desenvolvimento para a solução em software do projeto “Me Representa” . Nele está contido os seguintes pontos, respectivamente: Representação da Arquitetura, Metas e Restrições de Arquitetura, Visão de Casos de Uso, visão lógica,Visão de Lógica, Visão de Processos, Visão de Implantação, Visão de Implementação, Visão de Dados, tamanho e Desempenho, Qualidade e Referências bibliográficas.</p>

### 2. Representação da Arquitetura

<p align="justify">&emsp;&emsp;O padrão de arquitetura será uma adaptação do Model-View-Controller, que separa as formas de interação entre software e usuário. Essa adaptação será o padrão <i>Model-Controller-Controller-View</i>. Para que isso ocorra existirá uma uma integração entre as tecnologias Django Rest framework versão 3 com uma combinação entre o React 15.4.0 e o Redux 3.7.2.</p>

### 2.1 Django Rest framework (versão 3)

<p align="justify">&emsp;&emsp;Django API Rest é um framework que facilita a construção de Web APIs. O Django fará o papel de um <i>Model-Controller</i>, capturando as informações do banco de dados original do governo, chamado de Dados Abertos. Uma vez que essas informações forem retiradas o Controller irá separá-las, guardando no banco de dados da aplicação somente aquelas que forem ser utilizadas. Ele também será usado para construir um API que passará as informações deste banco de dados local para o Redux.</p>

![untitled diagram](https://user-images.githubusercontent.com/1852287/29849208-a8dcfd92-8cfb-11e7-841a-b3e0dcd9b7c8.png)<br>
Figura 1. Modelo do Django Rest Framework.

### 2.2 React/Redux

<p align="justify">&emsp;&emsp;A combinação entre o  React e o Redux irá realizar a função de um <i>View-Controller</i>.  O React.js é uma biblioteca JavaScript e será utilizada para  representar a camada <i>View</i>, já que facilita a construção de componentes reutilizáveis e bem modularizados. O Redux funcionará como a camada <i>Controller</i>, para definir e controlar os estados da aplicação e os dados que serão passados para os componentes através das ações ocorridas.</p>

<img src=https://camo.githubusercontent.com/9de527b9432cc9244dc600875b46b43311918b59/68747470733a2f2f73332e616d617a6f6e6177732e636f6d2f6d656469612d702e736c69642e65732f75706c6f6164732f3336343831322f696d616765732f323438343739302f415243482d5265647578322d657874656e6465642d7265616c2d6465636c657261746976652e676966 width="300"><br>
Figura 2. Representação do funcionamentos do React+Redux.

<p align="justify">&emsp;&emsp;Na camada <i>View</i>, ao ocorrer algum evento em algum componente React, é enviada uma <i>Action</i> para a <i>Store</i> que passará dois argumentos para a <i>Reducer</i>, o estado atual do componente e a ação realizada. A <i>Reducer</i> irá computar o próximo estado do componente. Desse modo é possível obter componentes conexos e independentes, gerando maior confiabilidade no sistema.</p>


![react-redux](https://user-images.githubusercontent.com/1852287/29901616-5f96eda8-8dcf-11e7-9fda-dd0fc0d814e4.png)
<br>
Figura 3. Modelo do React+Redux.

### 3. Metas e Restrições de Arquitetura
---
<p align="justify">&emsp;&emsp;O sistema Me Representa será desenvolvido para ser funcional apenas quando o usuário estiver online para acessar o banco de dados da disciplina. Por rodar diretamente de um navegador, ela não está restrita a um sistema operacional ou plataforma.</p>
<p align="justify">&emsp;&emsp;Será feita uma API com Django Rest Framework que tratará as informações presentes no banco de dados. Esses dados serão acessados pela Reducer, que é responsável por criar as rotas entre a Action e Store. O front-end será feito utilizando o React. O padrão que será utilizado Model-Controller-Controller-View, Dessa maneira, tudo que for desenvolvido pode ser refatorado com facilidade, caso seja necessário.</p>
<p align="justify">&emsp;&emsp;Será utilizado o ambiente Ubuntu 16.04, com Django Rest framework versão 3 e uma combinação entre o React 15.4.0 e o Redux 3.7.2.</p>
<p align="justify">&emsp;&emsp;As equipes serão dividida, em primeiro momento, entre equipe de desenvolvimento e de gestão, obedecendo a metodologia RUP. No segundo momento, não haverá divisão de função, seguindo alguns princípios da metodologia ágil.</p>

### 4. Visão dos Casos de Uso
---

### 4.1 Atores
1. Usuário Cadastrado: Usuário capaz de responder questionário, visualizar ranking e acessar dados de votações e parlamentares.
2. Usuário não cadastrado: Usuário capaz de criar uma conta.
3. Usuário Administrador: Usuário capaz de elaborar questionário e acessar dados de votações e parlamentares.


### 4.2 Diagrama dos Casos de Uso

![diagrama de caso de uso](https://user-images.githubusercontent.com/22080321/30236837-aa7fdf56-94f9-11e7-962a-fc46a94d2e24.png)
Figura 4. Diagrama dos Casos de Uso

### 4.2.1 Descrição dos Casos de Uso

<p align="justify">&emsp;&emsp;A seguir são descritos os casos de uso presentes no diagrama:</p>

<p align="justify">&emsp;&emsp;<b>UC01 - Cadastrar usuário</b>
Este caso de uso permite ao usuário se cadastrar na aplicação. Esse cadastro poderá ser feito na própria aplicação utilizando contas do Facebook ou Google.</b>

<p align="justify">&emsp;&emsp;<b>UC02 - Acessar cadastro</b>
O  usuário poderá acessar seu cadastro na aplicação.</p>

<p align="justify">&emsp;&emsp;<b>UC03 - Alterar cadastro</b>
O usuário poderá alterar alguma informação fornecida no cadastro anteriormente.</p>

<p align="justify">&emsp;&emsp;<b>UC04 - Remover cadastro</b>
O usuário poderá remover seu cadastro do sistema.</p>

<p align="justify">&emsp;&emsp;<b>UC05 - Elaborar questionário</b>
O administrador poderá criar o questionário que deverá ser respondido pelo usuário comum.</p>

<p align="justify">&emsp;&emsp;<b>UC06 - Responder questionário</b>
O usuário poderá responder questionários referentes às proposições adquiridas nos dados abertos do governo.</p>

<p align="justify">&emsp;&emsp;<b>UC07 - Alterar resposta da questão</b>
O usuário poderá alterar as respostas da questão.</p>

<p align="justify">&emsp;&emsp;<b>UC08 - Traçar perfil ideológico do usuário</b>
O sistema irá traçar o perfil ideológico dos usuários com base nos resultados dos questionários respondidos por eles.</p>

<p align="justify">&emsp;&emsp;<b>UC09 - Traçar perfil ideológico do candidato</b>
O sistema irá traçar o perfil ideológico dos candidatos com base nas votações deles nas proposições. Já os candidatos que nunca participaram de votações deverão responder um questionário para formarem dados referentes aos seus posicionamentos políticos.</p>

<p align="justify">&emsp;&emsp;<b>UC10 - Relacionar perfil do usuário com candidato</b>
O sistema irá relacionar os usuários com os candidatos que melhor se adequem ao seu perfil ideológico.</p>

<p align="justify">&emsp;&emsp;<b>UC11 - Criar ranking dos candidatos</b>
O sistema irá criar um ranking de candidatos para cada usuário com base nos perfis ideológicos deles.</p>

<p align="justify">&emsp;&emsp;<b>UC12 - Acessar ranking</b>
Os atores irão acessar o ranking</p>

<p align="justify">&emsp;&emsp;<b>UC13 - Acessar dados das proposições</b>
Os atores irão acessar dados referentes às proposições dos Dados abertos do governo.</p>

<p align="justify">&emsp;&emsp;<b>UC14 - Acessar dados das votações</b>
Os atores irão acessar dados referentes às votações nos Dados Abertos do governo.</p>

<p align="justify">&emsp;&emsp;<b>UC15 - Acessar dados dos candidatos</b>
	Os atores poderão acessar os dados principais dos candidatos.</p>

<p align="justify">&emsp;&emsp;<b>UC16 - Realizar busca por parlamentares</b>
	Os atores poderão realizar busca pelos deputados.</p>

<p align="justify">&emsp;&emsp;<b>UC17 - Compartilhar ranking em redes sociais</b>
O usuário poderá compartilhar seu ranking pessoal em redes sociais como Facebook e Google+.</p>

### 5. Visão Lógica
---
### 5.1 Pacotes de Design Significativos do Ponto de Vista da Arquitetura

### 5.1.1 Diagrama de Classes

![copy of diagrama de classe antigo](https://user-images.githubusercontent.com/22080321/30236839-d6107e00-94f9-11e7-86df-86b5d6a6db57.png)
Figura 5. Diagrama de Classe.

### 5.1.2 Diagrama de Pacote

![diagrama de pacote](https://user-images.githubusercontent.com/22080321/30236841-f1bd400c-94f9-11e7-8942-73568e1155a2.png)

Figura 6. Diagrama de Pacote.

### 5.1.3 Banco de Dados

### 5.1.3.1 Conceitual

![conceitual](https://user-images.githubusercontent.com/22080321/30236842-0be254c2-94fa-11e7-8f97-fa42330a0787.jpg)
Figura 7. ME-R Conceitual

### 5.1.3.2 Lógico

![logico](https://user-images.githubusercontent.com/22080321/30236848-491f0100-94fa-11e7-9316-89d6ee38825c.jpg)
Figura 8. ME-R Lógico

### 6. Visão Lógica
---
<p align="justify">&emsp;&emsp;A visão lógica da aplicação é composta por quatro pacotes principais: API, Controller, Redux e React.</p>
<p align="justify">&emsp;&emsp;A API é responsável por fazer as requisições, a comunicação e os pedidos de acesso ao banco de dados, de forma geral ela é responsável por automatizar as modificações e acessos necessários aos dados.</p>
<p align="justify">&emsp;&emsp;Controller faz o controle da entrada de dados e dependendo do tipo de entrada são gerados comandos para a View ou para a Model.</p>
<p align="justify">&emsp;&emsp;O Redux é quem faz as requisições para a API, através das actions, e filtra os dados que vem dela, com as Reducers. Ele também deixa os dados disponíveis para o React através de sua Store.</p>
<p align="justify">&emsp;&emsp;O React é uma biblioteca do JavaScript que utiliza dados, os quais podem ser atualizados sem a necessidade de atualizar a página. No software, ele é responsável por criar interfaces para usuários, isto é, é a parte responsável por interagir com o usuário. Estas interfaces são responsivas, isso quer dizer, elas se adequam ao dispositivo usado, seja mobile e/ou desktop.</p>

### 7. Referências Bibliográficas

> Django Rest Framework; Disponível em: <http://www.django-rest-framework.org/>; Acesso em 28 de agosto de 2017.

> BRENDON, Hudson. Criando API Rest com Django Rest Framework; Disponível em: <https://medium.com/grupy-rn/criando-api-rest-com-django-rest-framework-1-10-e77208f7e5b9>; Acesso em 28 de agosto de 2017.

>Dados Abertos; Disponível em: <http://dados.gov.br/>; Acesso em 28 de agosto de 2017.

>EVANS, David; React - Redux - dapp; Disponível em: <https://github.com/davidoevans/react-redux-dapp>; Acesso em 28 de agosto de 2017.

>About Node.js; Disponível em:
<https://nodejs.org/en/about/>; Acesso em 28 de agosto de 2017.

>Data Flow; Disponível em: <http://redux.js.org/docs/basics/DataFlow.html>; Acesso em 28 de agosto de 2017.


