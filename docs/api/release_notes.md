---
sidebar_position: 4
---

# Release notes

A list of all the changes and enhancements that were introduced in our API. Use it to check whenever new endpoints are added, or changes are made.

## December 21, 2026

### ✨ What's new

- Added the [Analytics API](/api/reference/analytics_api/introduction), with the same numbers as the dashboard's Analytics tabs. [GET /analytics/conversations](/api/reference/analytics_api/get_analytics_conversations) returns new, active and closed conversations and messages received and sent. [GET /analytics/performance](/api/reference/analytics_api/get_analytics_performance) returns first response time, response time, closing time and CSAT. Both endpoints return totals for a period, an optional time series by day, week or month, and optional totals per team or agent, or per channel for conversations. The Analytics API is available on the Business Plus plan and during the trial.

## December 18, 2026

### ✨ What's new

- [POST /messages/send](/api/reference/messages_api/post_send_messages) can now send [interactive messages](/api/reference/messages_api/post_send_messages#send-interactive-messages) on WhatsApp Cloud API channels: quick-reply buttons with `type` `buttons`, a URL button with `type` `cta_url`, and a media carousel with `type` `carousel`.
- When a contact taps a quick-reply button, the [message_created](/api/reference/webhooks/message_events/message_created#button-replies) webhook and the [Message](/api/reference/object_types/message) object include `buttonReply.id`, the `id` that you set on the tapped button. WhatsApp template quick-reply taps also return `buttonReply.id`, with the payload configured on the template button.

## November 18, 2026

### ✨ What's new

- Added the `lastInboundMessageAt` and `lastMessageFrom` fields to the [Contact](/api/reference/object_types/contact) object type. `lastInboundMessageAt` is the time of the most recent message received from the contact, and `lastMessageFrom` tells who sent the latest message of the conversation: `contact` or `business`. They match the `last_inbound_message_after`, `last_inbound_message_before`, `last_message_from` and `order=last_inbound_message_at` parameters of [GET /contacts](/api/reference/contacts_api/get_contacts), so you can check the filtered results and see how long a contact has been waiting for a reply. The other endpoints and webhooks that include a contact return these fields too.

## November 17, 2026

### ✨ What's new

- [GET /contacts](/api/reference/contacts_api/get_contacts) can now search contacts by name with the new `query` parameter. The match ignores case and accents and accepts part of a word, and every word of the query must appear in the name. The query also matches the start of a WhatsApp username or of a phone number. It combines with the other filters and works with page-based and cursor pagination.

## November 16, 2026

### 🛠️ Changes

- [GET /tags](/api/reference/tags_api/get_tags) and [GET /custom_fields](/api/reference/custom_fields_api/get_custom_fields) now return `meta.total`, the total number of records. For [GET /tags](/api/reference/tags_api/get_tags) with `search`, it counts only the matching tags. The existing `meta.page` and `meta.pages` fields are unchanged.

## November 13, 2026

### ✨ What's new

- Added [GET /tags](/api/reference/tags_api/get_tags) to list the tags of your account, with an optional `search` parameter that matches part of the label, case-insensitively.
- Added [GET /custom_fields](/api/reference/custom_fields_api/get_custom_fields) to list the custom fields of your account, with their type and, for dropdown and checkbox fields, their allowed options.
- Added the [Tag](/api/reference/object_types/tag) and [Custom Field](/api/reference/object_types/custom_field) object types.

### 🛠️ Changes

- When [creating](/api/reference/contacts_api/post_contacts) or [updating](/api/reference/contacts_api/patch_contacts) a contact with tags or custom fields that don't exist, the `400 Bad Request` error now also lists up to 10 valid labels of your account under `valid_tags` or `valid_custom_fields`, closest matches first. The existing error messages are unchanged.

## November 12, 2026

### ✨ What's new

- [GET /contacts](/api/reference/contacts_api/get_contacts) can now filter and sort contacts by conversation activity. The new `conversation_state`, `last_message_from`, `last_inbound_message_after`, `last_inbound_message_before` and `assigned_user` parameters filter by open or closed state, by who sent the latest message, by when the contact last wrote, and by assigned team member (or `unassigned`). The new `order` parameter sorts by the most recent message received from the contact (`last_inbound_message_at`) instead of the conversation creation date. All of them work with page-based and cursor pagination. Requests without the new parameters behave as before.

### 🛠️ Changes

- The [GET /contacts](/api/reference/contacts_api/get_contacts) page now states the default order precisely: contacts are sorted by the creation date of their conversation, newest first.

## November 6, 2026

### 🛠️ Changes

- The `recordingStatus` field of the [Call](/api/reference/object_types/call) object type has a new value, `deleted`. A team member can now delete the recording of a call from the chat. For a deleted call, `recordingUrl`, `transcriptUrl`, `urlExpiresAt` and `mediaExpiresAt` are `null`.

## October 30, 2026

### ✨ What's new

- Added a `sender` field to the [Message](/api/reference/object_types/message#sender-object) object type, returned by [GET /contacts/:uuid/messages](/api/reference/contacts_api/get_contact_messages) and by the [message_created](/api/reference/webhooks/message_events/message_created) webhook. It tells who sent each message: the contact, a team member (`agent`), the API, a bot, an automation, a broadcast, Meta's Business AI agent or Callbell itself. For messages written by a team member, and for API messages sent with `assigned_user`, `sender.user` contains the team member's `uuid`, `name` and `email`.
- Added the [Calls API](/api/reference/calls_api/introduction) to retrieve the WhatsApp calls of your account, with temporary links to download their recordings and transcripts: [GET /calls](/api/reference/calls_api/get_calls) lists the calls created in a date range, and [GET /calls/:uuid](/api/reference/calls_api/get_call) returns a single call.
- Added [GET /contacts/:uuid/calls](/api/reference/contacts_api/get_contact_calls) endpoint to list the calls with a contact.
- Added the [Call](/api/reference/object_types/call) object type.
- Added the [`call_recording_created`](/api/reference/webhooks/call_events/call_recording_created) and [`call_transcript_created`](/api/reference/webhooks/call_events/call_transcript_created) webhook events, sent when the recording or the transcript of a call is ready to download.

### 🛠️ Changes

- For messages sent with [POST /messages/send](/api/reference/messages_api/post_send_messages), `sender.user` now names the account owner when the owner is passed explicitly as `assigned_user`. It stays `null` when no `assigned_user` is passed. Messages sent before this change keep `null` for the account owner.

## September 10, 2026

### 🛠️ Changes

- [POST /messages/send](/api/reference/messages_api/post_send_messages) now returns `402 Payment Required` with the `whatsapp_wallet_depleted_credit` [error code](/api/reference/errors#error-codes) when a template message is sent from an account whose WhatsApp credit balance is exhausted. Regular messages are not affected, and template sends resume as soon as credit is added.

## September 28, 2026

### ✨ What's new

- Webhook requests can now be signed with a secret that belongs to your webhook, sent in the new `X-Callbell-Signature` header. Verifying the signature lets your endpoint confirm that a request comes from Callbell without allow-listing IP addresses. Signing is optional: generate a secret from the Webhooks tab of the API Settings to turn it on. See [Verifying signatures](/api/reference/webhooks/signatures) for code samples in Ruby, Node and Python.

## August 7, 2026

### ✨ What's new

- [GET /contacts](/api/reference/contacts_api/get_contacts) now supports cursor pagination: every response includes a `meta.next` token that can be passed back through the new `after` parameter to fetch the next batch of contacts. This makes it possible to retrieve the complete contact list, past the 10,000-contact limit of page-based pagination.

## July 1, 2026

### ✨ What's new

- Added `note` field to the [Contact](/api/reference/object_types/contact) object type. It can now be set when [creating](/api/reference/contacts_api/post_contacts) or [updating](/api/reference/contacts_api/patch_contacts) a contact (free-text, up to 1000 characters).

## June 22, 2026

### ✨ What's new

- Added [GET /contacts/bsuid/:bsuid](/api/reference/contacts_api/get_contact_by_bsuid) endpoint to look up a contact by its WhatsApp Business Suite User ID (BSUID).
- Added `bsuid` field to the [Contact](/api/reference/object_types/contact) object type, returned for WhatsApp Cloud API contacts with a known BSUID.
- [POST /messages/send](/api/reference/messages_api/post_send_messages) now accepts a `bsuid` parameter as an alternative to `to` for identifying the recipient.

## March 3, 2026

### ✨ What's new

- Added `include_field_types` query parameter to [GET /contacts](/api/reference/contacts_api/get_contacts) and [GET /contacts/:uuid](/api/reference/contacts_api/get_contact). When set to `true`, the response includes a `customFieldsMetadata` attribute with the typed value, field type, and available options (for dropdown and checkbox fields) for each custom field.
- Custom field values are now validated based on their field type when [creating](/api/reference/contacts_api/post_contacts) or [updating](/api/reference/contacts_api/patch_contacts) contacts. Supported types: `text`, `email`, `number`, `date`, `dropdown`, `checkbox`.

## February 19, 2026

### ✨ What's new

- Added closing reason field to `conversation_closed` webhook event.

## February 10, 2026

### ✨ What's new

- Added [GET /plan](/api/reference/plan_api/get_plan) endpoint to retrieve the current account's plan details, including active users and team breakdown.

## February 6, 2026

### 🛠️ Changes

- [GET /channels](/api/reference/channels_api/get_channels) endpoint now supports `active` parameter to filter channels by their active status.

## December 22, 2025

### ✨ What's new

- Added [GET /funnels](/api/reference/funnels_api/get_funnels) endpoint to list all account's created funnels.
- Added [PUT /:id/conversation/update_funnel](/api/reference/contacts_api/put_contacts_conversation_update_funnel) that allows to change a conversation funnel

## May 20, 2025

- Added [DELETE /messages/:uuid](/api/reference/messages_api/delete_message) endpoint to delete a message by its UUID or external ID.

## February 17, 2025

- Added [DELETE /users/:uuid/status](/api/reference/users_api/delete_user_status) endpoint to unassign a custom status from a user.

### 🛠️ Changes

- Added the possibility to unassign a custom status from a user by passing `null` as the `custom_status_uuid` parameter on the [Users API](/api/reference/users_api/put_user_status).

## February 5, 2025

### ✨ What's new

- Added new field `emoji` on [CustomStatus](/api/reference/object_types/custom_status) object type.
- Added [UserCustomStatus](/api/reference/object_types/user_custom_status) information in [TeamMember](/api/reference/object_types/team_member) object type.

## January 6, 2025

### ✨ What's new

- Added new field `blocked_at` on [Contact](/api/reference/object_types/contact) object type.
- Added new fields `status`, `category` on [Template Messages](/api/reference/template_messages_api/get_templates#example-response) object type.

## December 5, 2024

### ✨ What's new

- [Custom Status API](/api/reference/custom_status_api/introduction)
- Added new endpoint to [update a user's status](/docs/api/reference/users_api/put_user_status.md), which means their availability and/or their custom status.

## November 26, 2024

### ✨ What's new

- Added a new endpoint to [create notes](/docs/api/reference/contacts_api/post_contact_conversation_create_note.md) on the conversation associated to contacts.
- [Agent Session Updated](/api/reference/webhooks/agent_events/agent_session_updated.md) webhook event to notify when an agent logs in or logs out.

## November 21, 2024

### ✨ What's new

- [MessageContext](/api/reference/object_types/message_context) and [MessageForward](/api/reference/object_types/message_forward) added as object types.
- [Message Created Webhook event](/api/reference/webhooks/message_events/message_created) now includes the `messageContext` and `messageForward` references. This is useful to have information about location messages and contact cards.

## November 19, 2024

### ✨ What's new

- [MessageReplyButton](/api/reference/object_types/message_reply_button) and [MessageInteractiveList](/api/reference/object_types/message_interactive_list) added as object types.
- [Message Created Webhook event](/api/reference/webhooks/message_events/message_created) now includes the `messageReplyButton` and `messageInteractiveList` references. This is useful to have information about location messages and contact cards.

## November 18, 2024

### ✨ What's new

- [MessageContactCard](/api/reference/object_types/message_contact_card) and [MessageLocation](/api/reference/object_types/message_location) added as object types.
- [Message Created Webhook event](/api/reference/webhooks/message_events/message_created) now includes the `messageContactCard` and `MessageLocation` references. This is useful to have information about location messages and contact cards.

## September 24, 2024

### ✨ What's new

- Added `conversationHref` to all the endpoints that return a [Contact](/api/reference/object_types/contact) object; this field links to the conversation associated with the contact on Callbell dashboard.
- The field is also present in all webhooks related to contacts, messages and conversations.
- Added a new field `conversation` to the [Send Message](/api/reference/messages_api/post_send_messages) endpoint request body. This fields allows to return the conversation in the response.

## July 30, 2024

### ✨ What's new

- [POST Send Messages now supports metadata field](/api/reference/messages_api/post_send_messages#send-message-with-metadata) to send messages with custom key-value pairs.

## July 25, 2024

### ✨ What's new

- Added code snippets for **C#**, **Java** and **Rust**

## May 15, 2024

### ✨ What's new

- [Create Contact](/api/reference/contacts_api/post_contacts), [Edit Contact](/api/reference/contacts_api/post_contacts) and [Send Message](/api/reference/messages_api/post_send_messages) endpoints now supports the `bot_status` parameter to set the status of the bot associated with a specific contact.

## March 11, 2024

### ✨ What's new

- [GET Contact Bot](/api/reference/contacts_api/get_contact_bot) endpoint to get the bot associated with a specific contact.
- [POST Contact Bot](/api/reference/contacts_api/post_contact_bot) endpoint to change the status of the bot associated with a specific contact.

## March 5, 2024

### 🛠️ Changes

- [Get Contact By Phone](/api/reference/contacts_api/get_contact_by_phone) endpoint now supports the `channel_uuid` parameter to search the contact by phone number and channel.

## February 22, 2024

### ✨ What's new

- [Team Membership Updated](/api/reference/webhooks/team_events/team_membership_updated) webhook event to notify when a team member is added or removed from a team.
- [Agent Status Updated](/api/reference/webhooks/agent_events/agent_status_updated) webhook event to notify when an agent changes their status.

## February 20, 2024

### ✨ What's new

- Added a new endpoint for listing all the [team members](/api/reference/teams_api/get_team_members) belonging to a team.

### 🛠️ Changes

- [Send Message](/api/reference/messages_api/post_send_messages) endpoint now supports an optional `fields` parameter to specify which fields to include in the response. This is useful to reduce the response size and speed up the API calls. Currently only `contact` is supported.

## February 14, 2024

### ✨ What's new

- [Create contact](/api/reference/contacts_api/post_contacts) endpoint now supports the `channel_uuid` parameter to create a contact associated with a specific channel.

## February 9, 2024

### ✨ What's new

- [Channels API](/api/reference/channels_api/introduction) to manage your Callbell Channels programmatically. Use this endpoint to list, show and update your channels.

### 🛠️ Changes

- [Send Messages](/api/reference/messages_api/post_send_messages) endpoint now supports the `channel_uuid` parameter to send a message to a specific channel.

## January 11, 2024

### ✨ What's new

- [Contact Conversation Open](/api/reference/contacts_api/post_contact_conversation_open) and [Contact Conversation Close](/api/reference/contacts_api/post_contact_conversation_close) endpoints to open and close a conversation associated to a contact.

## January 8, 2024

### ✨ What's new

Added information and examples about how to use Callbell with Zapier.

## January 4, 2024

### ✨ What's new

- [Contact messages API](/api/reference/contacts_api/get_contact_messages) to fetch all the messages of a contact. This endpoint is useful to fetch all the messages of a contact, the result is paginated and sorted by date.

## December 19, 2023

### ✨ What's new

- Added `team_uuid` to [send message requests](/api/reference/messages_api/post_send_messages) and contact [creation](/api/reference/contacts_api/post_contacts) and [update](/api/reference/contacts_api/patch_contacts) requests. This allows you to assign a contact to a team via API.

## December 14, 2023

### 🛠️ Changes

- [Message Created Webhook event](/api/reference/webhooks/message_events/message_created) now includes the whole `contact` reference. This is useful to have further information about the contact without having to perform an extra API call.

## November 30, 2023

### ✨ What's new

- [Conversation Opened Webhook Event](/api/reference/webhooks/conversation_events/conversation_opened)
- [Conversation Closed Webhook Event](/api/reference/webhooks/conversation_events/conversation_closed)

## November 7, 2023

### ✨ What's new

- [Teams API Endpoint](/api/reference/teams_api/introduction)

## June 29, 2023

### 🛠️ Changes

- Allow to send [Multi-Variables Template Messages](/api/reference/messages_api/post_send_messages#send-multi-variables-template-messages)

## June 15, 2023

### ✨ What's new

- The [`MessageSendRequest`](/api/reference/object_types/message_send_request) object now includes a new attribute: `messageStatusPayload`. This attribute provides the status payload for the corresponding message, sourced directly from the integration.
- This attribute is useful when [fetching status updates for a message](/api/reference/messages_api/get_message_status).
- For troubleshooting purposes, `messageStatusPayload` can also be accessed via the [Message Status Update Webhook Event](/api/reference/webhooks/message_events/message_status_updated).

## April 5, 2023

### ✨ What's new

- The `assignedUser` attribute has been added to the [Contact](/api/reference/object_types/contact) object
- Users can now be assigned to a contact during creation or update by providing the assigned_user parameter with a user's email (eg. `john.doe@email.com`). Ensure that the provided email corresponds to a confirmed user in your account.
- To unassign a user from a contact during an update, include the unassign_user parameter in the request body and set its value to true. This action will remove the assigned user from the contact.

## March 3, 2023

### ✨ What's new

- Multi-language code snippets (`curl`, `node`, `go`, `ruby`, `php`, `python`) for all the requests
- Release Notes section

### 🛠️ Changes

- [Contact](/api/reference/object_types/contact) now includes `custom_fields`
- `custom_fields`, `tags` can be passed in the body when [creating](/api/reference/contacts_api/post_contacts) or [creating](/api/reference/contacts_api/post_contacts) a contact
- `phone_number` of [Contact](/api/reference/object_types/contact) can't be updated anymore

## January 17, 2023

### ✨ What's new

- [Templates API](/api/reference/template_messages_api/introduction)

### 🛠️ Changes

- Allow to send [Template Messages](/api/reference/messages_api/post_send_messages#send-template-messages)

## November 11, 2022

### ✨ What's new

- [Auth API](/api/reference/auth_api/introduction)

## October 18, 2022

### ✨ What's new

- [Webhooks API](/api/reference/webhooks_api/introduction)
