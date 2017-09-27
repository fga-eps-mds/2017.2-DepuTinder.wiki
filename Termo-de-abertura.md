# MeRepresenta

#### Histórico de Versão

Data|Versão|Descrição|Responsável
:---:|:------:|:-----:|:------:
22/08|1.0|Criação da estrutura do documento|Gustavo Braz, Ricardo
22/08|1.1|Adição dos tópicos de 1 à 4|Ricardo
22/08|1.2|Adição dos tópicos de 5 e 6|Gustavo
22/08|1.3|Descrição do problema|Julliana
22/08|1.4|Revisar tópicos 1 a 4|Julliana
27/09|1.5|Revisão do orçamento|Gustavo Braz

### 1.Introdução

----

<p align="justify">&emsp;&emsp;O presente documento visa introduzir e mostrar as características do projeto DepuTinder. Será apresentada a visão geral do projeto, seus objetivos, quais motivações levaram ao seu desenvolvimento, os riscos envolvidos e os interessados no projeto a fim de reconhecer o início do mesmo.</p>

### 2.Objetivo

----

<p align="justify">&emsp;&emsp;O DepuTinder tem como objetivo auxiliar o eleitor na hora de escolher seu candidato, visto que muitas vezes os votos são feitos sem muita pesquisa ou consciência. O aplicativo poderá ajudar na escolha de deputados e senadores, traçando semelhanças com o usuário ao indicar quais políticos votam nas leis conforme o pensamento do eleitor.</p>

### 3.Visão Geral

----

<p align="justify">&emsp;&emsp;Nesse tópico será abordado as principais características do produto DepuTinder.</p>

#### 3.1 Descrição do problema

<p align="justify">&emsp;&emsp;Esse projeto tem o propósito de resolver a falta de representatividade política, porque a população, em sua maioria, na época das eleições não encontram candidatos que realmente as represente,
 por falta de informações acessíveis ou simplesmente não se sentirem motivadas para buscar informações que ajude em decisões eleitorais por não entender as ideologias do partido. Além disso, há um problema muito evidente que a sociedade no geral não sabe se os políticos cumpriram as promessas. A imagem a seguir ilustra tais problemas. <br>

![Imgur](http://i.imgur.com/lX3x03E.png)

Os problemas apresentados no fishbone podem ser vistos com mais detalhes abaixo:<br>
1. Voto inconsciente<br>
&emsp;&emsp;a. Pessoas elegem deputados que não tem afinidade ideológica.<br>
&emsp;&emsp;b. Pessoas não sabem de fato o que o deputado apoiado representa.<br>
&emsp;&emsp;c. Pessoas votam em deputados por vínculos afetivos.<br>
&emsp;&emsp;d. Pessoas não lembram em quem votaram.<br>
2. Não entendem as ideologias do partido.<br>
&emsp;&emsp;a. Voto indireto.<br>
&emsp;&emsp;b. Não se sabe quem são os deputados que entram por tabela.<br>
&emsp;&emsp;c. Não saber quais as alianças estabelecidas por um deputado.<br>
3. Não sabe o que o deputado eleito está apoiando. <br>
4. Não sabe  se ele cumpriu as promessas.<br>
5. Não há estímulo para a participação da sociedade na política em geral.<br></p>

#### 3.2 Restrições do projeto
<p align="justify">1. O Sistema deve ser implementado utilizando a linguagem Python com o framework para desenvolvimento web Django.<br><br>
2. O sistema deve ser um Web-Site, e deve oferecer suporte aos browsers Google Chrome, Mozilla Firefox, Safari, Internet Explorer. Além disso, o Web-Site deverá ser responsivo, podendo assim ser visualizado nas plataformas mobile de maneira visual agradável para o usuário.<br><br>
3. O projeto tem um prazo fixo para ser desenvolvido, pois será desenvolvido por alunos de uma disciplina com duração fixa.<br></p>

### 4. Motivação

----

<p align="justify">&emsp;&emsp;Ao chegar o período de votações, muitos cidadãos se veem obrigados a eleger alguém que os represente no cenário político e acabam não sabendo em quem votar, algumas vezes por falta de conhecimento sobre a real atuação e pensamento de cada político.
Existem muitos senadores e deputados, mas em quem votar? A motivação desse projeto surgiu devido a necessidade de existir um suporte para escolher políticos baseado nos votos em leis feitos por eles e o pensamento do eleitor, a fim de identificar quem melhor representa o cidadão.</p>

### 5. Riscos

----

<p align="justify">&emsp;&emsp;1. Capacitação técnica.<br>
A tecnologia Python Django é nova para a maioria dos membros da equipe e isso pode trazer alguma dificuldade na produção.<br>
&emsp;&emsp;2. Recursos.<br>
Em relação a recursos externos, há o risco de os recursos necessários para a confecção da aplicação (tais como dados sobre os políticos e seus votos nas sessões) não serem disponibilizados, impossibilitando, assim, a utilização da aplicação.<br>
&emsp;&emsp;3. Desistência de Aluno.<br>
Como o projeto está no contexto de disciplinas de graduação, caso algum aluno desista, isso pode trazer dificuldades à equipe.<br>
&emsp;&emsp;4. Prazo de Entrega Fixo.<br>
Como o prazo de entrega não é negociável, atrasos no cronograma podem trazer dificuldades.<br></p>

### 6. Resumo do Cronograma de Marcos

----

<p align="justify">&emsp;&emsp;Este projeto possui dois marcos principais de entrega do produto: Release 1 e Release 2.</p>

Data|Entrega
:---:|:------:
16/09/2017 - Release 1|Toda documentação e versão inicial do produto.
14/12/2017 - Release 2|Todas as funcionalidades concluídas e documentação finalizada.

### 7. Resumo do orçamento

----

#### 7.1 Custos com Recursos Humanos

<p align="justify">&emsp;&emsp;O cálculo hora/aluno foi feito com base no Relatório de Gestão do ano de 2016 da UnB, onde é indicado o custo anual de R$ 26.040,00 para cada aluno do curso de engenharia de software. Levando em conta que cada crédito corresponde a 15 horas mensais, e que o curso requer 240 créditos para ser concluído, chegamos ao total de 720 horas anuais.<br><br>
Custo médio por aluno/hora:<br>
((custo anual por aluno)))÷((Créditos da Engenharia de Software ÷ 5 anos) × 15 horas por crédito) <br> ((R$ 26.040,00) ÷ ((240 ÷ 5 ) × 15)) = aproximadamente R$ 36,17 /h<br><br>
&emsp;&emsp;Este valor serviu para estimarmos o custo da mão de obra do desenvolvefores, o cálculo foi feito utilizando a seguinte fórmula: 10hrs/semana × R$ 36,17/hr × 12 pessoas da equipe. Assim teremos que o custo por semana com mão de obra é de R$ 4.340,40.<br>
&emsp;&emsp;Como o desenvolvimento dura o período letivo do segundo semestre de 2017, então será ao longo de 16 semanas. Assim temos um total de R$ 69.446,40 gasto com recursos humanos.<br>
Adicionando também o custo de dois coaches que trabalham duas horas por semana (R$ 2.314,88) o total gasto com recursos humanos será de 71.761,28 reais. </p>

