# Stores Sales Forecasting
## Documentação 🗒️
> **Autor**: Millena Thalyne <br>
> **Linguagens**: Python, DAX <br>
> **Ferramentas**: Microsoft Power BI, Figma <br>
> **Ambientes**: WSL, VSCode
### Descrição 
Esse projeto foi desenvolvido com o propósito de analisar uma base de dados que contém registros históricos das vendas de uma empresa do setor de móveis para o varejo. Para isso, utilizei de algumas abordagens e automatização para tratar os dados e *subi-los* para este repositório. Além disso, construi uma visualização utilizando o Power BI que contem diversas maneiras de englobar esse contexto e extrair as informações mais pertinentes. <br>
**Explorando os Dados**: Nessa parte, li os dados, renomeei colunas e tratei as variáveis que mais precisavam de transformações. Além disso, salvei os dados tratados em um novo arquivo com o tipo CSV; <br>
**Automatizando**: Após realizar a exploração dos dados, resgatei as necessidades dos dados para criar Scripts afim de automatizar as operações em formato de funções, dentro de uma Classe. Após isso, subi os arquivos para este repositório com a mesma abordagem; <br>
**Modelagem**: Estruturei os dados em um modelo estrela, com tabelas fato e dimensão (clientes, produtos, localidade, pedidos e calendário), chaves substitutas e medidas DAX para análises como YTD, comparação entre anos e variação mensal; <br>
**Dashboard**: Esse relatório possui quatro visões bem definidas: a visão geral de vendas, a visão de produto, a visão de cliente, e a visão das vendas ao longo do tempo. <br>
*Abaixo detalhei cada uma dessas etapas, além da visualização das telas construídas.*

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

