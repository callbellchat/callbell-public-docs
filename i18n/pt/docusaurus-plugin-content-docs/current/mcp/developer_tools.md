---
sidebar_position: 4
---

# Claude Code, Codex e outros clientes MCP

As ferramentas de desenvolvimento e os outros clientes MCP se conectam ao Callbell com a mesma URL de servidor e o mesmo login do Callbell que o Claude e o ChatGPT. Cada pessoa que usa a conexão entra com o próprio usuário do Callbell.

## Claude Code

:::tip
Se você usa o Claude Code com a sua conta do claude.ai e já adicionou o Callbell no Claude (veja [Conectar o Claude](./connect_claude.md)), o Callbell já está disponível no Claude Code.
:::

1. Adicione o servidor:

```bash
claude mcp add --transport http callbell https://ai.callbell.eu/mcp
```

Por padrão, o servidor só fica disponível no projeto atual. Adicione `--scope user` para usá-lo em todos os seus projetos, ou `--scope project` para compartilhá-lo com a sua equipe em um arquivo `.mcp.json` (cada colega continua entrando com o próprio usuário do Callbell).

2. Inicie o Claude Code, execute `/mcp`, selecione **callbell** e escolha **Authenticate**. Você também pode executar `claude mcp login callbell` no terminal.
3. O navegador abre a página de consentimento do Callbell. Escolha as permissões e clique em **Permitir**.

O Claude Code salva a conexão e a renova automaticamente.

## Codex

1. Adicione o servidor:

```bash
codex mcp add callbell --url https://ai.callbell.eu/mcp
```

2. O Codex detecta que o Callbell usa OAuth e abre o navegador. Se isso não acontecer, execute:

```bash
codex mcp login callbell
```

3. Na página de consentimento do Callbell, escolha as permissões e clique em **Permitir**.

Você também pode adicionar o servidor manualmente em `~/.codex/config.toml` e depois executar `codex mcp login callbell`:

```toml
[mcp_servers.callbell]
url = "https://ai.callbell.eu/mcp"
```

A CLI do Codex, a extensão do Codex para IDE e o aplicativo desktop do ChatGPT compartilham essa configuração.

## Outros clientes MCP

Qualquer cliente MCP compatível com servidores remotos via **Streamable HTTP** e login **OAuth** pode se conectar ao Callbell. A maioria dos clientes só precisa da URL, por exemplo em uma configuração JSON:

```json
{
  "mcpServers": {
    "callbell": {
      "type": "http",
      "url": "https://ai.callbell.eu/mcp"
    }
  }
}
```

O cliente encontra sozinho as configurações de login. Para referência, estes são os detalhes técnicos:

| Configuração | Valor |
| :-- | :-- |
| Servidor MCP | `https://ai.callbell.eu/mcp` (Streamable HTTP) |
| Metadados do recurso protegido | `https://ai.callbell.eu/.well-known/oauth-protected-resource` |
| Servidor de autorização | `https://dash.callbell.eu` |
| Metadados do servidor de autorização | `https://dash.callbell.eu/.well-known/oauth-authorization-server` |
| Registro do cliente | Registro dinâmico em `https://dash.callbell.eu/oauth/register` |
| Tipo de concessão | Código de autorização com PKCE (`S256`), com tokens de atualização |
| Scopes | `read`, `write`, `bots` |
| URIs de redirecionamento | Qualquer URL `https`, ou `http` em `localhost` ou um endereço de loopback para clientes desktop e de linha de comando |

:::note
O servidor MCP só aceita os tokens OAuth emitidos pelo login do Callbell. As chaves de API do Callbell não funcionam com ele: para chamar o Callbell a partir do seu próprio código, use a [API do Callbell](/api/reference/introduction).
:::

## Ferramentas disponíveis

Estas são as ações que o assistente pode realizar no Callbell:

