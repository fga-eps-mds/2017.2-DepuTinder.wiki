#### Histórico de versão

Data|Versão|Descrição|Responsável
:---:|:------:|:-----:|:------:
06/09/2017|1.0|Criação da estrutura do documento|Ricardo Canela
14/09/2017|1.1|Elaboração da EAR e riscos|Ricardo Canela
16/09/2017|1.2|Análise quantitativa, qualitativa e resposta para os riscos|Ricardo Canela
20/09/2017|1.3|Refinando ident riscos com SWOT|Julliana Almeida 
### 1. Introdução

Este documento tem por objetivo identificar e categorizar os riscos do projeto, realizar uma análise quantitativa e estabelecer estratégias de resposta aos riscos identificados, descrevendo o processo de gerenciamento dos riscos no projeto.


### 2. Identificação dos Riscos

#### 2.1. SWOT 
É uma ferramenta de análise de cenários que tem como base planejamento estratégicos para definir fatores internos e externos que são de suma importância para não afetar de forma significativa na execução do projeto. O acrônimo SWOT significa: Forças (Strengths), Fraquezas (Weaknesses), Oportunidades (Opportunities) e Ameaças (Threats). O ambiente interno mencionado preocupa-se com a integração e padronização dos processos, eliminação de redundância, foco na atividade principal, descrito nos tópicos **Forças** e **Fraquezas**. Já no ambiente externo - onde está relatado os outros dois tópicos: **Oportunidades** e **Ameaças** - existe uma confiabilidade nos dados, é realizada redução de erros. A seguir você pode ver como isso foi analisado no nosso projeto:

![swot](https://i.imgur.com/eXKGH0L.jpg)

#### 2.2. Listas de riscos

Código|Categoria|Subcategoria|Decrição do risco
:---:|:------:|:-----:|:------:
1|Técnico|Tecnologia|Dificuldade na implementação da Linguagem
2|Técnico|Requisitos|Alteração dos requisitos por parte do cliente
3|Técnico|Qualidade|Falta de cobertura de testes unitários
4|Técnico|Requisitos|Coleta errônea de requisitos
5|Organizacional|Recursos|Abandono de membro da equipe
6|Organizacional|Priorização|Priorização errônea dos requisitos
7|Externo|Greve da UnB|Mudança de calendário por greve da UnB
8|Gerenciamento do projeto|Estimativas|Estimativas equivocadas de tempo de atividades
9|Externo|Cliente|Possibilidade de cliente não terem tempo para reuniões
10|Gerenciamento do projeto|Controle|Atraso no cumprimento das atividades do cronograma
11|Gerenciamento do projeto|Comunicação|Membros não utilizarem canal de comunicação
12|Gerenciamento do projeto|Comunicação|Perda de aparelhos de comunicação dos membros
13|Gerenciamento do projeto|Comunicação|Ausência ou atraso de resposta nos canais de comunicação


### 3. Planejamento da Gerência de Riscos

Levando em conta o PMBOK, este planejamento busca decidir como proceder em situações de risco para o projeto, para que qualquer acontecimento inesperado não resulte em grandes prejuízos de custo e prazo.


#### 3.1. Categorização dos Riscos - EAR

A Estrutura Analítica de Riscos (EAR) permite a organização dos riscos em categorias que representam suas causas, resultando em uma estrutura hierárquica de categorias e sub-categorias.
 
![ear](https://i.imgur.com/RRhOlL1.png)


#### 3.2. Descrição dos itens da EAR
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

![ear](https://i.imgur.com/UgqOw1k.png)

Os graus de riscos serão priorizados da seguinte forma:
##### (>14): risco elevado;
##### (>5 e <15): risco médio;
##### (<6): risco baixo.


Cód.|Risco|Categoria|Subcategoria|Descrição do risco|Prob.|Imp.
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:----:|
10|16|Gerencial|Controle|Atraso no cumprimento das atividades do cronograma|4|4
1|15|Técnica|Tecnologia|Dificuldade na implementação da Linguagem|3|5
5|12|Organizacional|Recursos|Abandono de membro da equipe|3|4
3|10|Técnica|Qualidade|Falta de cobertura de testes unitários|2|5
4|10|Técnica|Requisitos|Coleta errônea de requisitos|2|5
9|9|Externo|Cliente|Possibilidade de clientes não terem tempo para reunião|3|3
11|9|Gerenciamento de projeto|Comunicação|Membros não utilizarem canais de comunicação|3|3
2|8|Técnica|Requisitos|Alteração dos requisitos por parte do cliente|2|4
12|8|Gerenciamento de projeto|Comunicação|Perda de aparelho de comunicação dos membros|2|4
6|6|Organizacional|Priorização|Priorização errônea dos requisitos|2|3
8|6|Gerencial|Estimativas|Estimativas equivocadas de tempo de atividades|3|2
13|6|Gerenciamento de projeto|Comunicação|Ausência ou atraso de resposta nos canais de comunicação|2|3
7|4|Externo|Greve da UnB|Mudança de calendário por greve da UnB|2|2



### 5. Planejamento de respostas aos riscos


Cód.|Risco|Descrição do risco|Ação|Descrição da ação|Responsável
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
10|16|Atraso no cumprimento das atividades do cronograma|Prevenir|Monitoramento diário das atividades da equipe em relação às atividades do cronograma do projeto, auxílio mútuo quando percebido risco de atraso|Julliana
1|15|Dificuldade na implementação da Linguagem|Mitigar|Realizar treinamentos e produzir e disponibilizar tutoriais|Túlio
5|12|Abandono de membro da equipe|Aceitar|Redistribuir o trabalho entre os membros restantes da equipe|Augusto
3|10|Falta de cobertura de testes unitários|Prevenir|Monitorar a cobertura destes testes, não aceitar trabalho não testado como trabalho completo|Ricardo
4|10|Coleta errônea de requisitos|Previnir|Todos os requisitos coletados devem ser validados com o cliente.|Ricardo
9|9|Possibilidade de clientes não terem tempo para reunião|Mitigar|Marcar com antecedência as datas das reuniões|Ricardo
11|9|Membros não utilizarem canais de comunicação|Mitigar|Incentivar membro a utilização do canal de comunicação|Augusto
2|8|Alteração dos requisitos por parte do cliente|Aceitar|Analisar todos os requisitos afetados por meio da rastreabilidade e realizar as alterações necessárias, adequando o trabalho às novas decisões|Julliana
12|8|Perda de aparelho de comunicação dos membros|Mitigar|Encontrar um meio de comunicação alternativo com o membro|Gustavo
6|6|Priorização errônea dos requisitos|Mitigar|Reanalisar a priorização dos requisitos e realocar esforços para os requisitos de maior prioridade|Julliana
8|6|Estimativas equivocadas de tempo de atividades|Prevenir|Alocar um gestor experiente para a elaboração do cronograma, utilizando a análise PERT|Gustavo
13|6|Ausência ou atraso de resposta nos canais de comunicação|Mitigar|Conversar com o membro para aumentar assiduidade nos canais de comunicação|Túlio
7|4|Mudança de calendário por greve da UnB|Mitigar|Reavaliar cronograma do projeto|Julliana



 