## Exploração 🔎
A primeira etapa do processo foi explorar os dados e entender suas variáveis. Para isso, utilizei do notebook [![Gráfico](https://img.shields.io/badge/exploração.ipynb-blue?style=flat&logo=bar-chart&logoColor=pink)]([https://www.kaggle.com/datasets/tanayatipre/store-sales-forecasting-dataset](https://github.com/MillenaThalyne/stores_sales_forecasting/blob/main/notebooks/exploracao.ipynb)) <br>
**Leitura de Dados**: Para poder visualizar os dados, fiz a leitura do arquivo utilizando a função *DictReader*, (com o delimitador sendo a vírgula por se tratar de um arquivo do tipo CSV), para, depois, repositá-los numa lista. Essa operação gera uma lista, onde cada registro dos dados é um dicionário; <br>
**Renomeando Variáveis**: Para facilitar o processo de entendimento dos dados, achei necessário fazer o renomeação das colunas dos dados, traduzindo diretamente do inglês. Para isso, criei um dicionário com os nomes originais e os que gostaria de renomear, para então utilizar um laço *for* para criar uma nova lista de dicionários com os nomes atualizados; <br>
**Criação de um DataFrame**: Houve a necessidade de transformar a nossa lista de dados em DF, uma vez que facilitaria muito a operação dos tratamentos a seguir. Com isso, apenas trouxe a função do Pandas e passei os dados atualizados. <br>
## Tratamento 🔧
Ainda no arquivo de exploração, pude utilizar os dados agora em formato de DataFrame para tratar algumas anormalidades. <br>
**Tratamento de Nulos**: Como primeira medida de tratamento, busco compreender se os dados possuem alguma informação nula. Utilizando a função *info* do DF, pode-se visualizar algumas informações importantes dos dados: tipos e quantidade de nulos por variável. Portanto, não foi necessário tratar essa questão, pois esta base não compreendia a condição de nulos; <br>
**Transformação de Tipos**:  Ainda utilizando a função *info*, pude notar que algumas variáveis precisavam ser ajustadas, tais como, as colunas 'Venda Total', 'Desconto Aplicado' e 'Lucro Obtido', que seria necessário a transformação do tipo para float, e 'Quantidade Vendida' para inteiro. Também seria necessário ajustar os tipos das Datas de Pedido e Envio para o tipo Datetime. Para isso, utilizei da função *astype* para ajustar os tipos numéricos e a função do Pandas *to_datetime* para ajustar as variáveis de data; <br>
**Salvando Dados**: Após o tratamento, bastou apenas salvar os dados em formato CSV utilizando a função *to_csv* do Pandas. [![Gráfico](https://img.shields.io/badge/Dados_Tratados-blue?style=flat&logo=bar-chart&logoColor=pink)](https://github.com/MillenaThalyne/stores_sales_forecasting/tree/main/data_processed)
## Automatização 🤖
Para automatizar todo esse processo, criei os [![Gráfico](https://img.shields.io/badge/Scripts-blue?style=flat&logo=bar-chart&logoColor=pink)](https://github.com/MillenaThalyne/stores_sales_forecasting/tree/main/scripts), eles são divididos em três:
- scripts/processamento_dados.py: Cria a classe Dados, onde contém as funções de leitura, renomeação de colunas, transformações de tipos, e salvamento. Todas essas funções foram baseadas nas utilizadas no arquivo de exploração; <br>
- scripts/stores_sales_forecasting.py: Lê os dados, renomeia as colunas, atualiza os tipos numéricos e de data e salva em CSV, utilizando as funções criadas a partir da classe Dados; <br>
- scripts/manipula_repo.py: Esse script tem como objetivo criar um repositório no GitHub para adicionar as informações desejadas. Nele, adicionei os arquivos descritos até então.
## Modelagem 🧱
<img width="1025" height="727" alt="image" src="https://github.com/user-attachments/assets/df551270-e81c-40fc-8f82-fe66ba01bad4" />
Nessa etapa, estruturei os dados em um modelo estrela, com tabelas fato e dimensão (clientes, produtos, localidade, pedidos e calendário), chaves substitutas e medidas DAX para análises como YTD, comparação entre anos e variação mensal. 
<br>

Tabela fato
- fVendas: só chaves e métricas (venda, quantidade, desconto e lucro)
  
Tabelas dimensão
- dCliente: nome e segmento
- dProduto: categoria, sub-categoria e nome
- dLocalidade: país, estado, cidade, região e código postal
- dPedido: código do pedido, modo de envio e datas
- dTempo: calendário completo (ano, trimestre, mês, dia da semana)
<br>
Algumas decisões interessantes que tomei foi com relação as Chaves substitutas (surrogate keys): criei chaves numéricas sequenciais nas dimensões, em vez de depender dos IDs do sistema de origem. Isso protege o modelo de mudanças na fonte e deixa os relacionamentos mais leves. <br>
Além disso, fiz uma nova tabela Calendário gerado dinamicamente: a dTempo é construída em Power Query a partir da menor e da maior data da base, então se adapta sozinha quando entram dados novos. A chave de data usa o formato AAAAMMDD. <br>
Também estruturei uma dimensão de papel duplo (role-playing): a data do pedido e a data de envio apontam para a mesma dTempo. Um relacionamento fica ativo e o outro inativo, ativado só quando necessário com USERELATIONSHIP. <br>
Também gerei uma Query base intermediária: para evitar referência cíclica, mantive uma query base com o carregamento desativado. Todas as dimensões e a fato partem dela, e ela não pesa no modelo final. <br>
Após toda essa modelagem, criei as medidas nas vertentes de Cliente, Cores, Gráficos, Pedidos, Produtos, Ranking, Temporais de Ano e Mês, e Vendas. Convido-o a verificar todos os códigos DAX no arquivo principal do Dashboard disponível nesse repositório ou no link a seguir.

## Dashboard 📊 [![Gráfico](https://img.shields.io/badge/Link-blue?style=flat&logo=bar-chart&logoColor=pink)](https://github.com/MillenaThalyne/stores_sales_forecasting/blob/main/sales_forecasting.pbix)                     
Para se ter uma análise mais dinâmica, construi esse relatório na plataforma do Power Bi, dividido em quatro telas: Sales Overview, Product Performance, Customer Behavior, e Time Analysis.
### Capa
<img width="1439" height="802" alt="image" src="https://github.com/user-attachments/assets/d4fd3ba2-031c-4b7b-817d-f08e65d9140a" />
Essa capa permite navegar pelas telas a sua escolha, e também pode entrar em contato comigo clicando no botão do Linkedin, canto superior esquerdo. <br>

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
Para visualizar as vendas no decorrer do tempo, algumas informações são bem importantes, tais como, visualizar por ano o total de vendas, a porcentagem em comparação ao ano passado, o mês mais vendido (com o valor logo abaixo), e a média de vendas por mês. Já nas visualizações, as informações dissertadas são acerca da diferença nas vendas ao longo do ano (em porcentagem), o montante de vendas por mês em uma tabela, e a comparação nas vendas ao longo do ano e o ano anterior. <br>
<br>

*Importante destacar que todas essas visualizações foram desenvolvidas por mim utilizando a ferramenta **Figma**, em conjunto com o que é disponível no Power BI gratuito.*

## Conclusão ✏️
Com a análise dos dados, pode-se compreender que as vendas possuem diferentes impactos dependendo do ano. Na visão geral, as vendas são, em sua maioria, concentradas do meio pro final do ano, tendo os estados de California, Texas, e New York como principais polos. <br> Na visão de produto, é notório que a categoria Forniture concentra a maior quantidade de vendas, sendo a sub-categoria de Books e Chairs as mais impactadas. <br> Já na visão do cliente, varia bastante de acordo com o ano, sendo a categoria de Consumer mais relevante. Porém, para uma visão mais aprofundada dessa visão, seria interessante trazer perguntas específicas para afunilar as informações mais pertinentes no contexto da empresa. <br> Por fim, na visão de vendas no decorrer do tempo, é muito interessante visualizar como os valores se diferem dependendo do ano filtrado; sendo o ano de 2017 o ano que mais obteve-se melhores porcentagem de vendas no decorrer dos meses. <br>
Com a download do Dashboard, você pode visualizar essas informações de maneira dinâmica, então não deixe de conferir esse arquivo disponível nesse repositório ou no botão de link ao lado do título "Dashboard" logo acima. <br> Agradeço demais por ter acompanhado meu projeto até aqui e estou aberta a críticas e melhorias, basta apenas me chamar no meu LinkedIn disponível no meu perfil, ou no próprio arquivo do Dashboard. 🌟




