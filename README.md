# Desempenho de vendas | Power BI

Dashboard executivo com dados fictícios de 2024 e 2025. O projeto usa Power Query, modelo estrela, medidas DAX e gráficos em HTML e SVG.

## Resultados de 2025

A receita chegou a R$ 2,62 milhões (+8,41% sobre 2024). O lucro cresceu 8,26% e atingiu R$ 780 mil. A margem caiu 0,04 ponto percentual, para 29,79%.

## Explore o relatório

- **Visão Executiva** — compare receita e lucro mês a mês e identifique as categorias, regiões e canais com maior participação.
- **Detalhamento** — selecione um produto no ranking para investigar as vendas e a margem. O atingimento compara a receita anual de cada vendedor com sua meta integral.

## Como abrir

1. Extraia o projeto em uma pasta curta, como C:\BI.
2. Copie a planilha da pasta dados para C:\Dados.
3. Abra Vendas_Executivo.pbip no Power BI Desktop com suporte a projetos PBIP e ao visual HTML Content.
4. Clique em Atualizar. Se preferir outra pasta, ajuste o caminho na etapa Fonte das consultas tbVendas, tbProdutos e tbVendedores no Power Query.

## Arquivos

- Vendas_Executivo.Report contém as páginas e os visuais.
- [Medidas DAX](Vendas_Executivo.SemanticModel/definition/tables/_Medidas.tmdl) reúne os cálculos e o código HTML.
- dados contém a base sintética em Excel.
