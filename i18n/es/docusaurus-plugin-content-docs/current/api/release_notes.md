---
sidebar_position: 4
---

# Notas de la versión

Una lista de todos los cambios y mejoras que se han introducido en nuestra API. Úsala para verificar cuando se agregan nuevos puntos finales o se realizan cambios.

## 21 de diciembre de 2026

### ✨ Novedades

- Se ha añadido la [Analytics API](/api/reference/analytics_api/introduction), con los mismos números que las pestañas de Métricas del panel. [GET /analytics/conversations](/api/reference/analytics_api/get_analytics_conversations) devuelve las conversaciones nuevas, activas y cerradas y los mensajes recibidos y enviados. [GET /analytics/performance](/api/reference/analytics_api/get_analytics_performance) devuelve el tiempo de primera respuesta, el tiempo de respuesta, el tiempo de cierre y el CSAT. Ambos endpoints devuelven los totales de un periodo, una serie temporal opcional por día, semana o mes, y totales opcionales por equipo o agente, o por canal en el caso de las conversaciones. La Analytics API está disponible en el plan Business Plus y durante el periodo de prueba.

## 18 de diciembre de 2026

### ✨ Novedades

- [POST /messages/send](/api/reference/messages_api/post_send_messages) ahora puede enviar [mensajes interactivos](/api/reference/messages_api/post_send_messages#send-interactive-messages) en los canales de WhatsApp Cloud API: botones de respuesta rápida con `type` `buttons`, un botón de URL con `type` `cta_url` y un carrusel multimedia con `type` `carousel`.
- Cuando un contacto pulsa un botón de respuesta rápida, el webhook [message_created](/api/reference/webhooks/message_events/message_created#button-replies) y el objeto [Message](/api/reference/object_types/message) incluyen `buttonReply.id`, el `id` que asignaste al botón pulsado. Las respuestas a los botones de respuesta rápida de las plantillas de WhatsApp también devuelven `buttonReply.id`, con el payload configurado en el botón de la plantilla.

## 18 de noviembre de 2026

### ✨ Novedades

- Se han añadido los campos `lastInboundMessageAt` y `lastMessageFrom` al tipo de objeto [Contact](/api/reference/object_types/contact). `lastInboundMessageAt` es la hora del mensaje más reciente recibido del contacto, y `lastMessageFrom` indica quién envió el último mensaje de la conversación: `contact` o `business`. Corresponden a los parámetros `last_inbound_message_after`, `last_inbound_message_before`, `last_message_from` y `order=last_inbound_message_at` de [GET /contacts](/api/reference/contacts_api/get_contacts), así que puedes comprobar los resultados filtrados y ver cuánto tiempo lleva un contacto esperando una respuesta. Los demás endpoints y webhooks que incluyen un contacto también devuelven estos campos.

## 17 de noviembre de 2026

### ✨ Novedades

- [GET /contacts](/api/reference/contacts_api/get_contacts) ahora puede buscar contactos por nombre con el nuevo parámetro `query`. La coincidencia no distingue mayúsculas de minúsculas ni acentos y acepta parte de una palabra, y todas las palabras de la búsqueda deben aparecer en el nombre. La búsqueda también coincide con el inicio de un nombre de usuario de WhatsApp o de un número de teléfono. Se combina con los demás filtros y funciona con la paginación por páginas y por cursor.

## 16 de noviembre de 2026

### 🛠️ Cambios

- [GET /tags](/api/reference/tags_api/get_tags) y [GET /custom_fields](/api/reference/custom_fields_api/get_custom_fields) ahora devuelven `meta.total`, el número total de registros. En [GET /tags](/api/reference/tags_api/get_tags) con `search`, solo cuenta las etiquetas que coinciden. Los campos existentes `meta.page` y `meta.pages` no cambian.

## 13 de noviembre de 2026

### ✨ Novedades

- Se ha añadido [GET /tags](/api/reference/tags_api/get_tags) para listar las etiquetas de su cuenta, con un parámetro opcional `search` que busca parte de la etiqueta sin distinguir mayúsculas y minúsculas.
- Se ha añadido [GET /custom_fields](/api/reference/custom_fields_api/get_custom_fields) para listar los campos personalizados de su cuenta, con su tipo y, para los campos de lista desplegable y casillas de verificación, sus opciones permitidas.
- Se han añadido los tipos de objeto [Tag](/api/reference/object_types/tag) y [Custom Field](/api/reference/object_types/custom_field).

### 🛠️ Cambios

- Al [crear](/api/reference/contacts_api/post_contacts) o [actualizar](/api/reference/contacts_api/patch_contacts) un contacto con etiquetas o campos personalizados que no existen, el error `400 Bad Request` ahora también lista hasta 10 etiquetas válidas de su cuenta en `valid_tags` o `valid_custom_fields`, empezando por las más parecidas. Los mensajes de error existentes no cambian.

## 12 de noviembre de 2026

### ✨ Novedades

- [GET /contacts](/api/reference/contacts_api/get_contacts) ahora puede filtrar y ordenar los contactos por actividad de la conversación. Los nuevos parámetros `conversation_state`, `last_message_from`, `last_inbound_message_after`, `last_inbound_message_before` y `assigned_user` filtran por estado abierto o cerrado, por quién envió el último mensaje, por cuándo escribió el contacto por última vez y por miembro del equipo asignado (o `unassigned`). El nuevo parámetro `order` ordena por el mensaje más reciente recibido del contacto (`last_inbound_message_at`) en lugar de por la fecha de creación de la conversación. Todos funcionan con la paginación por páginas y con la paginación por cursor. Las solicitudes sin los nuevos parámetros se comportan como antes.

### 🛠️ Cambios

- La página de [GET /contacts](/api/reference/contacts_api/get_contacts) ahora indica con precisión el orden predeterminado: los contactos se ordenan por la fecha de creación de su conversación, de la más reciente a la más antigua.

## 6 de noviembre de 2026

### 🛠️ Cambios

- El campo `recordingStatus` del tipo de objeto [Call](/api/reference/object_types/call) tiene un nuevo valor, `deleted`. Ahora un miembro del equipo puede eliminar la grabación de una llamada desde el chat. Para una llamada eliminada, `recordingUrl`, `transcriptUrl`, `urlExpiresAt` y `mediaExpiresAt` son `null`.

## 30 de octubre de 2026

### ✨ Novedades

- Se ha añadido el campo `sender` al tipo de objeto [Message](/api/reference/object_types/message#sender-object), devuelto por [GET /contacts/:uuid/messages](/api/reference/contacts_api/get_contact_messages) y por el webhook [message_created](/api/reference/webhooks/message_events/message_created). Indica quién envió cada mensaje: el contacto, un miembro del equipo (`agent`), la API, un bot, una automatización, una difusión, el agente de IA para empresas de Meta o el propio Callbell. Para los mensajes escritos por un miembro del equipo, y para los mensajes de la API enviados con `assigned_user`, `sender.user` contiene el `uuid`, el `name` y el `email` de ese miembro del equipo.
- Se ha añadido la [Calls API](/api/reference/calls_api/introduction) para obtener las llamadas de WhatsApp de su cuenta, con enlaces temporales para descargar sus grabaciones y transcripciones: [GET /calls](/api/reference/calls_api/get_calls) lista las llamadas creadas en un rango de fechas y [GET /calls/:uuid](/api/reference/calls_api/get_call) devuelve una sola llamada.
- Se ha añadido el endpoint [GET /contacts/:uuid/calls](/api/reference/contacts_api/get_contact_calls) para listar las llamadas con un contacto.
- Se ha añadido el tipo de objeto [Call](/api/reference/object_types/call).
- Se han añadido los eventos de webhook [`call_recording_created`](/api/reference/webhooks/call_events/call_recording_created) y [`call_transcript_created`](/api/reference/webhooks/call_events/call_transcript_created), enviados cuando la grabación o la transcripción de una llamada está lista para descargar.

### 🛠️ Cambios

- Para los mensajes enviados con [POST /messages/send](/api/reference/messages_api/post_send_messages), `sender.user` ahora indica el propietario de la cuenta cuando se pasa explícitamente como `assigned_user`. Sigue siendo `null` cuando no se pasa ningún `assigned_user`. Los mensajes enviados antes de este cambio mantienen `null` para el propietario de la cuenta.

## 10 de septiembre de 2026

### 🛠️ Cambios

- [POST /messages/send](/api/reference/messages_api/post_send_messages) ahora devuelve `402 Payment Required` con el [código de error](/api/reference/errors#error-codes) `whatsapp_wallet_depleted_credit` cuando se envía un mensaje de plantilla desde una cuenta cuyo saldo de crédito de WhatsApp se ha agotado. Los mensajes normales no se ven afectados, y los envíos de plantillas se reanudan en cuanto se añade crédito.

## 28 de septiembre de 2026

### ✨ Novedades

- Las solicitudes de webhook ahora se pueden firmar con un secreto que pertenece a su webhook, enviado en el nuevo encabezado `X-Callbell-Signature`. Verificar la firma permite que su endpoint confirme que una solicitud proviene de Callbell sin tener que autorizar direcciones IP. La firma es opcional: genere un secreto desde la pestaña Webhooks de la configuración de la API para activarla. Consulte [Verificar firmas](/api/reference/webhooks/signatures) para ver ejemplos de código en Ruby, Node y Python.

## 7 de agosto de 2026

### ✨ Novedades

- [GET /contacts](/api/reference/contacts_api/get_contacts) ahora admite paginación por cursor: cada respuesta incluye un token `meta.next` que se puede devolver a través del nuevo parámetro `after` para obtener el siguiente lote de contactos. Esto permite recuperar la lista completa de contactos, más allá del límite de 10.000 contactos de la paginación por páginas.

## 10 de febrero de 2026

### ✨ Novedades

- Se agregó el endpoint [GET /plan](/api/reference/plan_api/get_plan) para obtener los detalles del plan de la cuenta actual, incluyendo los usuarios activos y el desglose de equipos.

## 6 de febrero de 2026

### 🛠️ Cambios

- El endpoint [GET /channels](/api/reference/channels_api/get_channels) ahora admite el parámetro `active` para filtrar canales por su estado activo.

## 20 de mayo de 2025

### ✨ Novedades

- Añadido el endpoint [DELETE /messages/:uuid](/api/reference/messages_api/delete_message) para eliminar un mensaje por su UUID o ID externo.

## 17 de febrero de 2025

### ✨ Novedades
- Añadido el endpoint [DELETE /users/:uuid/status](/api/reference/users_api/delete_user_status) para desasignar un estado personalizado de un usuario.

### 🛠️ Cambios

- Añadida la posibilidad de desasignar un estado personalizado de un usuario pasando `null` como parámetro `custom_status_uuid` en la [Users API](/api/reference/users_api/put_user_status).

## 5 de febrero de 2025

### ✨ Novedades

- Añadido nuevo campo `emoji` en el tipo de objeto [CustomStatus](/api/reference/object_types/custom_status).
- Añadida información [UserCustomStatus](/api/reference/object_types/user_custom_status) en el tipo de objeto [TeamMember](/api/reference/object_types/team_member).

## 6 de enero de 2025

### ✨ Novedades

- Añadido nuevo campo `blocked_at` en el tipo de objeto [Contact](/api/reference/object_types/contact).
- Añadidos nuevos campos `status`, `category` en el tipo de objeto [Template Messages](/api/reference/template_messages_api/get_templates#example-response).

## 5 de diciembre de 2024

### ✨ Novedades

- API de estado personalizada](/api/reference/custom_status_api/introduction)
- Añadido nuevo endpoint para [actualizar el estado de un usuario](/docs/api/reference/users_api/put_user_status.md), lo que significa su disponibilidad y/o su estado personalizado.

## 26 de noviembre de 2024

### ✨ Novedades

- Añadido un nuevo endpoint para [crear notas](/docs/api/reference/contacts_api/post_contact_conversation_create_note.md) en la conversación asociada a los contactos.
- Evento webhook [Agent Session Updated](/api/reference/webhooks/agent_events/agent_session_updated.md) para notificar cuando un agente inicia o cierra sesión.
  
## 21 de noviembre de 2024

### ✨ Novedades

- [MessageContext](/api/reference/object_types/message_context) y [MessageForward](/api/reference/object_types/message_forward) añadidos como tipos de objeto.
- El evento [Message Created Webhook](/api/reference/webhooks/message_events/message_created) incluye ahora las referencias `messageContext` y `messageForward`. Esto es útil para tener información sobre mensajes de localización y tarjetas de contacto.

## 19 de noviembre de 2024

### ✨ Novedades

- [MessageReplyButton](/api/reference/object_types/message_reply_button) y [MessageInteractiveList](/api/reference/object_types/message_interactive_list) añadidos como tipos de objeto.
- El evento [Message Created Webhook](/api/reference/webhooks/message_events/message_created) incluye ahora las referencias `messageReplyButton` y `messageInteractiveList`. Esto es útil para tener información sobre mensajes de localización y tarjetas de contacto.

## 18 de noviembre de 2024

### ✨ Novedades

- [MessageContactCard](/api/reference/object_types/message_contact_card) y [MessageLocation](/api/reference/object_types/message_location) añadidos como tipos de objeto.
- El evento [Message Created Webhook](/api/reference/webhooks/message_events/message_created) incluye ahora las referencias `messageContactCard` y `MessageLocation`. Esto es útil para tener información sobre mensajes de localización y tarjetas de contacto.

## 24 de septiembre de 2024

### ✨ Novedades

- Añadido `conversationHref` a todos los endpoints que devuelven un objeto [Contacto](/api/reference/object_types/contact); este campo enlaza con la conversación asociada al contacto en el dashboard de Callbell.
- El campo también está presente en todos los webhooks relacionados con contactos, mensajes y conversaciones.
- Añadido un nuevo campo `conversation` al cuerpo de la petición del endpoint [Send Message](/api/reference/messages_api/post_send_messages). Este campo permite devolver la conversación en la respuesta.

## 30 de julio de 2024

### ✨ Novedades

- [POST Send Messages ahora admite el campo de metadatos](/api/reference/messages_api/post_send_messages#send-message-with-metadata) para enviar mensajes con pares clave-valor personalizados.

## 25 de julio de 2024

### ✨ Novedades

- Añadidos fragmentos de código para **C#**, **Java** y **Rust**.

## 15 de mayo de 2024

### ✨ Novedades

- Los puntos finales [Crear contacto](/api/reference/contacts_api/post_contacts), [Editar contacto](/api/reference/contacts_api/post_contacts) y [Enviar mensaje](/api/reference/messages_api/post_send_messages) ahora admiten el parámetro `bot_status` para establecer el estado del bot asociado a un contacto específico.

## 11 de marzo de 2024

### ✨ Novedades

- El endpoint [GET Contacto Bot](/api/reference/contacts_api/get_contact_bot) para obtener el bot asociado a un contacto específico.
- El endpoint [POST Contact Bot](/api/reference/contacts_api/post_contact_bot) para cambiar el estado del bot asociado a un contacto específico.

## 5 de marzo de 2024

### 🛠️ Cambios

- El endpoint [Get Contact By Phone](/api/reference/contacts_api/get_contact_by_phone) ahora soporta el parámetro `channel_uuid` para buscar el contacto por número de teléfono y canal.

## 22 de febrero de 2024

### ✨ Novedades

- Evento de webhook [Team Membership Updated](/api/reference/webhooks/team_events/team_membership_updated) para ser notificado cuando se agrega o elimina un miembro del equipo.
- Evento de webhook [Agent Status Updated](/api/reference/webhooks/agent_events/agent_status_updated) para ser notificado cuando un agente cambia su estado.

## 20 de febrero de 2024

### ✨ Novedades

- Se agregó un nuevo punto final para listar todos los [miembros del equipo](/api/reference/teams_api/get_team_members) pertenecientes a un equipo.

### 🛠️ Cambios

- El punto final [Send Message](/api/reference/messages_api/post_send_messages) ahora admite un parámetro opcional `fields` para especificar qué campos incluir en la respuesta. Esto es útil para reducir el tamaño de la respuesta y acelerar las llamadas a la API. Actualmente, solo se admite `contacto`.

## 14 de febrero de 2024

### ✨ Novedades

- El punto final [Create contact](/api/reference/contacts_api/post_contacts) ahora admite el parámetro `channel_uuid` para crear un contacto asociado con un canal específico.

## 9 de febrero de 2024

### ✨ Novedades

- API de [Canales](/api/reference/channels_api/introduction) para administrar tus canales de Callbell de forma programática. Utiliza este punto final para listar, mostrar y actualizar tus canales.

### 🛠️ Cambios

- El punto final [Send Messages](/api/reference/messages_api/post_send_messages) ahora admite el parámetro `channel_uuid` para enviar un mensaje a un canal específico.

## 11 de enero de 2024

### ✨ Novedades

- Endpoints [Contact Conversation Open](/api/reference/contacts_api/post_contact_conversation_open) y [Contact Conversation Close](/api/reference/contacts_api/post_contact_conversation_close) para abrir y cerrar una conversación asociada a un contacto.

## 8 de enero de 2024

### ✨ Novedades

Se agregó información y ejemplos sobre cómo utilizar Callbell con Zapier.

## 4 de enero de 2024

### ✨ Novedades

- API de mensajes de contacto [Contact messages API](/api/reference/contacts_api/get_contact_messages) para obtener todos los mensajes de un contacto. Este punto final es útil para obtener todos los mensajes de un contacto, el resultado se paginará y ordenará por fecha.

## 19 de diciembre de 2023

### ✨ Novedades

- Se agregó `team_uuid` a las solicitudes de [envío de mensajes](/api/reference/messages_api/post_send_messages) y a las solicitudes de [creación](/api/reference/contacts_api/post_contacts) y [actualización](/api/reference/contacts_api/patch_contacts) de contacto. Esto te permite asignar un contacto a un equipo a través de la API.

## 14 de diciembre de 2023

### 🛠️ Cambios

- El evento de webhook [Message Created Webhook event](/api/reference/webhooks/message_events/message_created) ahora incluye la referencia completa de `contacto`. Esto es útil para tener más información sobre el contacto sin tener que realizar una llamada adicional a la API.

## 30 de noviembre de 2023

### ✨ Novedades

- Evento de webhook [Conversati

30 de noviembre de 2023

### ✨ Novedades

- [Conversation Opened Webhook Event](/api/reference/webhooks/conversation_events/conversation_opened)
- [Conversation Closed Webhook Event](/api/reference/webhooks/conversation_events/conversation_closed)

## 7 de noviembre de 2023

### ✨ Novedades

- API de [Teams API Endpoint](/api/reference/teams_api/introduction)

## 29 de junio de 2023

### 🛠️ Cambios

- Permitir enviar [Mensajes de plantillas de múltiples variables](/api/reference/messages_api/post_send_messages#send-multi-variables-template-messages)

## 15 de junio de 2023

### ✨ Novedades

- El objeto [`MessageSendRequest`](/api/reference/object_types/message_send_request) ahora incluye un nuevo atributo: `messageStatusPayload`. Este atributo proporciona el estado del mensaje correspondiente, obtenido directamente desde la integración.
- Este atributo es útil al [obtener actualizaciones de estado para un mensaje](/api/reference/messages_api/get_message_status).
- Para fines de solución de problemas, `messageStatusPayload` también se puede obtener a través del evento de webhook [Message Status Update Webhook Event](/api/reference/webhooks/message_events/message_status_updated).

## 5 de abril de 2023

### ✨ Novedades

- Se ha agregado el atributo `assignedUser` al objeto [Contact](/api/reference/object_types/contact).
- Ahora se puede asignar usuarios a un contacto durante la creación o actualización, proporcionando el parámetro `assigned_user` con el correo electrónico del usuario (por ejemplo, `john.doe@email.com`). Asegúrate de que el correo electrónico proporcionado corresponda a un usuario confirmado en tu cuenta.
- Para desasignar un usuario de un contacto durante una actualización, incluye el parámetro `unassign_user` en el cuerpo de la solicitud y establece su valor en true. Esta acción eliminará el usuario asignado del contacto.

## 3 de marzo de 2023

### ✨ Novedades

- Snippets de código multilenguaje (`curl`, `node`, `go`, `ruby`, `php`, `python`) para todas las solicitudes.
- Sección de Notas de lanzamiento.

### 🛠️ Cambios

- [Contacto](/api/reference/object_types/contact) ahora incluye `custom_fields`.
- `custom_fields` y `tags` se pueden pasar en el cuerpo al [crear](/api/reference/contacts_api/post_contacts) o [actualizar](/api/reference/contacts_api/post_contacts) un contacto.
- El `phone_number` del [Contacto](/api/reference/object_types/contact) ya no se puede actualizar.

## 17 de enero de 2023

### ✨ Novedades

- API de [Templates API](/api/reference/template_messages_api/introduction)

### 🛠️ Cambios

- Se permite enviar [Mensajes de plantillas](/api/reference/messages_api/post_send_messages#send-template-messages)

## 11 de noviembre de 2022

### ✨ Novedades

- API de [Auth API](/api/reference/auth_api/introduction)

## 18 de octubre de 2022

### ✨ Novedades

- API de [Webhooks API](/api/reference/webhooks_api/introduction)