# GitLab CI Pipeline Approach (Generic Outline)

This document describes the high-level approach used by this CI pipeline for containerized build and test workflows.
It is intentionally generic and excludes institution-specific details.

## 1) Goal

- Build versioned container images for application and test execution.
- Reuse those exact image tags in downstream jobs.
- Run integration-style tests with dependent services using Docker Compose.
- Fail fast when required containers or services are unavailable.

## 2) Core Requirements

- A GitLab runner that supports Docker-in-Docker (DinD) and privileged mode.
- Access to a container registry (GitLab or external).
- Credentials available as protected CI variables.
- Docker Compose support in CI job environment.

## 3) High-Level Pipeline Flow

### Stage: `build`

- Parse a version identifier (for example, from a config file like `cypress.env.json`).
- Check whether target image tags already exist in the registry.
- If missing, build and push:
  - App image
  - Cypress/test image
- Keep image tags deterministic (example: `REDCAP_VERSION`, release tag, or commit SHA).

### Stage: `test`


Example of Cypress version tagged image in container registry

<img width="1335" height="327" alt="Screenshot 2026-09-09 at 9 42 35 AM" src="https://github.com/user-attachments/assets/e4df34cf-fbb6-4418-9fa2-29dc2fb66f1c" />


Dockerfile to generate Cypress container to run tests in
```
FROM cypress/included:15.13.1
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends default-mysql-client chromium curl \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/*

# Drop privileges for runtime/test execution
USER node
```

Why this is important?  It's best to use the Cypress images provided to run tests within CI because they come preinstalled with the libraries you need.  Otherwise, if you use a base Linux image, you're going to chase a bunch of package dependencies.  


```
# System dependencies required by Cypress/Chrome
RUN apt-get update && apt-get install -y \
git \
wget \
curl \
xvfb \
libgtk2.0-0 \
libgtk-3-0 \
libgbm-dev \
libnotify-dev \
libnss3 \
libxss1 \
libasound2 \
libxtst6 \
xauth \
chromium \
&& rm -rf /var/lib/apt/lists/*
```

Save yourself the headache!

- Pull pre-built images by the exact expected tag.
- Generate a `docker-compose.yml` at runtime using those image tags.
- Start service stack (`app`, `db`, optional `mailhog`, `cypress`).
- Run readiness checks before tests (HTTP checks, DNS checks, container health).
- Copy latest module/repo code into running containers if needed.
- Execute unit and end-to-end tests.
- Collect artifacts (coverage, logs, screenshots) and always tear down services.

## 4) Why Compose Is Important in This Pattern

- Tests depend on multiple cooperating services, not a single container.
- Compose gives reproducible networking (`app` hostname, service dependencies).
- It supports realistic integration checks before test execution.
- It simplifies startup/teardown and artifact collection.

## 5) Variable Strategy (Recommended)

Define reusable variables once and reference them everywhere:

- `APP_IMAGE`, `CYPRESS_IMAGE`: registry image names
- `MODULE_SLUG`: module folder name
- `MODULE_DIR`: app container path (example: `/var/www/html/modules/${MODULE_SLUG}/`)
- `MODULE_DIR_CYPRESS`: cypress/source path (example: `/redcap_source/modules/${MODULE_SLUG}/`)
- `DOCKER_TLS_CERTDIR` and optional `DOCKER_HOST` for DinD setup

Benefits:

- Avoid hardcoded project names in scripts
- Reduce rename risk
- Keep `docker compose cp` and cleanup commands consistent

## 6) Build/Test Reliability Patterns

- Guard build jobs with registry-existence checks to avoid unnecessary rebuilds.
- Use explicit waits for app readiness before running tests.
- Run network diagnostics when flaky behavior is suspected.
- Keep teardown in `after_script` so cleanup runs even on failure.

## 7) Security and Sharing Guidelines

When sharing this pipeline externally:

- Replace runner tags with generic placeholders.
- Replace private Git URLs with variables/placeholders.
- Do not include secrets, tokens, or internal hostnames.
- Keep only required variable names; set values in CI/CD settings.

## 8) Common Customization Points

- Dockerfile paths for app and test images
- Compose service list and versions
- Test command 

```
docker compose exec -T \
        -e COMMIT_INFO_SHA="$COMMIT_INFO_SHA" \
        -e CYPRESS_RECORD_KEY="$CYPRESS_RECORD_KEY" \
        -e COMMIT_INFO_BRANCH="$COMMIT_INFO_BRANCH" \
        -e COMMIT_INFO_MESSAGE="$COMMIT_INFO_MESSAGE" \
        -e COMMIT_INFO_AUTHOR="$COMMIT_INFO_AUTHOR" \
        -e CI_PIPELINE_ID="$CI_PIPELINE_ID" \
        -e COMMIT_INFO_EMAIL="$COMMIT_INFO_EMAIL" \
        -e CI_NODE_INDEX="$CI_NODE_INDEX" \
        -e CI_NODE_TOTAL="$CI_NODE_TOTAL" \
        -e CYPRESS_prettyEnabled="true" \
        cypress \
        sh -lc '
          set -e
          SPEC_CSV=$(find /redcap_source/modules -type f -path "*/automated-tests/*" -name "*.feature" | sort | awk "((NR - 1) % ${CI_NODE_TOTAL}) == (${CI_NODE_INDEX} - 1)" | paste -sd, -)

          if [ -z "$SPEC_CSV" ]; then
            echo "No feature specs assigned to shard ${CI_NODE_INDEX}/${CI_NODE_TOTAL}"
            exit 0
          fi

          echo "Running shard ${CI_NODE_INDEX}/${CI_NODE_TOTAL} with specs:"
          printf "%s\n" "$SPEC_CSV" | tr "," "\n"
          
          npx cypress run --record --key "$CYPRESS_RECORD_KEY" --spec "$SPEC_CSV" --tag "$COMMIT_INFO_SHA"
          
        '
```

- Trigger rules (`merge_requests`, branches, tags)
- Artifact retention period and report formats

## 9) Minimal Adoption Checklist

- Confirm DinD-capable runner availability.
- Set required CI variables and registry permissions.
- Decide image tag source (version file, branch tag, SHA).
- Verify compose services and readiness checks for your app.
- Run one full pipeline and confirm artifact outputs.

