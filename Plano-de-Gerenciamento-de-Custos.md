# MeRepresenta

#### Histórico de versão

Data|Versão|Descrição|Responsável
:---:|:------:|:-----:|:------:
12/09/2017|1.0|Criação da estrutura do documento|Gustavo Braz
12/09/2017|1.1|Modelagem do processo|Gustavo Braz
12/09/2017|1.2|Descrição do processo|Gustavo Braz

### 1. Introdução

----

<p align="justify">&emsp;&emsp;Os custos são uma das principais restrições do projeto. Portanto, o gerenciamento de custos possui os processos necessários para gerenciá-los, de modo que o projeto possa ser concluído dentro do orçamento aprovado. Segundo o PMBOK esse planejamento é constituído por quatro processos, sendo três deles na fase de planejamento e um na fase de monitoramento e controle.<br><br>

Iniciação|Planejamento|Execução|Monitoramento e Controle|Encerramento
:---:|:---------:|:---:|:-------:|:----:
-|Planejar o gerenciamento de custos|-|Controlar os custos|-
-|Estimar os custos|-|-|-
-|Determinar o orçamento|-|-|- 

### 2. Processo de gerenciamento de custos

----

![PGC](https://i.imgur.com/Tbe6oM4.png)

#### 2.1 Planejar o gerenciamento de custos

<p align="justify">&emsp;&emsp;É o processo que estabelece as políticas, procedimentos e documentações para o gerenciamento, planejamento e controle relacionados aos custos do projeto. As principais entradas são o plano de gerenciamento de projeto e o termo de abertura. O principal artefato gerado nesse processo é o plano de gerenciamento de custos, que será utilizado como artefato de entrada para os demais processos do gerenciamento de custos.<br>

#### 2.2 Estimar os custos

<p align="justify">&emsp;&emsp;Esse processo é responsável por gerar uma estimativa dos recursos financeiros necessários para a execução das atividades do projeto. As principais entradas são o plano de gerenciamento de custos, o plano de gerenciamento do projeto, o cronograma e o registro de riscos. E o principal artefato de saída é o documento de estimativas de custos das atividades.<br></p>

* **Técnica utilizada**: Estimativa de três pontos (PERT)<br> 
<p align="justify">&emsp;&emsp;Essa técnica permite um aperfeiçoamento, uma vez que considera as incertezas e riscos nas estimativas, definindo uma faixa aproximada do custo da atividade. São coletados três parâmetros: o custo mais provável (cM), o custo otimista (cO) e o custo pessimista (cP).<br>
&emsp;&emsp;O cálculo será baseado na distribuição beta (PERT): cE = (cO + 4cM + cP)/6 .<br>

#### 2.3 Determinar o orçamento

<p align="justify">&emsp;&emsp;É o processo que agrega os custos estimados de cada atividade para gerar uma linha base dos custos. As principais entradas são as estimativas de custos das atividades, os registros dos riscos e  os acordos com o cliente. Como principais saídas esse processo gera a linha base de custos e os requisitos de recursos financeiros do projeto.<br>

#### 2.4 Controlar os custos

 <p align="justify">&emsp;&emsp;É o processo de monitoramento e controle do andamento do projeto, que é utilizado para atualizar o orçamento e fazer um gerenciamento de mudanças feita na linha de base de custos.<br>
&emsp;&emsp;O método de controle utilizado será a <b>Gestão de Valor Agregado (GVA)</b> que define três dimensões importantes para cada pacote de trabalho:<br></p>

* **Valor Agregado(VA)**: custo orçado para as tarefas.<br>
* **Valor Planejado(VP)**: valor planejado para ser gasto.<br>
* **Custo Real(CR)**: valor já gasto.<br><br>

&emsp;&emsp;Depois de calculado essas três dimensões serão analisados alguns indicadores que mostram a situação do projeto.<br>

* **VC - Variação de custos**: É a quantidade de déficit ou excedente orçamentário em um determinado momento.
 <b>VC = VA - CR</b>.<br>
* **VPR - Variação de prazos**: É a medida de desempenho do cronograma expressa como a diferença entre o valor agregado e o valor planejado. <b>VPR = VA - VP</b>.<br>
* **IDC - Índice de desempenho de custos**: É a medida de eficiência de custos dos recursos orçados expressa como a relação valor agregado por custo real. <b>IDC = VA/CR</b>.<br>
* **IDP - Índice de desempenho de prazos**: É a medida de eficiência do cronograma expressa como a relação valor agregado por valor planejado. <b>IDP = VA/VP</b>.<br>

### 3. Regra de Medição e Desempenho

----

<p align="justify">&emsp;&emsp;Através dos índices apresentados no tópico anterior é possível analisar o desempenho de acordo com as seguintes faixas de valores:<br>

Valor|Representa
:---:|:---------:
IDC < 1|Custo mais alto do que planejado
IDC = 1|Custo igual ao planejado
IDC > 1|Custo mais baixo do que o planejado
<br>

Valor|Representa
:---:|:---------:
IDP < 1|Atrasado
IDP = 1|No prazo
IDP > 1|Adiantado
<br>

### 4. Referências

----

<b>Diogo Macêdo</b> , 01 de julho de 2014. Acessado em 12/09/2017. Disponível em <[http://www.diegomacedo.com.br/gerenciamento-do-tempo-do-projeto-pmbok-5a-ed/]>
(http://www.diegomacedo.com.br/gerenciamento-do-tempo-do-projeto-pmbok-5a-ed/).
<br>
<b>Fabiana de Lima. Acessado em 12/09/2017. Disponível em <[http://www.devmedia.com.br/pmbok-trabalhando-com-gerenciamento-de-custos/31158]>(http://www.devmedia.com.br/pmbok-trabalhando-com-gerenciamento-de-custos/31158).