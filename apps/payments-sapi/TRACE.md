# payments-sapi trace

This table tells which Camel route replaces each Mule flow. Routes are in `src/main/resources/routes/`.

| Mule flow | Camel route | Remarks |
|---|---|---|
| `payments-sapi-main` | `api` (rest openApi), reply | Camel serves `openapi.yaml` and refuses the requests that do not follow it. |
| `post:\charges:application\json:payments-sapi-config` | createCharge | The status of the processor is read here. An answer that is not a JSON object fails before the mapping. |
| `call-processor` | call-processor | The repetition is the redelivery policy of configuration-errors: silence, refused connection or status from 500 up. The refused card is logged once, with the charge. |
| `global-error-handler` | configuration-errors | Two outcomes, 503 when the called system is unavailable and 500 for the rest. A business refusal is answered where it is found. |
| `build-error-response` | configuration-errors, and the route that finds a business refusal | The bodies are written there. |
