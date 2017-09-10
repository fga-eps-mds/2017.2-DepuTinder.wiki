# MeRepresenta

#### Histórico de versão

Data|Versão|Descrição|Responsável
:---:|:------:|:-----:|:------:
06/09/2017|1.0|Criação da estrutura do documento|Ricardo Canela
09/09/2017|1.1|Elaboração da EAR e riscos|Ricardo Canela

### 1. Introdução

Este documento tem por objetivo identificar e categorizar os riscos do projeto, realizar uma análise quantitativa e estabelecer estratégias de resposta aos riscos identificados, descrevendo o processo de gerenciamento dos riscos no projeto.


### 2. Planejamento da Gerência de Riscos

Levando em conta o PMBOK, este planejamento busca decidir como proceder em situações de risco para o projeto, para que qualquer acontecimento inesperado não resulte em grandes prejuízos de custo e prazo.


#### 2.1. Categorização dos Riscos - EAR

A Estrutura Analítica de Riscos (EAR) permite a organização dos riscos em categorias que representam suas causas, resultando em uma estrutura hierárquica de categorias e sub-categorias.
 
![ear](https://github.com/fga-gpp-mds/2017.2-Grupo5/blob/master/EAR.png)


#### 2.2. Descrição dos itens da EAR
##### Técnico:

Requisitos: Diz respeito aos riscos derivados ou que afetem os requisitos do projeto, como por exemplo, mudança de escopo, que pode ser advinda de uma má especificação dos requisitos.

Tecnologia: Diz respeito aos riscos derivados de problemas com as tecnologias utilizadas no projeto, como por exemplo, dificuldade de aprendizagem.

Complexidade: Diz respeito aos riscos relacionados à complexidade de desenvolvimento do produto, por exemplo, dificuldade para implementar o produto com bom desempenho.

Qualidade: Diz respeito à qualidade do produto, por exemplo, usabilidade, disponibilidade, entre outros.

##### Externo:

Cliente: Diz respeito aos riscos que envolvem cliente do projeto, como aprovação do produto.

Greve da UnB: Diz respeito ao risco de atraso do projeto devido a greve da UnB.

##### Organizacional:

Dependências: Diz respeito às dependências do projeto, por exemplo, a API do Laboratório Hacker que provê os dados para o aplicativo.

Recursos Humanos: Diz respeito aos riscos relacionados aos recursos humanos do projeto, como integrantes desmotivados ou que saiam da equipe.

Priorização: Diz respeito aos riscos decorrente de erros na priorização do projeto, como planejar atividades para datas anteriores às suas dependências.

##### Gerenciamento do projeto:

Estimativa: Diz respeito aos riscos decorrente de erros de estimativa do projeto, como estimativas de esforço, tempo, custos, dentre outros.

Controle: Diz respeito aos riscos relacionados ao erro no controle do projeto, por exemplo, não tomar medidas quanto à integrantes desmotivados.

Comunicação: Diz respeito aos riscos decorrentes de falhas de comunicação das equipes.

Planejamento: Diz respeito aos riscos decorrente de erros no planejamento, como prazos muito curtos para atividades longas.

### 3. Identificação dos Riscos

Código|Categoria|Subcategoria|Decrição do risco
:---:|:------:|:-----:|:------:
1|Técnico|Tecnologia|Dificuldade na implementação da Linguagem
2|Técnico|Requisitos|Alteração dos requisitos por parte do cliente
3|Técnico|Qualidade|Falta de cobertura de testes unitários
4|Técnico|Requisitos|Coleta errônea de requisitos
5|Organizacional|Recursos|Abandono de membro da equipe
6|Organizacional|Priorização|Priorização errônea dos requisitos
7|Organizacional|Dependência|Impossibilidade de acesso ao banco de dados da aplicação
8|Gerenciamento do projeto|Estimativas|Estimativas equivocadas de tempo de atividades
9|Gerenciamento do projeto|Comunicação|Risco não comunicado
10|Gerenciamento do projeto|Controle|Atraso no cumprimento das atividades do cronograma

### 4. Análise Qualitativa e Quantitativa dos Riscos

A análise qualitativa e quantitativa dos riscos do projeto é feita a partir da probabilidade de ocorrência, do impacto gerado e a partir desses dois valores a análise do grau de risco. As tabelas a seguir mostram como esses valores são definidos.

 
Probabilidade|% de certeza
:---:|:------:|
1-Muito baixa|0 a 20%
2-Baixa|20 a 40%
3-Média|40 a 60%
4-Alta|60 a 80%
5-Muito Alta|> 80%

O impacto varia levando em consideração a área impactada. Caso o risco gere impacto em mais de uma área, a com maior gravidade deve ser considerada.

 
Impacto|Muito baixo (1)|Baixo (2)|Médio (3)|Alto (4)|Muito alto (5)
:-----:|:------:|:-----:|:------:|:-----:|:------:|
Custo|Até 2% no orçamento|De 2 a 5% no orçamento|De 5 a 8% no orçamento|De 8 a 10% no orçamento|Acima de 10% no orçamento
Tempo|Até 2% no prazo total|De 2 a 5% no prazo|De 5 a 8% no prazo|De 8 a 10% no prazo|Acima de 10% no prazo
Escopo| |Mudança impactará no custo|Mudança impactará no custo e no tempo|Mudança impactará no custo, tempo e qualidade

O grau de risco é definido pela multiplicação da probabilidade pelo impacto. Conforme tabela abaixo.

![ear](https://github.com/fga-gpp-mds/2017.2-Grupo5/blob/master/probabilidade.png)

Os graus de riscos serão priorizados da seguinte forma:
##### (>14): risco elevado;
##### (>5 e <15): risco médio;
##### (<6): risco baixo.


Cód.|Risco|Categoria|Subcategoria|Descrição do risco|Prob.|Imp.
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:----:|
10|16|Gerencial|Controle|Atraso no cumprimento das atividades do cronograma|4|4
1|15|Técnica|Tecnologia|Dificuldade na implementação da Linguagem|3|5
9|12|Gerencial|Comunicação|Risco não comunicado|3|4
3|10|Técnica|Qualidade|Falta de cobertura de testes unitários|2|5
4|10|Técnica|Requisitos|Coleta errônea de requisitos|2|5
2|8|Técnica|Requisitos|Alteração dos requisitos por parte do cliente|2|4
5|8|Organizacional|Recursos|Abandono de membro da equipe|2|4
8|6|Gerencial|Estimativas|Estimativas equivocadas de tempo de atividades|3|2
6|3|Organizacional|Priorização|Priorização errônea dos requisitos|1|3
7|3|Organizacional|Dependência|Impossibilidade de acesso ao banco de dados da aplicação|1|3

### 5. Planejamento de respostas aos riscos


Cód.|Risco|Descrição do risco|Ação|Descrição da ação|Responsável
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
10|16|Atraso no cumprimento das atividades do cronograma|Prevenir|Monitoramento diário das atividades da equipe em relação às atividades do cronograma do projeto, auxílio mútuo quando percebido risco de atraso|Julliana
1|15|Dificuldade na implementação da Linguagem|Mitigar|Realizar treinamentos e produzir e disponibilizar tutoriais|Túlio
9|12|Risco não comunicado|Prevenir|Incentivar a comunicação de riscos entre os membros da equipe|Augusto
3|10|Falta de cobertura de testes unitários|Prevenir|Monitorar a cobertura destes testes, não aceitar trabalho não testado como trabalho completo|Ricardo
4|10|Coleta errônea de requisitos|Previnir|Todos os requisitos coletados devem ser validados com o cliente.|Ricardo
2|8|Alteração dos requisitos por parte do cliente|Aceitar|Analisar todos os requisitos afetados por meio da rastreabilidade e realizar as alterações necessárias, adequando o trabalho às novas decisões|Julliana
5|8|Abandono de membro da equipe|Aceitar|Redistribuir o trabalho entre os membros restantes da equipe|Augusto
8|6|Estimativas equivocadas de tempo de atividades|Prevenir|Alocar um gestor experiente para a elaboração do cronograma|Gustavo
6|3|Priorização errônea dos requisitos|Mitigar|Reanalisar a priorização dos requisitos e realocar esforços para os requisitos de maior prioridade|Julliana
7|3|Impossibilidade de acesso ao banco de dados da aplicação|Aceitar|Criar e utilizar um banco de dados próprio com novos dados não relacionados à aplicação web|Túlio

 