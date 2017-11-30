## Introdução
<p align="justify">&emsp;&emsp; O Code Climate é uma plataforma aberta e extensível para garantir a saúde do código que analisa trilhões de linhas de código por semana.  Ao utilizar codeClimate definimos faixas de valores aceitáveis, o que significa que dependendo se um bloco de código alcança determinado limite estabelecido no arquivo de configuração do codeclimate, esse código pode ser aprovado ou não. </p>

## Problemas 
<p align="justify">&emsp;&emsp;O Problema de utilizar apenas o codeClimate é que não teve como medir o código para melhorias futuras, como por exemplo complexidade de código porque se passa da complexidade de código estabelecida a ferramenta não deixa subir o código, então apenas é possível garantir que não estamos passando do limite estabelecido.</p>

## Métricas estabelecidas no codeclimate
 A imagem a seguir ilustra as configurações no codeClimate desse projeto que pode ser visualizado no arquivo [codeclimate.yml](https://github.com/fga-gpp-mds/2017.2-DepuTinder/blob/development/.codeclimate.yml).

![Imgur](https://i.imgur.com/zBBACgV.png)

Como não foi configurado valores específicos são utilizados valores default que podem ser visualizados no [link](https://docs.codeclimate.com/v1.0/docs/default-analysis-configuration) 


## GPL 4
<p align="justify">&emsp;&emsp; O _Code Climate_ introduziu métricas radicalmente simples para a qualidade do código: uma média de nota (GPA) de 0 a 4,0 para repositórios e uma classificação de letras para cada arquivo.

* **Manutenção:** uma estimativa da dívida técnica no repo com base em nossa avaliação padronizada de 10 pontos que analisa a duplicação, a complexidade e as questões estruturais.

* **Cobertura de teste:** a porcentagem de linhas cobertas em comparação com o número total de linhas de código. </p>