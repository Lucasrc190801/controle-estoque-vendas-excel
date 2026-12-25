# Dashboard de Controle de Estoque e Vendas

Projeto prático desenvolvido no Microsoft Excel para organizar informações de produtos, acompanhar vendas e visualizar resultados de estoque e faturamento.

## Objetivo

Criar uma planilha que reúna dados de produtos, calcule indicadores automaticamente e apresente gráficos para facilitar a leitura das informações.

## Funcionalidades

- Cadastro demonstrativo de produtos, preços e quantidades.
- Cálculo do percentual vendido por produto.
- Classificação do resultado com base em critérios definidos na planilha.
- Cálculo do faturamento por produto e do faturamento total.
- Cálculo do saldo restante em estoque.
- Indicadores gerais:
  - Faturamento total;
  - Unidades vendidas;
  - Produtos cadastrados;
  - Estoque total restante.
- Gráfico de quantidade de produtos vendidos.
- Gráfico de faturamento por produto.

## Visualização do Projeto

### Dados e Indicadores

![Dados e indicadores](dashboard-dados.png)

### Gráficos

![Gráficos do dashboard](dashboard-graficos.png)

## Ferramentas e recursos utilizados

- Microsoft Excel (versão online).
- Fórmulas e funções: `SOMA`, `CONT.VALORES`, `SE`, `E`.
- Cálculos percentuais.
- Formatação de moeda.
- Formatação condicional.
- Gráficos de colunas.
- Indicadores de desempenho.

## Critério de classificação

A coluna **Resultado** classifica um produto como **Acima da meta** quando as duas condições são atendidas ao mesmo tempo:

1. O percentual vendido é superior a 50%.
2. A quantidade vendida é superior a 4 unidades.

Quando uma ou ambas as condições não são atendidas, o resultado é **Abaixo da meta**. Esses limites são critérios demonstrativos definidos para este projeto e podem ser ajustados conforme a necessidade.

## Como utilizar

1. Baixe o arquivo `Controle-de-Estoque-e-Vendas.xlsx`.
2. Abra-o no Microsoft Excel ou no Excel para a Web.
3. Altere os nomes dos produtos, preços, quantidades e unidades vendidas nas linhas da tabela.
4. Confira os cálculos de percentual, resultado, faturamento e saldo em estoque.
5. Consulte os indicadores e os gráficos para acompanhar os resultados.

> Para manter os cálculos corretos, informe quantidades numéricas e não registre uma quantidade vendida maior que a quantidade disponível.

## Observação

Este é um projeto prático de aprendizagem e demonstração de conhecimentos em Excel. Os dados cadastrados servem como exemplo de uso da planilha; o arquivo não representa integração com um sistema comercial ou controle de uma empresa real.

## Autor

Lucas Ramalho Coimbra

Projeto desenvolvido como prática de Excel, com foco em organização de dados, controle de estoque, acompanhamento de vendas e visualização de indicadores.
