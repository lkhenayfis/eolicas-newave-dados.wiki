Esta página descreve o modo de execução da preparação de dados. Deste ponto em diante, se assume que todas as instruções de instalação contidas no README do repositório foram seguidas com sucesso.

Os exemplos dados aqui serão realizados utilizando o [dado teste](https://drive.google.com/file/d/179yOqmcevFtwDHjzEjtvNKBtfE2W58uz/view?usp=sharing) anteriormente mencionado, descompactado em um diretório denominado *data* no *home* do usuário.

## Execução padrão

Considerando as premissas descritas acima, a execução mais simples do programa se dá a partir do próprio diretório *home*

```sh
~$ eolicas-newave-dados
```

Onde `~$` indica o prompt do terminal no diretório *home*. 

Um log de execução será exibido no console detalhando cada etapa de processamento, similar a

```sh
[1] "======= CLUSTERIZACAO DE USINAS ======="

[1] "LEITURA DOS DADOS"
[1] "CLUSTERIZACAO DAS USINAS"
[1] "*    Subsistema: NE -- Compactacao: PCA_09 -- Clusterizacao: kmeans_3"
[1] "*    Subsistema: S -- Compactacao: PCA_09 -- Clusterizacao: kmeans_2"
[1] "CLUSTERIZACAO CONCLUIDA"

[1] "========== ESTIMACAO DE FTMs =========="

[1] "LEITURA DOS DADOS"
[1] "ESTIMACAO DAS FUNCOES"
[1] "ESTIMACAO CONCLUIDA"

[1] "======== ADICAO DE NOVAS USINAS ======="

[1] "LEITURA DOS DADOS"
[1] "ADICAO DE USINAS"
[1] "*    Subsistema: NE"
[1] "*    Subsistema: S"
[1] "ADICAO CONCLUIDA"
```

Uma vez concluído, haverá no *home* um novo diretório denominado *out*, contendo as saídas da execução deste programa. Dentro de *out* existem subdiretórios nomeados de acordo com a chave *tag* no arquivo de configuração. Isto permite a centralização de resultados em um único diretório pai, mantendo a possibilidade de múltiplas execuções. 

## Passando um arquivo de configuração modificado

Alternativamente, o usuário pode gerar um arquivo de configuração modificado a partir daquele apresentado em [Arquivo de configuração](wiki/Arquivo-de-configuração). Supondo que este arquivo modificado se chame *meu_config.jsonc* a execução se torna

```sh
~$ eolicas-newave-dados caminho/ate/meu_config.jsonc
```

Observe que para a realização de diversas rodadas com diferentes configurações de PEEs, o usuário deve se atentar a modificação da chave *tag*, do diretorio de saída *outdir* ou simplesmente executar o comando acima a partir de diferentes diretórios. Por exemplo, se houver um diretório para cada caso de Newave poderia ser feito

```sh
~/dir-caso-1$ eolicas-newave-dados caminho/ate/config_caso_1.jsonc
~/dir-caso-2$ eolicas-newave-dados caminho/ate/config_caso_2.jsonc
~/dir-caso-3$ eolicas-newave-dados caminho/ate/config_caso_3.jsonc
```

E assim por diante.