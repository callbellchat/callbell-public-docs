---
title: GET /analytics/conversations
sidebar_position: 2
---

import RequestTabs from "@site/src/components/Requests/RequestTabs"

# GET /analytics/conversations

Get the conversation volume of your account for a period: new, active and closed conversations, and messages received and sent. The numbers are the same as in the **Conversations** tab of the dashboard's Analytics.

Read the [introduction](./introduction.md) for the period, timezone, filter and rate limit rules.

### Required Parameters

| Parameter | Type   | Description                                                                                                                                                                                  |
| :-------- | :----- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `from`    | String | Start of the period (ISO 8601, e.g. `2026-11-01` or `2026-11-01T08:00:00Z`). A date without a time starts at midnight in `timezone`.                                                         |
| `to`      | String | End of the period (ISO 8601, e.g. `2026-11-30` or `2026-11-30T18:00:00Z`). A date without a time includes the whole day. With a date-time, the period ends at that time. At most 367 days after `from`.         |

:::caution
Encode the `+` sign of a time zone offset as `%2B` in the URL (e.g. `2026-11-30T18:00:00%2B01:00`), otherwise it is read as a space and the request fails. You can also send the dates in UTC with the `Z` suffix.
:::

### Optional Parameters

| Parameter      | Type   | Description                                                                                                                                                  |
| :------------- | :----- | :----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `timezone`     | String | IANA time zone name (e.g. `Europe/Rome`) that sets where days, weeks and months start. Defaults to the timezone of your business hours, otherwise UTC.        |
| `granularity`  | String | `day`, `week` or `month`. Adds a `series` array with one bucket per day, week or month.                                                                      |
| `group_by`     | String | `team`, `channel` or `agent`. Adds a `groups` array with the period's totals for each team, channel or agent.                                                |
| `team_uuid`    | String | Comma-separated team UUIDs, up to 100. Only conversations of these teams count.                                                                              |
| `channel_uuid` | String | Comma-separated channel UUIDs, up to 100. Only conversations on these channels count.                                                                        |
| `agent`        | String | Comma-separated member emails, up to 100, or `unassigned`. Only conversations assigned to these members, or to nobody, count.                                |

### Example Request

<RequestTabs endpoint='analytics_api' request="get_analytics_conversations"/>

### Response

