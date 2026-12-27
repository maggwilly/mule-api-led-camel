# student-app-xapi migration report

From MuleSoft 4.9.0 to Apache Camel on Quarkus, 26 December 2026.

## Result

All 50 frozen tests pass on Camel (26 December 2026). They had passed twice on Mule CE 4.9.0 before being frozen, and have not changed since.

| | |
|---|---|
| Mule flows covered | 4 out of 4, see `TRACE.md` |
| YAML route files | 4 |
| DataWeave transformations translated to JSONata | 3, compared with Mule CE or the DataWeave command line |
| Java classes of the project | 0 (only the classes shared by all migrated projects) |
| Contract | OpenAPI, 1 operation, unchanged, served and enforced by Camel itself |

The cases follow the student's screen: the confirmation, the amounts written the Brazilian way, the text of each refusal. They also cover the outages of the enrolment API, its slowness, its unusual answers and the requests that break the contract. For these errors the tests check that they are handled, and leave the status and the body to Camel.

## To read before going to production

You accepted the first two behaviours on 26 December 2026. Camel reproduces all of them.

| Situation | What the student sees | Test |
|---|---|---|
| The first attempt times out, then the retry is refused | the refusal, "class full" for example, although the first attempt may have enrolled and charged them | TC-037, TC-038 |
| The enrolment succeeds, but its answer has no amount, is empty or is cut | "something went wrong, try again" (500), although they are enrolled and charged | TC-029 to TC-032 |
| A refusal comes without a body, or as an HTML page | the same "something went wrong", instead of the status of the refusal | TC-026, TC-027 |

Both the retry and the message of the 503 ("you will not be charged twice") rely on the Idempotency-Key. Check that the mobile app keeps the same key when the student tries again. The contract says one key "per tap on the button", which would allow a second charge.

The application trusts the `X-Student-Id` header, as in Mule. It must only be reachable through the gateway that checks the student's token and sets this header.

## Workarounds

| In Mule | Replacement | To do |
|---|---|---|
| `api-gateway:autodiscovery` | nothing in the application | put the policies (token, quotas, client control) back in the API gateway |
| `secure-properties` and its module | environment variables or a vault | provide the client secret at deployment |

Six points have no test. Nothing from outside can make four of these expressions fail, and the other two situations cannot happen in this application.

For the tests, the HTTP connector of Mule was lowered from 1.12.2 to 1.11.3, the latest version Mule 4.9.0 accepts.

## Known differences, not covered by a test

This list was drawn up by reading the code and trying Camel alone, without comparing the two running applications.

| Situation | Mule | Camel |
|---|---|---|
| Request that breaks the contract | error body of the application | 400 with the list of faults, `{"messages": [...]}`, written by Camel; no `X-Correlation-ID` header |
| Unknown path, method or media type | error body of the application | the answer of Camel |
| Refusal whose code is a number | one of the known texts, chosen by position | the general text |
| Refusal in XML | probably its own status, with the general text | 500 |
| Logs of an error | event with its fields | one line `request.failed` with the cause given by Camel |
| Timeout | on the whole answer, probably | on the silence between two reads |
| Address outside `/api` | 404 page of Mule | 404 page of Quarkus |

## Production settings

| Setting | Value |
|---|---|
| `PAPI_CLIENTSECRET` | **mandatory**, the application does not start without it |
| `QUARKUS_PROFILE` | `env-dev`, `env-prod` or `env-mocks`, instead of `-Denv`; sets the address of the enrolment API, the client identifier and port 8081 |
| `PAPI_TIMEOUTMS`, `RETRY_MAXRETRIES`, `RETRY_INTERVALMS` | 30000, 1 and 300, as in Mule |
| `camel.component.http.connectionsPerRoute` | 200 calls at once to the enrolment API; Mule sets no limit |
| JVM option `-Dstdout.encoding=UTF-8` | keeps the accents of the console logs on a machine whose default encoding is not UTF-8 |

None of these profiles was started. The addresses of `env-dev` and `env-prod` end in `example.com`: they come from the Mule project and are placeholders to replace before the first start.

## What the bench did not verify

- load and response times;
- the real enrolment API, which was simulated, even though `enrollment-papi` is migrated too;
- the token check and the policies of the API gateway;
- HTTPS calls and certificates.

## Before opening the traffic

1. Provide the client secret and the real address, then start the application with `env-dev`.
2. Run one enrolment through the five migrated applications together.
3. Put the policies back in the gateway, and check that nobody can call the application without going through it.
4. Send one request after each start, because the first one can take several seconds.

<!-- classification: written by state.py -->
## Classification

**Non-standard.** A person decides on the points below; everything else is standard.

| Stage | Criterion | Why | Decision |
|---|---|---|---|
| preflight | harmful-original | after a timeout, the enrolment is sent again and a 4xx on this second attempt is taken as final: the student can be told that the class is full or already started although the first attempt charged them; keep this behaviour in Camel, or fix it? | accepted by maggwilly |
| cases | harmful-original | when the Process API confirms an enrolment but its answer has no amount, is empty or is cut, the student is enrolled and charged but reads 'something went wrong, try again' (500), and may enrol again with a new key; keep this behaviour in Camel, or fix it? | accepted by maggwilly |
<!-- end of classification -->
