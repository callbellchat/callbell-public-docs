---
title: POST /messages/send
---

import RequestTabs from "@site/src/components/Requests/RequestTabs"

# POST /messages/send

:::caution
After 24h without a reply from the customer, it is not possible to send regular messages, you'll need to use a [Template](#send-template-messages) message, see examples below.
:::

### Required Parameters

| Parameter         | Type           | Description                                |
| :---------------- | :------------- | :----------------------------------------- |
| `from`            | String         | Channel identifier (e.g. `whatsapp`)       |
| `type`            | MessageType    | Type of message to be sent                 |
| `content`         | MessageContent | Content of the message                     |
| `channel_uuid`    | String         | The message will be sent from this channel |

:::info
Either `to` or `bsuid` must be provided. When both are provided, `to` (phone number) takes precedence as the recipient identifier.
:::

### Optional Parameters

| Parameter         | Type    | Description                                                                                     |
| :---------------- | :------ | :---------------------------------------------------------------------------------------------- |
| `to`              | String  | Phone number or platform identifier. Required if `bsuid` is not provided.                       |
| `bsuid`           | String  | WhatsApp Business Suite User ID. Required if `to` is not provided.                              |
| `template_uuid`   | String  | Unique identifier of the template message                                                       |
| `optin_contact`   | Boolean | Confirmation that the contact has opted-in for receiving messages                               |
| `template_values` | Array   | Values for multi-variable template message                                                      |
| `assigned_user`   | String  | Message will be assigned to this collaborator's email                                           |
| `team_uuid`       | String  | Message will be assigned to this team                                                           |
| `fields`          | String  | Comma-separated fields to be returned in the message. Supported values: `contact,conversation`  |
| `bot_status`      | String  | The status of the bot for this contact. Accepts either `bot_start` or `bot_end`.                |
| `metadata`        | Object  | Metadata to be attached to the message.                                                         |

