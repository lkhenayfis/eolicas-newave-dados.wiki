Esta página descreve os dados de entrada necessários para estimação dos PEEs, seus históricos de velocidade do vento e FTMs. 

## Diretório local

Atualmente a única forma de entrada de dados disponibilizada é através de arquivos locais em formato csv. Todos devem estar no mesmo nível de um único diretório e seguir o padrão detalhado nas seções a seguir. Esta estrutura é próxima de um *dump* de banco de dados relacional, onde cada tabela se torna um arquivo csv distinto.

### usinas.csv

Tabela contendo informações descritivas dos parques eólicos sendo considerados. Deve seguir a estrutura

| id | codigo | nome | capacidade_instalada | data_inicio_operacao | latitude | longitude | coordenadas_aproximadas | subsistema |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | BAEA02 | ASSURUA II | 30 | 2016-04-05 | -11.1638 | -42.6707 | FALSE | NE |
| 2 | BAEA03 | ASSURUA III | 12.5 | 2018-04-21 | -11.1677 | -42.6849 | FALSE | NE |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 302 | 050463-7 | ASSURUA 4 I | 36 | 2023-06-21 | -12.2023| -41.5941| TRUE | NE |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 1002 | SCECBO | CAMPO BELO | 10.5 | 2011-11-15 | -26.6124 | -51.7402 | FALSE | S |

Os tipos e formato de dado em cada coluna são autoexplicativos. A coluna *coordenadas_aproximadas* existe para indicar se o par (latitude,longitude) representa a localização exata da usina ou não, pois em determinados casos usinas planejadas ainda não possuem cadastro de localização geográfica. Esta informação permite que o programa identifique tais casos e lide com eles adequadamente (esta diferenciação está descrita na página [Arquivo de configuração](https://github.com/lkhenayfis/eolicas-newave-dados/wiki/Arquivo-de-configuração)).

### geracao.csv

Tabela de geração verificada *média mensal* por usina.

| id_usina | data_hora | geracao |
| --- | --- | --- |
| 1 | 2017-01-01 | 15.7804 |
| 1 | 2017-02-01 | 12.9418 |
| 1 | 2017-03-01 | 11.5190 |
| ... | ... | ... |

A coluna *id_usina* realiza a conexão entre o dado verificado e as características na usina (em um banco relacional, corresponde a uma chave estrangeira). Não é necessário que todas as usinas possuam as mesmas datas nesta tabela, isto é, usinas mais recentes podem ter menos linhas do que aquelas mais antigas.

### reanalise_interpolado.csv

Tabela de velocidade do vento de reanalise *médio mensal* por usina.

| id_usina | data_hora | vento |
| --- | --- | --- |
| 1 | 1979-01-01 | 3.4787 |
| 1 | 1979-02-01 | 3.5133 |
| 1 | 1979-03-01 | 3.9903 |
| ... | ... | ... |

Tal qual dado de geração verificada, as observações nesta tabela são indexadas por *id_usina*. Ao contrário do dado verificado, aqui é necessário que todas as usinas possuam o mesmo número de observações. Caso alguma delas tenha menos dados, todas as outras terão parte da informação removida para o processo de clusterização. Como este dado é de reanálise, a data de entrada em operação de uma usina não interfere diretamente em sua disponibilidade.

## Dado teste

O conjunto de dados utilizado para testes está disponível [aqui](https://drive.google.com/file/d/179yOqmcevFtwDHjzEjtvNKBtfE2W58uz/view?usp=sharing). Este arquivo compactado contém as três tabelas descritas acima e ainda duas outras tabelas não mencionadas:

1. vertices.csv
2. reanalise_grade.csv

Estas correspondem a informações a respeito do dado de reanálise bruto, em grade, do modelo ERA5. Dentro do repositório da aplicação estão as ferramentas necessárias para conversão deste na tabela *reanalise_interpolado.csv*, porém o uso delas não é detalhado pois não consta como caso de uso comum.