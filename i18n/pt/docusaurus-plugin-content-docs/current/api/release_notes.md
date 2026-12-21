---
sidebar_position: 4
---

# Notas de lançamento

Uma lista de todas as alterações e melhorias que foram introduzidas em nossa API. Use para verificar sempre que novos endpoints forem adicionados ou alterações forem feitas.

## 21 de dezembro de 2026

### ✨ Novidades

- Adicionada a [Analytics API](/api/reference/analytics_api/introduction), com os mesmos números das abas de Métricas do painel. [GET /analytics/conversations](/api/reference/analytics_api/get_analytics_conversations) retorna as conversas novas, ativas e fechadas e as mensagens recebidas e enviadas. [GET /analytics/performance](/api/reference/analytics_api/get_analytics_performance) retorna o tempo de primeira resposta, o tempo de resposta, o tempo de fechamento e o CSAT. Os dois endpoints retornam os totais de um período, uma série temporal opcional por dia, semana ou mês, e totais opcionais por equipe ou agente, ou por canal no caso das conversas. A Analytics API está disponível no plano Business Plus e durante o período de teste.

## 18 de dezembro de 2026

### ✨ Novidades

- [POST /messages/send](/api/reference/messages_api/post_send_messages) agora pode enviar [mensagens interativas](/api/reference/messages_api/post_send_messages#send-interactive-messages) nos canais do WhatsApp Cloud API: botões de resposta rápida com `type` `buttons`, um botão de URL com `type` `cta_url` e um carrossel de mídia com `type` `carousel`.
- Quando um contato toca em um botão de resposta rápida, o webhook [message_created](/api/reference/webhooks/message_events/message_created#button-replies) e o objeto [Message](/api/reference/object_types/message) incluem `buttonReply.id`, o `id` que você definiu no botão tocado. As respostas aos botões de resposta rápida dos modelos do WhatsApp também retornam `buttonReply.id`, com o payload configurado no botão do modelo.

## 18 de novembro de 2026

### ✨ Novidades

- Adicionados os campos `lastInboundMessageAt` e `lastMessageFrom` ao tipo de objeto [Contact](/api/reference/object_types/contact). `lastInboundMessageAt` é o horário da mensagem mais recente recebida do contato, e `lastMessageFrom` indica quem enviou a última mensagem da conversa: `contact` ou `business`. Eles correspondem aos parâmetros `last_inbound_message_after`, `last_inbound_message_before`, `last_message_from` e `order=last_inbound_message_at` de [GET /contacts](/api/reference/contacts_api/get_contacts), então você pode conferir os resultados filtrados e ver há quanto tempo um contato espera uma resposta. Os outros endpoints e webhooks que incluem um contato também retornam esses campos.

## 17 de novembro de 2026

### ✨ Novidades

- [GET /contacts](/api/reference/contacts_api/get_contacts) agora pode buscar contatos pelo nome com o novo parâmetro `query`. A busca ignora maiúsculas, minúsculas e acentos e aceita parte de uma palavra, e todas as palavras da busca precisam aparecer no nome. A busca também encontra o início de um nome de usuário do WhatsApp ou de um número de telefone. Ela se combina com os outros filtros e funciona com a paginação por páginas e por cursor.

## 16 de novembro de 2026

### 🛠️ Alterações

- [GET /tags](/api/reference/tags_api/get_tags) e [GET /custom_fields](/api/reference/custom_fields_api/get_custom_fields) agora retornam `meta.total`, o número total de registros. Em [GET /tags](/api/reference/tags_api/get_tags) com `search`, conta apenas as etiquetas correspondentes. Os campos existentes `meta.page` e `meta.pages` não mudam.

## 13 de novembro de 2026

### ✨ Novidades

- Adicionado [GET /tags](/api/reference/tags_api/get_tags) para listar as etiquetas da sua conta, com um parâmetro opcional `search` que busca parte da etiqueta sem diferenciar maiúsculas de minúsculas.
- Adicionado [GET /custom_fields](/api/reference/custom_fields_api/get_custom_fields) para listar os campos personalizados da sua conta, com o tipo e, para os campos de lista suspensa e caixa de seleção, as opções permitidas.
- Adicionados os tipos de objeto [Tag](/api/reference/object_types/tag) e [Custom Field](/api/reference/object_types/custom_field).

### 🛠️ Alterações

- Ao [criar](/api/reference/contacts_api/post_contacts) ou [atualizar](/api/reference/contacts_api/patch_contacts) um contato com etiquetas ou campos personalizados que não existem, o erro `400 Bad Request` agora também lista até 10 etiquetas válidas da sua conta em `valid_tags` ou `valid_custom_fields`, começando pelas mais parecidas. As mensagens de erro existentes não mudam.

## 12 de novembro de 2026

### ✨ Novidades

- [GET /contacts](/api/reference/contacts_api/get_contacts) agora pode filtrar e ordenar os contatos pela atividade da conversa. Os novos parâmetros `conversation_state`, `last_message_from`, `last_inbound_message_after`, `last_inbound_message_before` e `assigned_user` filtram por estado aberto ou fechado, por quem enviou a última mensagem, por quando o contato escreveu pela última vez e por membro da equipe atribuído (ou `unassigned`). O novo parâmetro `order` ordena pela mensagem mais recente recebida do contato (`last_inbound_message_at`) em vez da data de criação da conversa. Todos funcionam com a paginação por páginas e com a paginação por cursor. Requisições sem os novos parâmetros se comportam como antes.

### 🛠️ Alterações

- A página de [GET /contacts](/api/reference/contacts_api/get_contacts) agora informa com precisão a ordem padrão: os contatos são ordenados pela data de criação da conversa, do mais recente para o mais antigo.

## 6 de novembro de 2026

### 🛠️ Alterações

- O campo `recordingStatus` do tipo de objeto [Call](/api/reference/object_types/call) tem um novo valor, `deleted`. Agora um membro da equipe pode excluir a gravação de uma chamada pelo chat. Para uma chamada excluída, `recordingUrl`, `transcriptUrl`, `urlExpiresAt` e `mediaExpiresAt` são `null`.

## 30 de outubro de 2026

### ✨ Novidades

- Adicionado o campo `sender` ao tipo de objeto [Message](/api/reference/object_types/message#sender-object), retornado por [GET /contacts/:uuid/messages](/api/reference/contacts_api/get_contact_messages) e pelo webhook [message_created](/api/reference/webhooks/message_events/message_created). Ele indica quem enviou cada mensagem: o contato, um membro da equipe (`agent`), a API, um bot, uma automação, uma transmissão, o agente de IA para empresas da Meta ou o próprio Callbell. Para mensagens escritas por um membro da equipe, e para mensagens da API enviadas com `assigned_user`, `sender.user` contém o `uuid`, o `name` e o `email` desse membro da equipe.
- Adicionada a [Calls API](/api/reference/calls_api/introduction) para obter as chamadas de WhatsApp da sua conta, com links temporários para baixar as gravações e as transcrições: [GET /calls](/api/reference/calls_api/get_calls) lista as chamadas criadas em um intervalo de datas, e [GET /calls/:uuid](/api/reference/calls_api/get_call) retorna uma única chamada.
- Adicionado o endpoint [GET /contacts/:uuid/calls](/api/reference/contacts_api/get_contact_calls) para listar as chamadas com um contato.
- Adicionado o tipo de objeto [Call](/api/reference/object_types/call).
- Adicionados os eventos de webhook [`call_recording_created`](/api/reference/webhooks/call_events/call_recording_created) e [`call_transcript_created`](/api/reference/webhooks/call_events/call_transcript_created), enviados quando a gravação ou a transcrição de uma chamada está pronta para download.

### 🛠️ Alterações

- Para mensagens enviadas com [POST /messages/send](/api/reference/messages_api/post_send_messages), `sender.user` agora indica o proprietário da conta quando ele é passado explicitamente como `assigned_user`. Continua `null` quando nenhum `assigned_user` é passado. As mensagens enviadas antes desta alteração mantêm `null` para o proprietário da conta.

## 10 de setembro de 2026

### 🛠️ Alterações

- [POST /messages/send](/api/reference/messages_api/post_send_messages) agora retorna `402 Payment Required` com o [código de erro](/api/reference/errors#error-codes) `whatsapp_wallet_depleted_credit` quando uma mensagem de template é enviada por uma conta cujo saldo de crédito do WhatsApp está esgotado. Mensagens normais não são afetadas, e os envios de template voltam a funcionar assim que o crédito for adicionado.

## 28 de setembro de 2026

### ✨ Novidades

- As solicitações de webhook agora podem ser assinadas com um segredo que pertence ao seu webhook, enviado no novo cabeçalho `X-Callbell-Signature`. Verificar a assinatura permite que o seu endpoint confirme que uma solicitação vem da Callbell sem precisar liberar endereços IP. A assinatura é opcional: gere um segredo na aba Webhooks das configurações da API para ativá-la. Consulte [Verificar assinaturas](/api/reference/webhooks/signatures) para exemplos de código em Ruby, Node e Python.

## 7 de agosto de 2026

### ✨ Novidades

- [GET /contacts](/api/reference/contacts_api/get_contacts) agora suporta paginação por cursor: cada resposta inclui um token `meta.next` que pode ser enviado de volta pelo novo parâmetro `after` para obter o próximo lote de contatos. Isso permite recuperar a lista completa de contatos, além do limite de 10.000 contatos da paginação por páginas.

## 10 de fevereiro de 2026

### ✨ Novidades

- Adicionado o endpoint [GET /plan](/api/reference/plan_api/get_plan) para obter os detalhes do plano da conta atual, incluindo os usuários ativos e a divisão de equipes.

## 6 de fevereiro de 2026

### 🛠️ Alterações

- O endpoint [GET /channels](/api/reference/channels_api/get_channels) agora oferece suporte ao parâmetro `active` para filtrar canais pelo seu status ativo.

## 20 de maio de 2025

### ✨ Novidades

- Adicionado o endpoint [DELETE /messages/:uuid](/api/reference/messages_api/delete_message) para eliminar um mensagem por UUID ou ID externo.

## 17 de fevereiro de 2025

### ✨ Novidades

- Adicionado o endpoint [DELETE /users/:uuid/status](/api/reference/users_api/delete_user_status) para cancelar a atribuição de um status personalizado de um usuário.

### 🛠️ Alterações

- Adicionada a possibilidade de cancelar a atribuição de um status personalizado de um usuário passando `null` como o parâmetro `custom_status_uuid` no [Users API] (/api/reference/users_api/put_user_status).

## 5 de fevereiro de 2025

### ✨ Novidades

- Adicionado novo campo `emoji` no tipo de objeto [CustomStatus](/api/reference/object_types/custom_status).
- Adicionadas informações de [UserCustomStatus](/api/reference/object_types/user_custom_status) no tipo de objeto [TeamMember](/api/reference/object_types/team_member).

## 6 de janeiro de 2025

### ✨ Novidades

- Adicionado novo campo `blocked_at` no tipo de objeto [Contact](/api/reference/object_types/contact).
- Adicionados novos campos `status`, `category` no tipo de objeto [Template Messages](/api/reference/template_messages_api/get_templates#example-response).

## 5 de dezembro de 2024

### ✨ Novidades

- API de status personalizado](/api/reference/custom_status_api/introduction)
- Adicionado novo ponto de extremidade para [atualizar o status de um usuário](/docs/api/reference/users_api/put_user_status.md), o que significa sua disponibilidade e/ou seu status personalizado.

## 26 de novembro de 2024

### ✨ Novidades

- Adicionado um novo ponto de extremidade para [criar notas](/docs/api/reference/contacts_api/post_contact_conversation_create_note.md) na conversa associada aos contatos.
- Evento de webhook [Agent Session Updated](/api/reference/webhooks/agent_events/agent_session_updated.md) para notificar quando um agente faz login ou logout.

## 21 de novembro de 2024

### ✨ Novidades

- [MessageContext](/api/reference/object_types/message_context) e [MessageForward](/api/reference/object_types/message_forward) adicionados como tipos de objeto.
- O evento [Message Created Webhook](/api/reference/webhooks/message_events/message_created) agora inclui as referências `messageContext` e `messageForward`. Isso é útil para obter informações sobre mensagens de localização e cartões de contato.

## 19 de novembro de 2024

### ✨ Novidades

- [MessageReplyButton](/api/reference/object_types/message_reply_button) e [MessageInteractiveList](/api/reference/object_types/message_interactive_list) adicionados como tipos de objeto.
- O evento [Message Created Webhook](/api/reference/webhooks/message_events/message_created) agora inclui as referências `messageReplyButton` e `messageInteractiveList`. Isso é útil para ter informações sobre mensagens de localização e cartões de contato.

## November 18, 2024

### ✨ Novidades

- [MessageContactCard](/api/reference/object_types/message_contact_card) e [MessageLocation](/api/reference/object_types/message_location) foram adicionados como tipos de objeto.
- O evento [Message Created Webhook] (/api/reference/webhooks/message_events/message_created) agora inclui as referências `messageContactCard` e `MessageLocation`. Isso é útil para ter informações sobre mensagens de localização e cartões de contato.

## 24 de setembro de 2024

### ✨ Novidades

- Adicionado `conversationHref` a todos os endpoints que retornam um objeto [Contact](/api/reference/object_types/contact); esse campo é vinculado à conversa associada ao contato no painel da Callbell.
- O campo também está presente em todos os webhooks relacionados a contatos, mensagens e conversas.
- Foi adicionado um novo campo `conversation` ao corpo da solicitação do ponto final [Send Message] (/api/reference/messages_api/post_send_messages). Esse campo permite retornar a conversa na resposta.

## 30 de julho de 2024

### ✨ Novidades 

- O [POST Send Messages agora oferece suporte ao campo de metadados](/api/reference/messages_api/post_send_messages#send-message-with-metadata) para enviar mensagens com pares de valores-chave personalizados.

## 25 de julho de 2024

### ✨ Novidades

- Adicionados trechos de código para **C#**, **Java** e **Rust**

## 15 de maio de 2024

### ✨ Novidades

- Os pontos de extremidade [Create Contact](/api/reference/contacts_api/post_contacts), [Edit Contact](/api/reference/contacts_api/post_contacts) e [Send Message](/api/reference/messages_api/post_send_messages) agora suportam o parâmetro `bot_status` para definir o status do bot associado a um contato específico.

## 11 de março de 2024

### ✨ Novidades

- O endpoint [GET Contact Bot](/api/reference/contacts_api/get_contact_bot) para obter o bot associado a um contato específico.
- O endpoint [POST Contact Bot](/api/reference/contacts_api/post_contact_bot) para alterar o status do bot associado a um contato específico.

## 5 de março de 2024

### 🛠️ Alterações

- O endpoint [Get Contact By Phone] (/api/reference/contacts_api/get_contact_by_phone) agora suporta o parâmetro `channel_uuid` para pesquisar o contato por número de telefone e canal

## 22 de fevereiro de 2024

### ✨ Novidades

- Evento de webhook [Atualização de Membresia da Equipe](/api/reference/webhooks/team_events/team_membership_updated) para notificar quando um membro da equipe é adicionado ou removido de uma equipe.
- Evento de webhook [Atualização de Status do Agente](/api/reference/webhooks/agent_events/agent_status_updated) para notificar quando um agente altera seu status.

## 20 de fevereiro de 2024

### ✨ Novidades

- Adicionado um novo endpoint para listar todos os [membros da equipe](/api/reference/teams_api/get_team_members) pertencentes a uma equipe.

### 🛠️ Alterações

- O endpoint [Enviar Mensagem](/api/reference/messages_api/post_send_messages) agora suporta um parâmetro opcional `fields` para especificar quais campos incluir na resposta. Isso é útil para reduzir o tamanho da resposta e acelerar as chamadas à API. Atualmente, apenas `contact` é suportado.
 
## 14 de fevereiro de 2024

### ✨ Novidades

- O endpoint [Criar contato](/api/reference/contacts_api/post_contacts) agora suporta o parâmetro `channel_uuid` para criar um contato associado a um canal específico.

## 9 de fevereiro de 2024

### ✨ Novidades

- [API de Canais](/api/reference/channels_api/introduction) para gerenciar seus canais do Callbell de forma programática. Use este endpoint para listar, mostrar e atualizar seus canais.

### 🛠️ Alterações

- O endpoint [Enviar Mensagens](/api/reference/messages_api/post_send_messages) agora suporta o parâmetro `channel_uuid` para enviar uma mensagem para um canal específico.

## 11 de janeiro de 2024

### ✨ Novidades

- Endpoints [Abrir Conversa de Contato](/api/reference/contacts_api/post_contact_conversation_open) e [Fechar Conversa de Contato](/api/reference/contacts_api/post_contact_conversation_close) para abrir e fechar uma conversa associada a um contato.

## 8 de janeiro de 2024

### ✨ Novidades

Adicionadas informações e exemplos sobre como usar o Callbell com o Zapier.

## 4 de janeiro de 2024

### ✨ Novidades

- [API de Mensagens de Contato](/api/reference/contacts_api/get_contact_messages) para buscar todas as mensagens de um contato. Este endpoint é útil para buscar todas as mensagens de um contato, o resultado é paginado e ordenado por data.

## 19 de dezembro de 2023

### ✨ Novidades

- Adicionado `team_uuid` às solicitações de [envio de mensagem](/api/reference/messages_api/post_send_messages) e solicitações de [criação](/api/reference/contacts_api/post_contacts) e [atualização](/api/reference/contacts_api/patch_contacts) de contato. Isso permite atribuir um contato a uma equipe via API.

## 14 de dezembro de 2023

### 🛠️ Alterações

- O evento de webhook [Mensagem Criada](/api/reference/webhooks/message_events/message_created) agora inclui a referência completa do `contact`. Isso é útil para ter informações adicionais sobre o contato sem precisar fazer uma chamada extra à API.

## 30 de novembro de 2023

### ✨ Novidades

- Evento de webhook [Conversa Aberta](/api/reference/webhooks/conversation_events/conversation_opened)
- Evento de webhook [Conversa Fechada](/api/reference/webhooks/conversation_events/conversation_closed)

## 7 de novembro de 2023

### ✨ Novidades

- [Endpoint de Equipes da API](/api/reference/teams_api/introduction)

## 29 de junho de 2023

### 🛠️ Alterações

- Permitir enviar [Mensagens de Modelos Multi-Variáveis](/api/reference/messages_api/post_send_messages#send-multi-variables-template-messages)

## 15 de junho de 2023

### ✨ Novidades

- O objeto [`MessageSendRequest`](/api/reference/object_types/message_send_request) agora inclui um novo atributo: `messageStatusPayload`. Este atributo fornece o payload de status para a mensagem correspondente, obtido diretamente da integração.
- Este atributo é útil ao [buscar atualizações de status para uma mensagem](/api/reference/messages_api/get_message_status).
- Para fins de solução de problemas, é possível acessar `messageStatusPayload` também via Evento de webhook [Atualização de Status da Mensagem](/api/reference/webhooks/message_events/message_status_updated).

## 5 de abril de 2023

### ✨ Novidades

- O atributo `assignedUser` foi adicionado ao objeto [Contact](/api/reference/object_types/contact).
- Agora é possível atribuir usuários a um contato durante a criação ou atualização, fornecendo o parâmetro `assigned_user` com o email de um usuário (por exemplo, `joao.silva@email.com`). Certifique-se de que o email fornecido corresponda a um usuário confirmado em sua conta.
- Para desatribuir um usuário de um contato durante uma atualização, inclua o parâmetro `unassign_user` no corpo da solicitação e defina seu valor como true. Essa ação removerá o usuário atribuído do contato.

## 3 de março de 2023

### ✨ Novidades

- Snippets de código multi-idioma (`curl`, `node`, `go`, `ruby`, `php`, `python`) para todas as solicitações
- Seção de Notas de Lançamento

### 🛠️ Alterações

- [Contato](/api/reference/object_types/contact) agora inclui `custom_fields`
- `custom_fields`, `tags` podem ser passados no corpo ao [criar](/api/reference/contacts_api/post_contacts) ou [atualizar](/api/reference/contacts_api/post_contacts) um contato
- `phone_number` de [Contato](/api/reference/object_types/contact) não pode ser atualizado mais

## 17 de janeiro de 2023

### ✨ Novidades

- [API de Modelos](/api/reference/template_messages_api/introduction)

### 🛠️ Alterações

- Permitir enviar [Mensagens de Modelo](/api/reference/messages_api/post_send_messages#send-template-messages)

## 11 de novembro de 2022

### ✨ Novidades

- [API de Autenticação](/api/reference/auth_api/introduction)

## 18 de outubro de 2022

### ✨ Novidades

- [API de Webhooks](/api/reference/webhooks_api/introduction)