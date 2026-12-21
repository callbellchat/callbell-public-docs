---
sidebar_position: 4
---

# Notes de version

Une liste de tous les changements et améliorations qui ont été introduits dans notre API. Utilisez-la pour vérifier si de nouveaux points finaux sont ajoutés ou si des modifications sont apportées.

## 21 décembre 2026

### ✨ Nouveautés

- Ajout de l'[Analytics API](/api/reference/analytics_api/introduction), avec les mêmes chiffres que les onglets Statistiques du tableau de bord. [GET /analytics/conversations](/api/reference/analytics_api/get_analytics_conversations) renvoie les conversations nouvelles, actives et fermées et les messages reçus et envoyés. [GET /analytics/performance](/api/reference/analytics_api/get_analytics_performance) renvoie le temps de première réponse, le temps de réponse, le temps de clôture et le CSAT. Les deux endpoints renvoient les totaux d'une période, une série temporelle facultative par jour, semaine ou mois, et des totaux facultatifs par équipe ou par agent, ou par canal pour les conversations. L'Analytics API est disponible avec le plan Business Plus et pendant l'essai.

## 18 décembre 2026

### ✨ Nouveautés

- [POST /messages/send](/api/reference/messages_api/post_send_messages) peut désormais envoyer des [messages interactifs](/api/reference/messages_api/post_send_messages#send-interactive-messages) sur les canaux WhatsApp Cloud API : des boutons de réponse rapide avec `type` `buttons`, un bouton d'URL avec `type` `cta_url` et un carrousel multimédia avec `type` `carousel`.
- Lorsqu'un contact appuie sur un bouton de réponse rapide, le webhook [message_created](/api/reference/webhooks/message_events/message_created#button-replies) et l'objet [Message](/api/reference/object_types/message) incluent `buttonReply.id`, l'`id` que vous avez défini sur le bouton appuyé. Les réponses aux boutons de réponse rapide des modèles WhatsApp renvoient aussi `buttonReply.id`, avec le payload configuré sur le bouton du modèle.

## 18 novembre 2026

### ✨ Nouveautés

- Ajout des champs `lastInboundMessageAt` et `lastMessageFrom` au type d'objet [Contact](/api/reference/object_types/contact). `lastInboundMessageAt` est l'heure du message le plus récent reçu du contact, et `lastMessageFrom` indique qui a envoyé le dernier message de la conversation : `contact` ou `business`. Ils correspondent aux paramètres `last_inbound_message_after`, `last_inbound_message_before`, `last_message_from` et `order=last_inbound_message_at` de [GET /contacts](/api/reference/contacts_api/get_contacts), ce qui permet de vérifier les résultats filtrés et de voir depuis combien de temps un contact attend une réponse. Les autres endpoints et webhooks qui incluent un contact renvoient aussi ces champs.

## 17 novembre 2026

### ✨ Nouveautés

- [GET /contacts](/api/reference/contacts_api/get_contacts) peut désormais rechercher des contacts par nom avec le nouveau paramètre `query`. La correspondance ignore la casse et les accents et accepte une partie de mot, et chaque mot de la recherche doit figurer dans le nom. La recherche correspond aussi au début d'un nom d'utilisateur WhatsApp ou d'un numéro de téléphone. Elle se combine avec les autres filtres et fonctionne avec la pagination par page et par curseur.

## 16 novembre 2026

### 🛠️ Changements

- [GET /tags](/api/reference/tags_api/get_tags) et [GET /custom_fields](/api/reference/custom_fields_api/get_custom_fields) renvoient désormais `meta.total`, le nombre total d'enregistrements. Pour [GET /tags](/api/reference/tags_api/get_tags) avec `search`, il ne compte que les étiquettes correspondantes. Les champs existants `meta.page` et `meta.pages` ne changent pas.

## 13 novembre 2026

### ✨ Nouveautés

- Ajout de [GET /tags](/api/reference/tags_api/get_tags) pour lister les étiquettes de votre compte, avec un paramètre facultatif `search` qui recherche une partie du libellé, sans tenir compte de la casse.
- Ajout de [GET /custom_fields](/api/reference/custom_fields_api/get_custom_fields) pour lister les champs personnalisés de votre compte, avec leur type et, pour les champs de type liste déroulante et case à cocher, leurs options autorisées.
- Ajout des types d'objet [Tag](/api/reference/object_types/tag) et [Custom Field](/api/reference/object_types/custom_field).

### 🛠️ Changements

- Lors de la [création](/api/reference/contacts_api/post_contacts) ou de la [mise à jour](/api/reference/contacts_api/patch_contacts) d'un contact avec des étiquettes ou des champs personnalisés qui n'existent pas, l'erreur `400 Bad Request` liste désormais aussi jusqu'à 10 libellés valides de votre compte dans `valid_tags` ou `valid_custom_fields`, les plus proches en premier. Les messages d'erreur existants ne changent pas.

## 12 novembre 2026

### ✨ Nouveautés

- [GET /contacts](/api/reference/contacts_api/get_contacts) peut désormais filtrer et trier les contacts par activité de conversation. Les nouveaux paramètres `conversation_state`, `last_message_from`, `last_inbound_message_after`, `last_inbound_message_before` et `assigned_user` filtrent par état ouvert ou fermé, par auteur du dernier message, par date du dernier message du contact et par membre de l'équipe assigné (ou `unassigned`). Le nouveau paramètre `order` trie par message le plus récent reçu du contact (`last_inbound_message_at`) au lieu de la date de création de la conversation. Tous fonctionnent avec la pagination par pages et la pagination par curseur. Les requêtes sans les nouveaux paramètres se comportent comme avant.

### 🛠️ Changements

- La page [GET /contacts](/api/reference/contacts_api/get_contacts) indique désormais précisément l'ordre par défaut : les contacts sont triés par date de création de leur conversation, du plus récent au plus ancien.

## 6 novembre 2026

### 🛠️ Changements

- Le champ `recordingStatus` du type d'objet [Call](/api/reference/object_types/call) a une nouvelle valeur, `deleted`. Un membre de l'équipe peut désormais supprimer l'enregistrement d'un appel depuis le chat. Pour un appel supprimé, `recordingUrl`, `transcriptUrl`, `urlExpiresAt` et `mediaExpiresAt` valent `null`.

## 30 octobre 2026

### ✨ Nouveautés

- Ajout du champ `sender` au type d'objet [Message](/api/reference/object_types/message#sender-object), renvoyé par [GET /contacts/:uuid/messages](/api/reference/contacts_api/get_contact_messages) et par le webhook [message_created](/api/reference/webhooks/message_events/message_created). Il indique qui a envoyé chaque message : le contact, un membre de l'équipe (`agent`), l'API, un bot, une automatisation, une diffusion, l'agent IA pour entreprises de Meta ou Callbell lui-même. Pour les messages écrits par un membre de l'équipe, et pour les messages de l'API envoyés avec `assigned_user`, `sender.user` contient le `uuid`, le `name` et l'`email` de ce membre de l'équipe.
- Ajout de la [Calls API](/api/reference/calls_api/introduction) pour récupérer les appels WhatsApp de votre compte, avec des liens temporaires pour télécharger leurs enregistrements et leurs transcriptions : [GET /calls](/api/reference/calls_api/get_calls) liste les appels créés dans une plage de dates, et [GET /calls/:uuid](/api/reference/calls_api/get_call) renvoie un seul appel.
- Ajout de l'endpoint [GET /contacts/:uuid/calls](/api/reference/contacts_api/get_contact_calls) pour lister les appels avec un contact.
- Ajout du type d'objet [Call](/api/reference/object_types/call).
- Ajout des événements webhook [`call_recording_created`](/api/reference/webhooks/call_events/call_recording_created) et [`call_transcript_created`](/api/reference/webhooks/call_events/call_transcript_created), envoyés lorsque l'enregistrement ou la transcription d'un appel est prêt à être téléchargé.

### 🛠️ Changements

- Pour les messages envoyés avec [POST /messages/send](/api/reference/messages_api/post_send_messages), `sender.user` indique désormais le propriétaire du compte lorsqu'il est passé explicitement comme `assigned_user`. Il reste `null` lorsqu'aucun `assigned_user` n'est passé. Les messages envoyés avant ce changement conservent `null` pour le propriétaire du compte.

## 10 septembre 2026

### 🛠️ Changements

- [POST /messages/send](/api/reference/messages_api/post_send_messages) renvoie désormais `402 Payment Required` avec le [code d'erreur](/api/reference/errors#error-codes) `whatsapp_wallet_depleted_credit` lorsqu'un message modèle est envoyé depuis un compte dont le solde de crédit WhatsApp est épuisé. Les messages ordinaires ne sont pas concernés, et l'envoi de modèles reprend dès que du crédit est ajouté.

## 28 septembre 2026

### ✨ Nouveautés

- Les requêtes webhook peuvent désormais être signées avec un secret propre à votre webhook, envoyé dans le nouvel en-tête `X-Callbell-Signature`. Vérifier la signature permet à votre endpoint de confirmer qu'une requête provient de Callbell sans autoriser d'adresses IP. La signature est facultative : générez un secret depuis l'onglet Webhooks des paramètres de l'API pour l'activer. Consultez [Vérifier les signatures](/api/reference/webhooks/signatures) pour des exemples de code en Ruby, Node et Python.

## 7 août 2026

### ✨ Nouveautés

- [GET /contacts](/api/reference/contacts_api/get_contacts) prend désormais en charge la pagination par curseur : chaque réponse inclut un token `meta.next` qui peut être renvoyé via le nouveau paramètre `after` pour récupérer le lot de contacts suivant. Cela permet de récupérer la liste complète des contacts, au-delà de la limite de 10 000 contacts de la pagination par pages.

## 10 février 2026

### ✨ Nouveautés

- Ajout du point de terminaison [GET /plan](/api/reference/plan_api/get_plan) pour récupérer les détails du plan du compte actuel, y compris les utilisateurs actifs et la répartition des équipes.

## 6 février 2026

### 🛠️ Changements

- Le point de terminaison [GET /channels](/api/reference/channels_api/get_channels) supporte désormais le paramètre `active` pour filtrer les canaux en fonction de leur statut actif.

## 20 mai 2025

### ✨ Nouveautés

- Ajout d'un point de terminaison [DELETE /messages/:uuid](/api/reference/messages_api/delete_message) pour supprimer un message par son UUID ou ID externe.

## 17 février 2025

### ✨ Nouveautés
- Ajout d'un point de terminaison [DELETE /users/:uuid/status](/api/reference/users_api/delete_user_status) pour annuler l'attribution d'un statut personnalisé à un utilisateur.

### 🛠️ Changements

- Ajout de la possibilité d'annuler un statut personnalisé d'un utilisateur en passant `null` comme paramètre `custom_status_uuid` sur l'[API Utilisateurs](/api/reference/users_api/put_user_status).

## 5 février 2025

### ✨ Nouveautés

- Ajout d'un nouveau champ `emoji` sur le type d'objet [CustomStatus](/api/reference/object_types/custom_status).
- Ajout d'informations sur [UserCustomStatus](/api/reference/object_types/user_custom_status) dans le type d'objet [TeamMember](/api/reference/object_types/team_member).

## 6 janvier 2025

### ✨ Nouveautés

- Ajout d'un nouveau champ `blocked_at` sur le type d'objet [Contact](/api/reference/object_types/contact).
- Ajout de nouveaux champs `status`, `category` sur le type d'objet [Template Messages](/api/reference/template_messages_api/get_templates#example-response).

## 5 décembre 2024

### ✨ Nouveautés

- API de statut personnalisé](/api/reference/custom_status_api/introduction)
- Ajout d'un nouveau point de terminaison pour [mettre à jour le statut d'un utilisateur](/docs/api/reference/users_api/put_user_status.md), ce qui signifie leur disponibilité et/ou leur statut personnalisé.

