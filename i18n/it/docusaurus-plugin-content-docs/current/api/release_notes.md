---
sidebar_position: 4
---

# Note di rilascio

Un elenco di tutte le modifiche e miglioramenti introdotti nella nostra API. Utilizzalo per controllare se sono stati aggiunti nuovi endpoint o apportate modifiche.

## 21 dicembre 2026

### ✨ Novità

- Aggiunta l'[Analytics API](/api/reference/analytics_api/introduction), con gli stessi numeri delle schede Statistiche della dashboard. [GET /analytics/conversations](/api/reference/analytics_api/get_analytics_conversations) restituisce le conversazioni nuove, attive e chiuse e i messaggi ricevuti e inviati. [GET /analytics/performance](/api/reference/analytics_api/get_analytics_performance) restituisce il tempo di prima risposta, il tempo di risposta, il tempo di chiusura e il CSAT. Entrambi gli endpoint restituiscono i totali di un periodo, una serie temporale facoltativa per giorno, settimana o mese, e totali facoltativi per team o agente, o per canale nel caso delle conversazioni. L'Analytics API è disponibile con il piano Business Plus e durante la prova.

## 18 dicembre 2026

### ✨ Novità

- [POST /messages/send](/api/reference/messages_api/post_send_messages) ora può inviare [messaggi interattivi](/api/reference/messages_api/post_send_messages#send-interactive-messages) sui canali WhatsApp Cloud API: pulsanti di risposta rapida con `type` `buttons`, un pulsante URL con `type` `cta_url` e un carosello multimediale con `type` `carousel`.
- Quando un contatto tocca un pulsante di risposta rapida, il webhook [message_created](/api/reference/webhooks/message_events/message_created#button-replies) e l'oggetto [Message](/api/reference/object_types/message) includono `buttonReply.id`, l'`id` che hai impostato sul pulsante toccato. Anche le risposte ai pulsanti di risposta rapida dei modelli WhatsApp restituiscono `buttonReply.id`, con il payload configurato sul pulsante del modello.

## 18 novembre 2026

### ✨ Novità

- Aggiunti i campi `lastInboundMessageAt` e `lastMessageFrom` al tipo di oggetto [Contact](/api/reference/object_types/contact). `lastInboundMessageAt` è l'ora del messaggio più recente ricevuto dal contatto, e `lastMessageFrom` indica chi ha inviato l'ultimo messaggio della conversazione: `contact` o `business`. Corrispondono ai parametri `last_inbound_message_after`, `last_inbound_message_before`, `last_message_from` e `order=last_inbound_message_at` di [GET /contacts](/api/reference/contacts_api/get_contacts), quindi puoi verificare i risultati filtrati e vedere da quanto tempo un contatto aspetta una risposta. Anche gli altri endpoint e webhook che includono un contatto restituiscono questi campi.

## 17 novembre 2026

### ✨ Novità

- [GET /contacts](/api/reference/contacts_api/get_contacts) ora può cercare i contatti per nome con il nuovo parametro `query`. La ricerca ignora maiuscole, minuscole e accenti e accetta parte di una parola, e tutte le parole della ricerca devono comparire nel nome. La ricerca trova anche l'inizio di un nome utente WhatsApp o di un numero di telefono. Si combina con gli altri filtri e funziona sia con la paginazione a pagine sia con quella a cursore.

## 16 novembre 2026

### 🛠️ Modifiche

- [GET /tags](/api/reference/tags_api/get_tags) e [GET /custom_fields](/api/reference/custom_fields_api/get_custom_fields) ora restituiscono `meta.total`, il numero totale di record. In [GET /tags](/api/reference/tags_api/get_tags) con `search`, conta solo le etichette corrispondenti. I campi esistenti `meta.page` e `meta.pages` non cambiano.

## 13 novembre 2026

### ✨ Novità

- Aggiunto [GET /tags](/api/reference/tags_api/get_tags) per elencare le etichette del tuo account, con un parametro facoltativo `search` che cerca una parte dell'etichetta senza distinguere tra maiuscole e minuscole.
- Aggiunto [GET /custom_fields](/api/reference/custom_fields_api/get_custom_fields) per elencare i campi personalizzati del tuo account, con il loro tipo e, per i campi a tendina e a caselle di controllo, le opzioni consentite.
- Aggiunti i tipi di oggetto [Tag](/api/reference/object_types/tag) e [Custom Field](/api/reference/object_types/custom_field).

### 🛠️ Modifiche

- Quando [crei](/api/reference/contacts_api/post_contacts) o [aggiorni](/api/reference/contacts_api/patch_contacts) un contatto con etichette o campi personalizzati che non esistono, l'errore `400 Bad Request` ora elenca anche fino a 10 etichette valide del tuo account in `valid_tags` o `valid_custom_fields`, a partire dalle più simili. I messaggi di errore esistenti non cambiano.

## 12 novembre 2026

### ✨ Novità

- [GET /contacts](/api/reference/contacts_api/get_contacts) ora può filtrare e ordinare i contatti in base all'attività della conversazione. I nuovi parametri `conversation_state`, `last_message_from`, `last_inbound_message_after`, `last_inbound_message_before` e `assigned_user` filtrano per stato aperto o chiuso, per chi ha inviato l'ultimo messaggio, per quando il contatto ha scritto l'ultima volta e per membro del team assegnato (o `unassigned`). Il nuovo parametro `order` ordina per messaggio più recente ricevuto dal contatto (`last_inbound_message_at`) invece che per data di creazione della conversazione. Tutti funzionano con la paginazione a pagine e con la paginazione a cursore. Le richieste senza i nuovi parametri si comportano come prima.

### 🛠️ Modifiche

- La pagina [GET /contacts](/api/reference/contacts_api/get_contacts) ora indica con precisione l'ordinamento predefinito: i contatti sono ordinati per data di creazione della loro conversazione, dal più recente al meno recente.

## 6 novembre 2026

### 🛠️ Modifiche

- Il campo `recordingStatus` del tipo di oggetto [Call](/api/reference/object_types/call) ha un nuovo valore, `deleted`. Ora un membro del team può eliminare la registrazione di una chiamata dalla chat. Per una chiamata eliminata, `recordingUrl`, `transcriptUrl`, `urlExpiresAt` e `mediaExpiresAt` sono `null`.

## 30 ottobre 2026

### ✨ Novità

- Aggiunto il campo `sender` al tipo di oggetto [Message](/api/reference/object_types/message#sender-object), restituito da [GET /contacts/:uuid/messages](/api/reference/contacts_api/get_contact_messages) e dal webhook [message_created](/api/reference/webhooks/message_events/message_created). Indica chi ha inviato ogni messaggio: il contatto, un membro del team (`agent`), l'API, un bot, un'automazione, un broadcast, l'agente IA per le aziende di Meta o Callbell stesso. Per i messaggi scritti da un membro del team, e per i messaggi dell'API inviati con `assigned_user`, `sender.user` contiene `uuid`, `name` ed `email` di quel membro del team.
- Aggiunta la [Calls API](/api/reference/calls_api/introduction) per recuperare le chiamate WhatsApp del tuo account, con link temporanei per scaricare le registrazioni e le trascrizioni: [GET /calls](/api/reference/calls_api/get_calls) elenca le chiamate create in un intervallo di date e [GET /calls/:uuid](/api/reference/calls_api/get_call) restituisce una singola chiamata.
- Aggiunto l'endpoint [GET /contacts/:uuid/calls](/api/reference/contacts_api/get_contact_calls) per elencare le chiamate con un contatto.
- Aggiunto il tipo di oggetto [Call](/api/reference/object_types/call).
- Aggiunti gli eventi webhook [`call_recording_created`](/api/reference/webhooks/call_events/call_recording_created) e [`call_transcript_created`](/api/reference/webhooks/call_events/call_transcript_created), inviati quando la registrazione o la trascrizione di una chiamata è pronta per il download.

### 🛠️ Modifiche

- Per i messaggi inviati con [POST /messages/send](/api/reference/messages_api/post_send_messages), `sender.user` ora indica il proprietario dell'account quando viene passato esplicitamente come `assigned_user`. Resta `null` quando non viene passato alcun `assigned_user`. I messaggi inviati prima di questa modifica mantengono `null` per il proprietario dell'account.

## 10 settembre 2026

### 🛠️ Modifiche

- [POST /messages/send](/api/reference/messages_api/post_send_messages) ora restituisce `402 Payment Required` con il [codice di errore](/api/reference/errors#error-codes) `whatsapp_wallet_depleted_credit` quando un messaggio template viene inviato da un account il cui saldo di credito WhatsApp è esaurito. I messaggi normali non sono interessati e l'invio dei template riprende non appena viene aggiunto del credito.

## 28 settembre 2026

### ✨ Novità

- Le richieste webhook ora possono essere firmate con una chiave che appartiene al tuo webhook, inviata nel nuovo header `X-Callbell-Signature`. Verificare la firma permette al tuo endpoint di confermare che una richiesta proviene da Callbell senza dover autorizzare indirizzi IP. La firma è facoltativa: genera una chiave dalla scheda Webhooks delle impostazioni API per attivarla. Consulta [Verificare le firme](/api/reference/webhooks/signatures) per esempi di codice in Ruby, Node e Python.

## 7 agosto 2026

### ✨ Novità

- [GET /contacts](/api/reference/contacts_api/get_contacts) ora supporta la paginazione a cursore: ogni risposta include un token `meta.next` che può essere rimandato tramite il nuovo parametro `after` per ottenere il gruppo di contatti successivo. Questo permette di recuperare l'elenco completo dei contatti, oltre il limite di 10.000 contatti della paginazione a pagine.

## 10 febbraio 2026

### ✨ Novità

- Aggiunto l'endpoint [GET /plan](/api/reference/plan_api/get_plan) per recuperare i dettagli del piano dell'account corrente, inclusi gli utenti attivi e la suddivisione dei team.

## 6 febbraio 2026

### 🛠️ Modifiche

- L'endpoint [GET /channels](/api/reference/channels_api/get_channels) ora supporta il parametro `active` per filtrare i canali in base al loro stato attivo.

## 20 maggio 2025

### ✨ Novità

- Aggiunto l'endpoint [DELETE /messages/:uuid](/api/reference/messages_api/delete_message) per eliminare un messaggio per UUID o ID esterno.

## 17 febbraio 2025

### ✨ Novità

- Aggiunto l'endpoint [DELETE /users/:uuid/status](/api/reference/users_api/delete_user_status) per disassegnare uno stato personalizzato a un utente.

### 🛠️ Modifiche

- Aggiunta la possibilità di disassegnare uno stato personalizzato da un utente passando `null` come parametro `custom_status_uuid` all'endpoint [Users API](/api/reference/users_api/put_user_status).

## 5 febbraio 2025

### ✨ Novità

- Aggiunto il nuovo campo `emoji` sul tipo di oggetto [CustomStatus](/api/reference/object_types/custom_status).
- Aggiunte informazioni su [UserCustomStatus](/api/reference/object_types/user_custom_status) nel tipo di oggetto [TeamMember](/api/reference/object_types/team_member).

## 6 gennaio 2025

### ✨ Novità

- Aggiunto il nuovo campo `blocked_at` sul tipo di oggetto [Contact](/api/reference/object_types/contact).
- Aggiunti i nuovi campi `status`, `category` su [Template Messages](/api/reference/template_messages_api/get_templates#example-response).

## 5 dicembre 2024

### ✨ Novità

- API di stato personalizzate](/api/reference/custom_status_api/introduction)
- Aggiunto un nuovo endpoint per [aggiornare lo stato di un utente](/docs/api/reference/users_api/put_user_status.md), ovvero la sua disponibilità e/o il suo stato personalizzato.

## 26 novembre 2024

### ✨ Novità

- Aggiunto un nuovo endpoint per [creare note](/docs/api/reference/contacts_api/post_contact_conversation_create_note.md) sulla conversazione associata ai contatti.
- Evento webhook [Agent Session Updated](/api/reference/webhooks/agent_events/agent_session_updated.md) per notificare quando un agente si collega o si scollega.

## 21 novembre 2024

### ✨ Novità

- [MessageContext](/api/reference/object_types/message_context) e [MessageForward](/api/reference/object_types/message_forward) aggiunti come tipi di oggetto.
- L'evento [Message Created Webhook](/api/reference/webhooks/message_events/message_created) ora include i riferimenti a `messageContext` e `messageForward`. Questo è utile per avere informazioni sui messaggi di localizzazione e sulle schede di contatto.

## 19 novembre 2024

### ✨ Novità

- [MessageReplyButton](/api/reference/object_types/message_reply_button) e [MessageInteractiveList](/api/reference/object_types/message_interactive_list) aggiunti come tipi di oggetto.
- L'evento [Message Created Webhook](/api/reference/webhooks/message_events/message_created) ora include i riferimenti a `messageReplyButton` e `messageInteractiveList`. Questo è utile per avere informazioni sui messaggi di localizzazione e sulle schede di contatto.

## 18 novembre 2024

### ✨ Novità

- [MessageContactCard](/api/reference/object_types/message_contact_card) e [MessageLocation](/api/reference/object_types/message_location) aggiunti come tipi di oggetto.
- L'evento [Message Created Webhook](/api/reference/webhooks/message_events/message_created) ora include i riferimenti a `messageContactCard` e `MessageLocation`. Questo è utile per avere informazioni sui messaggi di localizzazione e sulle schede di contatto.

## 24 settembre 2024

### ✨ Novità

- Aggiunto `conversationHref` a tutti gli endpoint che restituiscono un oggetto [Contact](/api/reference/object_types/contact); questo campo rimanda alla conversazione associata al contatto nella dashboard di Callbell.
- Il campo è presente anche in tutti i webhook relativi a contatti, messaggi e conversazioni.
- Aggiunto un nuovo campo `conversation` al corpo della richiesta dell'endpoint [Send Message](/api/reference/messages_api/post_send_messages). Questo campo consente di restituire la conversazione nella risposta.

## 30 luglio 2024

### ✨ Novità

- Il campo [POST Send Messages ora supporta metadata](/api/reference/messages_api/post_send_messages#send-message-with-metadata) per inviare messaggi con coppie chiave-valore personalizzate.

## 25 luglio 2024

### ✨ Novità

- Aggiunti snippet di codice per **C#**, **Java** e **Rust**

## 15 maggio 2024

### ✨ Novità

- Gli endpoint [Crea contatto](/api/reference/contacts_api/post_contacts), [Modifica contatto](/api/reference/contacts_api/post_contacts) e [Invia messaggio](/api/reference/messages_api/post_send_messages) ora supportano il parametro `bot_status` per impostare lo stato del bot associato a un contatto specifico.

## 11 marzo 2024

### ✨ Novità

- Endpoint [GET Contact Bot](/api/reference/contacts_api/get_contact_bot) per ottenere il bot associato a un contatto specifico.
- Endpoint [POST Contact Bot](/api/reference/contacts_api/post_contact_bot) per modificare lo stato del bot associato a un contatto specifico.

## 5 marzo 2024

### 🛠️ Modifiche

- L'endpoint [Get Contact By Phone](/api/reference/contacts_api/get_contact_by_phone) ora supporta il parametro `channel_uuid` per cercare il contatto per numero di telefono e canale.

## 22 febbraio 2024

### ✨ Novità

- Evento di webhook [Team Membership Updated](/api/reference/webhooks/team_events/team_membership_updated) per notificare quando un membro del team viene aggiunto o rimosso da un team.
- Evento di webhook [Agent Status Updated](/api/reference/webhooks/agent_events/agent_status_updated) per notificare quando un agente cambia il proprio stato.

## 20 febbraio 2024

### ✨ Novità

- Aggiunto un nuovo endpoint per elencare tutti i [membri del team](/api/reference/teams_api/get_team_members) appartenenti a un team.

### 🛠️ Modifiche

- L'endpoint [Send Message](/api/reference/messages_api/post_send_messages) supporta ora un parametro opzionale `fields` per specificare quali campi includere nella risposta. Questo è utile per ridurre le dimensioni della risposta e velocizzare le chiamate API. Attualmente, è supportato solo `contact`.
 
## 14 febbraio 2024

### ✨ Novità

- L'endpoint [Create contact](/api/reference/contacts_api/post_contacts) supporta ora il parametro `channel_uuid` per creare un contatto associato a un canale specifico.

## 9 febbraio 2024

### ✨ Novità

- L'API [Channels](/api/reference/channels_api/introduction) per gestire i tuoi Canali Callbell in modo programmato. Utilizza questo endpoint per elencare, visualizzare e aggiornare i tuoi canali.

### 🛠️ Modifiche

- L'endpoint [Send Messages](/api/reference/messages_api/post_send_messages) supporta ora il parametro `channel_uuid` per inviare un messaggio a un canale specifico.

## 11 gennaio 2024

### ✨ Novità

- Endpoint [Contact Conversation Open](/api/reference/contacts_api/post_contact_conversation_open) e [Contact Conversation Close](/api/reference/contacts_api/post_contact_conversation_close) per aprire e chiudere una conversazione associata a un contatto.

## 8 gennaio 2024

### ✨ Novità

Aggiunte informazioni ed esempi su come utilizzare Callbell con Zapier.

## 4 gennaio 2024

### ✨ Novità

- L'API [Contact messages](/api/reference/contacts_api/get_contact_messages) per recuperare tutti i messaggi di un contatto. Questo endpoint è utile per recuperare tutti i messaggi di un contatto, il risultato è suddiviso in pagine e ordinato per data.

## 19 dicembre 2023

### ✨ Novità

- Aggiunto `team_uuid` alle richieste di [invio messaggi](/api/reference/messages_api/post_send_messages) e di creazione e aggiornamento [contatti](/api/reference/contacts_api/post_contacts). Ciò consente di assegnare un contatto a un team tramite API.

## 14 dicembre 2023

### 🛠️ Modifiche

- L'evento di webhook [Message Created](/api/reference/webhooks/message_events/message_created) ora include l'intero riferimento al `contact`. Questo è utile per avere ulteriori informazioni sul contatto senza dover effettuare una chiamata API aggiuntiva.

## 30 novembre 2023

### ✨ Novità

- Evento di webhook [Conversation Opened](/api/reference/webhooks/conversation_events/conversation_opened)
- Evento di webhook [Conversation Closed](/api/reference/webhooks/conversation_events/conversation_closed)

## 7 novembre 2023

### ✨ Novità

- [Endpoint API Teams](/api/reference/teams_api/introduction)

## 29 giugno 2023

### 🛠️ Modifiche

- Consenti di inviare [Messaggi di Template Multi-Variabili](/api/reference/messages_api/post_send_messages#send-multi-variables-template-messages)

## 15 giugno 2023

### ✨ Novità

- L'oggetto [`MessageSendRequest`](/api/reference/object_types/message_send_request) ora include un nuovo attributo: `messageStatusPayload`. Questo attributo fornisce i dati di stato per il messaggio corrispondente, direttamente dall'integrazione.
- Questo attributo è utile quando si [recuperano gli aggiornamenti di stato per un messaggio](/api/reference/messages_api/get_message_status).
- A scopo di risoluzione dei problemi, `messageStatusPayload` può essere ottenuto anche tramite l'evento di webhook [Message Status Update](/api/reference/webhooks/message_events/message_status_updated).

## 5 aprile 2023

### ✨ Novità

- L'attributo `assignedUser` è stato aggiunto all'oggetto [Contact](/api/reference/object_types/contact)
- Ora è possibile assegnare un utente a un contatto durante la creazione o l'aggiornamento fornendo il parametro `assigned_user` con l'email di un utente (ad esempio `john.doe@email.com`). Assicurarsi che l'email fornita corrisponda a un utente confermato nel proprio account.
- Per annullare l'assegnazione di un utente a un contatto durante un aggiornamento, includere il parametro `unassign_user` nel corpo della richiesta e impostarne il valore su true. Questa azione rimuoverà l'utente assegnato dal contatto.

## 3 marzo 2023

### ✨ Novità

- Esempi di codice multilingue (`curl`, `node`, `go`, `ruby`, `php`, `python`) per tutte le richieste
- Sezione Note di Rilascio

### 🛠️ Modifiche

- Il [Contatto](/api/reference/object_types/contact) include ora `custom_fields`
- È possibile passare `custom_fields`, `tags` nel corpo della richiesta durante la [creazione](/api/reference/contacts_api/post_contacts) o l'[aggiornamento](/api/reference/contacts_api/post_contacts) di un contatto
- Non è più possibile aggiornare il campo `phone_number` di un [Contatto](/api/reference/object_types/contact)

## 17 gennaio 2023

### ✨ Novità

- [API dei template](/api/reference/template_messages_api/introduction)

### 🛠️ Modifiche

- Consentire l'invio di [Messaggi di Template](/api/reference/messages_api/post_send_messages#send-template-messages)

## 11 novembre 2022

### ✨ Novità

- [Auth API](/api/reference/auth_api/introduction)

## 18 ottobre 2022

### ✨ Novità

- [Webhooks API](/api/reference/webhooks_api/introduction)
