### - Alterar tipo de coluna
Para fazermos mudanças do tipo de coluna e transformar números inteiros em strings, float em números inteiros etc, você pode estar usando o comando “df.astype({‘coluna’:’tipo’})".
~~~
df.astype({‘coluna’:’tipo’})
~~~

### - Preencher campos nulos
No comando “df.fillna({‘coluna’ : “exemplo”})”, você escolhe uma coluna e preenche todas as células nulas daquela coluna com um valor escolhido.
~~~
df.fillna({"coluna" : “exemplo”})
~~~