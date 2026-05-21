
# 📊 Documentação de KPIs

## 📌 Objetivo do Projeto

Este projeto foi desenvolvido no Power BI com foco em análise financeira e acompanhamento de faturamento mensal.

O dashboard foi construído utilizando dados anonimizados baseados em um cenário real de negócio, com o objetivo de transformar dados operacionais em informações estratégicas para apoio à tomada de decisão.

---

# 🛠️ Tecnologias Utilizadas

- Power BI
- DAX
- Power Query
- Modelagem de Dados
- CSV
- Visualização de Dados

---

# 🗂️ Estrutura do Modelo de Dados

O projeto foi modelado utilizando:

- Tabela fato de faturamento
- Tabela calendário
- Medidas DAX
- Relacionamentos entre tabelas

## Principais Tabelas

### faturamento
Tabela fato contendo:
- mês
- plano
- tipo de faturamento
- valores financeiros

### Calendario

Tabela auxiliar para análises temporais:
- mês
- ano
- ano/mês
- ordenação cronológica

---

# 💰 KPI 1 — Total Faturado

## Objetivo

Mensurar o valor total efetivamente faturado no período analisado.

## Fórmula DAX

```DAX
Total Faturado =
CALCULATE(
    SUM(faturamento[Valor]),
    faturamento[Tipo] = "Faturado"
)

Insight Gerado

Permite acompanhar:

receita consolidada
desempenho financeiro mensal
evolução operacional

---

# KPI 2 — Total Não Faturado

## Objetivo

Mensurar valores pendentes de faturamento.

## Fórmula DAX

```DAX
Total Não Faturado =
CALCULATE(
    SUM(faturamento[Valor]),
    faturamento[Tipo] = "Não Faturado"
)

Insight Gerado

Permite identificar:

pendências financeiras
possíveis atrasos operacionais
impacto no fechamento financeiro

---

# 📈 KPI 3 — Maior Faturamento Mensal
## Objetivo

Identificar o mês com maior faturamento dentro do período analisado.

Fórmula DAX
Maior Faturamento Mensal =
MAXX(
    ADDCOLUMNS(
        VALUES(Calendario[AnoMes]),
        "ValorMes",
            CALCULATE(
                SUM(faturamento[Valor]),
                faturamento[Tipo] = "Faturado"
            )
    ),
    [ValorMes]
)

Insight Gerado

Permite identificar:
- pico operacional
- períodos de maior receita

---

# KPI 4 — Plano Líder por Mês
## Objetivo

Identificar qual plano apresentou maior faturamento em cada mês.

Fórmula DAX

Ranking Plano Mês =
RANKX(
    FILTER(
        ALL(faturamento[Plano]),
        NOT ISBLANK([Total Faturado])
    ),
    [Total Faturado],
    ,
    DESC,
    DENSE
)

Insight Gerado

Permite:
- visualizar os planos mais relevantes
- acompanhar liderança mensal
- identificar concentração de receita

---

# KPI 5 — Comparativo Mensal
## Objetivo

Comparar o faturamento entre os meses analisados.

Insight Gerado

Permite:
- acompanhar crescimento
- identificar quedas de receita
- visualizar tendências financeiras

Visual Utilizado
- Gráfico de Barras Horizontal

---

# KPI 6 — Ranking de Faturamento por Plano
## Objetivo

Classificar os planos conforme o volume de faturamento.

Insight Gerado

Permite:
- identificar os maiores convênios
- comparar desempenho financeiro
- priorizar análises estratégicas

Visual Utilizado
- Gráfico de Funil

---

# 🎨 Estratégia Visual do Dashboard

## O dashboard foi desenvolvido seguindo princípios de visualização de dados:

- layout clean
- redução de excesso de cores
- foco em leitura rápida
- priorização de KPIs executivos
- melhor experiência do usuário

---

# 🤖 Uso de IA no Projeto

## Durante o desenvolvimento do projeto, ferramentas de IA foram utilizadas como apoio para:

- refinamento de KPIs
- validação de medidas DAX
- sugestões de visualização
- melhoria da experiência visual do dashboard

A modelagem, construção dos indicadores e interpretação dos dados foram conduzidas manualmente.

---

# 🧠 Principais Insights Encontrados
- Plano B apresentou maior participação no faturamento total
- Março foi o mês de maior faturamento
- Abril apresentou redução significativa na receita
- Valores pendentes impactaram o fechamento financeiro
- Houve concentração relevante de receita em poucos convênios





👨‍💻 Autor

Igor Lima

Projeto desenvolvido para fins de estudo, prática em Power BI e construção de portfólio profissional na área de dados.

