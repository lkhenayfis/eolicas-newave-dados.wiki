Esta página descreve o arquivo jsonc para controle da execução do programa *eolicas-newave-dados*.

O arquivo *default* que é utilizado no caso de não fornecimento se encontra em *ROOT/conf/defaults/execucao_completa.jsonc*, sendo ROOT a raiz do repositório. Uma cópia deste arquivo é apresentada abaixo

```jsonc
{
    // CONFIGURACOES GERAIS ------------------------------------------------------------------------

    // Nome do estudo, sera usado para gerar uma pasta em "outdir" chamada "tag" para salvamento dos
    // resultados
    "tag": "DEFAULT",

    // Informacoes acerca do registro de um log de execucao
    "log_info": {
        // Booleano indicando se deve ser registrado um log da execucao
        "dolog": false,
        // Nivel de informacao para o log
        // - 0: nenhuma informacao e impressa
        // - 1: apenas o minimo necessario de acompanhamento da execucao
        // - 2: imprime echo do caminho do arquivo de configuracao utilizado
        // - 3: imprime echo do caminho do arquivo de configuracao utilizado e seu conteudo
        "trace": 1,
        // Diretorio onde salvar o log. Sera criado um diretorio chamado "log" em logdir
        "logdir": "."
    },

    // Diretorio onde salvar resultados da clusterizacao. Se nao existir, sera criado
    "outdir": "./out",
    
    // Booleano indicando se o diretorio de saida "outdir"/"tag" deve ser limpo antes de salvar 
    // novos resultados
    "limpadir": false,

    // FONTE DE DADOS ------------------------------------------------------------------------------

    // Informacoes da fonte de dados
    "datasource": {
        // Tipo de fonte de dados. Se "csv", indica leitura de arquivos locais; se "odbc", indica 
        // leitura a partir de um banco de dados. Ate o momento apenas "csv" foi implementado
        "tipo": "csv",

        // Caso "tipo" seja "csv" deve ser informado um diretorio que contenha todos os arquivos
        // necessarios para clusterizacao:
        // - "usinas.csv" contendo os dados das usinas
        // - "hist_reanalise" contendo dados historicos de reanalise
        // - "pontos_reanalise" contendo indexacao dos pontos (lon, lat) da grade de reanalise
        // Pode ser um vetor contendo os caminhos ate cada um dos tres arquivos individualmente
        "diretorio": "./data"
    },

    // CONFIGURACOES DE EXECUCAO -------------------------------------------------------------------

    // Data de referencia. Serao clusterizadas, inicialmente, todas as usinas existentes ate esta
    // data. Todas aquelas entrando em operacao depois receberao o tratamento de usinas futuras
    "data_ref": "2022-01-01",

    // Vetor de subsistemas para rodar
    "subsistemas": ["NE", "S"],

    // Modelos de compactacao. Deve conter tantos elementos quantos ha em "subsistemas", sendo cada 
    // um uma lista. Os elementos da lista de cada subsistema devem ser listas descrevendo a forma 
    // de compactacao: deve conter um elemento chamado "fun" indicando a funcao de compactacao e os 
    // demais elementos correspondendo aos argumentos da funcao, exceto pelo dado a ser compactado
    // pois este ja sera automaticamente incorporado durante a clusterizacao.
    // Caso "mod_compact" seja uma lista de apenas um nivel, cada configuracao de compactacao sera 
    // aplicada a todos os subsistemas em "subsistemas".
    // Os metodos de compactacao disponiveis sao aqueles implementados em clustcens -- Veja
    // help("compact_funs", package = "clustcens")
    "mod_compact": {
        "NE": {
            "PCA_09": {"fun": "PCA", "vartot": 0.9}
        },
        "S": {
            "PCA_09": {"fun": "PCA", "vartot": 0.9}
        }
    },

    // Modelos de clusterizacao. Deve conter tantos elementos quantos ha em "subsistemas", sendo 
    // cada um uma lista. Os elementos da lista de cada subsistema devem ser listas descrevendo a 
    // forma de clusterizacao: deve conter um elemento chamado "fun" indicando a funcao de 
    // clusterizacao e os demais elementos correspondendo aos argumentos da funcao, exceto pelo dado
    // a ser compactado pois este ja sera automaticamente incorporado durante a clusterizacao.
    // Caso "mod_compact" seja uma lista de apenas um nivel, cada configuracao de clusterizacao sera 
    // aplicada a todos os subsistemas em "subsistemas".
    // As compactacoes e clusterizacoes serao pareadas para formar o processo completo. Caso haja 
    // mais de um do que do outro para algum subsistema, o menor e reciclado ate o tamanho do maior
    // Os metodos de clusterizacao disponiveis sao aqueles implementados em clustcens -- Veja
    // help("clust_funs", package = "clustcens")
    "mod_cluster": {
        "NE": {
            "kmeans_3": {"fun": "kmeans", "n": 3, "nstart": 200}
        },
        "S": {
            "kmeans_2": {"fun": "kmeans", "n": 2, "nstart": 200}
        }
    },

    // Janela temporal para considerar na estimacao das funcoes no padrao xts
    "janela": "/2022-01-01",

    // Booleano indicando se usinas com coordenadas aproximadas devem ser adicionadas por cluster ou
    // somente por distancia geografica
    "coord_aprox_by_cluster": true
}
```

