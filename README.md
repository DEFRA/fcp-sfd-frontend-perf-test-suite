# fcp-sfd-frontend-perf-test-suite

A JMeter based test runner for the CDP Platform.

- [Licence](#licence)
  - [About the licence](#about-the-licence)

## Build

Test suites are built automatically by the [.github/workflows/publish.yml](.github/workflows/publish.yml) action whenever a change are committed to the `main` branch.
A successful build results in a Docker container that is capable of running your tests on the CDP Platform and publishing the results to the CDP Portal.

## Run

The performance test suites are designed to be run from the CDP Portal.
The CDP Platform runs test suites in much the same way it runs any other service, it takes a docker image and runs it as an ECS task, automatically provisioning infrastructure as required.

## Test data

`scenarios/data/UserList.csv` supplies the `CRN` variable to the test plan. It must contain synthetic CRNs only. Never commit real customer CRNs, or any other real customer data, to this repository. This repository is public.

The list holds the `CRN` header line followed by 592 synthetic CRNs (`9500001000` upwards) taken from the performance data in `fcp-dal-upstream-services-mock` (`src/factories/sfd-test-data/performance.js`). Only CRNs linked to exactly one business are included, because the test plan picks the business automatically after sign-in. Seven people (`9500105`, `9500133`, `9500211`, `9500307`, `9500349`, `9500477`, `9500493`) are left out because the mock generated an email with an apostrophe for them, and the mock rejects that email when the plan changes their name.

The CRN CSV config is shared by all threads and does not recycle, and it stops a thread when the list runs out. The setUp thread group also reads 0 to 20 lines before the run starts, so keep the list at least 20 entries longer than the number of sign-ins a run needs.

For a CRN to work on an environment, it must exist in both the Defra ID stub dataset for that environment and the DAL mock. If sign-in fails with a 400 from the id-stub, the CRN is missing from the stub dataset.

`scenarios/data/Postcodes15k.csv` has eight postcodes removed (`NR10 5FE`, `NN8 9TA`, `S1 2LE`, `DE21 4AZ`, `PL33 9YZ`, `NN7 1WG`, `WN3 6XR`, `W1F 8PS`) because the frontend answers 400 "No addresses found for this postcode" for them on perf-test. Other postcodes in the list may do the same, so step 11 (`POST /business-address-change`) sits in a While controller. On a 400 that contains "No addresses found" it retries with the next postcode, up to 10 attempts. Retried requests are labelled `(retry, no addresses found)` and count as successful, and the container prints `POSTCODE_SKIPPED postcode=… attempt=… reqId=…` for each one. If all 10 attempts fail, the last request is reported as a failure and `POSTCODE_RETRIES_EXHAUSTED` is printed. Any other failure is not retried. The postcode CSV config sits inside the While controller so each retry reads the next line.

The name change step posts generated names (`Perf…` and `Test…` plus a random suffix). It does not post back the name read from the page, because that value is HTML-escaped and grows on every run until it passes the frontend's 100 character limit.

## Failed requests

Every failed request is easy to trace:

- The report's Errors table and the CSV `responseMessage` show the page's error text, for example `400/Bad Request - No addresses found for this postcode`.
- The CSV has `reqId` and `failReason` columns. `reqId` is the `X-cdp-request-id` header, which is the nginx `request_id` and the `trace.id` in the service logs.
- The container prints one `SAMPLE_FAILED label=… code=… reqId=… postcode=… reason=… assertion=…` line per failed request. In the CDP test suite logs, search the `log` field for `SAMPLE_FAILED`.

## Slack notifications

The suite has `testpassed` and `testfailed` rules in the CDP portal (Notifications tab) for Perf-test, sent to `#sfd-team-alerts-non-prod`. CDP decides passed or failed from the container exit code. After publishing the report, `entrypoint.sh` exits 1 when at least one sample failed, so `testfailed` means the run had a failed request. It also exits 1 when the report or `RESULTS_OUTPUT_S3_PATH` is missing. The report is published either way. Retried "No addresses found" requests count as successful (see Test data).

## Local Testing with Docker Compose

You can run the entire performance test stack locally using Docker Compose, including LocalStack, Redis, and the target service. This is useful for development, integration testing, or verifying your test scripts **before committing to `main`**, which will trigger GitHub Actions to build and publish the Docker image.

### Build the Docker image

```bash
docker compose build --no-cache development
```

This ensures any changes to `entrypoint.sh` or other scripts are picked up properly.

---

### Start the full test stack

```bash
docker compose up --build
```

This brings up:

* `development`: the container that runs your performance tests
* `localstack`: simulates AWS S3, SNS, SQS, etc.
* `redis`: backing service for cache
* `service`: the application under test

Once all services are healthy, your performance tests will automatically start.

---

### Replace `service-name` in Compose File

In the `docker-compose.yml`, make sure to replace:

```yaml
image: defradigital/service-name:${SERVICE_VERSION:-latest}
```

with the actual name of your service’s image.

This is the service under test, which must expose a `/health` endpoint and listen on port `3000`.

---

### Notes

* S3 bucket is expected to be `s3://test-results`, automatically created inside LocalStack.
* Logs and reports are written to `./reports` on your host.
* `entrypoint.sh` should contain the logic to wait for dependencies and kick off the test run.
* The `depends_on` healthchecks ensure services like `localstack` and `service` are ready before tests start.
* If you make changes to test scripts or entrypoints, rerun with:

```bash
docker compose up --build
```

## Local Testing with LocalStack

### Build a new Docker image
```
docker build . -t my-performance-tests
```
### Create a Localstack bucket
```
aws --endpoint-url=localhost:4566 s3 mb s3://my-bucket
```

### Run performance tests

```
docker run \
-e S3_ENDPOINT='http://host.docker.internal:4566' \
-e RESULTS_OUTPUT_S3_PATH='s3://my-bucket' \
-e AWS_ACCESS_KEY_ID='test' \
-e AWS_SECRET_ACCESS_KEY='test' \
-e AWS_SECRET_KEY='test' \
-e AWS_REGION='eu-west-2' \
my-performance-tests
```

docker run -e S3_ENDPOINT='http://host.docker.internal:4566' -e RESULTS_OUTPUT_S3_PATH='s3://cdp-infra-dev-test-results/cdp-portal-perf-tests/95a01432-8f47-40d2-8233-76514da2236a' -e AWS_ACCESS_KEY_ID='test' -e AWS_SECRET_ACCESS_KEY='test' -e AWS_SECRET_KEY='test' -e AWS_REGION='eu-west-2' -e ENVIRONMENT='perf-test' my-performance-tests


## Pre-commit hook

A [Husky](https://typicode.github.io/husky/) pre-commit hook runs [`sfd-id-check`](https://github.com/DEFRA/fcp-sfd-core/tree/main/scripts/check-synthetic-ids), which blocks commits that add real-looking CRNs or SBIs. Pull requests run the same check.

Enable the hook once per clone:

```bash
npm install
npm run setup:husky
```

Use synthetic identifiers only: CRNs from `9000000000` to `9999999999` and SBIs from `800000000` to `899999999`. If a flagged number isn't a CRN or SBI, such as a timestamp, add `sfd-id-check: allow` in a comment on the same line, or list it in `.sfd-id-check-allow`. See the [`sfd-id-check` README](https://github.com/DEFRA/fcp-sfd-core/tree/main/scripts/check-synthetic-ids) for details.

## Licence

THIS INFORMATION IS LICENSED UNDER THE CONDITIONS OF THE OPEN GOVERNMENT LICENCE found at:

<http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3>

The following attribution statement MUST be cited in your products and applications when using this information.

> Contains public sector information licensed under the Open Government licence v3

### About the licence

The Open Government Licence (OGL) was developed by the Controller of Her Majesty's Stationery Office (HMSO) to enable
information providers in the public sector to license the use and re-use of their information under a common open
licence.

It is designed to encourage use and re-use of information freely and flexibly, with only a few conditions.
