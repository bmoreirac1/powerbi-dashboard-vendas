# Dashboard executivo de vendas | Power BI

**Como avaliar o crescimento das vendas sem perder de vista a margem?** Este projeto compara 2024 e 2025 em uma operação comercial fictícia. O painel permite sair da visão geral e investigar quais produtos, regiões, canais e vendedores explicam os resultados.

![Resumo visual do projeto: em 2025, receita de R$ 2,62 milhões, lucro de R$ 780 mil e margem de 29,79%, com dados fictícios.](docs/resumo-vendas.svg)

## O que os dados mostram

| Indicador em 2025 | Resultado | Comparação com 2024 |
|---|---:|---:|
| Receita | R$ 2,62 milhões | +8,41% |
| Lucro | R$ 780 mil | +8,26% |
| Margem | 29,79% | −0,04 ponto percentual |

A receita e o lucro cresceram, mas a margem recuou ligeiramente. O painel permite investigar se essa diferença se concentra em certos produtos, canais ou regiões.

## O que você pode explorar

| Página | O que analisar |
|---|---|
| **Visão Executiva** | Compare receita e lucro mês a mês e examine a participação de categorias, regiões e canais. |
| **Detalhamento** | Selecione um produto no ranking para investigar vendas e margem. O atingimento por vendedor compara a receita anual com a meta integral do ano. |

## Como o projeto foi construído

1. **Power Query:** importação e tratamento da base sintética em Excel.
2. **Modelo estrela:** estrutura que separa os registros de vendas das dimensões usadas para análise.
3. **DAX:** medidas de receita, custo, lucro e margem. A margem é calculada sobre a receita total, não pela média simples das margens das linhas.
4. **Visualização:** duas páginas no Power BI com componentes personalizados em HTML e SVG.

## Como abrir no Power BI Desktop

1. Baixe o repositório pelo botão **Code → Download ZIP** e extraia em uma pasta curta, como `C:\BI`.
2. Copie a planilha da pasta [`dados/`](dados/) para `C:\Dados`. Se usar outra pasta, ajuste a etapa **Fonte** das consultas `tbVendas`, `tbProdutos` e `tbVendedores` no Power Query.
3. Abra [`Vendas_Executivo.pbip`](Vendas_Executivo.pbip) em uma versão do Power BI Desktop compatível com PBIP e com o visual **HTML Content**. Clique em **Atualizar**.

## Onde está cada parte

- [Relatório e páginas](Vendas_Executivo.Report/)
- [Modelo semântico](Vendas_Executivo.SemanticModel/)
- [Medidas DAX e componentes HTML](Vendas_Executivo.SemanticModel/definition/tables/_Medidas.tmdl)
- [Base de exemplo](dados/)

> Projeto de portfólio. A base e os resultados são fictícios e não representam uma empresa real.
