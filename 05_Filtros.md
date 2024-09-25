### - Filtros por Valores
O comando “df[df[‘coluna’] == ‘valor’]”, vê a coluna em seu data frame escolhida e procura o valor ao qual você procura.
~~~
df[df[‘coluna’] == "valor"]
~~~
> [!NOTE]
> “>” : Filtro para valores acima do escolhido.
> 
> “<” : Filtro para valores acima do escolhido.
> 
> “==” : Filtro para valores iguais ao escolhido.
>
> "!=" : Filtro para valores diferentes do selecionado.
> 
> “>=” : Filtro para valores acima ou iguais.
> 
> “<=” : Filtro para valores menores ou iguais.

### - Filtros por Valores Nulos
Para fazer filtros de valores nulos você pode estar usando o comando “df[df[coluna].isna()]”;
~~~
df[df[coluna].isna()]
~~~

### - Filtros por Valores Não Nulos
Para fazer filtros de valores que não estão nulos você pode estar usando o comando “df[df['id'].notna()]”
~~~
df[df['coluna'].notna()]
~~~