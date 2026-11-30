---
name: diagnosticar-falhas-ligacoes
description: Diagnostica por que ligações da própria conta Nvoip falharam e orienta a correção sem fazer chamadas.
---

# Diagnosticar falhas de ligações

1. Confirme o período e, se houver, o ramal ou destino informado pelo usuário.
2. Consulte `get_support_call_failures`; complemente com `get_call_status_report` e `list_call_records` somente quando necessário.
3. Separe causa observada, hipótese e próximo teste. Não afirme falha de operadora sem evidência.
4. Para registro SIP ou áudio, use `list_support_extensions` e a Central de Ajuda. Não altere rede, firewall, SG, permissões nem credenciais.
5. Nunca faça uma ligação como parte do diagnóstico sem um pedido explícito e uma confirmação separada.

Proteja a conta: não use identificadores de outra conta e não exponha dados de perfis 11/12.
