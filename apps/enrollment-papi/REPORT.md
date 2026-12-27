# enrollment-papi migration report

From MuleSoft 4.9.0 to Apache Camel on Quarkus. Date: 26 December 2026.

## Result

All 41 frozen tests pass on Camel (26 December 2026). They had passed twice on Mule CE 4.9.0 before being frozen, and have not changed since.

| | |
|---|---|
| Mule flows covered | 14 out of 14, see `TRACE.md` |
| YAML route files | 17 |
| DataWeave transformations translated to JSONata | 5, compared with Mule CE or the DataWeave command line |
| Java classes of the project | 0 (only the classes shared by all migrated projects) |
| Contract | OpenAPI, 1 operation, unchanged, served and enforced by Camel itself |

The tests cover the paid enrolment, the contract, each business error, the outages and slowness of the three systems called, the retries, the release of the seat after a refused payment, and the ERP being unavailable.

The project was redone on 26 December 2026, by your decision on errors. Camel now serves the contract itself and validates the requests; the router and the error classes written in Java are gone. The nominal answers, the calls to the three systems and the business refusals are still checked exactly. For a technical error or an invalid request, the tests check that it is handled, and leave the status and the body to Camel. The four cases on unknown paths, methods and media types were removed.

## To read before going to production

### 1. A defect of the original Mule application was fixed

In `confirm-reservation`, an expression without an output format made the confirmation fail **after the client was charged**, so every paid enrolment answered 500. You chose to fix it; Camel follows the fixed behaviour.

The Mule source still has this defect. If that version runs in production, look for clients who were charged without a confirmed enrolment.

### 2. A risk of the original is kept

If Studio answers the reservation without an identifier, or with a `null` one, the client is charged, then the application answers 500. In Mule no log says that a refund is due. Camel gives the same answer and adds an error line, `enrollment.unconfirmed`, with the charge. Watch it. Tests TC-027 and TC-045 set the answer.

## Worked around, with your approval

| In Mule | Replacement | To do |
|---|---|---|
| `api-gateway:autodiscovery` | nothing in the application | put the policies (quotas, client control) back in the API gateway |
| `secure-properties` and its module | environment variables or a vault | provide the secrets at deployment |

You also accepted 14 points without a test. Ten are log or clock expressions that nothing from outside can make fail. Three `HTTP:BAD_REQUEST` errors cannot happen with the validator in place, and one `APIKIT:NOT_IMPLEMENTED` does not apply.

For the tests, the HTTP connector of Mule was lowered from 1.12.2 to 1.11.3, the latest version Mule 4.9.0 accepts.

## Known differences, not covered by a test

Your final approval also covers this list. It was drawn up by reading the code, without comparing the two running applications.

| Situation | Mule | Camel |
|---|---|---|
| Request that breaks the contract | error body of the application | 400 with the list of faults, `{"messages": [...]}`, written by Camel; no `X-Correlation-ID` header |
| Unknown path, method or media type | error body of the application | the answer of Camel |
| Logs of an error | event with its fields | one line, `request.failed` or `request.rejected`, with the cause given by Camel |
| Logs | `instant` field | `timestamp` field; level, message and correlation kept |
| A system answers without announcing JSON | probably fails | reads the answer as JSON |
| Reservation identifier of an unexpected type (object or list) | probably fails | would be written as is in the address |
| Connection cut by a system | silently resends GET and DELETE, up to three times | only the configured attempts |
| Slow answer | time limit on the whole answer | time limit on the silence between two packets |
| Address outside `/api` | 404 page of Mule | 404 page of Quarkus |

A reservation without an identifier is neither confirmed nor released. TC-045 checks the confirmation; no test covers the release after a refused payment.

## Production settings

| Setting | Value |
|---|---|
| `SAPI_CLIENTSECRET` | **mandatory**, no default value |
| `QUARKUS_PROFILE` | `env-dev` or `env-prod`, instead of `-Denv` |
| `SAPI_STUDIO_HOST`, `SAPI_PAYMENTS_HOST`, `SAPI_FINERP_HOST` and the ports | to check: the values taken from Mule are example addresses (`example.com`) |
| `SAPI_TIMEOUTMS`, `RETRY_MAXRETRIES`, `RETRY_INTERVALMS` | 15000, 2 and 300, as in Mule |
| `camel.component.http.connectionsPerRoute` | 200 calls at once to one system; Mule sets no limit |
| Listening port | 8082 locally, 8081 with the `env-dev` and `env-prod` profiles |

The `env-dev` and `env-prod` profiles **were not started**. The file `config/mocks.yaml` of Mule was not carried over.

The first request after startup takes 7 to 8 seconds. Send one before opening the traffic.

## What the bench did not verify

- load and response times;
- the real Studio, Payments and FinERP systems, which were simulated;
- the policies of the API gateway;
- HTTPS calls and certificates;
- the alerts and dashboards that read the logs.

## Before opening the traffic

1. Provide the secret and the real addresses, then start the application with `env-dev`.
2. Replay a complete enrolment with the real acceptance systems.
3. Put the policies back in the gateway.
4. Check the alerts that read the logs.
5. Look for clients charged without an enrolment in the current application.

<!-- classification: written by state.py -->
## Classification

**Non-standard.** A person decides on the points below; everything else is standard.

| Stage | Criterion | Why | Decision |
|---|---|---|---|
| parity | defect-fixed | confirm-reservation answered 500 after charging the customer; the copy was fixed, so the reference is not the original behaviour | accepted by maggwilly |
| parity | harmful-original | a reservation without an identifier charges the customer, answers 500 and logs no refund to make (TC-027, TC-045); kept as in Mule | accepted by maggwilly |
<!-- end of classification -->
