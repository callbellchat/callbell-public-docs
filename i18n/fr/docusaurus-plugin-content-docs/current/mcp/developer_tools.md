---
sidebar_position: 4
---

# Claude Code, Codex et autres clients MCP

Les outils de développement et les autres clients MCP se connectent à Callbell avec la même URL de serveur et la même connexion Callbell que Claude et ChatGPT. Chaque personne qui utilise la connexion se connecte avec son propre utilisateur Callbell.

## Claude Code

:::tip
Si vous utilisez Claude Code avec votre compte claude.ai et avez déjà ajouté Callbell dans Claude (voir [Connecter Claude](./connect_claude.md)), Callbell est déjà disponible dans Claude Code.
:::

1. Ajoutez le serveur :

```bash
claude mcp add --transport http callbell https://ai.callbell.eu/mcp
```

Par défaut, le serveur n'est disponible que dans le projet en cours. Ajoutez `--scope user` pour l'utiliser dans tous vos projets, ou `--scope project` pour le partager avec votre équipe dans un fichier `.mcp.json` (chaque collègue se connecte quand même avec son propre utilisateur Callbell).

2. Lancez Claude Code, exécutez `/mcp`, sélectionnez **callbell** et choisissez **Authenticate**. Vous pouvez aussi exécuter `claude mcp login callbell` depuis votre terminal.
3. Votre navigateur ouvre la page de consentement de Callbell. Choisissez les permissions et cliquez sur **Autoriser**.

Claude Code enregistre la connexion et la renouvelle automatiquement.

## Codex

1. Ajoutez le serveur :

```bash
codex mcp add callbell --url https://ai.callbell.eu/mcp
```

2. Codex détecte que Callbell utilise OAuth et ouvre votre navigateur. Sinon, exécutez :

```bash
codex mcp login callbell
```

3. Sur la page de consentement de Callbell, choisissez les permissions et cliquez sur **Autoriser**.

Vous pouvez aussi ajouter le serveur à la main dans `~/.codex/config.toml`, puis exécuter `codex mcp login callbell` :

```toml
[mcp_servers.callbell]
url = "https://ai.callbell.eu/mcp"
```

La CLI Codex, l'extension Codex pour IDE et l'application ChatGPT pour ordinateur partagent cette configuration.

## Autres clients MCP

Tout client MCP compatible avec les serveurs distants en **Streamable HTTP** et la connexion **OAuth** peut se connecter à Callbell. La plupart des clients n'ont besoin que de l'URL, par exemple dans une configuration JSON :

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

Le client trouve les paramètres de connexion tout seul. Pour référence, voici les détails techniques :

| Paramètre | Valeur |
| :-- | :-- |
| Serveur MCP | `https://ai.callbell.eu/mcp` (Streamable HTTP) |
| Métadonnées de la ressource protégée | `https://ai.callbell.eu/.well-known/oauth-protected-resource` |
| Serveur d'autorisation | `https://dash.callbell.eu` |
| Métadonnées du serveur d'autorisation | `https://dash.callbell.eu/.well-known/oauth-authorization-server` |
| Enregistrement du client | Enregistrement dynamique sur `https://dash.callbell.eu/oauth/register` |
| Type d'autorisation | Code d'autorisation avec PKCE (`S256`), avec jetons de rafraîchissement |
| Scopes | `read`, `write`, `bots` |
| URI de redirection | N'importe quelle URL `https`, ou `http` sur `localhost` ou une adresse de bouclage pour les clients de bureau et en ligne de commande |

:::note
Le serveur MCP n'accepte que les jetons OAuth émis par la connexion Callbell. Les clés API Callbell ne fonctionnent pas avec lui : pour appeler Callbell depuis votre propre code, utilisez l'[API Callbell](/api/reference/introduction).
:::

## Outils disponibles

Voici les actions que l'assistant peut effectuer dans Callbell :

