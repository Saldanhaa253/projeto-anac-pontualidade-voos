# Pontualidade de voos no Brasil (dados abertos da ANAC)

Projeto em andamento: análise de pontualidade e cancelamentos de voos regulares usando SQL e Power BI.

## Fonte dos dados
ANAC, Voo Regular Ativo (VRA), outubro de 2026. Licença Creative Commons Attribution.

## Base
87.130 voos: 84.465 realizados e 2.665 cancelados (3,06%).

## Regra de pontualidade
Pontual: chegada com até 15 minutos de atraso (regra definida neste projeto).
Pontualidade = Pontual ÷ (Pontual + Atrasado).

## Resultado preliminar (Power Query)
- Pontuais: 66.272
- Atrasados: 15.715
- Pontualidade: 80,8%
- 2.478 voos realizados sem horário real de chegada (em investigação)

## Limites da análise
- Apenas um mês de dados.
- A coluna de justificativa vem sem informação (N/A), então não analiso causas dos atrasos.
- Resultados ainda não validados em SQL.

## Status
Em andamento.
