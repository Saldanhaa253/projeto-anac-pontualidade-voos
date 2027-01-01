# ✈️ Pontualidade de voos ANAC, outubro/2026

Dashboard em Power BI que analisa a pontualidade e os cancelamentos de voos com dados da ANAC.

![Dashboard](dashboard.png)

## Perguntas respondidas

- Qual é a pontualidade geral no período?
- Como ela varia ao longo dos dias?
- Como se saem as 10 companhias e as 10 origens com mais voos?

## Números principais

| Indicador | Valor |
|---|---|
| Total de voos | 87.130 |
| Voos cancelados | 2.665 |
| Taxa de cancelamento | 3,1% |
| Pontualidade | 80,8% |

## Destaques

- A pontualidade diária variou bastante, com o pior dia perto de 67% (09/10).
- Entre as 10 companhias com mais voos, a ARG teve a menor pontualidade, cerca de 51%.
- Entre as 10 origens com mais voos, SBGR (Guarulhos) teve a menor, cerca de 70%.

## Critério de pontualidade

Voo pontual: chegada com até 15 minutos de atraso. Acima disso, é atrasado.

Pontualidade = pontuais ÷ (pontuais + atrasados). Voos cancelados e voos sem horário para o cálculo ficam de fora.

## Ferramentas e etapas

- **Power Query:** tratamento dos dados e cálculo dos atrasos.
- **Modelagem:** tabela `fato_voos` relacionada à `dim_calendario`.
- **DAX:** medidas de total, cancelamento e pontualidade.
- **Power BI:** cartões, filtros, gráfico diário e rankings.

## Limitações

- A análise cobre um período curto e não indica tendência de longo prazo.
- Os gráficos mostram o que aconteceu, não a causa dos atrasos.

## Fonte

Dados abertos da ANAC.
