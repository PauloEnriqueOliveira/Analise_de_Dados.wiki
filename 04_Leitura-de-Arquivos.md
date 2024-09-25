## - Chamada da Biblioteca Pandas

O "import" nada mais é do que a chamada da biblioteca, "pandas" é a biblioteca que estamos chamando ao nosso código, “as pd” serve como abreviação para a chamada do pandas
~~~
import pandas as pd
~~~

## - Leitura de arquivos

O pd.read é utilizado para fazer a leitura da sua base, seja ela em csv, excel, parquet etc.
~~~
pd.read
~~~
Exemplo: “pd.read_csv(r”caminho”). O “r” antes do caminho é para uso do “raw string”, que ajuda a evitar problemas com barras invertidas “\” no caminho do arquivo.
~~~
pd.read_csv(r”caminho”)
~~~

## - Filtros na Leitura de Excel/CSV

### - Separador por caractere
sep: O “sep”, tem como função fazer a separação de colunas por um tipo de caractere específico, ex: sep=”,”.
~~~
pd.read_csv(r”caminho”, sep=";")
~~~

### - Seleção de Tabela
sheets: O “sheets” é utilizado para quando ocorrer do excel ter mais de uma tabela, usando o sheets você pode selecionar a tabela que preferir, ex: sheets=”tabela”.
~~~
pd.read_csv(r”caminho”, sheets="Tabela")
~~~

### - Low Memory
low_memory: O “low_memory”, tem como objetivo tirar as tratativas do excel deixando mais leve o arquivo, ex: low_memory=true.
~~~
pd.read_csv(r”caminho”, low_memory=true)
~~~

### - Seleção de quantidade de linhas
nrows: nrows tem como finalidade você definir quantas linhas ele vai ler do arquivo, com intuito de ficar mais rápida a leitura caso não queira ler a base inteira, ex: nrows=1
~~~
pd.read_csv(r”caminho”, nrows=x)
~~~