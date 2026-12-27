# student-app-xapi trace

This table tells which Camel route replaces each Mule flow. Routes are in `src/main/resources/routes/`.

| Mule flow | Camel route | Remarks |
|---|---|---|
| `student-app-xapi-main` | `api` (rest openApi) | Camel serves `openapi.yaml` and refuses the requests that do not follow it. |
| `post:\me\enrollments:application\json:student-app-xapi-config` | enrollInClass, reply | X-Correlation-ID is optional: one is generated when it is missing. |
| `call-enrollment-papi` | step `call-enrollment-papi` of enrollInClass | A call without an answer is repeated by the redelivery policy of configuration-errors, with the same Idempotency-Key. An answer from 500 up is not repeated. |
| `global-error-handler` | configuration-errors | Two outcomes, 503 when the Process API is unavailable and 500 for the rest. |
| `build-error-response` | configuration-errors | The bodies are written there. |
