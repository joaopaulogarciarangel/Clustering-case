# Segmentação de Clientes — Varejo Online

> Clusterização comportamental de 4 segmentos de clientes de um varejista online britânico — habilitando marketing direcionado, canal B2B e campanhas de reativação.

*Read in [English](README.md)*

## Resumo

Um varejista online precisava entender o comportamento de compra dos seus clientes a partir de 540 mil transações. Usando features derivadas de RFM e K-Means (k=4), identificamos quatro segmentos distintos: atacadistas/revendedores, compradores frequentes e diversificados, clientes pontuais de baixo valor e compradores raros de produto único. Cada segmento recebeu recomendações de negócio específicas — demonstrando ciência de dados de ponta a ponta, dos dados brutos transacionais à estratégia acionável.

**Stack:** Python · pandas · numpy · scikit-learn · matplotlib · seaborn · scipy  
**Tipo de case:** Segmentação de clientes (clusterização não-supervisionada) com recomendações de negócio

## Problema

Uma empresa de varejo online precisava parar de tratar todos os compradores da mesma forma. Marketing genérico desperdiça verba e perde oportunidades de retenção. Entender os padrões de compra permite ações direcionadas que aumentam o valor do ciclo de vida do cliente, reativam inativos e fortalecem o relacionamento com os compradores de maior valor.

## Abordagem

- Limpeza de 540 mil registros transacionais brutos: remoção de cancelamentos (prefixo `C` na fatura), ajustes contábeis (`A`) e códigos de não-produto (`POST`, `DOT`, `AMAZONFEE`, etc.)
- Engenharia de features de comportamento por cliente baseadas em RFM: Recência, Frequência, Valor Monetário, Lifetime, intervalo médio entre compras, número de SKUs únicos, total de itens, entropia de SKU (diversidade de compra), razão do SKU principal (fidelidade a produto), preço médio e preço mediano
- Remoção de outliers e de clientes sem `CustomerID` — criar IDs artificiais distorceria as métricas RFM (frequency=1, lifetime=0)
- Normalização com `StandardScaler` (necessário para os cálculos de distância do K-Means)
- Seleção de k=4 via Método do Cotovelo + Silhouette Score; justificado como o melhor equilíbrio entre qualidade do modelo e interpretabilidade

## Segmentos e recomendações

**Cluster 0 — Compradores Frequentes e Diversificados**  
Alta variedade (~110 SKUs únicos), múltiplas compras (média de 6,7 faturas), longo relacionamento (242 dias), gasto moderado-alto (£2.188 total). Clientes consistentes, fiéis e exploratórios.
- Upsell para itens premium (tendência a experimentar justifica a exposição)
- Programa de fidelidade baseado em recorrência (esses clientes valorizam o reconhecimento e tendem a aumentar o ticket médio)
- E-mails automáticos pós-compra com ofertas personalizadas (aumentar engajamento e ticket)

**Cluster 1 — Clientes de Baixo Valor**  
Baixa variedade (24 SKUs), baixo volume, poucas compras (média de 1,7 faturas), baixo gasto (£367), inativos há ~133 dias, curto tempo de relacionamento (43 dias). Compradores pontuais que não retornam.
- Cupom de retorno com oferta agressiva (para voltarem a consumir)
- Empurrar produtos de entrada/carros-chefes (objetivo é trazer para uma segunda compra)

**Cluster 2 — Atacadistas / Revendedores**  
Volume muito alto (54 mil+ itens), maior gasto (£35.899 em média), enorme variedade (978 SKUs), frequência altíssima (88 faturas em média, intervalo de ~0,3 dia), preço médio unitário muito baixo (£1,10 — padrão de atacado). Provavelmente revendedores B2B.
- Canal exclusivo B2B (evita concorrência com consumidores comuns)
- Automação de compra repetida (o padrão de alta frequência sustenta isso)
- Sugestão de produtos de alto giro (maior liquidez)
- Linha atacadista dedicada com preço diferenciado e embalagens maiores

**Cluster 3 — Compradores Raros de Produto Único**  
Baixíssima variedade (2,4 SKUs), baixo gasto (£121), preço médio unitário alto (£17,50), frequência muito baixa (1,15 faturas), longa inatividade (218 dias em média), grande intervalo entre compras (225 dias). Compram itens específicos e caros, raramente.
- Campanhas centradas no item preferido (aumentar a frequência nesse item)
- Campanhas de "recompre com desconto" (aumentar a frequência)

## Dataset

> [REVISAR: confirmar link público do dataset — provavelmente UCI Machine Learning Repository ou Kaggle "Online Retail"]

Dataset Online Retail — varejista online não-loja sediado no Reino Unido, transações de 01/12/2010 a 09/12/2011. ~540 mil registros com 8 features: número da fatura, código do produto, descrição, quantidade, data da fatura, preço unitário, ID do cliente e país.

## Notebook

Análise completa com todos os gráficos, decisões de engenharia de features e clusterização passo a passo em `notebook.ipynb`.