## 26 novembre 2024

### ✨ Nouveautés

- Ajout d'un nouveau point de terminaison pour [créer des notes](/docs/api/reference/contacts_api/post_contact_conversation_create_note.md) sur la conversation associée aux contacts.
- Evénement webhook [Agent Session Updated](/api/reference/webhooks/agent_events/agent_session_updated.md) pour notifier lorsqu'un agent se connecte ou se déconnecte.

## 21 novembre 2024

### ✨ Nouveautés

- [MessageContext](/api/reference/object_types/message_context) et [MessageForward](/api/reference/object_types/message_forward) ajoutés en tant que types d'objets.
- L'événement Webhook [Message Created](/api/reference/webhooks/message_events/message_created) inclut maintenant les références `messageContext` et `messageForward`. Ceci est utile pour avoir des informations sur les messages de localisation et les cartes de contact.

## 19 novembre 2024

### ✨ Nouveautés

- [MessageReplyButton](/api/reference/object_types/message_reply_button) et [MessageInteractiveList](/api/reference/object_types/message_interactive_list) ajoutés en tant que types d'objets.
- L'événement Webhook [Message Created Webhook event](/api/reference/webhooks/message_events/message_created) inclut maintenant les références `messageReplyButton` et `messageInteractiveList`. Ceci est utile pour avoir des informations sur les messages de localisation et les cartes de contact.