:::info
When passing `bot_status` make sure that the bot is enabled in your account. Visit [bots](https://dash.callbell.eu/bots) in your Callbell account to create and enable one.

If you have a bot enabled, the default status is `bot_start` meaning that the bot will reply whenever the contact writes. If this is not the intended behavior, you can set the status to `bot_end` to stop the bot from replying to the contact. This can be useful when you want to take over the conversation manually or when you want to stop the bot from replying to the contact for any other reason.
:::

### Example Request

<RequestTabs endpoint='messages_api' request="post_messages"/>

### Response

| Parameter | Type                                                                   | Description                                                              |
| :-------- | :--------------------------------------------------------------------- | :----------------------------------------------------------------------- |
| message   | [MessageSendRequest](/api/reference/object_types/message_send_request) | The message send request. The system will initially enqueue the message. |

### Example Response

```json title=response.json
{
  "message": {
    "uuid": "adf3d1216d4c4dcd908199d6700f2381",
    "status": "enqueued"
  }
}
```

### Example Response (with `fields=contact`)

```json title=response.json
{
  "message": {
    "uuid": "adf3d1216d4c4dcd908199d6700f2381",
    "status": "enqueued",
    "contact": {
      "uuid": "c7b3d1216d4c4dcd908199d6700f2381",
      "name": "John Doe",
      "phone": "+1234567890",
      "email": "john@doe.com"
    }
  }
}
```

### Example Response (with `fields=conversation`)

```json title=response.json
{
  "message": {
    "uuid": "adf3d1216d4c4dcd908199d6700f2381",
    "status": "enqueued",
    "conversation": {
      "source": "whatsapp",
      "href": "https://dash.callbell.eu/chat/f3670b13446b412796238b1cd78899f9",
      "createdAt": "2024-09-23T20:09:10Z"
    }
  }
}
```

### Example Response (with `fields=conversation,contact`)

```json title=response.json
{
  "message": {
    "uuid": "adf3d1216d4c4dcd908199d6700f2381",
    "status": "enqueued",
    "conversation": {
      "source": "whatsapp",
      "href": "https://dash.callbell.eu/chat/f3670b13446b412796238b1cd78899f9",
      "createdAt": "2024-09-23T20:09:10Z"
    },
    "contact": {
      "uuid": "c7b3d1216d4c4dcd908199d6700f2381",
      "name": "John Doe",
      "phone": "+1234567890",
      "email": "john@doe.com"
    }
  }
}
```

## Send Message with Automatic User Assignment

It is possible to send a message via API request with an assigned user by sending their email in the `assigned_user` parameter.

:::caution
The user has to be part of your team, otherwise the assignment will not work.
:::

<RequestTabs endpoint='messages_api' request="post_messages_with_user_assignment"/>

## Send Message with Metadata

You can send a message with custom metadata by passing an object in the `metadata` parameter. This is useful for storing additional information about the message, especially when combined with the [webhooks](/api/reference/webhooks_api/introduction) feature. This metadata will be returned in the webhook events.

:::caution
Don’t store any sensitive information (bank account numbers, card details, and so on) as metadata or in the description parameter. Use it only for non-sensitive information like internal ids, references or similar.
:::

<RequestTabs endpoint='messages_api' request="post_messages_with_metadata"/>

### Metadata Limitations

The metadata object can contain up to 10 key-value pairs. The key must be a string with a maximum length of 50 characters, and the value must be a string with a maximum length of 500 characters.


## Send Message with Media Attachments

You can use the API to send **media messages** containing **images**, **documents**, **audio** and **video** messages.

Is it also possible to add a _caption_ when sending `image` attachments (see the example request below).

### Send Image Attachment Example

<RequestTabs endpoint='messages_api' request="post_messages_image"/>

### Send Image Attachment & Caption Example

<RequestTabs endpoint='messages_api' request="post_messages_image_caption"/>

### Send Document Attachment Example

<RequestTabs endpoint='messages_api' request="post_messages_document"/>

### Send Audio Attachment Example

:::info
This is only available for accounts using the official **WhatsApp Business API** integration.
:::

<RequestTabs endpoint='messages_api' request="post_messages_audio"/>

### Send Video Attachment Example

:::info
This is only available for accounts using the official **WhatsApp Business API** integration.
:::

<RequestTabs endpoint='messages_api' request="post_messages_video"/>

## Send Interactive Messages

You can send three kinds of interactive WhatsApp messages: quick-reply buttons (`buttons`), a URL button (`cta_url`) and a media carousel (`carousel`).

:::info
Interactive messages are only available on **WhatsApp Cloud API** channels. Set `channel_uuid` to a Cloud API channel, otherwise the request is rejected with `400 Bad Request`.
:::

:::caution
Interactive messages are regular messages, not templates, so WhatsApp only delivers them within 24 hours of the contact's last message. They cannot be combined with `template_uuid`.
:::

### Quick-reply Buttons

Set `type` to `buttons` to send a text with up to three buttons that the contact can tap to reply.

| Field               | Type   | Description                                                                                          |
| :------------------ | :----- | :--------------------------------------------------------------------------------------------------- |
| `content.text`      | String | Required. The message text, up to 1024 characters.                                                   |
| `content.buttons`   | Array  | Required. One to three buttons.                                                                      |
| `buttons[].title`   | String | Required. The button label, up to 20 characters. Titles must be unique within the message.          |
| `buttons[].id`      | String | Optional. Your own identifier for the button, up to 256 characters, without leading or trailing spaces. Ids must be unique within the message. |

When the contact taps a button, Callbell creates a received message whose text is the button title. Its [message_created](/api/reference/webhooks/message_events/message_created) webhook includes `buttonReply.id` with the `id` of the tapped button, so your integration can tell which button was tapped without matching titles. If you leave out `id`, Callbell generates one, so set your own `id` whenever you need to recognize the button.

<RequestTabs endpoint='messages_api' request="post_messages_buttons"/>

### URL Button

Set `type` to `cta_url` to send a text with one button that opens a web page.

| Field                  | Type   | Description                                                                |
| :--------------------- | :----- | :------------------------------------------------------------------------- |
| `content.text`         | String | Required. The message text, up to 1024 characters.                        |
| `content.button.title` | String | Required. The button label, up to 20 characters.                           |
| `content.button.url`   | String | Required. The `http` or `https` URL that the button opens.                 |
| `content.header`       | String | Optional. A text header shown above the message, up to 60 characters.     |
| `content.footer`       | String | Optional. A text footer shown below the message, up to 60 characters.     |

Tapping a URL button opens the page in the contact's browser and does not send a reply, so no webhook is sent for the tap.

<RequestTabs endpoint='messages_api' request="post_messages_cta_url"/>

### Carousel

Set `type` to `carousel` to send a text followed by cards that the contact can scroll horizontally. Each card has an image or a video, an optional text and its own buttons.

| Field                   | Type   | Description                                                                                                  |
| :---------------------- | :----- | :----------------------------------------------------------------------------------------------------------- |
| `content.text`          | String | Required. The text shown above the cards, up to 1024 characters.                                             |
| `content.cards`         | Array  | Required. Two to ten cards.                                                                                  |
| `cards[].media.type`    | String | Required. `image` or `video`.                                                                                |
| `cards[].media.url`     | String | Required. The `http` or `https` URL of the image or video.                                                   |
| `cards[].text`          | String | Optional. The card text, up to 160 characters and at most two line breaks.                                   |
| `cards[].buttons`       | Array  | Quick-reply buttons of the card, each with a `title` of up to 20 characters and an optional `id` of up to 256 characters. Button ids must be unique within a card. |
| `cards[].button`        | Object | A URL button of the card, with a `title` of up to 20 characters and a `url`.                                 |

Each card needs either `buttons` or `button`, not both. Every card of a carousel must use the same kind of button, and when the cards use quick-reply buttons, every card must have the same number of buttons.

When the contact taps a quick-reply button on a card, the [message_created](/api/reference/webhooks/message_events/message_created) webhook includes `buttonReply.id` with the `id` of the tapped button, in the same way as for quick-reply buttons. Use ids that identify both the card and the button, for example `add:SKU-123:1`, because two cards can have buttons with the same title.

<RequestTabs endpoint='messages_api' request="post_messages_carousel"/>

## Send Template Messages

You can use the API to send an approved [Template](/api/reference/object_types/template) Message.

:::info
This is only available for accounts using the official **WhatsApp Business API** integration.
:::

:::caution
In order to send template messages `template_uuid` and `optin_contact` **must** be present in the payload.
:::

<RequestTabs endpoint='messages_api' request="post_messages_template"/>

In this context `text` refers to the placeholder of the template message, for example let's say you have a template message like this:

```bash title=template_example
Hello {{1}}, this is a template message example
```

The placeholder replacement will be done with the value passed in the payload, so in this case it will be the following:

```bash title=template_example
Hello John Doe, this is a template message example
```

## WhatsApp Credit and Template Messages

:::info
This only concerns channels using the official **WhatsApp Business API** integration. **QR code** channels are not billed through the WhatsApp credit balance, so sends through them are never rejected for this reason.
:::

Outbound template messages are paid WhatsApp conversations. If your WhatsApp Business API conversations are billed through your Callbell WhatsApp credit balance and that balance runs out, template sends are rejected with `402 Payment Required`:

```json title=response.json
{
  "error": "Your WhatsApp wallet is out of credit. Add credit to your wallet to keep sending outbound WhatsApp template messages.",
  "code": "whatsapp_wallet_depleted_credit"
}
```

The request is rejected before anything is created: no message is enqueued, no [MessageSendRequest](/api/reference/object_types/message_send_request) is returned, and no conversation is opened.

Only template sends on WhatsApp Business API channels are affected. Regular messages sent inside an open messaging window, and anything sent through a QR code channel, are delivered as usual while the balance is empty.

Retrying the same payload keeps failing until credit is added, so branch on the `code` attribute instead of retrying blindly. Add credit from [Billing > WhatsApp wallet](https://dash.callbell.eu/settings/billing?tab=whatsapp_wallet) in your Callbell account; sends resume as soon as the balance is topped up.

## Send Multi-variables Template Messages

You can use the API to send an approved [Template](/api/reference/object_types/template) Message.

:::info
This is only available for accounts using the official **WhatsApp Business API** integration.
:::

:::caution
In order to send template messages `template_uuid` and `optin_contact` **must** be present in the payload.
:::

<RequestTabs endpoint='messages_api' request="post_multi_variable_messages_template"/>

In this context `template_values` refers to the placeholders of the template message, for example let's say you have a template message like this:

```bash title=template_example
Hello {{1}}, this is a template {{2}} example. {{3}}!
```

The placeholders replacements will be done with the values passed in the payload inside an array, so in this case it will be the following:

```bash title=template_example
Hello Jack, this is a template message example. Cheers!
```

:::info
When `template_values` are valid, the values inside `content` will be ignored, since it is used for template messages with only one variable.
:::

## Send Template Messages with Media Attachments

You can use the API to send an approved [Template](/api/reference/object_types/template) Message

:::info
This is only available for accounts using the official **WhatsApp Business API** integration.
:::

:::caution
In order to send template messages `template_uuid` and `optin_contact` must be present in the payload.
:::

If you have media template messages approved, you can send them by including a valid `url` of the media

### Send Image Attachment

<RequestTabs endpoint='messages_api' request="post_messages_template_image"/>

### Send Document Attachment

<RequestTabs endpoint='messages_api' request="post_messages_template_document"/>

### Send Video Attachment

<RequestTabs endpoint='messages_api' request="post_messages_template_video"/>

:::info
Use the [Templates API](/api/reference/template_messages_api/introduction) to the get the `template_uuid`s your templates.
:::
