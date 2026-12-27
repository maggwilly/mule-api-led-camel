# finerp-sapi migration report

From MuleSoft 4.9.0 to Apache Camel on Quarkus, 26 December 2026.

## Result

All 45 frozen tests pass on Camel (26 December 2026). They had passed twice on Mule CE 4.9.0 before being frozen, and have not changed since.

| | |
|---|---|
| Mule flows covered | 4 out of 4, see `TRACE.md` |
| YAML route files | 6 |
| DataWeave transformations translated to JSONata | 2, compared with Mule CE or the DataWeave command line |
| Java classes of the project | 0 (only the classes shared by all migrated projects) |
| Contract | OpenAPI, 1 operation, unchanged, served and enforced by Camel itself |

Twelve cases check what is sent to the ERP, with accents, emoji, empty texts, amounts and leap days. Others cover the ERP's return codes, its outages and slowness, the retries and the contract. FinERP answers HTTP 200 even when it refuses a title, so several cases look at the return code alone.

The project was redone on 26 December 2026, by your decision on errors. Camel now serves the contract itself and validates the requests; the router and the error classes written in Java are gone. The nominal answers, the calls to the ERP and the business refusals are still checked exactly. For a technical error or an invalid request, the tests check that it is handled, and leave the status and the body to Camel. The four cases on unknown paths, methods and media types were removed.

## To read before going to production

Some answers of the original application can mislead the caller. You accepted that Camel reproduces them, and they are worth improving later.

| Situation | Current answer | Test |
|---|---|---|
| FinERP asks to slow down | 422 "the ERP rejected the title", without a retry | TC-022 |
| FinERP registers the title but gives no number | 500, although the title exists | TC-016, TC-017 |
| FinERP answers without a return code | 422, even when a document number is present | TC-019 |

After a 500 of the second kind, sending the same reference again should be safe, because FinERP recognises a title it already holds and the application then answers 201.

## Workarounds

| In Mule | Replacement | To do |
|---|---|---|
| `api-gateway:autodiscovery` | nothing in the application | put the policies (quotas, client control) back in the API gateway |
| `secure-properties` and its module | environment variables or a vault | provide the password at deployment |

Seven points have no test. Nothing from outside can make five of these expressions fail, and the other two situations cannot happen in this application.

For the tests, the HTTP connector of Mule was lowered from 1.12.2 to 1.11.3, the latest version Mule 4.9.0 accepts.

## Known differences, not covered by a test

This list was drawn up by reading the code and trying Camel alone, without comparing the two running applications.

| Situation | Mule | Camel |
|---|---|---|
| Request that breaks the contract | error body of the application | 400 with the list of faults, `{"messages": [...]}`, written by Camel; no `X-Correlation-ID` header |
| Unknown path, method or media type | error body of the application | the answer of Camel |
| Logs of an error | event with its fields | one line, `request.failed` or `request.rejected`, with the cause given by Camel |
| Log of a title already registered | its own line, `finerp.receivable.duplicate` | the line `finerp.receivable.registered`, with the word `duplicate` |
| FinERP answers in XML | may read a return code in it | 500 |
| FinERP repeats a field in its JSON | DataWeave takes the first value | probably the last one |
| Address outside `/api` | 404 page of Mule | 404 page of Quarkus |

## Production settings

| Setting | Value |
|---|---|
| `FINERP_PASSWORD` | **mandatory**, the application does not start without it |
| `QUARKUS_PROFILE` | `env-dev` or `env-prod`, instead of `-Denv`; sets the address, the user name and port 8081 |
| `FINERP_TIMEOUTMS`, `RETRY_MAXRETRIES`, `RETRY_INTERVALMS` | 10000, 3 and 1000, as in Mule |
| `camel.component.http.connectionsPerRoute` | 200 calls at once to one system; Mule sets no limit |
| JVM option `-Dstdout.encoding=UTF-8` | keeps the accents of the console logs on a machine whose default encoding is not UTF-8 |

Neither `env-dev` nor `env-prod` was started. The FinERP addresses they hold, `finerp.dev.example.com` and `finerp.example.com`, come from the Mule project and are placeholders. Replace them before the first start.

## What the bench did not verify

- load and response times;
- the real FinERP, which was simulated;
- the policies of the API gateway;
- HTTPS calls and certificates.

## Before opening the traffic

1. Provide the password and the real address, then start the application with `env-dev`.
2. Register a title in the acceptance FinERP, then send the same reference again.
3. Put the policies back in the gateway.
4. Send one request after each start, because the first one can take several seconds.

<!-- classification: written by state.py -->
## Classification

**Standard.** No criterion of a non-standard project was met.
<!-- end of classification -->