A seguir são discutidas as partes mais relevantes deste arquivo.

### Fonte de dados

Como mencionado na página [Dados de entrada](https://github.com/lkhenayfis/eolicas-newave-dados/wiki/Dados-de-entrada), apenas diretórios de arquivos locais são atualmente suportados como fonte de dados. No arquivo de configuração padrão, espera-se que exista no caminho a partir do qual o programa foi executado um diretório nomeado *data* contendo as três tabelas necessárias. Caso isto não seja verdade, o programa abortará com erro.

### Configurações de execução

A principal parte deste trecho do arquivo são os métodos de compactação e clusterização, nas chaves *mod_compact* e *mod_clust* respectivamente. As documentações detalhadas das funções executadas podem ser encontradas acessadas via comando (de R)

```R
# para funcoes de compactacao
help("compact_funs", package = "clustcens")
# para funcoes de clusterizacao
help("clust_funs", package = "clustcens")
```

Aqui serão descritos de forma geral. Para compactação, apenas o método PCA (o padrão) está disponível neste momento. A chave *vartot* indica o percentual da variação total a ser retida na compactação de cada subsistema. Maiores valores levam a maiores números de componentes. Isto não é necessariamente algo desejável, visto que o objetivo da clusterização é identificar comportamentos semelhantes de maneira macroscópica, tal que a inclusão de muitas componentes pode interferir neste processo.

No quesito clusterização, são fornecidos dois métodos através das tags:

1. "kmeans" representa a clusterização pelo tradicional método K-means (default)
2. "EM" representa a clusterização baseada em modelos atráves da estimação de misturas gaussianas

Para o método K-means, duas outras chaves são necessárias: *nstart* e *nc*. A primeira indica o número de inicializações a serem testadas e a segunda o número de clusters que se deseja estimar. Múltiplas inicializações são necessárias em função da natureza aleatória da inicialização deste método. Maiores valores levam a resultados mais robustos, porém podem levar a tempos computacionais desnecessariamente elevados.

Clusterizações por misturas gaussianas exigem apenas uma chave: a mesma *nc* indicando o número de clusters a estimar. Também é possível passar uma chave chamada *modelNames* indicando os tipos de estrutura de covariância sendo buscados no dado. Esta chave deve ser um array com um ou mais nomes de modelos descritos em https://journal.r-project.org/archive/2016/RJ-2016-021/RJ-2016-021.pdf, especificamente na Figura 2. Por padrão todos os tipos são estimados e aquele com melhor critério de informação BIC é escolhido. Caso *modelNames* contenha mais de um tipo de modelo, apenas estes serão testados para seleção do melhor BIC.

## Tratamento de coordenadas aproximadas

A adição de usinas com entrada em operação posteriores àquela informada na chave *data_ref* é realizada por um de dois métodos. O mais simples avalia apenas a distância geográfica da usina até o centroide de de cada cluster em seu subsistema, alocando-a àquele que se encontra mais próximo. Isto é feito para usinas que não possuam dado de reanálise na tabela *reanalise_interpolados.csv* ou, caso *coord_aprox_by_cluster* seja `false`, para as usinas cujas coodenadas são aproximadas.

O outro método é significativamente mais complexo. Os dados de reanálise nas coordenadas da usina (que devem constar em *reanalise_interpolados.csv*) são compactados para o mesmo espaço ao qual o conjunto de usinas originalmente clusterizado foi. Isto significa que a mesma matriz de carregamentos originalmente estimada e número de componentes são utilizadas.
O pertencimento deste novo dado compactado a cada cluster é avaliado pela mesma métrica utilizada na clusterização. Isto significa que, para clusterizações por K-means, será avaliada a distância euclididana entre as novas observações e o centroide do cluster no espaço reduzido e, para misturas gaussianas, a probabilidade de o novo dado ser originado de cada uma das componentes da mistura (verossimilhança condicional).