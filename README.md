# 🏭 Painel de Ordens de Produção

Demo de um **painel de acompanhamento de ordens de produção (OPs)** para indústria automotiva: quanto foi planejado, quanto foi produzido, o que está atrasado e como a produção se distribui por dia.

> Recriação de portfólio, feita do zero com dados fictícios. A versão que desenvolvi em produção rodava em **ColdFusion + Oracle**, lendo as OPs direto do **ERP Protheus/TOTVS** e cruzando com apontamentos do **MES**.

## Funcionalidades

- **Filtros** por conjunto (código pai), período, status e busca por nº da OP ou produto
- **Indicadores**: OPs no período, quantidade planejada, produzida, % de atendimento e OPs atrasadas
- **Tabela ordenável** (clique no cabeçalho) com barra de atendimento por OP
- **Status automático**: Aberta, Parcial, Encerrada ou Atrasada (previsão vencida sem completar)
- **Gráfico diário** planejado x produzido (canvas, sem biblioteca)
- **Exportação CSV** para Excel

## Como rodar

Abra o index.html no navegador. Os dados são gerados na hora, sempre os mesmos (gerador com semente fixa).

## Tecnologias

HTML · CSS · JavaScript · Canvas API
*(original: ColdFusion 2023 · Oracle · Protheus/TOTVS · MES)*

---
Feito por [Matheus Lima](https://github.com/MatheusMlc06)
