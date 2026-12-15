# Stores Sales Forecasting
## Documentação 
> **Autor**: Millena Thalyne <br>
> **Linguagens**: Python, DAX <br>
> **Ferramentas**: Microsoft Power BI, Figma <br>
> **Ambientes**: WSL, VSCode
### Descrição 
A base de dados utilizada nesse projeto foi resgatada da plataforma Kaggle, onde contém registros históricos das vendas de uma empresa do setor de móveis para o varejo. <br>
### Base de Dados [![Gráfico](https://img.shields.io/badge/Link-blue?style=flat&logo=bar-chart&logoColor=pink)](https://www.kaggle.com/datasets/tanayatipre/store-sales-forecasting-dataset)
ROW ID → identificador único para cada registro

Order ID → código do pedido

Order Date → data do pedido

Ship Date → data de envio

Ship Mode → modalidade de envio do pedido

Customer ID → identificador único para cada cliente

Customer Name → nome do cliente 

Segment → classificação do segmento do cliente 

Country → país onde a venda ocorreu

City → cidade onde a venda ocorreu

State → estado onde a venda ocorreu

Postal Code → código de envio do pedido

Region → região onde a venda ocorreu

Product ID → identificador único para cada produto

Category → categoria do produto

Sub-Category → sub-categoria do produto

Product Name → nome do produto

Sales → preço da venda

Quantity → quantidade de produtos vendidos

Discount → desconto aplicado na venda

Profit → lucro da venda

