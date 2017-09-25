## Considerações iniciais.

Esse documento tem como objetivo explicar e justificar a forma como planejamos nosso projeto, com base nos estudos que fizemos ao longo do semestre.
____

## Índice

[1. O que foi considerado](#1-o-que-foi-considerado)

[2. Processo de criação](#2-processo-de-criação)

____

## 1. O que foi considerado 

A maioria de nossas considerações foram as recomendações feitas pelo artigo da IBM sobre projetos iterativos, portanto para entendê-las, recomendamos fortemente a leitura completa do nosso documento [Planejamento de Projetos Iterativos - IBM](https://github.com/fga-gpp-mds/2017.2-DepuTinder/wiki/Como-lidar-com-o-Planejamento-de-Projetos-Iterativos);

As principais considerações foram: 

1. A duração das iterações foram definidas analisando, principalmente, a quantidade de membros na equipe de desenvolvimento e a necessidade de monitoramento e controle que gostaríamos de ter durante o desenvolvimento do projeto. [1](#bibliografia)

2. As iterações foram planejadas uma de cada vez, e o acompanhamento dos riscos foi realizado com base no caminho crítico desenvolvido pela equipe. [1](#bibliografia)


## 2. Processo de criação

Como recomenda o artigo, nós realizamos dois planejamentos: O planejamento de projeto, definindo os principais marcos e a duração de cada fase, e o planejamento de iteração, que foi realizado a cada iteração.

### Planejamento de Projeto 

Para o planejamento de projetos, estabelecemos os principais marcos que seriam atingidos dentro da primeira release, considerando que apenas duas fases do RUP seriam concluídas (Concepção e Elaboração), portando os marcos definidos foram LifeCycle Objective (LCO) e o LifeCycle Architecture (LCA), para saber mais sobre eles, acesse nossa bibliografia [1](#bibliografia). 

Como o contexto do projeto envolve uma equipe de desenvolvedores crus, pois a maioria deles nunca teve experiência em desenvolvimento de projetos do início ao fim, além de estarem habituados com poucas tecnologias, a fase de elaboração precisava ser maior e possuir mais iterações, como recomenda o artigo utilizado como base para nosso planejamento [1](#bibliografia)

A duração das fases do nosso projeto, considerando que o ínicio do mesmo aconteceu na data 15/08/2017  e o final do projeto como um todo finalizaria 08/12/2017 (Segunda semana de Dezembro), totalizando 116 dias, temos que: 

* Concepção(LCO): 15/08/2017 a 28/08/2017. 
      
     **Quantidade de dias: 14** 
      
     **Porcentagem em relação ao projeto: 12%**  

* Elaboração(LCA): 1/09/2017 a 29/09/2017. 

    **Quantidade de dias: 29** 
    
    **Porcentagem em relação ao projeto: 25%**


Dados interessantes, pois a porcentagem padrão de duração de fases do rup é dada por: 

![fases](https://i.imgur.com/Ccxyh3h.gif).

  

Decidimos também que as nossas iterações teriam a duração de 1 semana, considerando a quantidade de membros no time de desenvolvimento e nossa necessidade por monitoramento e controle das atividades, pois quanto mais iterações você possui, maior é o controle que tem sob a equipe de desenvolvimento e das tarefas a serem desenvolvidas [1](#bibliografia). Também consideramos que o número de iterações deveria ser maior por conta do gerenciamento de riscos, já que no contexto da nossa disciplina existem muitos riscos associados, principalmente em déficit técnico. [1](#bibliografia)

Com os dois marcos definidos, a quantidade e a duração das iterações definidas, concluímos o planejamento do projeto e adicionamos esses marcos no nosso cronograma [1](#bibliografia).

### Planejamento de Iteração 

Para planejar as nossas iterações, utilizamos o caminho crítico de atividades, tanto da equipe de gestão quanto da equipe de desenvolvedores, gerando dois caminhos críticos distintos. Os caminhos críticos foram utilizados para a definição de quais tarefas seriam realizadas em cada iteração e nos ajudou a definir quais seriam nossas prioridades, além de nos auxiliar no acompanhamento dos riscos. 

Antes de planejar a primeira iteração de fato, nós mapeamos todas as atividades que seriam realizadas pela equipe de gestão e pela equipe de desenvolvimento. Para a construção do caminho crítico, utilizamos uma matriz de dependência entre as atividades, e as nossas estimativas de duração de cada atividade, obtidas pelo PERT. Para saber mais sobre caminhos críticos [acesse](https://en.wikipedia.org/wiki/Critical_path_method). Vale lembrar que adicionar tarefas já realizadas no caminho crítico, não faz muito sentido, seria como planejar o passado, portanto focamos em construir o caminho crítico apenas para as atividades que, naquele momento, ainda seriam realizadas. Como exemplo, a imagem abaixo representa o caminho crítico das principais atividades da equipe de gestão: 

![Caminho Crítico](https://i.imgur.com/UFaBLjO.jpg)

A cada nova iteração, olhávamos para o caminho crítico e conseguíamos ter uma noção de quais tarefas deveriam ser incluídas na iteração seguinte. Portanto, utilizamos o caminho crítico até o final da primeira release. Com o caminho crítico, era claro quais atividades não poderiam ser atrasadas, quais poderiam ser adiadas e isso nos auxiliou muito a realizar um planejamento iteração a iteração, sem nos prejudicar com a gestão de riscos.

## Bibliografia
[1 - Como lidar com planejamento de projetos iterativos](https://github.com/fga-gpp-mds/2017.2-DepuTinder/wiki/Como-lidar-com-o-Planejamento-de-Projetos-Iterativos)