## 18 novembre 2024

### ✨ Nouveautés

- [MessageContactCard](/api/reference/object_types/message_contact_card) et [MessageLocation](/api/reference/object_types/message_location) ajoutés en tant que types d'objets.
- L'événement Webhook [Message Created Webhook event](/api/reference/webhooks/message_events/message_created) inclut maintenant les références `messageContactCard` et `MessageLocation`. Ceci est utile pour avoir des informations sur les messages de localisation et les cartes de contact.

## 24 septembre 2024

### ✨ Nouveautés

- Ajout de `conversationHref` à tous les points de terminaison qui renvoient un objet [Contact](/api/reference/object_types/contact) ; ce champ renvoie à la conversation associée au contact sur le tableau de bord de Callbell.
- Le champ est également présent dans tous les webhooks liés aux contacts, aux messages et aux conversations.
- Ajout d'un nouveau champ `conversation` dans le corps de la requête du point final [Send Message](/api/reference/messages_api/post_send_messages). Ce champ permet de renvoyer la conversation dans la réponse.

## 30 juillet 2024

#### ✨ Nouveautés

- L'envoi de [messages POST prend désormais en charge le champ de métadonnées](/api/reference/messages_api/post_send_messages#send-message-with-metadata) pour envoyer des messages avec des paires clé-valeur personnalisées.

