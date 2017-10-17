## Recomendações do tulioco para leitura

Sério galera, leiam, conteúdo muito bom sobre scrum e metodologias ágeis em geral.

### Scrum 101
* [How to develop a Scrum Master](https://www.infoq.com/presentations/hire-scrum-master)
* [Erros comuns de gestão](https://www.infoq.com/br/presentations/erros-comuns-da-gestao)
* [Top 10 Agile Gotcha's and How to Recover](https://www.infoq.com/presentations/top-10-agile-gotchas)

### Heath Check e Pontuação de  Valor para histórias
* [Como irradiar informação através da medição em times ágeis](https://www.infoq.com/br/presentations/como-irradiar-informacao-atraves-de-metricas-em-times-ageis)

### Aprofundamento em metodologias ágeis

* [Agilidade: Fatos e Mitos](http://www.claudiamelo.org/2016/11/20/agilidade-fatos-e-mitos/)
* [Primeira Década com Métodos Ágeis: Desafios e Evidências](http://www.claudiamelo.org/2016/11/20/agilidade-fatos-e-mitos/)
* [Princípios de Gestão Ágil](http://www.claudiamelo.org/2016/11/25/principios-gestao-agil/)

### Daily Meeetings e Comunicação

* [Reunião diária do Scrum: não é somente para o ScrumMaster](https://www.infoq.com/br/news/2012/04/daily-nao-e-para-o-scrum-master)
* [Comunicação com Scrum](https://www.infoq.com/br/articles/comunicacao-com-scrum)


______________
## Implementação simples de request para csv em python 

Para executar o código, basta ```python3 nomedoarquivo.py```


```Python
import csv
import json
from urllib.request import urlopen


response_data = urlopen("https://dadosabertos.camara.leg.br/api/v2/deputados?siglaPartido=pt&ordenarPor=nome").read().decode('utf-8') # eh necessario especificar o utf
data = json.loads(response_data) # json loads salva seus dados em um dicionario

# print no data resultaria em um objeto 'dados' com um array de deputados dentro 

print (data['dados'][0]) # exemplo de um deputado


new_file = open("data.csv", "w") # abro o arquivo csv
csv_file = csv.writer(new_file) # defino o csv_writer no meu arquivo criado
csv_file.writerow(["Link da Foto", "Nome", "UF", "Partido"]) # crio o header do arquivo (titulo das colunas)

for deputy in data['dados']: #para cada objeto dentro do array de dados, eu escrevo uma linha com as infos
	csv_file.writerow(
			[
				deputy["urlFoto"],
				deputy["nome"],
				deputy["siglaUf"],
				deputy["siglaPartido"]
		        ])

new_file.close() # fecho o arquivo

# o arquivo csv fica salvo na pasta raiz

```

#### Exemplo do CSV resultante
![csv](https://i.imgur.com/sKejfvI.png)

______________

## Dica para verificação de objetos no React

Para fazer a verificação se um objeto esta vazio, pode-se utilizar a seguinte linha:

```JavaScript
Object.keys(obj).length === 0
```

Onde ```obj = ao seu objeto```.