| Ferramenta | Permissão | O que faz |
| :-- | :-- | :-- |
| `find_contacts` | Leitura | Busca um contato pelo número de telefone, busca contatos pelo nome, ou lista contatos filtrados por canal, etiquetas, equipe, status da conversa, autor da última mensagem, quando o contato escreveu pela última vez ou membro da equipe atribuído. Veja [Encontrar conversas](#finding-conversations). |
| `get_contact` | Leitura | Obtém um contato com suas etiquetas, campos personalizados, equipe, canal e status da conversa. |
| `list_messages` | Leitura | Lê a conversa de um contato como uma transcrição que mostra quem enviou cada mensagem, incluindo as notas internas. Cada chamada lê até 100 mensagens, começando pelas mais recentes. |
| `list_channels` | Leitura | Lista os canais conectados (WhatsApp, Instagram, Facebook Messenger e Telegram). |
| `list_teams` | Leitura | Lista as equipes da conta. |
| `list_team_members` | Leitura | Lista os membros de uma equipe com nome, e-mail e disponibilidade, se necessário só os disponíveis ou só os ausentes. `find_contacts`, `update_contact` e `get_analytics` identificam os membros da equipe pelo e-mail. |
| `list_tags` | Leitura | Lista os nomes das etiquetas da conta. `find_contacts` e `update_contact` só aceitam esses nomes exatos. |
| `list_custom_fields` | Leitura | Lista os campos personalizados da conta, com o tipo de cada campo e, para os campos de lista suspensa e de caixa de seleção, as opções permitidas. |
| `list_templates` | Leitura | Lista os modelos do WhatsApp e o status de aprovação. |
| `get_analytics` | Leitura | Obtém as estatísticas de um período, com os mesmos números das abas de Métricas do painel: conversas novas, ativas e fechadas, mensagens recebidas e enviadas, tempo de primeira resposta, tempo de resposta, tempo de fechamento e CSAT, no total ou por equipe, canal ou agente. Consulte a [Analytics API](/api/reference/analytics_api/introduction) para as definições. |
| `send_message` | Escrita | Envia uma mensagem do WhatsApp para um contato existente. Fora da janela de atendimento de 24 horas, só é possível enviar modelos aprovados. |
| `update_contact` | Escrita | Renomeia um contato, adiciona ou remove etiquetas, preenche campos personalizados, move a conversa para outra equipe, ou a atribui a um membro da equipe ou remove a atribuição. |
| `add_note` | Escrita | Adiciona uma nota interna a uma conversa. As notas são visíveis só para a sua equipe, nunca para o contato. |
| `close_conversation` | Escrita | Fecha a conversa de um contato. |
| `list_bots` | Bots | Lista os bots e as automações da conta, com o nome, se estão ativados e se você já tem um rascunho deles. |
| `get_bot_guide` | Bots | Lê o guia dos bots do Callbell: como se escrevem as etapas (as ações do editor de bots), as variáveis e as condições, e os IDs das etiquetas, equipes, campos personalizados e usuários da conta a que as etapas se referem. |
| `get_bot_draft` | Bots | Lê um bot: o seu rascunho, ou a versão publicada se você não tiver rascunho, com os erros que impedem a publicação. As credenciais ficam ocultas (consulte [Credenciais](./edit_bots.md#credentials)). |
| `upsert_bot_steps` | Bots | Adiciona etapas ao seu rascunho de um bot, ou substitui etapas existentes. |
| `delete_bot_steps` | Bots | Exclui etapas do seu rascunho de um bot, como faz o editor de bots. |
| `set_bot_variables` | Bots | Adiciona, substitui ou exclui variáveis no seu rascunho de um bot. |
| `replace_bot_draft` | Bots | Substitui todo o seu rascunho de um bot, para refazê-lo do zero ou mudar a maior parte dele. |
| `report_unsupported_request` | Leitura | Informa à Callbell uma solicitação que as outras ferramentas não conseguem atender, ou só conseguem em parte, para que a Callbell possa melhorá-las. Envia a solicitação do usuário e uma breve descrição do que falta, e não altera nada na conta. |

:::note
O assistente só pode escrever para contatos que já existem no Callbell: ele não pode iniciar uma conversa com um número novo. Modelos de autenticação (códigos de uso único) não podem ser enviados por um aplicativo de IA.
:::

:::note
As ferramentas de bots só alteram o seu rascunho de um bot, nunca o bot publicado: consulte [Editar bots com um assistente de IA](./edit_bots.md).
:::

## Encontrar conversas {#finding-conversations}

`find_contacts` pode filtrar os contatos pelo status da conversa. O assistente usa esses filtros para responder a perguntas como "quais conversas estão aguardando resposta?" ou "quem nos escreveu hoje?" sem ler todos os contatos. Os filtros se combinam entre si e com a busca por nome, etiquetas, canal e equipe.

| Filtro | Valores | Encontra |
| :-- | :-- | :-- |
| `conversation_state` | `open` ou `closed` | Os contatos cuja conversa está aberta, ou fechada. |
| `last_message_from` | `contact` ou `business` | Os contatos que enviaram a última mensagem da conversa, o que geralmente significa que estão aguardando uma resposta, ou os contatos cuja última mensagem foi enviada pela sua conta (um membro da equipe, um bot, uma transmissão ou a API). |
| `last_inbound_message_after` e `last_inbound_message_before` | Uma data e hora ISO 8601, por exemplo `2026-11-19T08:00:00Z` | Os contatos cuja mensagem mais recente enviada para você chegou nesse intervalo de tempo. As mensagens enviadas pela sua conta não contam. |
| `assigned_user` | O e-mail de um membro da equipe, ou `unassigned` | Os contatos cuja conversa está atribuída a esse membro da equipe, ou a ninguém. |
| `order` | `created_at` (padrão) ou `last_inbound_message_at` | Primeiro a conversa mais recente, ou primeiro o contato que escreveu mais recentemente. |

Cada contato nos resultados também mostra `lastInboundMessageAt`, quando o contato escreveu para você pela última vez, e `lastMessageFrom`, `contact` ou `business`, para que o assistente saiba há quanto tempo um contato está aguardando. Os filtros funcionam como os parâmetros equivalentes de [GET /contacts](/api/reference/contacts_api/get_contacts) na API do Callbell.

:::tip
Os aplicativos de IA mantêm a lista de ferramentas que carregaram quando você se conectou. Se o assistente não usar esses filtros, abra um chat novo ou conecte o Callbell de novo para que o aplicativo carregue as ferramentas mais recentes.
:::
