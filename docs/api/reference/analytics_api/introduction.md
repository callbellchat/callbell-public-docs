---
sidebar_position: 1
---

# Introduction

Analytics API returns the statistics of your account for a period, with the same numbers as the Analytics tabs of the Callbell dashboard:

- [GET /analytics/conversations](./get_analytics_conversations.md) returns conversation volume: new, active and closed conversations, and messages received and sent.
- [GET /analytics/performance](./get_analytics_performance.md) returns team performance: first response time, response time, closing time and CSAT.

Each endpoint returns totals for the whole period. It can also return a time series by day, week or month, and the totals of each team or agent, or of each channel for conversations.

:::info
The Analytics API is available on the **Business Plus** plan and during the trial. On other plans, the endpoints return `403 Forbidden`:

```json title=response.json
{
  "error": "the analytics API is available on the Business Plus plan"
}
```

:::

### Period and timezone

Every request needs a period, given by `from` and `to`, of at most 367 days.

- `from` is the start of the period. A date without a time (e.g. `2026-11-01`) starts at midnight in `timezone`. A date-time with an offset (e.g. `2026-11-01T08:00:00Z` or `2026-11-01T08:00:00+01:00`) is that exact time. A date-time without an offset is read in `timezone`.
- `to` is the end of the period. A date without a time includes the whole day, until midnight of the next day in `timezone`, so `from=2026-11-01&to=2026-11-30` covers all of November. With a date-time, the period ends at that time, and the time itself is not included.

`timezone` is an IANA time zone name, such as `Europe/Rome`. It sets where days, weeks and months start. When you don't send it, the endpoints use the timezone of your account's business hours, or UTC if business hours are not configured. The response always states the timezone it used.

:::caution
Encode the `+` sign of a time zone offset as `%2B` in the URL (e.g. `2026-11-30T18:00:00%2B01:00`), otherwise it is read as a space and the request fails. You can also send the dates in UTC with the `Z` suffix.
:::

### Time series

When you send `granularity` (`day`, `week` or `month`), the response includes a `series` array with one bucket for each day, week or month of the period, in `timezone`. Weeks start on Monday and months start on the 1st.

- Each bucket has a `start` date-time with the offset of `timezone`, for example `2026-11-02T00:00:00+01:00`.
- The first bucket starts at the beginning of the day, week or month that contains `from`, so it can start before `from`. The first and last buckets can cover only part of their week or month.
- Buckets in which nothing happened are included, with `0` for counts and `null` for averages.

Without `granularity`, the response has no `series` and is faster.

### Filters

Three optional filters narrow the conversations that count. Each one takes up to 100 comma-separated values:

| Parameter      | Values                                                                                                                   |
| :------------- | :----------------------------------------------------------------------------------------------------------------------- |
| `team_uuid`    | Team UUIDs, as returned by [GET /teams](/api/reference/teams_api/get_teams).                                             |
| `channel_uuid` | Channel UUIDs, as returned by [GET /channels](/api/reference/channels_api/get_channels).                                 |
| `agent`        | Emails of your account's members, or `unassigned` for conversations that are not assigned to anyone.                     |

Different filters combine with AND, and the values of one filter combine with OR. For example, `team_uuid=A,B&agent=ada@example.com` counts the conversations of team A or team B that are assigned to `ada@example.com`.

Conversations without a team count under your default team, in the `team_uuid` filter and in the per-team totals.

The response echoes the filters in `filters`, with the name of each team, channel and agent.

### Groups

When you send `group_by`, the response includes a `groups` array with the period's totals for each team, channel or agent. Groups don't have their own time series: to get the series of one team, filter by that team with `team_uuid`.

### Rate limit and cache

The analytics endpoints accept up to **30 requests per minute** for each API key. Above this limit, they return `429 Too Many Requests` with the `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` and `Retry-After` headers.

Results are cached for **5 minutes**, or for **1 hour** when the period ended more than 24 hours ago. So the numbers can be a few minutes old. The `generatedAt` field of the response tells you when they were computed.

### Errors

| Status                    | When                                                                                                                                      |
| :------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------- |
| `400 Bad Request`         | A parameter is missing or not valid, or a team, channel or agent doesn't belong to your account. The `error` message names the parameter. |
| `401 Unauthorized`        | The API key is missing or not valid.                                                                                                      |
| `403 Forbidden`           | Your plan doesn't include the Analytics API.                                                                                              |
| `429 Too Many Requests`   | You sent more than 30 requests in one minute with the same API key.                                                                       |
| `503 Service Unavailable` | The statistics could not be computed in time. Try again after the number of seconds in the `Retry-After` header.                          |

```json title=response.json
{
  "error": "analytics are temporarily unavailable, try again in a minute"
}
```
