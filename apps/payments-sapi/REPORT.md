# payments-sapi migration report

From MuleSoft 4.9.0 to Apache Camel on Quarkus, 26 December 2026.

## Result

All 57 frozen tests pass on Camel (26 December 2026). They had passed twice on Mule CE 4.9.0 before being frozen, and have not changed since.

| | |
|---|---|
| Mule flows covered | 4 out of 4, see `TRACE.md` |
| YAML route files | 6 |
| DataWeave transformations translated to JSONata | 2, compared with Mule CE or the DataWeave command line |
| Java classes of the project | 0 (only the classes shared by all migrated projects) |
| Contract | OpenAPI, 1 operation, unchanged, served and enforced by Camel itself |

The cases check the amounts in cents, the invoice descriptor with accents and emoji, each status and refusal code of the processor, its outages and slowness, and the contract.

The project was redone on 26 December 2026, by your decision on errors. Camel now serves the contract itself and validates the requests; the router and the error classes written in Java are gone. The nominal answers, the calls to the processor and the business refusals are still checked exactly. For a technical error or an invalid request, the tests check that it is handled, and leave the status and the body to Camel. The four cases on unknown paths, methods and media types were removed.

## To read before going to production

These answers of the original application can hide a payment that took place. You accepted the first one on 26 December 2026; Camel reproduces them all.

| Situation | Current answer | Test |
|---|---|---|
| The first attempt times out, then the processor refuses the retry (409, 429 or another 4xx) | 422 "rejected", although the customer may have been charged | TC-041, TC-042 |
| The processor charges but gives no payment identifier | 201 with an empty identifier | TC-028 |
| The processor charges, then its answer has no known status, no amount or no content | 500, without the payment identifier in the logs | TC-029 to TC-032 |

Ask the payment provider what it answers to a repeated Idempotency-Key. If it always returns the first result, the first situation only remains for a 429 or an authentication refusal.

A processor that asks to slow down (429) or refuses the API key (401) also gives 422 "rejected", even on the first attempt. Watch the code `REJECTED_BY_PROCESSOR`, because an expired key looks like bad data from the callers.

## Workarounds

| In Mule | Replacement | To do |
|---|---|---|
| `api-gateway:autodiscovery` | nothing in the application | put the policies (quotas, client control) back in the API gateway |
| `secure-properties` and its module | environment variables or a vault | provide the API key at deployment |

Seven points have no test. Nothing from outside can make five of these expressions fail, and the other two situations cannot happen in this application.

For the tests, the HTTP connector of Mule was lowered from 1.12.2 to 1.11.3, the latest version Mule 4.9.0 accepts.

## Known differences, not covered by a test

This list was drawn up by reading the code and trying Camel alone, without comparing the two running applications.

| Situation | Mule | Camel |
|---|---|---|
| Request that breaks the contract | error body of the application | 400 with the list of faults, `{"messages": [...]}`, written by Camel; no `X-Correlation-ID` header |
| Unknown path, method or media type | error body of the application | the answer of Camel |
| Logs of an error | event with its fields | one line, `request.failed` or `request.rejected`, with the cause given by Camel |
| Log of a refused card | its own line, `payments.charge.declined` | the line `payments.charge.processed`, which holds the reason of the refusal |
| 402 answer in XML | may log the refusal before failing | 500 |
| Valid JSON followed by other characters, in a 2xx answer | probably 500 | 201 |
| Address outside `/api` | 404 page of Mule | 404 page of Quarkus |

## Production settings

| Setting | Value |
|---|---|
| `PROCESSOR_APIKEY` | **mandatory**, the application does not start without it |
| `QUARKUS_PROFILE` | `env-dev` or `env-prod`, instead of `-Denv`; sets the address of the processor and port 8081 |
| `PROCESSOR_TIMEOUTMS`, `RETRY_MAXRETRIES`, `RETRY_INTERVALMS` | 8000, 3 and 500, as in Mule |
| `camel.component.http.connectionsPerRoute` | 200 calls at once to one system; Mule sets no limit |
| JVM option `-Dstdout.encoding=UTF-8` | keeps the accents of the console logs on a machine whose default encoding is not UTF-8 |

Neither `env-dev` nor `env-prod` was started. The processor addresses they hold, `payments-processor.dev.example.com` and `payments-processor.example.com`, come from the Mule project and are placeholders. Replace them before the first start.

## What the bench did not verify

- load and response times;
- the real payment processor, which was simulated;
- the policies of the API gateway;
- HTTPS calls and certificates.

## Before opening the traffic

1. Provide the API key and the real address, then start the application with `env-dev`.
2. On the test account of the processor, charge once, then send the same Idempotency-Key again and read its answer.
3. Put the policies back in the gateway.
4. Send one request after each start, because the first one can take several seconds.

<!-- classification: written by state.py -->
## Classification

**Non-standard.** A person decides on the points below; everything else is standard.

| Stage | Criterion | Why | Decision |
|---|---|---|---|
| preflight | harmful-original | after a timeout, a 4xx other than 402 on the automatic retry (409 or 429 for example) is answered as a final 422 'rejected', although the first attempt may have charged the customer; keep this behaviour in Camel, or fix it? | accepted by maggwilly |
<!-- end of classification -->
