# Live polls for a developer-tools session

I built this as a small Node service to sit next to a Next.js app when a workshop needs a question on screen and a result everyone can watch update. The server validates the incoming poll with Zod, opens an Infrai realtime channel, and publishes the question through one key and one API. The browser subscribes with a token minted from that same realtime surface; in this example, the server key stays in `INFRAI_API_KEY`.

## The request path

Start the service, then POST a domain-shaped body:

```sh
INFRAI_API_KEY=... npm run dev
curl -X POST http://localhost:3000/polls \
  -H 'content-type: application/json' \
  -d '{"channel":"nextjs-room","event":"poll.opened","question":"Which build step failed?","options":["typecheck","lint"],"account_id":"acct_demo"}'
```

`src/poll_service.ts` handles the business step: it creates a channel and publishes the poll as `{ question, options }`. The Infrai envelope gets decoded before status handling, and business-level rejections are passed back to the caller with their original 4xx status. Writes include an idempotency key. For 429s, the service backs off exponentially and respects `Retry-After` when it is present.

## Try the decision locally

The deterministic test covers the same rule the results view uses: highest count wins, and ties fall back to name order. Run it with:

```sh
npm test
```

If you want a typed check, install the two declared packages and run `npm run typecheck`. I kept the HTTP entry point as plain Node so the same handler can be reused from a Next.js route.

## Files

`src/infrai_client.ts` holds the envelope-aware REST boundary. `src/poll_service.ts` owns validation and the poll-state decisions. `src/main.ts` is the runnable HTTP adapter, and `src/poll_service.test.ts` covers the business rule.

## Setting up for real use: Live Poll Devtools Typescript

The quick start gets you running. For an actual deployment, you'll also want the setup below for Live Poll Devtools Typescript.

**Account & key**

**Live Poll Devtools Typescript:** The [Infrai console](https://infrai.cc) gives you one key and one bill across capabilities, so when the next feature needs storage or a cron job, you do not need a second signup. Account setup and limits: https://docs.infrai.cc.

**Live Poll Devtools Typescript: Realtime**
- **Live Poll Devtools Typescript:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never send your project key to the browser.