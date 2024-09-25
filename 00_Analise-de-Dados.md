## Introdução

Esta wiki tem como objetivo apresentar os conceitos básicos de Python e análise de dados, oferecendo uma direção clara para iniciantes. Ao longo do material, abordarei tanto a teoria quanto a prática de como aplicar Python em situações reais. Fornecerei arquivos com dados fictícios para prática, focando em modelagem de bases e tratamento de dados. Além disso, compartilharei dicas e códigos úteis para automatizar processos do seu dia a dia, como o envio automático de e-mails e módulos de tratamento de dados, entre outras funcionalidades.

## Conceitos fundamentais

Nesta introdução estarei explicando o fundamental sobre a manipulação de dados, sobre o que é um dataframe, como funciona as colunas e suas informações: 
Manipulação de dados: A manipulação de dados refere-se ao processo de trabalhar com dados estruturados para análise, limpeza, transformação e visualização, com foco de refinar uma base para uso em estudos, apresentações etc.

Dataframes: Um Dataframe é uma tabela bidimensional que armazena dados em linhas e colunas, semelhante a uma planilha de excel.

Colunas: As colunas são as informações principais das bases, onde vão estar consumidas as linhas para ter seus dados.

Linhas: As linhas alimentam as colunas com informações sobre os dados definidos na base.

## Conceitos fundamentais

Nesta introdução estarei explicando o fundamental sobre a manipulação de dados, sobre o que é um dataframe, como funciona as colunas e suas informações:
 
Manipulação de dados: A manipulação de dados refere-se ao processo de trabalhar com dados estruturados para análise, limpeza, transformação e visualização, com foco de refinar uma base para uso em estudos, apresentações etc.
Dataframes: Um Dataframe é uma tabela bidimensional que armazena dados em linhas e colunas, semelhante a uma planilha de excel.
Colunas: As colunas são as informações principais das bases, onde vão estar consumidas as linhas para ter seus dados.
Linhas: As linhas alimentam as colunas com informações sobre os dados definidos na base.

## Modelagem de Bases

Aqui será passada a teoria e o conceito da modelagem de bases, explicando alguns pontos essenciais, tendo como centro de base o ETL.

<img src="https://learn.microsoft.com/pt-br/azure/architecture/data-guide/images/etl.png" alt="ETL Process" width="800"/>

## Extract Transform Load (ETL)
Extração: A primeira etapa de um processo ETL (Extract, Transform, Load) é a extração. Esse passo envolve a coleta de dados brutos de diversas fontes, como bancos de dados, arquivos CSV, APIs, ou sistemas externos. Nesta fase, é fundamental garantir que todos os dados necessários para a análise futura sejam capturados, independentemente da sua forma original. A qualidade da extração afeta diretamente o sucesso das etapas subsequentes, pois os dados brutos são a base de tudo que será feito a seguir. 

Transformação: Uma vez que os dados foram extraídos, entra em cena a transformação. Aqui, os dados brutos passam por um refinamento e adequação para que se tornem úteis e utilizáveis. Durante essa etapa, ocorrem diversas manipulações, como limpeza de dados, remoção de duplicatas, correção de inconsistências e, muitas vezes, conversão de formatos. Além disso, é nesse ponto que se aplicam regras de negócio específicas, reorganizando os dados de acordo com as necessidades da análise final. 

Carregamento: A etapa final do ETL é o carregamento, onde os dados transformados são armazenados em uma base que será usada para análise e tomada de decisões. Nessa fase, os dados já estão prontos para serem carregados em um destino, que pode ser um banco de dados, um dashboard de visualização como o Power BI, ou até mesmo em planilhas de Excel. Esse armazenamento pode ocorrer de maneira incremental ou completa, dependendo da frequência e volume de dados. Pense no carregamento como o ato de servir a receita final: é o momento em que os dados refinados são disponibilizados para serem consumidos e estudados por analistas, cientistas de dados, ou qualquer outra parte interessada.
