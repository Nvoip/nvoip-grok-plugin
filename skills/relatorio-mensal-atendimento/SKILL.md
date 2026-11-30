---
name: relatorio-mensal-atendimento
description: Monta um relatório mensal de ligações e atendimentos da própria conta Nvoip com métricas e ressalvas verificáveis.
---

# Relatório mensal de atendimento

1. Determine o mês e use datas completas no fuso de Brasília.
2. Consulte `get_attendance_summary`, `get_attendance_by_day`, `get_top_attendants` e `get_call_status_report`.
3. Use `get_satisfaction_report` e `analyze_chat_quality` apenas quando a conta tiver dados e permissão.
4. Destaque volume, tendência, SLA, qualidade, limitações da amostra e três próximos passos concretos.
5. Não some métricas incompatíveis nem trate dados parciais como mês completo.

O relatório é somente leitura e deve preservar o escopo do usuário autenticado.
