<tbody contenteditable="false"><tr><td style="vertical-align:top"><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><h1>🌌 <strong>REDCap Cypress Test Framework — Test Data Strategy (Best Practices)</strong></h1>
<h2>🚀 <strong>1. Purpose of This Document</strong></h2>
<p>The REDCap Cypress Test Framework (RCTF) requires disciplined handling of test data because REDCap is a stateful system with persistent side effects (records, metadata changes, logs, users, project configuration, EM state, etc.).</p>
<p>A strong Test Data Strategy ensures:</p>
<ul>
<li>deterministic, repeatable tests</li>
<li>minimized side effects</li>
<li>clarity around mocks vs. real endpoints</li>
<li>predictable state resets</li>
<li>stable regression behavior across environments and REDCap versions</li>
</ul>
<hr>
<h1>🎯 <strong>2. Guiding Principles</strong></h1>
<h3><strong>Principle 1 — Tests must be deterministic</strong></h3>
<p>A test should behave the same every time, regardless of environment.  A nondeterministic test is sometimes worse than no test at all because it cannot be trusted and might require "endless" maintenance.</p>
<h3><strong>Principle 2 — Minimize side effects</strong></h3>
<p>Tests must clean up after themselves <em>or</em> run in a disposable environment.</p>
<h3><strong>Principle 3 — Prefer mocks unless validating an actual integration</strong></h3>
<p>Mocks create predictable conditions and faster runtime.</p>
<h3><strong>Principle 4 — Full E2E testing is high-value but high-cost</strong></h3>
<p>Use only when validating true REDCap behavior or true system integration.  These types of tests can sometimes be automated but aren't always the best to automate.  Sometimes a a well-crafted SOP is a better answer.</p>
<h3><strong>Principle 5 — Data resets simulate a clean REDCap install</strong></h3>
<p>A reset eliminates environment drift and hidden dependencies.</p>

https://github.com/vanderbilt-redcap/rctf/blob/fe11b744bf10232df526c723f54a0d2f2b0f4236/index.js#L62-L64

```
function reset_database(){
    cy.base_db_seed()
}
```

You can call `reset_database()` within a step definition wherever you want if you want to FULLY reset the REDCap install back to a factory default for some reason or another.  

One of thing to be aware of is that if the EM Global Draft is approved at some point, you need to make sure you call the wrapper `reset_database()` method and not `cy.base_db_seed()` directly to get the EM global settings.

<hr>
<h1>🧪 <strong>3. Types of Test Data in RCTF</strong></h1>

Type | Description | Best Use Case
-- | -- | --
Mocked API Data | JSON fixtures with simulated API responses | Fast, deterministic tests
Seeded System Data | Preloaded metadata or sample records | Domain context required
Generated Test Data | Data created on-the-fly | UI workflows, form submissions
Real Endpoint Data | Actual REDCap API/DB interactions | Integration & end-to-end testing



## 🔄 4. Mocks vs. Real Endpoints
### ✔ 4.1 Prefer Mocks by Default
Mocks provide the best combination of:

- speed
- stability
- portability
- repeatability
- environment independence

Use mocks for:
- API responses from resources outside of REDCap
- non-DB-dependent EM logic
- error/edge-case simulation
- external systems 
- infrastructure - good examples within https://github.com/vanderbilt-redcap/redcap_docker/blob/main/docker-compose.yml
  - minio
  - fake-gcs-server
  - webdav
  

### ⚠️ 4.2 Use Real Endpoints Only When Necessary
Real endpoints are appropriate for validating the REDCap core engine, such as:

- REDCap record lifecycle
audit and logging behavior
permission enforcement
EMs that write to REDCap’s tables
export/import mechanics
system-level workflows

These tests verify system correctness, not just UI behavior.

### 🌋 4.3 Risks of Real Endpoint Testing

Slow Execution
Real DB and API operations are slower.
Mitigation:
- Only use when validating integration
- Push most logic to mocked tests

Connection Available
Might not be possible to connect





<hr>
<h2>🧼 <strong>5.2 Benefits of a Full Reset</strong></h2>
<p>A full reset simulates:</p>
<ul>
<li>a clean REDCap install</li>
<li>a separate REDCap instance</li>
<li>default EM state (consider EM global configuraiton)</li>
<li>no residual users/projects/config</li>
<li>no lingering logs or project artifacts</li>
</ul>
<p>This is ideal for:</p>
<ul>
<li>regression testing</li>
<li>validating upgrades</li>
<li>EM compatibility tests</li>
<li>change detection across REDCap versions</li>
</ul>
<hr>
<h2>🚧 <strong>5.3 Avoid Resetting Mid-Suite</strong></h2>
<p>Mid-suite resets may break:</p>
<ul>
<li>session state</li>
<li>cookies</li>
<li>chained RSVC tests</li>
<li>EM initialization</li>
<li>expected project existence</li>
</ul>
<p>If resetting mid-suite is absolutely required:</p>
<ol>
<li>Re-authenticate</li>
<li>Recreate or validate required projects</li>
<li>Reinitialize Cypress state</li>
</ol>
<hr>

<h1>🧭 <strong>7. Decision Rule: Mocks vs. Real Endpoints</strong></h1>
<h3><strong>Use Mocks When Testing:</strong></h3>
<ul>
<li>UI behavior</li>
<li>branching logic</li>
<li>workflows</li>
<li>error conditions</li>
<li>form layouts</li>
<li>conditional visibility</li>
<li>EM behavior not tied to DB writes</li>
</ul>
<h3><strong>Use Real Endpoints When Testing:</strong></h3>
<ul>
<li>DB writes and reads</li>
<li>EMs interacting with REDCap tables</li>
<li>export/import functions</li>
<li>permissions</li>
<li>record creation/deletion lifecycles</li>
<li>schema changes</li>
</ul>
<hr>
</div></td></tr><tr></tr></tbody></html>