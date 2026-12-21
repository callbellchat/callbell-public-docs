---
title: GET /analytics/performance
sidebar_position: 3
---

import RequestTabs from "@site/src/components/Requests/RequestTabs"

# GET /analytics/performance

Get the performance of your team for a period: first response time, response time, closing time and CSAT, overall, per agent or per team. The numbers are the same as in the **Performance** tab of the dashboard's Analytics.

Read the [introduction](./introduction.md) for the period, timezone, filter and rate limit rules.

### Required Parameters

| Parameter | Type   | Description                                                                                                                                                                          |
| :-------- | :----- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `from`    | String | Start of the period (ISO 8601, e.g. `2026-11-01` or `2026-11-01T08:00:00Z`). A date without a time starts at midnight in `timezone`.                                                 |
| `to`      | String | End of the period (ISO 8601, e.g. `2026-11-30` or `2026-11-30T18:00:00Z`). A date without a time includes the whole day. With a date-time, the period ends at that time. At most 367 days after `from`. |

:::caution
Encode the `+` sign of a time zone offset as `%2B` in the URL (e.g. `2026-11-30T18:00:00%2B01:00`), otherwise it is read as a space and the request fails. You can also send the dates in UTC with the `Z` suffix.
:::

### Optional Parameters

| Parameter        | Type    | Description                                                                                                                                           |
| :--------------- | :------ | :---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `timezone`       | String  | IANA time zone name (e.g. `Europe/Madrid`) that sets where days, weeks and months start. Defaults to the timezone of your business hours, otherwise UTC. |
| `granularity`    | String  | `day`, `week` or `month`. Adds a `series` array with one bucket per day, week or month.                                                               |
| `group_by`       | String  | `team` or `agent`. Adds a `groups` array with the period's figures for each team or agent.                                                            |
| `business_hours` | Boolean | `true` to count only the time inside your business hours in the three durations. Defaults to `false`. See [Business hours](#business-hours).          |
| `team_uuid`      | String  | Comma-separated team UUIDs, up to 100. Only conversations of these teams count.                                                                       |
| `channel_uuid`   | String  | Comma-separated channel UUIDs, up to 100. Only conversations on these channels count. CSAT is then not available, see [CSAT](#csat).                  |
| `agent`          | String  | Comma-separated member emails, up to 100, or `unassigned`. Only conversations assigned to these members, or to nobody, count.                         |

### Example Request

<RequestTabs endpoint='analytics_api' request="get_analytics_performance"/>

### Response

| Parameter               | Type     | Description                                                                                                                                                                                                         |
| :---------------------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `analytics.period`      | Object   | The period used: `from` and `to` (the end, not included) as ISO 8601 date-times in `timezone`, `timezone`, `granularity` (`null` when not sent) and `businessHours`.                                                  |
| `analytics.filters`     | Object   | The filters used: `teams`, `channels` and `agents`, as on [GET /analytics/conversations](./get_analytics_conversations.md#filter-and-group-objects).                                                                |
| `analytics.groupBy`     | String   | The `group_by` value, or `null`.                                                                                                                                                                                    |
| `analytics.generatedAt` | String   | When the numbers were computed (ISO 8601). Results are cached for up to 5 minutes, or 1 hour for periods that ended more than 24 hours ago.                                                                          |
| `analytics.notes`       | String[] | Notes about the result, for example when CSAT is not available. Empty when there is nothing to note.                                                                                                                |
| `analytics.totals`      | Object   | The [figures](#figures) for the whole period.                                                                                                                                                                       |
| `analytics.series`      | Object[] | Only with `granularity`. One bucket per day, week or month, with `start` (ISO 8601 date-time in `timezone`), `firstResponseTime`, `responseTime`, `closingTime` and `csat`. A bucket without data has `null` values. |
| `analytics.groups`      | Object[] | Only with `group_by`. One entry per team or agent. See [Groups](#groups).                                                                                                                                           |

### Figures

All durations are averages in whole seconds. A duration is `null` when there were no samples in the period.

| Field                 | Type    | Description                                                                                                                                                                                         |
| :-------------------- | :------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `firstResponseTime`   | Integer | The average time it takes to respond to a customer's initial question or request. It only takes into consideration the first response after a conversation is opened or reopened.                   |
| `firstResponseCount`  | Integer | The number of first responses that `firstResponseTime` is based on.                                                                                                                                 |
| `responseTime`        | Integer | The average time it takes to respond to the customer's last message. It shows you how long, on average, conversations remain pending (waiting for a reply). It counts every reply, not only the first. |
| `responseCount`       | Integer | The number of replies that `responseTime` is based on.                                                                                                                                              |
| `closingTime`         | Integer | How long a chat remains open until it is closed. It represents the resolution time.                                                                                                                 |
| `closingCount`        | Integer | The number of closed conversations that `closingTime` is based on.                                                                                                                                  |
| `closedConversations` | Integer | Conversations closed in the period, as on [GET /analytics/conversations](./get_analytics_conversations.md#counts).                                                                                  |
| `csat`                | Object  | The CSAT survey answers recorded in the period. See [CSAT](#csat).                                                                                                                                  |

Use the `…Count` fields to judge an average: an agent with one reply has an average that says little.

The time series has only the durations and `csat`, without the `…Count` fields and `closedConversations`.

### CSAT

| Field        | Type    | Description                                                                                         |
| :----------- | :------ | :-------------------------------------------------------------------------------------------------- |
| `score`      | Number  | The percentage of promoters among all answers, with one decimal. `null` when there are no answers.   |
| `responses`  | Integer | The number of answered surveys: the sum of `promoters`, `neutrals` and `detractors`.                |
| `promoters`  | Integer | Positive answers.                                                                                   |
| `neutrals`   | Integer | Neutral answers.                                                                                    |
| `detractors` | Integer | Negative answers.                                                                                   |

The surveys are sent from automations or in the bot flow. Without `channel_uuid`, `csat` in `totals` is always an object, with zeros when there were no answers. In `series` and `groups`, `csat` is `null` when there were no answers.

:::caution
CSAT cannot be filtered by channel. When you send `channel_uuid`, `csat` is `null` everywhere in the response, and `notes` contains `"CSAT cannot be filtered by channel; csat is null"`.
:::

### Business hours

With `business_hours=true`, the three durations count only the time inside your account's business hours, and `period.businessHours` is `true`. The other figures don't change.

- Your account must have business hours configured, otherwise the request returns `400 Bad Request`.
- The durations use your **current** business hours for the whole period. If you changed your business hours during the period, the old schedule is not used.

### Groups

Each entry of `groups` has a `team` or `agent` object (as on [GET /analytics/conversations](./get_analytics_conversations.md#filter-and-group-objects)) and the same [figures](#figures) as `totals`. Groups are sorted by `closedConversations`, largest first. A group without samples has `null` durations, zero counts and `"csat": null`.

- **`group_by=team`** lists every team of your account, or only the teams in `team_uuid`. Conversations without a team count under your default team.
- **`group_by=agent`** lists every member of your account and one group with `"agent": null` for figures that are not attributed to a member. When you send `agent`, it lists only those members, and the `null` group only if you sent `unassigned`.

With `group_by=agent`:

- First response and response times count for the member who wrote the reply.
- CSAT answers count for the member the conversation was assigned to.

### Example Response

```json title=response.json
{
  "analytics": {
    "period": {
      "from": "2026-11-24T00:00:00+01:00",
      "to": "2026-11-28T00:00:00+01:00",
      "timezone": "Europe/Madrid",
      "granularity": "day",
      "businessHours": true
    },
    "filters": {
      "teams": [],
      "channels": [],
      "agents": []
    },
    "groupBy": "agent",
    "generatedAt": "2026-11-28T09:15:02Z",
    "notes": [],
    "totals": {
      "firstResponseTime": 313,
      "firstResponseCount": 840,
      "responseTime": 205,
      "responseCount": 5120,
      "closingTime": 14281,
      "closingCount": 770,
      "closedConversations": 790,
      "csat": {
        "score": 86.2,
        "responses": 312,
        "promoters": 269,
        "neutrals": 25,
        "detractors": 18
      }
    },
    "series": [
      {
        "start": "2026-11-24T00:00:00+01:00",
        "firstResponseTime": 305,
        "responseTime": 198,
        "closingTime": 13950,
        "csat": {
          "score": 86.4,
          "responses": 81,
          "promoters": 70,
          "neutrals": 6,
          "detractors": 5
        }
      },
      {
        "start": "2026-11-25T00:00:00+01:00",
        "firstResponseTime": 330,
        "responseTime": 214,
        "closingTime": 14820,
        "csat": {
          "score": 85.7,
          "responses": 77,
          "promoters": 66,
          "neutrals": 7,
          "detractors": 4
        }
      },
      {
        "start": "2026-11-26T00:00:00+01:00",
        "firstResponseTime": 298,
        "responseTime": 201,
        "closingTime": 13600,
        "csat": {
          "score": 88.3,
          "responses": 77,
          "promoters": 68,
          "neutrals": 5,
          "detractors": 4
        }
      },
      {
        "start": "2026-11-27T00:00:00+01:00",
        "firstResponseTime": 320,
        "responseTime": 207,
        "closingTime": 14700,
        "csat": {
          "score": 84.4,
          "responses": 77,
          "promoters": 65,
          "neutrals": 7,
          "detractors": 5
        }
      }
    ],
    "groups": [
      {
        "agent": {
          "email": "ana@example.com",
          "name": "Ana",
          "uuid": "c41e7b2a9d3f4e8c8a1b6d5f4e3c2b1a"
        },
        "firstResponseTime": 290,
        "firstResponseCount": 450,
        "responseTime": 180,
        "responseCount": 2800,
        "closingTime": 13200,
        "closingCount": 410,
        "closedConversations": 420,
        "csat": {
          "score": 87.5,
          "responses": 160,
          "promoters": 140,
          "neutrals": 12,
          "detractors": 8
        }
      },
      {
        "agent": {
          "email": "marco@example.com",
          "name": "Marco",
          "uuid": "5d9a3c1e7f2b4a6c8e0d1f3b5a7c9e2d"
        },
        "firstResponseTime": 340,
        "firstResponseCount": 390,
        "responseTime": 235,
        "responseCount": 2320,
        "closingTime": 15800,
        "closingCount": 350,
        "closedConversations": 360,
        "csat": {
          "score": 84.9,
          "responses": 152,
          "promoters": 129,
          "neutrals": 13,
          "detractors": 10
        }
      },
      {
        "agent": null,
        "firstResponseTime": null,
        "firstResponseCount": 0,
        "responseTime": null,
        "responseCount": 0,
        "closingTime": 5400,
        "closingCount": 10,
        "closedConversations": 10,
        "csat": null
      },
      {
        "agent": {
          "email": "laura@example.com",
          "name": "Laura",
          "uuid": "e2f4a6c8b0d1e3f5a7c9b1d3f5e7a9c1"
        },
        "firstResponseTime": null,
        "firstResponseCount": 0,
        "responseTime": null,
        "responseCount": 0,
        "closingTime": null,
        "closingCount": 0,
        "closedConversations": 0,
        "csat": null
      }
    ]
  }
}
```

### Errors

The request returns `400 Bad Request` when a parameter is missing or not valid, or when a team, channel or agent doesn't belong to your account. The message names the parameter:

```json title=response.json
{
  "error": "business_hours requires business hours to be configured on the account"
}
```

Other messages include `from is required`, `agent 'someone@example.com' is not a member of this account`, `group_by must be one of: team, agent` and `business_hours must be one of: true, false`.

The endpoint can also return `403 Forbidden` on plans without the Analytics API, `429 Too Many Requests` and `503 Service Unavailable`. See the [introduction](./introduction.md#errors).