## Explorando Dados
A primeira etapa do processo foi explorar os dados e entender suas variáveis. Para isso, utilizei do notebook [![Gráfico](https://img.shields.io/badge/exploração.ipynb-blue?style=flat&logo=bar-chart&logoColor=pink)]([https://www.kaggle.com/datasets/tanayatipre/store-sales-forecasting-dataset](https://github.com/MillenaThalyne/stores_sales_forecasting/blob/main/notebooks/exploracao.ipynb)) <br>
**Leitura de Dados**: Para poder visualizar os dados, fiz a leitura do arquivo utilizando a função *DictReader*, (com o delimitador sendo a vírgula por se tratar de um arquivo do tipo CSV), para, depois, repositá-los numa lista. Essa operação gera uma lista, onde cada registro dos dados é um dicionário; <br>
**Renomeando Variáveis**: Para facilitar o processo de entendimento dos dados, achei necessário fazer o renomeação das colunas dos dados, traduzindo diretamente do inglês. Para isso, criei um dicionário com os nomes originais e os que gostaria de renomear, para então utilizar um laço *for* para criar uma nova lista de dicionários com os nomes atualizados; <br>
**Criação de um DataFrame**: Houve a necessidade de transformar a nossa lista de dados em DF, uma vez que facilitaria muito a operação dos tratamentos a seguir. Com isso, apenas trouxe a função do Pandas e passei os dados atualizados. <br>
## Tratamento de Dados
Ainda no arquivo de exploração, pude utilizar os dados agora em formato de DataFrame para tratar algumas anormalidades. <br>
**Tratamento de Nulos**: Como primeira medida de tratamento, busco compreender se os dados possuem alguma informação nula. Utilizando a função *info* do DF, pode-se visualizar algumas informações importantes dos dados: tipos e quantidade de nulos por variável. Portanto, não foi necessário tratar essa questão, pois esta base não compreendia a condição de nulos; <br>
**Transformação de Tipos**:  Ainda utilizando a função *info*, pude notar que algumas variáveis precisavam ser ajustadas, tais como, as colunas 'Venda Total', 'Desconto Aplicado' e 'Lucro Obtido', que seria necessário a transformação do tipo para float, e 'Quantidade Vendida' para inteiro. Também seria necessário ajustar os tipos das Datas de Pedido e Envio para o tipo Datetime. Para isso, utilizei da função *astype* para ajustar os tipos numéricos e a função do Pandas *to_datetime* para ajustar as variáveis de data; <br>
**Salvando Dados**: Após o tratamento, bastou apenas salvar os dados em formato CSV utilizando a função *to_csv* do Pandas. [![Gráfico](https://img.shields.io/badge/Dados_Tratados-blue?style=flat&logo=bar-chart&logoColor=pink)](https://github.com/MillenaThalyne/stores_sales_forecasting/tree/main/data_processed)
## Scripts
Para automatizar todo esse processo, criei os [![Gráfico](https://img.shields.io/badge/Scripts-blue?style=flat&logo=bar-chart&logoColor=pink)](https://github.com/MillenaThalyne/stores_sales_forecasting/tree/main/scripts), eles são divididos em três:
- scripts/processamento_dados.py: Cria a classe Dados, onde contém as funções de leitura, renomeação de colunas, transformações de tipos, e salvamento. Todas essas funções foram baseadas nas utilizadas no arquivo de exploração; <br>
- scripts/stores_sales_forecasting.py: Lê os dados, renomeia as colunas, atualiza os tipos numéricos e de data e salva em CSV, utilizando as funções criadas a partir da classe Dados; <br>
- scripts/manipula_repo.py: Esse script tem como objetivo criar um repositório no GitHub para adicionar as informações desejadas. Nele, adicionei os arquivos descritos até então.
## Dashboard [![Gráfico](https://img.shields.io/badge/Link-blue?style=flat&logo=bar-chart&logoColor=pink)](https://github.com/MillenaThalyne/stores_sales_forecasting/blob/main/sales_forecasting.pbix)                     
Para se ter uma análise mais dinâmica, construi esse relatório na plataforma do Power Bi, dividido em quatro telas: Sales Overview, Product Performance, Customer Behavior, e Time Analysis.
### Capa
<img width="1439" height="802" alt="image" src="https://github.com/user-attachments/assets/d4fd3ba2-031c-4b7b-817d-f08e65d9140a" />
Essa capa permite navegar pelas telas a sua escolha, e também pode entrar em contato com o desenvolvedor clicando no botão do LinkedIn no canto superior esquerdo. <br>

### Sales Overview
<img width="1432" height="798" alt="image" src="https://github.com/user-attachments/assets/beaf6d05-2b5e-4f76-9833-0b153d3adeb2" />
Aqui é exibido a visão geral de vendas, onde logo acima vemos, a partir do ano filtrado, o total de vendas, o total de pedidos a média de pedidos e a diferença percentual em comparação ao ano anterior. Olhando para as visualizações, pode-se perceber a oscilação de vendas no decorrer dos meses em comparação com o ano passado. Também pode-se visualizar as vendas no decorrer dos trimestres, e geograficamente. 

### Product Performance
<img width="1432" height="796" alt="image" src="https://github.com/user-attachments/assets/1be66917-d481-455a-9ecf-2ec1da02c2f6" />
Na visão de produto, tem-se informações pertinentes de categorias e sub-categorias de produtos com base nas vendas. Nos campos superiores, é distribuído a média de vendas por unidade, o impacto nos descontos, e a categoria mais vendida. Já as visualizações mostram os 10 produtos mais vendidos, a distribuição dos descontos com base nas sub-categorias, e também, as vendas por produto na visão de categoria e sub-categoria.

### Customer Behavior
<img width="1434" height="798" alt="image" src="https://github.com/user-attachments/assets/d6afadb0-610a-4e68-a818-0067c7292407" />
A visão de cliente ajuda a visualizar quais clientes realizaram mais compras e em qual segmento foi o mais popular. Nos cartões superiores, tem o número de clientes, a média do ticket, a quantidade de clientes com mais de um pedido, o segmento mais consumido e o cliente com mais pedidos. Logo abaixo, tem-se a distribuição dos 10 clientes com mais vendas, os segmentos mais populares com base nesses clientes, e, também, com base no ano.

### Time Analysis
<img width="1430" height="796" alt="image" src="https://github.com/user-attachments/assets/81518f6c-12e3-4c2b-93c0-3177cdf5e73e" />





