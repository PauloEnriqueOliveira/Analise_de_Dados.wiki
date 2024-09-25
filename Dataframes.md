## - Definição de Dataframes

Neste exemplo a baixo fazemos a leitura de um csv, com ele eu faço a definição do meu dataframe como “df” e encaminho meu csv para este dataframe para manipularmos ele, sempre que ocorrer alguma alteração que você queira definir para seu dataframe sendo em filtros, retirada de colunas, etc você transforma em seu dataframe, sendo assim sempre que chamar apenas seu "df" você vai estar chamando o csv que você definiu e com as alterações feitas.
~~~
df = pd.read_csv(r”caminho”)
~~~

## - Comandos para serem utilizados no DataFrame

### - Seleção de linhas Iniciais do Dataframe
No comando “df.head()”, você faz a chamada das primeiras linhas do seu Dataframe, você pode estar inserindo um valor entre os parênteses para ele trazer o X de linhas que você quiser, caso não defina um valor ele vai trazer por padrão cinco linhas.
~~~
df.head()
~~~

### - Seleção de linhas finais do Dataframe
No comando “df.tail()”, você faz a chamada das últimas linhas do seu Dataframe, você pode estar inserindo um valor entre os parênteses para ele trazer o X de linhas que você quiser, caso não defina um valor ele vai trazer por padrão cinco linhas.
~~~
df.tail()
~~~

### - Tipo de coluna
Após a definição do dataframe, você pode estar usando “df.dtypes”, o dtypes tem como funcionalidade falar os tipos de cada coluna encontrada no seu dataframe.
~~~
df.dtypes
~~~

### - Nome das coluna
No comando “df.columns” estamos chamando as colunas do seu data frame, para você visualizar todas elas.
~~~
df.columns
~~~

### - Retirada de Colunas
No comando “df.drop(columns=[’coluna’])”, você retira a coluna desejada.
~~~
df.drop(columns=["coluna"])
~~~

### - Retirada de linhas nulas
No comando “df.dropna(subset=’coluna’])”, você retira qualquer linha que tiver a cédula da coluna selecionada nula, ou seja, se a coluna que eu selecionei tiver uma cédula nula na linha 38, a linha 38 inteira vai ser apagada do meu Dataframe.
~~~
df.dropna(subset=’coluna’])
~~~
Caso tenha preferência de retirar qualquer linha que tenha uma cédula nula, você pode apenas utilizar o comando “df.dropna()”.
~~~
df.dropna()
~~~

### - Retirada de duplicatas
No comando “df.drop_duplicates(subset=[‘coluna’])” você estará retirando qualquer outra linha que tenha o valor repetido dentro da coluna selecionada.
~~~
df.drop_duplicates(subset=["coluna"])
~~~
Caso tenha preferência de retirar linhas que são completamente duplicatas.
~~~
df.drop_duplicates()
~~~

### - Renomear Colunas
Para renomearmos colunas, podemos estar utilizando o comando, rename onde você seleciona a coluna que deseja mudar o nome e insere o novo nome dela.
~~~
df.rename(columns={‘coluna’: ‘coluna1’})
~~~