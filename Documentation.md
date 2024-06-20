## Uploading test results

Please make sure you have generated an API key from the UI before attempting to upload test results.

### Via GitHub Actions

Please see our GitHub Action docs for full information:

https://github.com/marketplace/actions/ci-speed

### Manually

The test results can be uploaded via a HTTP POST request to the CI-Speed server.

The API provides the specification: https://ci-speed.herokuapp.com/doc

The example below uses Curl:

```
HOST=https://ci-speed.herokuapp.com
PROJECT_NAME=your_project
BUILD_REF=your_build_reference
COMMIT=your_commit_sha
RESULTS=your_junit_results.xml

curl --fail -X "POST" \
  "${HOST}/api/test_runs/" \
  -H "accept: application/json" \
  -H "Authentication-Token: ${CI_SPEED_AUTH_TOKEN}" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@${RESULTS};type=text/xml" \
  -F "project_name=${PROJECT_NAME}" \
  -F "build_ref=${BUILD_REF}" \
  -F "commit_sha=${COMMIT}"
```

#### Build reference
The build reference specified allows you to upload several test results for a single build, useful if you have multiple test processes set up in your CI.

#### Commit reference
This is optional, it allows you to link results in the UI to a particular code commit.
