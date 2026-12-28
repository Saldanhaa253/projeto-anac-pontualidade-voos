# Pontualidade de voos no Brasil (dados abertos da ANAC)

Projeto em andamento: análise de pontualidade e cancelamentos de voos regulares com Power Query, SQL e Power BI.

## Objetivo
Responder, com dados reais e públicos: qual a pontualidade dos voos, qual a taxa de cancelamento e como esses indicadores variam por companhia, aeroporto e rota.

## Fonte dos dados
- ANAC, Voo Regular Ativo (VRA), outubro de 2026
- Portal: https://sistemas.anac.gov.br/dadosabertos/
- Licença: Creative Commons Attribution

## Base de dados
- 87.130 voos (uma linha por etapa de voo)
- Colunas usadas: empresa aérea, número do voo, aeródromos de origem e destino, partida e chegada (previstas e reais) e situação do voo

## Regras e métricas
- Atraso de partida (min) = partida real - partida prevista
- Atraso de chegada (min) = chegada real - chegada prevista
- Pontual: chegada com até 15 minutos de atraso (regra definida neste projeto)
- Atrasado: chegada com mais de 15 minutos de atraso
- Cancelado: situação do voo igual a CANCELADO
- Sem horário previsto: voo realizado sem partida e chegada previstas, o que impede o cálculo do atraso
- Pontualidade (%) = Pontual ÷ (Pontual + Atrasado)
- Taxa de cancelamento (%) = Cancelados ÷ Total de voos

## Resultados preliminares (Power Query)
| Categoria | Voos |
|---|---|
| Pontual | 66.272 |
| Atrasado | 15.715 |
| Sem horário previsto | 2.478 |
| Cancelado | 2.665 |
| Total | 87.130 |

- Pontualidade: 80,8% (66.272 de 81.987 voos com horário previsto)
- Taxa de cancelamento: 3,06%

## Tratamento dos dados
1. Importação do CSV (separador ponto e vírgula) no Power Query
2. Remoção das linhas iniciais e promoção do cabeçalho
3. Conversão de tipos (texto para códigos, data e hora para horários)
4. Remoção de colunas sem informação (justificativa com valor único N/A)
5. Cálculo do atraso de partida e de chegada em minutos
6. Classificação de pontualidade em colunas condicionais

## Limites da análise
- Apenas um mês de dados (outubro de 2026)
- A coluna de justificativa vem sem informação (N/A), então não analiso as causas dos atrasos
- A pontualidade considera apenas voos com horário previsto (81.987 voos)
- Os 2.478 voos sem horário previsto parecem ser voos fora da programação, mas isso ainda precisa ser confirmado
- Resultados ainda não validados por um segundo caminho (SQL)

## Próximos passos
- Validar os resultados em SQL (SQLite) com CTE
- Criar o modelo em estrela (fato de voos e dimensões de calendário, aeroporto e companhia)
- Construir o dashboard no Power BI e documentar as medidas em DAX
- Registrar insights com apoio de IA, conferidos manualmente

## Status
Em andamento.
