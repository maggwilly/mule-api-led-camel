# finerp-sapi trace

This table tells which Camel route replaces each Mule flow. Routes are in `src/main/resources/routes/`.

| Mule flow | Camel route | Remarks |
|---|---|---|
| `finerp-sapi-main` | `api` (rest openApi), reply | Camel serves `openapi.yaml` and refuses the requests that do not follow it. |
| `post:\receivables:application\json:finerp-sapi-config` | createReceivable | The choice on COD_RETORNO is erp-verdict.jsonata, which compares as DataWeave does. A receivable already registered is logged with the verdict "duplicate". |
| `call-finerp` | call-finerp | The repetition is the redelivery policy of configuration-errors: silence, refused connection or status from 500 up. |
| `global-error-handler` | configuration-errors | Two outcomes, 503 when the called system is unavailable and 500 for the rest. A business refusal is answered where it is found. |
| `build-error-response` | configuration-errors, and the route that finds a business refusal | The bodies are written there. |
