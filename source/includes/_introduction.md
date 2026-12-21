# Introduction

Welcome to the KalendMe's API! You can use our API endpoints to build your next platform and skip all scheduling headaches with a simple to use integration.

You can view code examples in the dark area to the right.

# Authentication

> To test authentication works, use this code:

```shell
# With shell, you can just pass the correct header with each request
curl "https://www.kalendme.com/api/v1/users" \
  -H "Authorization: Bearer abcdef123456"
```

> Make sure to replace `abcdef123456` with your API key.

KalendMe uses API keys to allow access to the API. You can get an API key by [creating a free account](https://www.kalendme.com/signin) and then heading over to settings to create an Organization.

<aside class="warning">You will only be able to use our API with an Organization account.</aside>

KalendMe expects for the API key to be included in all API requests to the server in a header that looks like the following:

`Authorization: Bearer abcdef123456`

<aside class="notice">
  You must replace <code>abcdef123456</code> with your <a href="https://www.kalendme.com/app/settings/developer" target="_blank">API key</a>.
</aside>

# Rate Limits

> A rate-limited request returns HTTP 429 and is not processed:

```shell
curl -i "https://www.kalendme.com/api/v1/users" \
  -H "Authorization: Bearer abcdef123456"

# HTTP/2 429
```

To keep the API fast and reliable for everyone, KalendMe limits how many requests each client can make. The limits apply to every endpoint under `https://www.kalendme.com/api/v1/` and are counted per client IP address:

| Window     | Maximum requests per client IP |
| ---------- | ------------------------------ |
| 10 seconds | 800                            |
| 60 seconds | 2,400                          |

Both limits use fixed time windows and apply at the same time. A request that goes over either limit receives an HTTP `429 Too Many Requests` response and is not processed, so it is safe to retry.

<aside class="notice">
  These limits apply to <code>www.kalendme.com/api/v1</code> only. The <a href="#bulk-operations">Bulk Operations</a> endpoints hosted on <code>api.kalendme.com</code> are not covered by them.
</aside>

### Handling 429 responses

Do not rely on `Retry-After` or `X-RateLimit-*` response headers; they are not guaranteed to be present. When you receive a `429`, back off and retry using exponential backoff with jitter: wait about 1 second before the first retry, then roughly double the wait on each subsequent attempt, adding a small random delay so that parallel clients don't retry in lockstep.

### Best practices

- Spread bulk jobs (imports, syncs, migrations) over time instead of sending requests in bursts.
- When checking availability for many users, pace your requests, for example to at most ~30 requests per second sustained (the 60-second limit works out to 40 per second).
- Cache availability results briefly instead of requesting the same data repeatedly.

<aside class="warning">
  Rate limits may change. If your integration needs a higher volume, please contact support.
</aside>