| Parameter               | Type     | Description                                                                                                                                       |
| :---------------------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| `analytics.period`      | Object   | The period used: `from` and `to` (the end, not included) as ISO 8601 date-times in `timezone`, `timezone` and `granularity` (`null` when not sent). |
| `analytics.filters`     | Object   | The filters used: `teams`, `channels` and `agents`. See [Filter and group objects](#filter-and-group-objects).                                     |
| `analytics.groupBy`     | String   | The `group_by` value, or `null`.                                                                                                                  |
| `analytics.generatedAt` | String   | When the numbers were computed (ISO 8601). Results are cached for up to 5 minutes, or 1 hour for periods that ended more than 24 hours ago.        |
| `analytics.totals`      | Object   | The [counts](#counts) for the whole period.                                                                                                      |
| `analytics.series`      | Object[] | Only with `granularity`. One bucket per day, week or month, with `start` (ISO 8601 date-time in `timezone`) and the [counts](#counts) of the bucket. |
| `analytics.groups`      | Object[] | Only with `group_by`. One entry per team, channel or agent. See [Groups](#groups).                                                                |

### Counts

| Field                 | Type    | Description                                                                                                                                                       |
| :-------------------- | :------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `newConversations`    | Integer | Conversations created in the period.                                                                                                                              |
| `newInbound`          | Integer | New conversations in which the contact sent the first message.                                                                                                    |
| `newOutbound`         | Integer | New conversations in which your account sent the first message.                                                                                                   |
| `activeConversations` | Integer | Conversations that received or sent at least one message, counted once **for each day** they had a message. See [Active conversations](#active-conversations). |
| `activeInbound`       | Integer | Active conversations in which the contact sent the first message of the day.                                                                                      |
| `activeOutbound`      | Integer | Active conversations in which your account sent the first message of the day.                                                                                     |
| `closedConversations` | Integer | Conversations closed in the period. A conversation closed twice counts once, and a conversation that was reopened and is still open doesn't count.                |
| `messagesReceived`    | Integer | Messages received from contacts.                                                                                                                                  |
| `messagesSent`        | Integer | Messages sent to contacts, by team members, bots, AI agents, broadcasts and the API.                                                                              |

#### Active conversations

A conversation counts in `activeConversations` once for each day on which it had a message. A conversation with messages on 3 days of one week counts 3 times in that week's total. So `activeConversations` is not the number of distinct conversations.

`activeInbound` and `activeOutbound` are computed from the messages, not from the same data as `activeConversations`. Their sum can differ slightly from `activeConversations`.

### Groups

Each entry of `groups` has a `team`, `channel` or `agent` object (see [Filter and group objects](#filter-and-group-objects)) and these counts for the period: `newConversations`, `activeConversations`, `closedConversations`, `messagesReceived` and `messagesSent`. Groups have no inbound and outbound split. They are sorted by `newConversations`, largest first.

- **`group_by=team`** lists the teams that had conversations in the period. Conversations without a team count under your default team. Messages count for the conversation's team when the message was sent or received.
- **`group_by=channel`** lists the channels that had conversations in the period.
- **`group_by=agent`** lists every member of your account, with zeros for members without conversations, and one group with `"agent": null` for conversations that are not assigned to anyone. When you send `agent`, it lists only those members, and the `null` group only if you sent `unassigned`. Members who left your account still appear when they had conversations in the period.

With `group_by=agent`, the message counts follow these rules:

- `messagesSent` counts the messages the member wrote.
- `messagesReceived` counts the messages that arrived while the conversation was assigned to the member.
- Messages sent by bots, AI agents, broadcasts and the API count in the `"agent": null` group, even when the conversation is assigned to a member.

A team, channel or user that was deleted counts in one group with `null` in place of the team, channel or agent.

### Filter and group objects

| Object  | Fields                                                                                    |
| :------ | :---------------------------------------------------------------------------------------- |
| Team    | `uuid` and `name`.                                                                        |
| Channel | `uuid`, `title` and `type` (e.g. `whatsapp`).                                             |
| Agent   | `email`, `name` and `uuid`. `null` stands for conversations not assigned to anyone.       |

### Example Response

```json title=response.json
{
  "analytics": {
    "period": {
      "from": "2026-11-01T00:00:00+01:00",
      "to": "2026-12-01T00:00:00+01:00",
      "timezone": "Europe/Rome",
      "granularity": "week"
    },
    "filters": {
      "teams": [],
      "channels": [],
      "agents": []
    },
    "groupBy": "team",
    "generatedAt": "2026-12-01T09:15:02Z",
    "totals": {
      "newConversations": 1240,
      "newInbound": 1102,
      "newOutbound": 138,
      "activeConversations": 3410,
      "activeInbound": 2980,
      "activeOutbound": 441,
      "closedConversations": 1185,
      "messagesReceived": 8020,
      "messagesSent": 9311
    },
    "series": [
      {
        "start": "2026-10-26T00:00:00+01:00",
        "newConversations": 42,
        "newInbound": 38,
        "newOutbound": 4,
        "activeConversations": 118,
        "activeInbound": 104,
        "activeOutbound": 15,
        "closedConversations": 35,
        "messagesReceived": 270,
        "messagesSent": 311
      },
      {
        "start": "2026-11-02T00:00:00+01:00",
        "newConversations": 290,
        "newInbound": 258,
        "newOutbound": 32,
        "activeConversations": 805,
        "activeInbound": 702,
        "activeOutbound": 105,
        "closedConversations": 281,
        "messagesReceived": 1890,
        "messagesSent": 2175
      },
      {
        "start": "2026-11-09T00:00:00+01:00",
        "newConversations": 301,
        "newInbound": 268,
        "newOutbound": 33,
        "activeConversations": 822,
        "activeInbound": 718,
        "activeOutbound": 107,
        "closedConversations": 290,
        "messagesReceived": 1932,
        "messagesSent": 2240
      },
      {
        "start": "2026-11-16T00:00:00+01:00",
        "newConversations": 284,
        "newInbound": 252,
        "newOutbound": 32,
        "activeConversations": 790,
        "activeInbound": 690,
        "activeOutbound": 102,
        "closedConversations": 275,
        "messagesReceived": 1850,
        "messagesSent": 2130
      },
      {
        "start": "2026-11-23T00:00:00+01:00",
        "newConversations": 279,
        "newInbound": 247,
        "newOutbound": 32,
        "activeConversations": 770,
        "activeInbound": 672,
        "activeOutbound": 100,
        "closedConversations": 262,
        "messagesReceived": 1818,
        "messagesSent": 2101
      },
      {
        "start": "2026-11-30T00:00:00+01:00",
        "newConversations": 44,
        "newInbound": 39,
        "newOutbound": 5,
        "activeConversations": 105,
        "activeInbound": 94,
        "activeOutbound": 12,
        "closedConversations": 42,
        "messagesReceived": 260,
        "messagesSent": 354
      }
    ],
    "groups": [
      {
        "team": {
          "uuid": "0c4d2a9f8b7e4f1a9d3c6b5a4e3f2d1c",
          "name": "Inbox"
        },
        "newConversations": 630,
        "activeConversations": 1710,
        "closedConversations": 595,
        "messagesReceived": 3920,
        "messagesSent": 4511
      },
      {
        "team": {
          "uuid": "8b0c3e1f2a4d4c6b9e7f5a3d1c2b4e6f",
          "name": "Sales"
        },
        "newConversations": 610,
        "activeConversations": 1700,
        "closedConversations": 590,
        "messagesReceived": 4100,
        "messagesSent": 4800
      }
    ]
  }
}
```

The weeks start on Monday, so the first bucket starts on Monday 26 October and covers only 1 November, the first day of the period. The last bucket covers only 30 November.

### Errors

The request returns `400 Bad Request` when a parameter is missing or not valid, or when a team, channel or agent doesn't belong to your account. The message names the parameter:

```json title=response.json
{
  "error": "team_uuid 'f3a1c9e2' is not a team of this account"
}
```

Other messages include `from is required`, `to must be at most 367 days after from`, `timezone must be an IANA time zone name, for example Europe/Rome` and `group_by must be one of: team, channel, agent`.

The endpoint can also return `403 Forbidden` on plans without the Analytics API, `429 Too Many Requests` and `503 Service Unavailable`. See the [introduction](./introduction.md#errors).
