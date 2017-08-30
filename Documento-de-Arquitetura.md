# Documento de arquitetura

#MeRepresenta

### Histórico de versão

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|26/08/2017|1.1|Seções 1.1, 1.5, 2, 2.1 e 2.2 feitas|Amanda Muniz, Gustavo Inácio, Luciana Ribeiro e Vítor Cardoso|
|28/08/2017|1.2| Seções 1.1, 1.2, 1.3, 2, 2.1, 2.2 e 4.1 feitas ou alteradas|Amanda Muniz, Byron Kamal, Calebe Rios, Gustavo Inácio, Pedro Daniel, Vítor Cardoso|
|29/08/2017|1.3|Revisão e ajustes|Amanda Muniz, Calebe Rios, Gustavo Inácio, Vítor Cardoso|

## Sumário

1. [Introdução](#1-introdução)  
  1.1. [Finalidade](#11-finalidade)  
  1.2. [Escopo](#12-escopo)  
  1.3. [Visão Geral](#13-visão-geral)  
2. [Representação da Arquitetura](#2-representação-da-arquitetura)  
3. [Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)  
4. [Visão de Casos de Uso](#4-visão-de-casos-de-uso)  
  4.1 [Realizações de Casos de Uso](#41-realizações-de-casos-de-uso)  
5. [Visão Lógica](#5-visão-lógica)  
  5.1 [Visão Geral](#51-visão-geral)  
  5.2 [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](#52-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)  
6. [Visão de Processos](#6-visão-de-processo)  
7. [Visão de Implantação](#7-visão-de-implantação)  
8. [Visão de Implementação](#8-visão-de-implementação)  
  8.1 [Visão Geral](#81-visão-geral)  
  8.2 [Camadas](#82-camadas)  
9. [Visão de Dados](#9-visão-de-dados)  
10. [Tamanho e Desempenho](#10-tamanho-e-desempenho)  
11. [Qualidade](#11-qualidade)  
12. [Referências](#-referências)  

### 1.                  Introdução
---
### 1.1               Finalidade

<p align="justify">&emsp;&emsp;Nesse documento será apresentada a visão sobre a arquitetura da aplicação web “Me Representa”, utilizando diferentes aspectos arquiteturais para ilustrar as características do software. O documento deve esclarecer, explicar e formalizar como será modelada a arquitetura do sistema, tendo como base os requisitos do sistema.</p>

### 1.2               Escopo
<p align="justify">&emsp;&emsp;O objetivo deste documento é guiar os desenvolvedores na construção do projeto, para que todos os aspectos do desenvolvimento estejam bem definidos e que todos os envolvidos tenham onde recorrer em caso de dúvidas.</p>

### 1.3               Visão Geral
<p align="justify">&emsp;&emsp;Este documento contém os detalhes sobre as características arquiteturais escolhidas pela equipe de desenvolvimento para a solução em software do projeto “Me Representa” . Nele está contido os seguintes pontos, respectivamente: Representação da Arquitetura, Metas e Restrições de Arquitetura, Visão de Casos de Uso, visão lógica,Visão de Lógica, Visão de Processos, Visão de Implantação, Visão de Implementação, Visão de Dados, tamanho e Desempenho, Qualidade e Referências bibliográficas.</p>

### 2.                  Representação da Arquitetura

<p align="justify">&emsp;&emsp;O padrão de arquitetura será uma adaptação do Model-View-Controller, que separa as formas de interação entre software e usuário. Essa adaptação será o padrão Model-Controller-Controller-View. Para que isso ocorra existirá uma uma integração entre as tecnologias Django Rest framework versão 3 com uma combinação entre o React 15.4.0 e o Redux 3.7.2.</p>

### 2.1. Django Rest framework (versão 3)

<p align="justify">&emsp;&emsp;Django API Rest é um framework que facilita a construção de Web APIs. O Django fará o papel de um Model-Controller, capturando as informações do banco de dados original do governo, chamado de Dados Abertos. Uma vez que essas informações forem retiradas o Controller irá separá-las, guardando no banco de dados da aplicação somente aquelas que forem ser utilizadas. Ele também será usado para construir um API que passará as informações deste banco de dados local para o Redux.</p>

![untitled diagram](https://user-images.githubusercontent.com/1852287/29849208-a8dcfd92-8cfb-11e7-841a-b3e0dcd9b7c8.png)<br>
Figura 1. Modelo do Django Rest Framework.

### 2.2. React/Redux

<p align="justify">&emsp;&emsp;A combinação entre o  React e o Redux irá realizar a função de um View-Controller.  O React.js é uma biblioteca JavaScript e será utilizada para  representar a camada View, já que facilita a construção de componentes reutilizáveis e bem modularizados. O Redux funcionará como a camada Controller, para definir e controlar os estados da aplicação e os dados que serão passados para os componentes através das ações ocorridas.</p>

<img src=https://camo.githubusercontent.com/9de527b9432cc9244dc600875b46b43311918b59/68747470733a2f2f73332e616d617a6f6e6177732e636f6d2f6d656469612d702e736c69642e65732f75706c6f6164732f3336343831322f696d616765732f323438343739302f415243482d5265647578322d657874656e6465642d7265616c2d6465636c657261746976652e676966 width="300"><br>
Figura 2. Representação do funcionamentos do React+Redux.

<p align="justify">&emsp;&emsp;Na camada View, ao ocorrer algum evento em algum componente React, é enviada uma Action para a Store que passará dois argumentos para a Reducer, o estado atual do componente e a ação realizada. A Reducer irá computar o próximo estado do componente. Desse modo é possível obter componentes conexos e independentes, gerando maior confiabilidade no sistema.</p>


![react-redux 2](https://user-images.githubusercontent.com/1852287/29849228-bdcc60da-8cfb-11e7-9079-d0d0e445e8b2.png)<br>
Figura 3. Modelo do React+Redux.

### 3.                  Metas e Restrições de Arquitetura
---

### 4.                  Visão de Casos de Uso
---

### 4.1	Realizações de Casos de Uso

![media-20170829 1](https://user-images.githubusercontent.com/1852287/29849279-12af4536-8cfc-11e7-9c93-40eae7df8448.png)<br>
Figura 4. Representação dos atores do sistema.

|Usuário|Descrição|
|-------|---------|
|Administrador do aplicativo|Selecionar as votações nominais a serem utilizadas pelos eleitores para que possam encontrar e interagir com dados dessas votações.|
|Eleitor brasileiro|Usuário principal capaz de ver informações dos políticos e interagir com o aplicativo de forma a traçar um perfil de candidato que o represente.|

### 4.2               Realizações de Casos de Uso

### 5.                  Visão Lógica
---
### 5.1               Visão Geral

### 5.2               Pacotes de Design Significativos do Ponto de Vista da Arquitetura

### 6.                  Visão de Processos
---

### 7.                  Visão de Implantação
---

### 8.                  Visão de Implementação
---

### 8.1               Visão Geral

### 8.2               Camadas

### 9.                  Visão de Dados (opcional)
---

### 10.             Tamanho e Desempenho
---

### 11.             Qualidade
---

### 12. Referências bibliográficas

> Django Rest Framework; Disponível em: <http://www.django-rest-framework.org/>; Acesso em 28 de agosto de 2017.

> BRENDON, Hudson. Criando API Rest com Django Rest Framework; Disponível em: <https://medium.com/grupy-rn/criando-api-rest-com-django-rest-framework-1-10-e77208f7e5b9>; Acesso em 28 de agosto de 2017.

>Dados Abertos; Disponível em: <http://dados.gov.br/>; Acesso em 28 de agosto de 2017.

>EVANS, David; React - Redux - dapp; Disponível em: <https://github.com/davidoevans/react-redux-dapp>; Acesso em 28 de agosto de 2017.

>About Node.js; Disponível em:
<https://nodejs.org/en/about/>; Acesso em 28 de agosto de 2017.

>Data Flow; Disponível em: <http://redux.js.org/docs/basics/DataFlow.html>; Acesso em 28 de agosto de 2017.