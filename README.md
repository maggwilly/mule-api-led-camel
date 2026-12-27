# Five Mule applications, migrated to Apache Camel

Camel version of the five applications of [JohnnyMatteus/mule-api-led](https://github.com/JohnnyMatteus/mule-api-led), a public example of API-led architecture in Mule 4 where a student enrols in a paid class. They were migrated with [m2c](https://github.com/maggwilly/mule-to-camel), a bench that runs the same tests on Mule and on Camel. All systems and all data are fictitious.

The starting point is commit [`6c24874`](https://github.com/JohnnyMatteus/mule-api-led/tree/6c248749b877d9daafcbfe4f7487170e6d779743) of the Mule repository.

| Application | What it does | Mule source | Camel version | Frozen tests | Route files |
|---|---|---|---|---|---|
| `studio-sapi` | students, classes and reservations | [source](https://github.com/JohnnyMatteus/mule-api-led/tree/main/apps/studio-sapi) | [`apps/studio-sapi`](apps/studio-sapi) | 45 | 11 |
| `payments-sapi` | charges, in cents, with an idempotency key | [source](https://github.com/JohnnyMatteus/mule-api-led/tree/main/apps/payments-sapi) | [`apps/payments-sapi`](apps/payments-sapi) | 57 | 6 |
| `finerp-sapi` | receivables of the ERP | [source](https://github.com/JohnnyMatteus/mule-api-led/tree/main/apps/finerp-sapi) | [`apps/finerp-sapi`](apps/finerp-sapi) | 45 | 6 |
| `enrollment-papi` | the paid enrolment, which calls the three others | [source](https://github.com/JohnnyMatteus/mule-api-led/tree/main/apps/enrollment-papi) | [`apps/enrollment-papi`](apps/enrollment-papi) | 41 | 17 |
| `student-app-xapi` | the screen of the mobile app, which calls `enrollment-papi` | [source](https://github.com/JohnnyMatteus/mule-api-led/tree/main/apps/student-app-xapi) | [`apps/student-app-xapi`](apps/student-app-xapi) | 50 | 4 |

## Contents

| Folder | Content |
|---|---|
| `apps/<application>/` | the Camel project on Quarkus, with YAML routes and JSONata transformations. `REPORT.md` gives the result and the known differences, `TRACE.md` tells which route replaces each Mule flow |
| `proof/<application>/` | the test cases, the Citrus tests, the contract, and `baseline/LOCK`, which holds the hash of each file frozen after two green runs on Mule |

Read `REPORT.md` before reusing an application. Most of them keep answers of the original that can mislead a caller about a payment or a reservation, and `enrollment-papi` fixes a defect that the Mule source still has. `student-app-xapi` trusts the `X-Student-Id` header, as in Mule, so it must only be reachable through a gateway that sets this header.

## Build and start

You need a JDK 17 or later and Maven.

```bash
mvn -f apps/studio-sapi/pom.xml package
STUDIO_APIKEY=any java -jar apps/studio-sapi/target/quarkus-app/quarkus-run.jar
```

The application listens on port 8083 and calls a studio system on `localhost:9090`, which you have to provide. The mandatory secret of the others is `PROCESSOR_APIKEY`, `FINERP_PASSWORD`, `SAPI_CLIENTSECRET` or `PAPI_CLIENTSECRET`.

## Run the frozen tests again

Install the bench as its [README](https://github.com/maggwilly/mule-to-camel#install) explains, in a folder next to this one. It simulates the systems that the application calls. From this folder:

```bash
mvn -f apps/studio-sapi/pom.xml package
mkdir -p proof/studio-sapi/dist && cp -r apps/studio-sapi/target/quarkus-app proof/studio-sapi/dist/camel
python ../mule-to-camel/skills/baseline-freeze/scripts/freeze.py verify proof/studio-sapi
python ../mule-to-camel/skills/bench-env/scripts/bench.py run proof/studio-sapi camel
```

Run one application at a time, because they share ports.

## Licence

MIT, as the original. See [LICENSE](LICENSE). `M2cFunctions.java` comes from m2c, under the Apache License 2.0.
