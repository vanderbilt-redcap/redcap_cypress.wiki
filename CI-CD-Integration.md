
# CI/CD Best Practices for Running REDCap Cypress Test Framework (RCTF) Automated Tests

This section outlines modern continuous integration and delivery (CI/CD) best practices for integrating automated E2E Feature Tests built with the **REDCap Cypress Test Framework (RCTF)**. 

It blends industry‑standard Cypress E2E strategies with REDCap‑specific constraints, such as strict environment determinism and database state control.

Below is an example GitLab CI Pipeline:
https://github.com/vanderbilt-redcap/redcap_cypress/wiki/Gitlab-CI-Pipeline-Approach

---

## 1. Run All Tests in Headless Mode
Running RCTF automation in CI/CD should always be performed using headless execution for consistency and performance.

**Recommended Command**
```bash
npx cypress run --browser chromium --headless
```

### Key Points
- Removes UI dependencies.
- Faster, more stable, and fully compatible with CI runners.
- Ensure all relevant environment variables are set within a `cypress.env.json file` (DB credentials, base URLs, EM paths, etc.).

---

## 2. Control and Reset REDCap State Explicitly
Test reliability requires deterministic REDCap state.

### Best Practices
- Use **fresh REDCap instances** for each pipeline run (containerized or ephemeral).
- Reminder that **database seeds to install REDCap** are run before every feature.

---

## 3. Parallelization & Spec Splitting
Speed up pipelines by distributing test execution across runners.  RSVC feature test runs use up to 30 machines via CircleCI.

### Approaches
- Split by spec file.
- Split by functional domain or EM.
- Use Cypress Dashboard parallelization (optional).
- Or handle via native CI job fan‑out.

### RCTF Considerations
- Avoid parallelizing tests that modify global REDCap configuration.
- Organize tests into logical groups that won’t conflict when run in parallel.

---

## 4. Tagging & Selective Test Execution
Not all tests need to run for every pipeline.

### Tagging Strategy
- **Smoke tests:** run on pull requests and all pushes.
- **Full suite:** run on `main` or nightly schedules.
- **EM-specific suites:** trigger on changes to corresponding EM code.

### Example (Cypress Grep or tag filters)
```bash
npx cypress run --env grepTags=smoke
```

---

## 5. Managing Flaky Tests
Even deterministic RCTF steps can be affected by environmental timing issues. If you want to retry tests, you have that option in Cypress.

Use with caution though and set reasonable amount of retries.  If it fails a second time, it's unlikely to pass and you're wasting time.

### Strategies
- Enable Cypress retries:
  ```json
  {
    "retries": {
      "runMode": 2,
      "openMode": 0
    }
  }
  ```
- Avoid static waits in your tests where possible; instead, wait for UI events or state transitions.
- Track and quarantine flaky tests:
  - Label them so they’re skipped in PR pipelines.
  - Run them separately in nightly builds.

---

## 6. Fail-Fast vs. Continue-on-Failure
Choose a strategy based on pipeline purpose.

### Fail Fast (recommended for PR validation)
- Fast feedback.
- Cleaner commit hygiene.

```yaml
continue-on-error: false
```

### Continue-on-Failure (recommended for nightly runs)
- Full failure overview for broader regression detection.

---

## 7. Standardized Environment Configuration
Define consistent environment variable management across all pipelines.

For example, you could reference these with `cypress.env.json`:

### Typical RCTF Variables
- `RCTF_REDCAP_URL`
- `RCTF_DB_HOST`, `RCTF_DB_USER`, `RCTF_DB_PASS`
- `RCTF_TEMP_FILE_DIR`
- `RCTF_PATH_TO_EMS`

### Best Practices
- Do not scatter configuration across pipeline scripts.
- Prefer standardized `.env` templates or CI variable groups.

---

## 8. Artifact Collection & Reporting
CI/CD should always preserve artifacts for debugging failed tests.

### Artifacts to Collect
- Screenshots (`cypress/screenshots`)
- Test videos (`cypress/videos`)
- REDCap logs (if collected by test setup)
- HTML reports or JUnit XML outputs

### Why This Matters
Most E2E failures stem from environment or timing issues. Artifacts significantly reduce time to resolution.

---

## 9. Test Isolation & Idempotence
Tests must not rely on or pollute global state.

### Best Practices
- Prefer RCTF-provided step definitions for creating REDCap objects safely.
- Use predictable, unique IDs for test-created data.

---

## 10. PHI & Security Best Practices
Because REDCap projects frequently contains PHI, CI/CD must be handled securely.  

Always prefer projects with no PHI.  If something calls for a project with PHI, ensure you've consulted with Cybersecurity and have appropriate approvals and mitigations to keep data secure.

### Guidelines
- **Never test against production.**
- Where possible, use synthetic datasets in data imports.
- Store secrets in secure CI vaults.
- Avoid committing credentials to Git repositories.

---

## 11. Performance Optimization
CI runtimes can be minimized with a few optimizations.

### Recommendations
- Cache:
  - Node modules
  - Cypress binary
  - Electron/Chrome downloads
- Prefer Chrome over Electron for better performance and fewer flaky behaviors.
- Run smoke tests early to short‑circuit failing builds.

---

## 12. Suggested Pipeline Structure
A general CI/CD flow for RCTF-based E2E testing:

1. **Checkout Code**
2. **Setup Node + Cypress**
3. **Restore caches**
4. **Provision REDCap instance**
5. **Load database seed**
6. **Install EMs**
7. **Run smoke tests**
8. **Run full test suite (parallelized)**
9. **Upload artifacts**
10. **Publish reports**
11. **Cleanup resources**

