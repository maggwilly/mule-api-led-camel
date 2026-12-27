# enrollment-papi trace

This table tells which Camel route replaces each Mule flow. Routes are in `src/main/resources/routes/`.

| Mule flow | Camel route | Remarks |
|---|---|---|
| `enrollment-papi-main` | `api` (rest openApi), reply | Camel serves `openapi.yaml` and refuses the requests that do not follow it. |
| `post:\enrollments:application\json:enrollment-papi-config` | createEnrollment | None |
| `enroll-student` | createEnrollment | Only called from there. |
| `load-student-and-class` | load-student-and-class | None |
| `check-eligibility` | check-eligibility | None |
| `reserve-seat` | reserve-seat | None |
| `charge-student` | charge-student | None |
| `confirm-reservation` | confirm-reservation | None |
| `release-seat` | release-seat | A failure is logged and the refusal of the payment stays the answer. |
| `sync-receivable` | sync-receivable | Its error handler is a doTry. |
| `call-studio-sapi` | call-studio-sapi | Its headers are set by prepare-sapi-request. Repeated by configuration-no-answer when no answer comes; an answer from 500 up is not repeated. |
| `call-payments-sapi` | call-payments-sapi | Its headers are set by prepare-sapi-request. Repeated by configuration-no-answer when no answer comes; an answer from 500 up is not repeated. |
| `call-finerp-sapi` | call-finerp-sapi | Its headers are set by prepare-sapi-request. Repeated by configuration-no-answer when no answer comes; an answer from 500 up is not repeated. |
| `global-error-handler` | configuration-errors | Two outcomes, 503 when the called system is unavailable and 500 for the rest. A business refusal is answered where it is found. |
| `build-error-response` | configuration-errors, and the route that finds a business refusal | The bodies are written there. |
