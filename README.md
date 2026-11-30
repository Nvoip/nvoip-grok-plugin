# Nvoip para Grok

Este plugin conecta o Grok Bot e o Grok Build ao MCP Server oficial da Nvoip e acrescenta skills para orientar jornadas comuns de telefonia e atendimento: diagnosticar falhas em ligações, preparar o relatório mensal, instalar o widget do site e dar os primeiros passos na plataforma.

O acesso usa OAuth (Authorization Code com PKCE) e respeita a conta, o plano, o perfil e as permissões configuradas no Painel Nvoip. O plugin não traz chave, token nem senha, e as skills não ampliam as permissões do usuário. Toda alteração na conta mostra uma prévia e só acontece depois da confirmação. Compras, renovações e cobranças não são executadas pelo plugin; quando for o caso, o assistente orienta ou abre um link para conferência no Painel.

## Componentes

- Servidor MCP remoto: `https://mcp.nvoip.com.br/mcp` (HTTP, OAuth no primeiro uso)
- Skill de diagnóstico de falhas em ligações
- Skill de relatório mensal de atendimento
- Skill de instalação do widget Nvoip
- Skill de primeiros passos na Nvoip

O plugin não executa código local, não tem hooks e não lê arquivos da máquina.

## Endereços e credenciais

| Endereço | Uso |
|---|---|
| `https://mcp.nvoip.com.br/mcp` | Servidor MCP |
| `https://api.nvoip.com.br/auth` | Login e consentimento OAuth da conta Nvoip |
| `https://api.nvoip.com.br/v2/mcp/oauth/register` | Registro dinâmico do cliente OAuth |

A única credencial é o token OAuth emitido depois do login do próprio usuário, guardado pelo Grok.

## Quem pode usar

Qualquer cliente Nvoip com a permissão MCP ligada no Painel, sempre na própria conta. No plano Free, só consultas e a visão simplificada da própria conta, com cota de 100 chamadas por mês. O Plano PRO (ou o Tier IV, para revendas) libera relatórios, ligações, gravações, conversas, chamados, fluxos e automações. Clientes de revenda seguem o Tier do revendedor.

## Uso manual no Grok Build

```bash
grok mcp add --transport http nvoip https://mcp.nvoip.com.br/mcp
```

## Suporte e privacidade

- [Central de Ajuda](https://suporte.nvoip.com.br/portal/pt/kb/articles/como-configurar-o-mcp-server-da-nvoip)
- [Política de Privacidade](https://www.nvoip.com.br/politica-de-privacidade/)
- [Termos de Uso](https://www.nvoip.com.br/documentos/termo-de-uso.pdf)
