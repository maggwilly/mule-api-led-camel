# studio-sapi trace

This table tells which Camel route replaces each Mule flow. Routes are in `src/main/resources/routes/`.

| Mule flow | Camel route | Remarks |
|---|---|---|
| `studio-sapi-main` | `api` (rest openApi), reply | Camel serves `openapi.yaml` and refuses the requests that do not follow it. |
| `get:\students\(studentId):studio-sapi-config` | getStudent | None |
| `get:\classes\(classId):studio-sapi-config` | getClass | None |
| `post:\reservations:application\json:studio-sapi-config` | createReservation | None |
| `delete:\reservations\(reservationId):studio-sapi-config` | cancelReservation | A 404 of the studio is a success, as in Mule. |
| `post:\reservations\(reservationId)\confirmation:studio-sapi-config` | confirmReservation | None |
| `call-studio-backend` | call-studio-backend, check-studio-answer | The repetition is the redelivery policy of configuration-errors: silence, refused connection or status from 500 up. The refusals of the studio are answered by check-studio-answer. |
| `global-error-handler` | configuration-errors | Two outcomes, 503 when the called system is unavailable and 500 for the rest. A business refusal is answered where it is found. |
| `build-error-response` | configuration-errors, and the route that finds a business refusal | The bodies are written there. |
