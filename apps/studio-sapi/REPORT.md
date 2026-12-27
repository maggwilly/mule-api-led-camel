# studio-sapi migration report

From MuleSoft 4.9.0 to Apache Camel on Quarkus. Date: 26 December 2026.

## Result

All 45 frozen tests pass on Camel (26 December 2026). They had passed twice on Mule CE 4.9.0 before being frozen, and have not changed since.

| | |
|---|---|
| Mule flows covered | 8 out of 8, see `TRACE.md` |
| YAML route files | 11 |
| DataWeave transformations translated to JSONata | 4, compared with Mule CE or the DataWeave command line |
| Java classes of the project | 0 (only the classes shared by all migrated projects) |
| Contract | OpenAPI, 5 operations, unchanged, served and enforced by Camel itself |

The tests cover the five operations (read a student, read a class, reserve, confirm, cancel), the refusals of the studio, its outages and slowness, the retries, incomplete data and the contract.

The project was redone on 26 December 2026, by your decision on errors. Camel now serves the contract itself and validates the requests; the router and the error classes written in Java are gone. The nominal answers, the calls to the studio and the business refusals are still checked exactly. For a technical error or an invalid request, the tests check that it is handled, and leave the status and the body to Camel. The four cases on unknown paths, methods and media types were removed.

## To read before going to production

Two answers of the original application mislead the caller. You chose to keep them during the migration; they should be improved afterwards.

| Situation | Current answer | Test |
|---|---|---|
| The studio refuses **our access key** | 400, as if the caller's request were wrong | TC-023 |
| The studio asks to slow down | 400, without a retry | TC-024 |

A key that expires in production will therefore look like a mistake of the callers, so monitor the code `REJECTED_BY_STUDIO`.

## Worked around, with your approval

| In Mule | Replacement | To do |
|---|---|---|
| `api-gateway:autodiscovery` | nothing in the application | put the policies (quotas, client control) back in the API gateway |
| `secure-properties` and its module | environment variables or a vault | provide the secrets at deployment |

You also accepted 9 points without a test. Nothing from outside can make 6 of these expressions fail, and 2 of the situations cannot happen in this application. The last one is a branch I had declared never reached, which was wrong. For an outage (5xx answer), Mule goes through the error handling twice, and the second pass takes this branch. The outage tests therefore exercise it, with the same result on Mule and on Camel.

For the tests, the HTTP connector of Mule was lowered from 1.12.2 to 1.11.3, the latest version Mule 4.9.0 accepts.

## Known differences, not covered by a test

Your final approval also covers this list. It was drawn up by reading the code, without comparing the two running applications.

| Situation | Mule | Camel |
|---|---|---|
| Request that breaks the contract | error body of the application | 400 with the list of faults, `{"messages": [...]}`, written by Camel; no `X-Correlation-ID` header |
| Unknown path, method or media type | error body of the application | the answer of Camel |
| Logs of an error | event with its fields | one line, `request.failed` or `request.rejected`, with the cause given by Camel |
| The studio answers a JSON object without announcing JSON | 500, from reading the code | reads it |
| A failed attempt | one error line when no answer arrives | one line at the end, once every attempt has failed |
| Successful cancellation (204) | may send a `Content-Type` | sends none |
| Layout of the JSON | indented | compact |
| Address outside `/api` | 404 page of Mule | 404 page of Quarkus |

Adjust the alerts that read the logs: the texts have changed.

## Production settings

| Setting | Value |
|---|---|
| `STUDIO_APIKEY` | **mandatory**: the application does not start without it |
| `QUARKUS_PROFILE` | `env-dev` or `env-prod`, instead of `-Denv` |
| `STUDIO_HOST`, `STUDIO_PORT`, `STUDIO_PROTOCOL`, `STUDIO_BASEPATH` | to check: the addresses taken from Mule are examples (`example.com`) |
| `STUDIO_TIMEOUTMS`, `RETRY_MAXRETRIES`, `RETRY_INTERVALMS` | 5000, 3 and 500, as in Mule |
| `camel.component.http.connectionsPerRoute` | 200 calls at once to one system; Mule sets no limit |
| Listening port | 8083 locally, 8081 with the `env-dev` and `env-prod` profiles |

The `env-dev` profile was only tried with local addresses. `env-prod` was not started.

## What the bench did not verify

- load and response times;
- the real studio system, which was simulated;
- the policies of the API gateway;
- HTTPS calls and certificates;
- repeated headers and addresses that end with `/`.

## Before opening the traffic

1. Provide the key and the real address, then start the application with `env-dev`.
2. Replay a reservation, its confirmation and a cancellation with the real acceptance studio.
3. Put the policies back in the gateway.
4. Adjust the alerts that read the logs.

<!-- classification: written by state.py -->
## Classification

**Non-standard.** A person decides on the points below; everything else is standard.

| Stage | Criterion | Why | Decision |
|---|---|---|---|
| parity | harmful-original | after a timeout on the confirmation of a reservation, a 409 on the automatic retry is reported as final although the first attempt may have confirmed it: a customer who paid and holds the seat is told that the reservation expired, and is listed for a refund; found by a later review; keep this behaviour in Camel, or fix it? | accepted by maggwilly |
<!-- end of classification -->
