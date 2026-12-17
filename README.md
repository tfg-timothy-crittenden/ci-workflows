# CI Workflows

Reusable GitHub Actions workflows for the TFG microservices.

## Java CI

Mandatory verification stages:

1. Generate the OpenAPI contract.
2. Detect breaking REST contract changes.
3. Build and execute automated tests.
4. Perform SonarQube Cloud static analysis.
5. Verify the Quality Gate.

Consumer repositories must provide:

- Java 21 and a Maven project.
- OpenApiDocumentationTest generating target/openapi.json.
- contracts/openapi-baseline.json.
- A valid SONAR_TOKEN secret.
- The corresponding SonarQube Cloud project key.

Workflows are versioned using Git tags.