## 25 juillet 2024

#### ✨ Nouveautés

- Ajout d'extraits de code pour **C#**, **Java** et **Rust**.

## 15 mai 2024

### ✨ Nouveautés

- Les points de terminaison [Create Contact](/api/reference/contacts_api/post_contacts), [Edit Contact](/api/reference/contacts_api/post_contacts) et [Send Message](/api/reference/messages_api/post_send_messages) supportent désormais le paramètre `bot_status` pour définir le statut du bot associé à un contact spécifique.

## 11 mars 2024

### ✨ Nouveautés

- GET [Contact Bot](/api/reference/contacts_api/get_contact_bot) pour obtenir le bot associé à un contact spécifique.
- POST [Contact Bot](/api/reference/contacts_api/post_contact_bot) pour changer le statut du bot associé à un contact spécifique.

## 5 mars 2024

### 🛠️ Changements

- Le point de terminaison [Get Contact By Phone](/api/reference/contacts_api/get_contact_by_phone) supporte désormais le paramètre `channel_uuid` pour rechercher le contact par numéro de téléphone et par canal.

## 22 février 2024

### ✨ Nouveautés

- [Événement de webhook Team Membership Updated](/api/reference/webhooks/team_events/team_membership_updated) pour notifier quand un membre d'une équipe est ajouté ou supprimé d'une équipe.
- [Événement de webhook Agent Status Updated](/api/reference/webhooks/agent_events/agent_status_updated) pour notifier quand un agent change son statut.

## 20 février 2024

### ✨ Nouveautés