| Outil | Permission | Ce qu'il fait |
| :-- | :-- | :-- |
| `find_contacts` | Lecture | Recherche un contact par numéro de téléphone, recherche des contacts par nom, ou liste les contacts filtrés par canal, étiquettes, équipe, état de la conversation, auteur du dernier message, date du dernier message du contact ou membre de l'équipe assigné. Voir [Trouver des conversations](#finding-conversations). |
| `get_contact` | Lecture | Récupère un contact avec ses étiquettes, ses champs personnalisés, son équipe, son canal et l'état de sa conversation. |
| `list_messages` | Lecture | Lit la conversation d'un contact sous forme de transcription qui indique qui a envoyé chaque message, notes internes comprises. Chaque appel lit jusqu'à 100 messages, en partant des plus récents. |
| `list_channels` | Lecture | Liste les canaux connectés (WhatsApp, Instagram, Facebook Messenger et Telegram). |
| `list_teams` | Lecture | Liste les équipes du compte. |
| `list_team_members` | Lecture | Liste les membres d'une équipe avec leur nom, leur adresse e-mail et leur disponibilité, au besoin uniquement les membres disponibles ou uniquement les membres occupés. `find_contacts`, `update_contact` et `get_analytics` identifient les membres de l'équipe par leur adresse e-mail. |
| `list_tags` | Lecture | Liste les noms des étiquettes du compte. `find_contacts` et `update_contact` n'acceptent que ces noms exacts. |
| `list_custom_fields` | Lecture | Liste les champs personnalisés du compte, avec le type de chaque champ et, pour les champs de liste déroulante et de case à cocher, les options autorisées. |
| `list_templates` | Lecture | Liste les modèles WhatsApp et leur statut d'approbation. |
| `get_analytics` | Lecture | Obtient les statistiques d'une période, avec les mêmes chiffres que les onglets Statistiques du tableau de bord : conversations nouvelles, actives et fermées, messages reçus et envoyés, temps de première réponse, temps de réponse, temps de clôture et CSAT, au total ou par équipe, canal ou agent. Consultez l'[Analytics API](/api/reference/analytics_api/introduction) pour les définitions. |
| `send_message` | Écriture | Envoie un message WhatsApp à un contact existant. En dehors de la fenêtre de service client de 24 heures, seuls les modèles approuvés peuvent être envoyés. |
| `update_contact` | Écriture | Renomme un contact, ajoute ou retire des étiquettes, remplit des champs personnalisés, transfère la conversation à une autre équipe, ou l'attribue à un membre de l'équipe ou annule l'attribution. |
| `add_note` | Écriture | Ajoute une note interne à une conversation. Les notes ne sont visibles que par votre équipe, jamais par le contact. |
| `close_conversation` | Écriture | Ferme la conversation d'un contact. |
| `list_bots` | Bots | Liste les bots et les automatisations du compte, avec leur nom, s'ils sont activés et si vous en avez déjà un brouillon. |
| `get_bot_guide` | Bots | Lit le guide des bots Callbell : comment s'écrivent les étapes (les actions de l'éditeur de bots), les variables et les conditions, et les ID des étiquettes, équipes, champs personnalisés et utilisateurs du compte auxquels les étapes font référence. |
| `get_bot_draft` | Bots | Lit un bot : votre brouillon, ou sa version publiée si vous n'avez pas de brouillon, avec les erreurs qui empêchent de le publier. Les identifiants d'accès sont masqués (voir [Identifiants d'accès](./edit_bots.md#credentials)). |
| `upsert_bot_steps` | Bots | Ajoute des étapes à votre brouillon d'un bot, ou remplace des étapes existantes. |
| `delete_bot_steps` | Bots | Supprime des étapes de votre brouillon d'un bot, comme le fait l'éditeur de bots. |
| `set_bot_variables` | Bots | Ajoute, remplace ou supprime des variables dans votre brouillon d'un bot. |
| `replace_bot_draft` | Bots | Remplace tout votre brouillon d'un bot, pour le refaire de zéro ou en changer la plus grande partie. |
| `report_unsupported_request` | Lecture | Signale à Callbell une demande que les autres outils ne peuvent pas traiter, ou seulement en partie, afin que Callbell puisse les améliorer. Il envoie la demande de l'utilisateur et une courte description de ce qui manque, et ne modifie rien dans le compte. |

:::note
L'assistant ne peut écrire qu'aux contacts qui existent déjà dans Callbell : il ne peut pas démarrer une conversation avec un nouveau numéro. Les modèles d'authentification (codes à usage unique) ne peuvent pas être envoyés depuis une application d'IA.
:::

:::note
Les outils de bots ne modifient que votre brouillon d'un bot, jamais le bot publié : consultez [Modifier des bots avec un assistant d'IA](./edit_bots.md).
:::

## Trouver des conversations {#finding-conversations}

`find_contacts` peut filtrer les contacts selon l'état de leur conversation. L'assistant utilise ces filtres pour répondre à des questions comme « quelles conversations attendent une réponse ? » ou « qui nous a écrit aujourd'hui ? » sans lire tous les contacts. Les filtres se combinent entre eux et avec la recherche par nom, étiquettes, canal et équipe.

| Filtre | Valeurs | Trouve |
| :-- | :-- | :-- |
| `conversation_state` | `open` ou `closed` | Les contacts dont la conversation est ouverte, ou fermée. |
| `last_message_from` | `contact` ou `business` | Les contacts qui ont envoyé le dernier message de leur conversation, ce qui signifie généralement qu'ils attendent une réponse, ou les contacts dont le dernier message a été envoyé depuis votre compte (un membre de l'équipe, un bot, une diffusion ou l'API). |
| `last_inbound_message_after` et `last_inbound_message_before` | Une date et heure ISO 8601, par exemple `2026-11-19T08:00:00Z` | Les contacts dont le message le plus récent qu'ils vous ont envoyé est arrivé dans cet intervalle. Les messages envoyés depuis votre compte ne comptent pas. |
| `assigned_user` | L'adresse e-mail d'un membre de l'équipe, ou `unassigned` | Les contacts dont la conversation est assignée à ce membre de l'équipe, ou à personne. |
| `order` | `created_at` (par défaut) ou `last_inbound_message_at` | La conversation la plus récente d'abord, ou le contact qui a écrit le plus récemment d'abord. |

Chaque contact des résultats indique aussi `lastInboundMessageAt`, la date à laquelle le contact vous a écrit pour la dernière fois, et `lastMessageFrom`, `contact` ou `business`, pour que l'assistant sache depuis combien de temps un contact attend. Les filtres fonctionnent comme les paramètres correspondants de [GET /contacts](/api/reference/contacts_api/get_contacts) dans l'API Callbell.

:::tip
Les applications d'IA gardent la liste d'outils qu'elles ont chargée lors de la connexion. Si l'assistant n'utilise pas ces filtres, ouvrez une nouvelle conversation ou reconnectez Callbell pour que l'application charge les outils les plus récents.
:::
