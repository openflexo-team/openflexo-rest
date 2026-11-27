# openflexo-rest — Known defects

Defects of openflexo-rest that are known and not fixed yet: symptom, what is verified, how to reproduce. Identifiers are stable and never
reused: `REST-D-<n>`. Fixed defects go to `FIXED_DEFECTS.md`.

Status legend: `TODO` · `IN PROGRESS` · `BLOCKED` · `NOT REPRODUCED` · `DONE` · `DEFERRED`.

---

## Tests

### REST-D-1 — The GitHub API tests need the network and are hidden under the UI category  ·  `TODO`

**GitHub:** [openflexo-team/openflexo-rest#2](https://github.com/openflexo-team/openflexo-rest/issues/2)

**Symptom.** The main use case of the adapter, an access point whose endpoints are queried live, is tested by nothing that
`./gradlew test` runs. `TestGithubAPI` (rest-ta-test) loads `GithubAPITest.fml` and calls the live `api.github.com` with the
secret `github`; its three tests are tagged `@Category(UITest.class)`, which removes them from the non-UI run although they
open no window. `GitHubIssuesTest` also calls `api.github.com` and is `@Ignore`. Only the error-kind scripts
(`RestErrorKinds/`) run in the continuous integration.

**What is verified (2026-11-26, read).** The categories and the `@Ignore` above; the base URI `https://api.github.com`.

**Direction.** Serve a small API from a local HTTP server started by the test (as the OPC UA tests embed their server), move
the scenario into an `AutomatedTests` script of `TestResourceCenter/AutomatedTests`, and drop the `UITest` tag.