- Ajout d'un nouveau point d'extrémité pour répertorier tous les [membres d'équipe](/api/reference/teams_api/get_team_members) appartenant à une équipe.

### 🛠️ Modifications

- Le point d'extrémité [Send Message](/api/reference/messages_api/post_send_messages) prend maintenant en charge un paramètre optionnel `fields` pour spécifier les champs à inclure dans la réponse. Cela permet de réduire la taille de la réponse et d'accélérer les appels API. Actuellement, seul `contact` est pris en charge.

## 14 février 2024

### ✨ Nouveautés

- Le point d'extrémité [Create contact](/api/reference/contacts_api/post_contacts) prend maintenant en charge le paramètre `channel_uuid` pour créer un contact associé à un canal spécifique.

## 9 février 2024

### ✨ Nouveautés

- [Channels API](/api/reference/channels_api/introduction) pour gérer vos canaux Callbell de manière programmable. Utilisez ce point d'extrémité pour répertorier, afficher et mettre à jour vos canaux.

### 🛠️ Modifications

- Le point d'extrémité [Send Messages](/api/reference/messages_api/post_send_messages) prend maintenant en charge le paramètre `channel_uuid` pour envoyer un message à un canal spécifique.

## 11 janvier 2024

### ✨ Nouveautés

- Les points d'extrémité [Contact Conversation Open](/api/reference/contacts_api/post_contact_conversation_open) et [Contact Conversation Close](/api/reference/contacts_api/post_contact_conversation_close) pour ouvrir et fermer une conversation associée à un contact.

## 8 janvier 2024

### ✨ Nouveautés

- Ajout d'informations et d'exemples sur la façon d'utiliser Callbell avec Zapier.

## 4 janvier 2024

### ✨ Nouveautés

- [Contact messages API](/api/reference/contacts_api/get_contact_messages) pour récupérer tous les messages d'un contact. Ce point d'extrémité est utile pour récupérer tous les messages d'un contact, le résultat est paginé et trié par date.

## 19 décembre 2023

### ✨ Nouveautés

- Ajout de `team_uuid` aux [demandes d'envoi de message](/api/reference/messages_api/post_send_messages) et aux demandes de création et de mise à jour de contact [creation](/api/reference/contacts_api/post_contacts) et [update](/api/reference/contacts_api/patch_contacts). Cela vous permet d'assigner un contact à une équipe via l'API.

## 14 décembre 2023

### 🛠️ Modifications

- L'événement du webhook [Message Created Webhook event](/api/reference/webhooks/message_events/message_created) inclut maintenant la référence complète du `contact`. Cela permet d'obtenir des informations supplémentaires sur le contact sans avoir à effectuer un appel API supplémentaire.

## 30 novembre 2023

### ✨ Nouveautés

- [Conversation Opened Webhook Event](/api/reference/webhooks/conversation_events/conversation_opened)
- [Conversation Closed Webhook Event](/api/reference/webhooks/conversation_events/conversation_closed)

## 7 novembre 2023

### ✨ Nouveautés

- [Teams API Endpoint](/api/reference/teams_api/introduction)

## 29 juin 2023

### 🛠️ Modifications

- Autoriser l'envoi de [Multi-Variables Template Messages](/api/reference/messages_api/post_send_messages#send-multi-variables-template-messages)

## 15 juin 2023

### ✨ Nouveautés

- L'objet [`MessageSendRequest`](/api/reference/object_types/message_send_request) inclut maintenant un nouvel attribut : `messageStatusPayload`. Cet attribut fournit la charge utile de statut correspondante pour le message, provenant directement de l'intégration.
- Cet attribut est utile lors de la récupération des mises à jour de statut pour un message via l'[API de statut de message](/api/reference/messages_api/get_message_status).
- À des fins de dépannage, `messageStatusPayload` peut également être consulté via l'événement du webhook [Message Status Update Webhook Event](/api/reference/webhooks/message_events/message_status_updated).

## 5 avril 2023

### ✨ Nouveautés

- L'attribut `assignedUser` a été ajouté à l'objet [Contact](/api/reference/object_types/contact).
- Les utilisateurs peuvent maintenant être assignés à un contact lors de la création ou de la mise à jour en fournissant le paramètre `assigned_user` avec l'e-mail d'un utilisateur (par exemple, `john.doe@email.com`). Assurez-vous que l'e-mail fourni correspond à un utilisateur confirmé de votre compte.
- Pour désassigner un utilisateur d'un contact lors d'une mise à jour, incluez le paramètre `unassign_user` dans le corps de la requête et définissez sa valeur sur `true`. Cette action supprimera l'utilisateur assigné du contact.

## 3 mars 2023

### ✨ Nouveautés

- Extraits de code multilingues (`curl`, `node`, `go`, `ruby`, `php`, `python`) pour toutes les requêtes
- Section Notes de version

### 🛠️ Modifications

- [Contact](/api/reference/object_types/contact) inclut maintenant `custom_fields`
- `custom_fields`, `tags` peuvent être envoyés dans le corps lors de la [création](/api/reference/contacts_api/post_contacts) ou de la [mise à jour](/api/reference/contacts_api/post_contacts) d'un contact
- La mise à jour du `phone_number` du [Contact](/api/reference/object_types/contact) n'est plus possible

## 17 janvier 2023

### ✨ Nouveautés

- [Templates API](/api/reference/template_messages_api/introduction)

### 🛠️ Modifications

- Autoriser l'envoi de [Template Messages](/api/reference/messages_api/post_send_messages#send-template-messages)

## 11 novembre 2022

### ✨ Nouveautés

- [Auth API](/api/reference/auth_api/introduction)

## 18 octobre 2022

### ✨ Nouveautés

- [Webhooks API](/api/reference/webhooks_api/introduction)