#### 7.2 Custos com equipamentos e Serviços

<p align="justify">&emsp;&emsp;Somando os valores das aquisições de uma máquina para cada integrante, internet e hospedagem anual do sistema, temos um custo total de R$ 25.928,60. O cálculo mais detalhado pode ser encontrado na [Planilha de orçamento](https://docs.google.com/spreadsheets/d/1fKbC-WMVZ82VaMO6R1JnjA7-b96gGQGwZ7k8WXKBG4w/) 
.</p>

#### 7.3 Estimativa

<p align="justify">&emsp;&emsp;O custo total estimado consiste no somatório entre os custos de Recursos Humanos e Equipamentos e serviços, além da adição de uma taxa de 10%, que é uma faixa de segurança. O resultado é expresso pela fórmula abaixo:<br><br>
(Recursos Humanos + Equipamentos e Serviços)*1,1 = (R$ 71.761,28 + R$ 25.928,60)*1,1 = R$ 107.458,87</p>

[Planilha de orçamento](https://docs.google.com/spreadsheets/d/1fKbC-WMVZ82VaMO6R1JnjA7-b96gGQGwZ7k8WXKBG4w/)

### 8. Interessados

----

<p align="justify">&emsp;&emsp;O aplicativo poderá ser utilizado por qualquer cidadão brasileiro com acesso a um dispositivo com internet.<br><br>
&emsp;&emsp;Equipe de Gerência de Projetos e Portifólio de Software.<br>
Esta equipe é formada por alunos de graduação de Engenharia de Software da Universidade de Brasília campus Gama que cursam a disciplina Gerência de Projetos e Portifólio de Software.<br>

Nome|Email|Github
:---:|:------:|:------:
Ricardo Lima Canela|ricardolimacanela@gmail.com|ricardocanela
Gustavo Vieira Braz|gustavo.unb27@gmail.com|gustavo2795
Juliana Almeida|julliana.coutoalmeida@gmail.com|jullianaa
Tulio|tulioopc@gmail.com|tulioc

&emsp;&emsp;Equipe de  Métodos de Desenvolvimento de Software.<br>
Esta equipe é formada por alunos de graduação de Engenharia de Software da Universidade de Brasília campus Gama que cursam a disciplina Métodos de Desenvolvimento de Software.<br>

Nome|Email|Github
:---:|:------:|:------:
Vítor Cardoso Xoteslem|vitorcx010@gmail.com|vitorcx
Calebe Rios de Sousa Mendes|jojo.rios.13@gmail.com|CalebeRios
Amanda Emilly Muniz de Menezes|amymuniiz@gmail.com|AmandaMuniz
Luciana Ribeiro Lins de Albuquerque|albuquerqueluciana54@gmail.com|lucianaribeiro
Pedro Daniel Carvalho Matias|pedrodaniel.unb@gmail.com|pdaniel37
Byron Kamal Barreto Correa|byronkamal14@gmail.com|byronkamal
Gustavo Soares Inácio|gsinacio94@gmail.com|gustavosinacio










