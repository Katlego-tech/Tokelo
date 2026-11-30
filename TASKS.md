# `Tokelo` — Tasks

**Plan:** [PLAN.md](PLAN.md) · **Spec:** [SPEC.md](SPEC.md) · **Designs:** [docs/design/](docs/design/)

> One of the three shared-state files (with [AGENTS.md](AGENTS.md) and [STATUS.md](STATUS.md)).
> **One writer per task** — claim it in STATUS.md before you start.

---

## How tasks are written here

A task is a **contract**, not a reminder. The person writing it and the person (or AI) building it
are usually not the same, and the builder will implement *exactly* what the task specifies — so a
task that under-specifies gets you something plausible-looking and wrong: the right file with a
`TODO` in it, a component that renders *a* screen rather than *the* screen, a function with the
agreed name and a stubbed body.

**The task is under-specified if a competent implementer who read nothing else could build
something structurally different from what you intend.** When that's true, the fix is not a longer
sentence — it's a design doc ([docs/design-documentation.md](docs/design-documentation.md)) and a
reference to it.

### Anatomy

```
- [ ] T0nn [P] [US1] <imperative one-line summary>
      Design:  docs/design/<lane>.md §<section>        <- the structure to build to
      Files:   <paths this task creates or changes>
      Contract:<exact signature / schema / props — or the design §ref that has it>
      Verify:  <the command or check that proves it works>
      Done:    <the observable end state, in the user's or caller's terms>
```

| Field | Required when | Why it's there |
| --- | --- | --- |
| **Design** | the task creates structure (types, services, screens, flows) | gives the implementer a diagram to build to instead of a guess |
| **Files** | always, unless genuinely unknowable | stops two lanes colliding; makes "did it touch the right thing" reviewable |
| **Contract** | anything another lane or task consumes | lets parallel lanes compose instead of each inventing an interface |
| **Verify** | always | a task with no check is a task nobody can close honestly |
| **Done** | always | phrased as an outcome, so "the file exists" can't pass for "it works" |

### Rules

1. **No placeholder deliverables.** A task may not be closed with `TODO`, `FIXME`, `pass`,
   `NotImplementedError`, an empty component, hard-coded fake data standing in for a real call, or
   a function that returns a constant to make a test green. If the real thing can't be built yet,
   the task is **blocked**, not done — say so in STATUS.md and name what unblocks it.
   *The one exception:* a deliberately stubbed dependency that the task text names as a stub, with
   a follow-up task ID already written for replacing it.
2. **Every task is a vertical slice.** "Create the module skeleton" is not a task; "parse a
   pain.001 payload into a `Transfer` and reject a malformed one" is. Scaffolding is part of the
   first behavioural task, not a task of its own.
3. **Sized to one sitting.** If a task can't be finished and verified in one working session,
   split it. Long tasks are where placeholders come from — the implementer runs out of room and
   leaves a marker.
4. **Tests first, and the test must fail for the right reason.** A test that passes against an
   empty implementation is not a test. Write it, watch it fail, then implement.
5. **UI tasks name their visual reference by path.** Never "build the dashboard" — always "build
   the dashboard in `<path>/screen.png`, matching layout, tokens and copy". See
   [docs/design-documentation.md](docs/design-documentation.md) § UI is a special case.
6. **One story label per task.** If a task serves two user stories, it's two tasks.
7. **`[P]` means genuinely parallel** — disjoint files *and* no unmet dependency. If two `[P]`
   siblings both touch the same file, one of them is mislabelled.

### Good vs. bad

> ❌ `- [ ] T014 [US2] Build the compliance dashboard`
>
> Produces: *a* dashboard. Some cards, some invented metrics, a chart library nobody chose.
>
> ✅
> ```
> - [ ] T014 [US2] Build the Compliance Health Dashboard screen
>       Design:  docs/design/compliance-ui.md §3 (component tree), §2 (reference)
>       Files:   apps/web/src/pages/ComplianceDashboard.tsx, apps/web/src/components/compliance/*
>       Contract:consumes GET /api/compliance/health -> ComplianceHealth (docs/design/compliance-ui.md §6)
>       Verify:  npm test -w apps/web && npm run dev, compare against legacy/mockups/compliance/screen.png
>       Done:    all six modules from the mockup render with live data from the endpoint; no
>                hard-coded metric values remain in the component
> ```

---

## Legend

Format: `[ID] [P?] [Story] Description`

- **[ID]** — task identifier `Tnnn`, monotonically increasing, never reused.
- **[P]** — parallelizable: touches different files from its siblings and has no unmet dependency.
- **[Story]** — the label the task serves (`US1`–`USn`, `SET` setup, `FND` foundational,
  `DSN` design/documentation, `POL` polish).
- Commit format: `feat(scope): Tnnn short description` (e.g. `feat(audio): T041 add HIP whisper loader`).

Each user-story phase is ordered **Design → Tests FIRST (must FAIL) → Implementation → Checkpoint**.

---

## Phase 0 — Design

> Merged before Phase 2 implementation starts. Cheap, markdown-only, and the thing that decides
> whether everything after it is built to a shape or to a guess.

- [x] T001 [DSN] Design the domain model: the core entities and their relations
      Req:     none — design documentation
      Files:   docs/design/domain-model.md
      Verify:  `scripts/realm/realm design-check` passes; the class diagram names every entity
               REQUIREMENTS.md uses (tenant, lease, page, clause, rule, flag, evidence file,
               timeline entry, dossier, audit entry, topic)
      Done:    each entity has its fields, keys and owner, and the audit log's append-only rule
- [x] T002 [P] [DSN] Design the `api` lane: endpoints, authorization, pre-signed URLs, job requests
      Req:     none — design documentation
      Files:   docs/design/api.md
      Verify:  `design-check` passes, with the lane's STRIDE threats each mitigated
      Done:    every endpoint has its request, response and errors; the sequence from upload to job
               is drawn; how a job request becomes an S3 object is specified (ADR-0003)
- [x] T003 [DSN] Decide the architecture: ADR-0001 to ADR-0006 in docs/adr/
      Req:     none — design documentation (the decisions the requirements and designs rest on)
      Files:   docs/adr/0001-region.md … docs/adr/0006-language-model.md
      Verify:  `scripts/realm/realm adr-check` passes, and each ADR's Status is Katlego's decision
      Done:    the region, the services and their runtimes, the network, the database, the OCR
               engine and the language model are each accepted or rejected, so the AWS bootstrap
               and the design docs can start
- [x] T004 [DSN] Write the specification, the plan, the operational concept, the requirements (proposed) and C4 levels 1–2
      Req:     none — design documentation (the requirements themselves are its output)
      Files:   SPEC.md, PLAN.md, REQUIREMENTS.md, docs/architecture/context.md, docs/architecture/containers.md
      Verify:  `scripts/realm/realm req-lint` and `design-check` pass; Katlego reviews the PR
      Done:    everything the Concept gate reads exists. The gate passes once the business and
               stakeholder requirements are approved, through approved requirements beneath them
               that tasks and tests name
- [x] T055 [DSN] Plan the build: TASKS.md by phase, every task naming its requirements
      Req:     none — design documentation (the plan of work)
      Files:   TASKS.md, PLAN.md (the build phases)
      Verify:  `scripts/realm/realm trace` has 0 broken links, and every REQ- and NFR- is named by at least one task
      Done:    phases 0–7 from design to release, each ending at a demoable checkpoint
- [x] T005 [P] [DSN] Design the infrastructure: VPC, subnets, security groups, S3, events, queues, Aurora, Cognito
      Req:     none — design documentation
      Files:   docs/design/infrastructure.md
      Verify:  `design-check` passes; the deployment diagram shows no route to the internet from
               the private subnets (ADR-0003)
      Done:    every resource T019–T021 create is named, with its settings and its cost line
- [x] T006 [P] [DSN] Design the `ocr` lane: text layer, OCR, clause splitting, the rule catalogue
      Req:     none — design documentation
      Files:   docs/design/ocr.md
      Verify:  `design-check` passes, with STRIDE threats (a malicious PDF included)
      Done:    the rule catalogue's file format is fixed: a match, an explanation and a section
               per rule; the page-per-message fan-out is drawn
- [x] T007 [P] [DSN] Design the `evidence` lane: digests, EXIF, verification, the audit log
      Req:     none — design documentation
      Files:   docs/design/evidence.md
      Verify:  `design-check` passes, with STRIDE threats
      Done:    when the digest is taken and how verification reads the file are drawn
- [x] T008 [P] [DSN] Design the `dossier` lane: the PDF's structure and the timeline
      Req:     none — design documentation
      Files:   docs/design/dossier.md
      Verify:  `design-check` passes, with STRIDE threats
      Done:    the PDF's sections and the timeline's ordering rules are fixed; the PDF library is chosen
- [x] T009 [P] [DSN] Design the navigator: the curated topics and how a question finds one
      Req:     none — design documentation
      Files:   docs/design/navigator.md
      Verify:  `design-check` passes, with STRIDE threats
      Done:    the topic file format, the matching rule and the "outside what Tokelo covers" reply are fixed
- [x] T010 [P] [DSN] Design the web app: screens, flows, the privacy notice, the wait while the database resumes
      Req:     none — design documentation
      Files:   docs/design/web.md, docs/design/web/*.svg (one reference per screen)
      Verify:  `design-check` passes, with STRIDE threats; each screen T028, T036, T041, T045 and
               T048 build has its reference image
      Done:    the toolchain is pinned; how the static site is released, and how the kit's pa11y
               check reaches it, is decided

**Checkpoint:** every lane in Phase 2+ has a merged design doc; `docs/design/README.md` indexes them.

---

## Phase 1 — Setup

- [x] T011 [SET] Create the Python project with its first behaviour: the `api` answers its health check
      Req:     none — setup (the gate's first project manifest)
      Design:  docs/design/api.md
      Files:   pyproject.toml, src/tokelo/api/handler.py, services/api/Dockerfile, tests/unit/test_health.py
      Contract:GET /health → 200 {"ok": true}
      Verify:  the test is written first and fails; then `bash scripts/gate.sh` passes, across 1 project
      Done:    ruff, pyright and pytest run in the gate, with the `req` marker registered. The image
               builds from Lambda's Python 3.14 base, pinned by digest. A new branch's first push
               no longer trips the no-manifest rule
- [x] T012 [SET] Give the three workers their health answers
      Req:     none — setup (the kit's worker health contract)
      Files:   src/tokelo/{ocr,evidence,dossier}/handler.py, services/{ocr,evidence,dossier}/Dockerfile, tests/unit/test_health.py
      Contract:invoked with {"realm":"health"} → {"ok": true}
      Verify:  the tests are written first and fail; then `pytest tests/unit/test_health.py` passes
      Done:    all four images build
- [x] T013 [SET] Declare the four services in realm.toml
      Req:     none — deployment configuration (ADR-0002)
      Files:   realm.toml
      Verify:  `scripts/realm/realm release services` prints four rows: `api` web with `ui = true`
               (ADR-0010), the rest workers, all `runtime = "lambda"`
      Done:    `realm release names` prints api, ocr, evidence, dossier: the bootstrap's input
- [x] T014 [P] [SET] Create the web app skeleton, built and tested in the gate
      Req:     none — setup
      Design:  docs/design/web.md
      Files:   web/ (package.json and its lock file, the pinned toolchain), services/api/Dockerfile (a Node
               stage), src/tokelo/api/static.py
      Verify:  `bash scripts/gate.sh` lints, tests and builds web/, across 2 projects
      Done:    an empty app builds, and the `api` image serves it at `/` with its security headers and
               `/config.json` (ADR-0010); no page is built yet (T027 builds the first)
- [x] T015 [SET] Require the `gate` check on `main` (branch protection, step 2)
      Req:     none — repository settings
      Verify:  `gh api repos/Katlego-tech/Tokelo/branches/main/protection --jq .required_status_checks.contexts` prints ["gate"]
      Done:    a PR can't merge with a red gate. It waits for T011, so no push run is red for want of a manifest
- [x] T016 [SET] Bootstrap AWS: the state bucket, the roles, the image repositories and the budget (with Katlego's go-ahead)
      Req:     REQ-019, NFR-008
      Files:   infra/*/backend.hcl, infra/bootstrap/terraform.tfvars, realm.toml ([deploy] registry)
      Verify:  Katlego runs `aws login --profile tokelo` and `TF_VAR_budget_email=… bash scripts/realm/aws-bootstrap.sh`.
               `gh variable list` shows AWS_REGION and the four role variables;
               `aws budgets describe-budgets` shows USD 20 with credits excluded;
               `aws ecr describe-repositories` lists tokelo/api, /ocr, /evidence, /dossier
      Done:    the files it writes are merged through a PR; the account is still on the free plan
- [x] T017 [SET] Seed the images: tag v0.0.0 (with Katlego's go-ahead)
      Req:     none — the kit's seed (the kit's DESIGN.md §14)
      Verify:  the release workflow publishes and stops; `aws ecr describe-images` shows v0.0.0 in each repository
      Done:    Terraform can create the functions from the seed images
- [x] T018 [SET] Create staging's network and tables (with Katlego's go-ahead)
      Req:     REQ-018, NFR-008
      Design:  docs/design/infrastructure.md, docs/design/domain-model.md
      Files:   infra/modules/tokelo-env/*.tf, infra/envs/staging/*.tf
      Verify:  the PR's plan shows no NAT, no internet gateway, both gateway endpoints, and two
               on-demand tables; after the merge applies it, the app route table has no 0.0.0.0/0
               route and `aws dynamodb describe-table` shows PAY_PER_REQUEST with the keys pk and sk
      Done:    the functions can reach the tables without a route to the internet (ADR-0011)
- [x] T019 [SET] Create staging's documents bucket, event rules and queues (with Katlego's go-ahead)
      Req:     REQ-002, REQ-017
      Design:  docs/design/infrastructure.md
      Files:   infra/modules/tokelo-env/{storage,events,alarms}.tf
      Verify:  the plan shows the bucket private (Block Public Access, SSE-KMS with the AWS-managed key,
               versioning) and one standard queue per job type (ADR-0007), each with a dead-letter
               queue after 3 receives and an alarm on it
      Done:    applied to staging, and Katlego has subscribed an address to the alerts topic
- [x] T020 [SET] Create staging's user pool, HTTP API and the four functions (with Katlego's go-ahead)
      Req:     REQ-001
      Design:  docs/design/infrastructure.md, docs/design/api.md
      Files:   infra/modules/tokelo-env/{functions,identity,api}.tf, realm.toml (staging_url)
      Verify:  `curl https://<staging API>/health` returns 200; all four functions are in the app
               subnets, and each role names only its own tables and prefixes
      Done:    the functions run the v0.0.0 images; realm.toml has the api's staging URL
- [x] T021 [SET] Release v0.1.2 to staging through the pipeline
      Req:     none — the release pipeline
      Verify:  the release workflow deploys by digest, the smoke checks pass for all four services,
               and "release: v0.1.2 staged" is open for the UAT sign-off (v0.1.0 and v0.1.1 were
               rejected by the DAST check; ECR's tags are immutable, so each fix took a version)
      Done:    staging runs signed images built from main
- [x] T058 [DSN] Give the repo its README, carrying the elective's verification code
      Req:     none — docs (the WeThinkCode_ Cohort 2025 elective's submission check)
      Files:   README.md
      Verify:  `grep -F WTC-5JF7FDRM README.md` finds the code; `bash scripts/gate.sh` passes
      Done:    README.md on `main` explains the project and carries `WTC-5JF7FDRM`, where the
               elective's daily check looks for it

**Checkpoint:** four healthy services on staging, deployed by the pipeline; the gate is required on `main`.

---

## Phase 2 — Foundational (blocking)

- [x] T022 [FND] Curate the legal sources: the sections the rules and answers may cite
      Req:     REQ-006
      Files:   docs/legal/*.md, src/tokelo/core/sources.py, tests/unit/test_sources.py
      Contract:sources.section(id) → text and official source; sources.ids() → the curated set
      Verify:  the test is written first and fails; then every ID is unique, and each section has
               its text and where it's from
      Done:    15 sections: the Rental Housing Act ss 4, 5, 13 (as amended by Act 43 of 2007; Act 35
               of 2014 is unproclaimed and excluded), the Consumer Protection Act ss 14 and 48, the
               PIE Act ss 1, 4, 5, 6, 8, and Gauteng's Unfair Practices Regulations 3, 9, 10, 12, 13.
               Each carries its source, its date and its amendment history; the PIE Act's currency
               rests on no amending Act being traced, which T052 must confirm
- [x] T023 [FND] Write the store: the item types, the keys and the conditional writes
      Req:     REQ-011
      Design:  docs/design/domain-model.md
      Files:   src/tokelo/core/model.py, src/tokelo/core/store.py, tests/integration/test_store.py
      Contract:domain-model.md §3's keys and §6's queries; store.<call>(tenant, …) takes the tenant first
      Verify:  the test is written first and fails; then, against DynamoDB Local in Docker, a second
               sha256 is refused, a repeated create leaves one item, and one tenant's query returns
               nothing of another's
      Done:    every read and write names a tenant's partition, and no code outside store.py calls
               DynamoDB (ADR-0011)
- [x] T024 [FND] Serve each tenant only their own records
      Req:     REQ-001
      Design:  docs/design/api.md
      Files:   src/tokelo/api/auth.py, src/tokelo/api/documents.py, src/tokelo/api/views.py,
               src/tokelo/api/handler.py, tests/api/test_authz.py
      Verify:  the test is written first and fails; then a tenant asking for another's lease gets 404
      Done:    every query is scoped to the tenant in the token's claims
- [x] T025 [FND] Issue pre-signed upload URLs
      Req:     REQ-002, NFR-006
      Design:  docs/design/api.md
      Files:   src/tokelo/api/uploads.py, tests/api/test_presign.py
      Contract:POST /api/uploads {kind, content_type, size_bytes, filename} → 201 {document_id, url,
               fields, expires_at} (docs/design/api.md §6: a POST policy, not a PUT URL)
      Verify:  the test is written first and fails; then the URL allows one key, one content type
               and at most the stated size, and expires within 15 minutes
      Done:    the API never receives a file's bytes
- [x] T026 [FND] Carry jobs from S3 through the queues, and fail them into dead-letter queues
      Req:     REQ-017
      Design:  docs/design/infrastructure.md, docs/design/api.md
      Files:   src/tokelo/core/jobs.py, src/tokelo/core/keys.py, tests/integration/test_job_spine.py
      Verify:  the tests are written first and fail; then, against DynamoDB Local, a job's key names
               its tenant and document, one bad message doesn't take its batch-mates with it, and the
               third failure marks the document failed and is still reported so it redrives.
               The staging leg — an object reaching a worker that does something with it — is proven
               by the first lane that has work: T029 (ocr) and T031 (evidence), which call jobs.run
      Done:    the tenant sees a failed item as failed. Until T029 and T031 wire their lanes in, an
               upload on staging has no worker to run it: its job retries and lands in the
               dead-letter queue, where the alarm says so
- [x] T027 [FND] Web: sign up after the privacy notice, sign in, and upload a file
      Req:     REQ-015, REQ-001, NFR-009
      Design:  docs/design/web.md, docs/design/web/sign-up.svg, docs/design/web/upload.svg
      Files:   web/src/{api,auth,components,components/ui,routes,test}/…, web/src/index.css
      Verify:  the tests are written first and fail; then axe reports 0 violations on all four
               screens, and the notice states where data is stored and the POPIA section 72 basis
      Done:    the app asks for a ticket and posts the file to storage itself — the bytes never go
               through the API. The walk-through on staging (a real Cognito sign-up, with its
               emailed code) is Katlego's, once the release carries this app

**Checkpoint:** a signed-in tenant uploads a file straight to storage, and its job reaches a worker on staging.

---

## Phase 3 — US1 Check a lease against the statutes

- [x] T028 [US1] Build the synthetic sample leases and the OCR accuracy test (ADR-0009's measurement)
      Req:     NFR-005, NFR-004
      Design:  docs/design/ocr.md
      Files:   tests/fixtures/leases/ (English only: digital, scanned, phone photo, each with its known text), tests/ocr/test_accuracy.py
      Verify:  the tests run and are expected-to-fail (strict) because no reader exists yet: the
               day T029 lands they pass, the suite goes red for an unexpected pass, and the markers
               come off
      Done:    one lease in lease.txt, built by build.py into three forms — a digital PDF, an
               office scan, and two phone photographs with keystone, one-sided light and grain.
               The test measures the character error rate per page against NFR-005's 5% and 15%,
               and the seconds per page against NFR-004's 30
- [x] T029 [US1] Read every page, and say which couldn't be read
      Req:     REQ-004, NFR-004, NFR-005
      Design:  docs/design/ocr.md
      Files:   src/tokelo/ocr/pages.py, services/ocr/Dockerfile, tests/ocr/test_pages.py
      Verify:  T028's tests pass, measured in the ocr image against Tesseract 5.5.0: the text
               layer 0.1–0.2%, the scan 0.1–0.2%, the photographs 4.3% and 6.1% — against NFR-005's
               5% and 15% — and 0.2–2.8 s a page against NFR-004's 30. The unreadable page is
               reported as unreadable rather than guessed at
      Done:    the text layer is used where present. Tesseract holds NFR-005 on the synthetic
               samples, so ADR-0009 stands and no PaddleOCR ADR is needed. The samples are a floor,
               not a promise: a photograph of a creased lease under a kitchen light is harder, and
               T036 reads a real one end to end on staging
- [x] T030 [US1] Accept or refuse a lease file
      Req:     REQ-003
      Design:  docs/design/api.md, docs/design/ocr.md
      Files:   src/tokelo/api/uploads.py, src/tokelo/ocr/intake.py, tests/api/test_lease_intake.py
      Verify:  the tests are written first and fail; then PDF, JPEG and PNG of at most 20 MB and 30
               pages are accepted, and anything else is refused with its reason
      Done:    checked when the URL is requested and again in the worker, from one table both read
               (intake.KINDS) — two lists would drift, and a file the API promised to take would
               be refused after the tenant had uploaded it. The worker's check is the one a policy
               can't do: the type comes from the file's first bytes, so a .docx renamed .pdf is
               refused; a PDF is counted and a 31st page refused; an image that claims 30000 square
               is refused before a pixel is allocated. A file that won't open is refused with a
               reason rather than raised on, so the job doesn't redrive three times in silence
- [x] T031 [US1] Split a lease's text into clauses
      Req:     REQ-005
      Design:  docs/design/ocr.md
      Files:   src/tokelo/ocr/clauses.py, tests/ocr/test_clauses.py
      Verify:  the tests are written first and fail; then the sample lease splits into 20 clauses,
               and the catalogue flags the ten planted ones and leaves the fair ones alone
      Done:    each clause keeps its number, its page and its text. A bare section number needs its
               full stop, so '28 February 2027 is…' is not clause 28
- [x] T032 [US1] Write the rule catalogue, each rule with its explanation and section
      Req:     REQ-005, REQ-006
      Design:  docs/design/ocr.md
      Files:   src/tokelo/ocr/rules/__init__.py (the loader), src/tokelo/ocr/rules/lease-terms.toml,
               tests/unit/test_rules.py
      Verify:  the tests are written first and fail; then each rule flags its example and not its
               counter-example, and every rule cites a section from T022's curated set
      Done:    10 rules — the seven the task named, plus late-payment penalties, entry without
               notice and receipts. A rule citing a section outside docs/legal/, or failing its own
               example, is refused when the catalogue loads rather than found in front of a tenant
- [x] T033 [US1] Flag the clauses, and never call one lawful
      Req:     REQ-005, REQ-007
      Design:  docs/design/ocr.md
      Files:   src/tokelo/ocr/flags.py, tests/ocr/test_flags.py
      Verify:  the tests are written first and fail; then matching clauses are flagged with their
               rule, and the rest read "no issue found by these checks"
      Done:    the flags are stored against the lease — each clause keyed by its ordinal, so a
               redelivered job rewrites the same items and a tenant sees what they saw the first
               time. Every clause comes back, flagged or not: a tenant reads their own lease, not
               a list of its worst lines. A flag copies the explanation, the sections and the
               catalogue's version, so what was shown stays readable after the rules improve
- [x] T057 [US1] Wire the `ocr` worker: the lease job, the fan-out and the analysis
      Req:     REQ-003, REQ-004, REQ-005, REQ-017
      Design:  docs/design/ocr.md §4, §6; docs/design/infrastructure.md §4
      Files:   src/tokelo/ocr/handler.py, src/tokelo/core/store.py, tests/ocr/test_worker.py
      Contract:a lease job reads the object by version, checks it (intake), records it stored,
               stores the pages that carry a text layer and writes one page job for each that
               doesn't; a page job reads its page; whichever invocation makes pages_done equal
               page_count runs the analysis (flags.record)
      Verify:  the tests are written first and fail; then a two-page lease on a stubbed S3 becomes
               an analysed lease with its clauses and flags, a refused file becomes a failed
               document carrying its reason, and a redelivered job changes nothing
      Done:    an upload on staging has somewhere to go — the dead-letter alarm stops being the
               expected outcome of uploading a lease. A digital lease is finished in the one
               invocation that takes it in, because a text layer costs nothing to read; a scan
               becomes one job per page. `store.finished_page` is the atomic counter the race is
               settled in, and `store.put_page` now answers whether it wrote, so the count can
               only move on a real insert. The routing is by the key's shape, not the queue's ARN
               (ocr.md §7 corrected, with the reason): EventBridge routed on that same key, and a
               message on the wrong queue then does the right thing or nothing
      Note:    numbered after T056 because the gap was found in Phase 3: T028–T033 built every
               piece of this lane and no task wired them to a job
- [x] T034 [US1] Serve a lease's flags
      Req:     REQ-005, REQ-006, REQ-007
      Design:  docs/design/api.md
      Files:   src/tokelo/api/leases.py, tests/api/test_flags.py
      Contract:GET /api/leases/{id}/flags → the flags, each with its explanation, section and the legal-information notice
      Verify:  the tests are written first and fail; then they pass
      Done:    only the lease's own tenant can read them (REQ-001) — another tenant's lease is the
               same 404 as one that never was, because a 403 would confirm it exists. A lease
               still being read is 409, not half its clauses, which would read as a lease with
               fewer problems than it has. A clause with no flag carries the finding, imported
               from where the worker wrote it so the two can't drift (REQ-007)
- [x] T035 [US1] Web: upload a lease and read its flags
      Req:     REQ-003, REQ-005, NFR-009
      Design:  docs/design/web.md, docs/design/web/lease.svg
      Files:   web/src/…
      Verify:  the tests are written first and fail; then axe reports 0 violations on the screen
      Done:    `/lease/:id` matches the reference, and the uploader links to it. While the workers
               are still reading, the screen waits on the API's 409 rather than showing half a
               lease — half its clauses would read as a lease with fewer problems than it has. The
               pages nobody could read are named by number above every flag, and a clause nothing
               matched carries the API's own finding, so the screen and the rules can't drift into
               saying different things. 12 screen tests, axe clean reading and read. Live data
               from staging waits on `v0.2.0` (T036)
- [ ] T036 [US1] Time a lease end to end on staging
      Req:     NFR-003, NFR-004
      Files:   tests/e2e/test_lease_timing.py
      Verify:  a 10-page digital lease's flags arrive in under 2 minutes, p95, and a scanned page takes under 30 s
      Done:    it runs against staging in the release pipeline

- [ ] T060 [US1] Stop the rules flagging clauses that only share their words
      Req:     REQ-005, REQ-007
      Design:  docs/design/ocr.md §6 (a rule file)
      Files:   src/tokelo/ocr/rules/lease-terms.toml, tests/unit/test_rules.py
      Verify:  the tests are written first and fail; then every rule still catches its example and
               the tenant-signs clauses, and a set of ordinary student-accommodation clauses, such
               as "an inventory is attached to this lease listing each item of furniture the tenant
               will rent with the room", is flagged by nothing
      Done:    a pattern's verbs and nouns match as whole words, so "attached" is not "attach" and
               renting furniture is not rent arrears. The catalogue's version moves on, so a flag
               stored under the old patterns still says which catalogue made it
      Note:    found by running the catalogue over a real student-accommodation lease template:
               171 clauses, one flag, and that one a furniture list read as a seizure clause
- [ ] T061 [US1] Catch the liability, services, deposit and cancellation-penalty terms real leases use
      Req:     REQ-005, REQ-006
      Design:  docs/design/ocr.md §6 (a rule file)
      Files:   src/tokelo/ocr/rules/lease-terms.toml, tests/unit/test_rules.py
      Verify:  the tests are written first and fail; then each clause below is flagged by its rule,
               and T060's ordinary clauses are still flagged by nothing
      Done:    `waiver-of-rights` also catches "shall not be (held) responsible for … howsoever
               caused" and "shall have no claim against the landlord" (CPA-48, GT-REG-3). A new
               `services-cut-no-recourse` rule catches a term that leaves the tenant no claim when
               water, electricity or gas is cut (GT-REG-13, GT-REG-3). `deposit-refund-delayed`
               also catches a refund made conditional on completing the lease or a number of months
               (RHA-5). A new rule catches a charge on a tenant who cancels, stated as a whole month's
               rent or more, and its explanation says only what CPA-14(3)(b) says: a *reasonable*
               cancellation penalty. Every clause in the tests is written for them, in the style of
               student-accommodation leases, not copied from any real tenant's lease. Also caught,
               from PR #67's review: "may lock the tenant out", "the tenant's personal movable
               property may be removed" (more than one word before the noun), and "the deposit
               will bear no interest"
- [ ] T062 [US1] Split scheduled leases into unambiguous clauses, without the page furniture
      Req:     REQ-005
      Design:  docs/design/ocr.md §6 (splitting into clauses) — amend it first, in its own PR: a
               clause under a "Schedule X" heading is labelled with its schedule, and a line that
               repeats on most pages (a page number, "Tenant Initial") is dropped before splitting
      Files:   src/tokelo/ocr/clauses.py, tests/ocr/test_clauses.py, tests/ocr/ (a synthetic
               scheduled lease)
      Contract:Clause.label for a clause in a schedule reads like "Schedule B 4.1"; elsewhere it is
               unchanged, so T028's samples split exactly as they do now
      Verify:  the tests are written first and fail; then a synthetic lease with Schedules A, B and
               C, each numbered from 1 and each page footed "Page n of N · Tenant Initial", splits
               into clauses whose labels are unique and whose text contains no footer line
      Done:    a flag, the lease screen and a dossier name a clause a tenant can find in their
               lease, and no clause's text ends in the page's initials boxes
**Checkpoint:** US1 is independently demoable on staging.

---

## Phase 4 — US2 Keep tamper-evident inspection evidence

- [x] T037 [US2] Fingerprint each evidence file as it's stored
      Req:     REQ-008, REQ-011
      Design:  docs/design/evidence.md
      Files:   src/tokelo/evidence/digest.py, src/tokelo/evidence/handler.py,
               tests/evidence/test_digest.py, tests/fakes.py
      Verify:  the tests are written first and fail; then each file's SHA-256 and time of storage are
               recorded, with an audit entry
      Done:    the `evidence` worker takes the digest from the stored object, not from the client —
               by version, streamed a chunk at a time so a 20 MB photo isn't held whole, and with
               `stored_at` taken from the object's own LastModified rather than whenever the queue
               got round to it. An object bigger than its kind allows fails with the reason, caught
               by a HEAD before a byte is read. The digest is written under a condition, so a
               redelivery cannot change it and the audit entry cannot double
- [x] T038 [US2] Record each photo's capture metadata, and never invent it
      Req:     REQ-009
      Design:  docs/design/evidence.md
      Files:   src/tokelo/evidence/exif.py, src/tokelo/evidence/handler.py,
               tests/evidence/test_exif.py, tests/fixtures/photos/
      Verify:  the tests are written first and fail; then capture time, device and GPS are read
               where present, and "not recorded" where absent
      Done:    stored with the file's record, and on the timeline at the time the photo was taken
               — a photo that doesn't know when it was taken gets no entry rather than one dated
               to the upload. The EXIF is read from the first chunk the digest already streamed
               (a JPEG caps that segment at 64 KB), so a 20 MB photo is never held whole and
               there is no second download. A file that can't be read records nothing and is not
               a failure. The coordinates store as Decimal: DynamoDB has no float and boto3
               refuses one, which `Capture.item()` had been handing it
- [x] T039 [US2] Verify that a file is unchanged
      Req:     REQ-010, REQ-011
      Design:  docs/design/evidence.md, docs/design/api.md
      Files:   src/tokelo/api/evidence.py, tests/api/test_verify.py
      Contract:POST /api/evidence/{id}/verify → api.md §6's Verification:
               {matches, recorded_sha256, computed_sha256, verified_at}
      Verify:  the tests are written first and fail; then an unchanged file matches and a changed one doesn't
      Done:    each verification is an audit entry. The recorded version is what's read, so an
               edited photo uploaded over the original can't pass for it; the digest is taken
               by the same code the worker used (`digest.sha256_of`). A lease, someone else's
               file, or a version that is gone is a 404; a file not fingerprinted yet is a 409
- [x] T059 [US2] Make the tenant's row on their first upload, so their uploads are audited
      Req:     REQ-011
      Design:  docs/design/api.md §4 (Identity: "On a tenant's first request, it inserts their
               `Tenant` and `AuditSubject` rows")
      Files:   src/tokelo/api/uploads.py, tests/api/test_presign.py
      Verify:  the tests are written first and fail; then an upload requested through the `api`
               and fingerprinted by the `evidence` worker leaves an `upload` audit entry
      Done:    `POST /api/uploads` makes the row (idempotently: the pseudonym never changes), so
               both workers find the tenant and file the upload. Until now nothing called
               `create_tenant`, and every upload's audit entry was silently skipped. Uploads made
               before this fix stay unaudited: their events are gone
- [x] T040 [US2] Web: upload evidence, see its metadata, and verify it
      Req:     REQ-008, REQ-009, REQ-010, NFR-009
      Design:  docs/design/web.md §6 (the evidence screen), docs/design/web/evidence.svg
      Files:   web/src/routes/Evidence.tsx, web/src/routes/Evidence.test.tsx,
               web/src/components/EvidenceCard.tsx, web/src/components/NotRecorded.tsx,
               web/src/components/VerifyButton.tsx, web/src/lib/evidence.ts,
               web/src/api/client.ts, web/src/api/types.ts, web/src/App.tsx,
               web/src/index.css, web/src/components/Uploader.tsx, web/src/test/render.tsx
      Verify:  the tests are written first and fail; then axe reports 0 violations on the screen
      Done:    `/evidence` matches the reference, checked by eye in a headless browser at phone
               width. Each photo, notice and export shows its capture details ("not recorded"
               where the photo carries none, and never the coordinates), its digest and when it
               was stored. "Verify this file" asks the API and says "Unchanged", or raises an
               alert with both digests. 14 screen tests, axe clean listed and verified. A
               finished evidence upload links here. Live data from staging waits on a release,
               as T035's did

**Checkpoint:** US2 is independently demoable on staging.

---

## Phase 5 — US3 Compile a dispute dossier

- [x] T041 [US3] Put notices and WhatsApp exports on the timeline
      Req:     REQ-012
      Design:  docs/design/dossier.md, docs/design/evidence.md §4, §6
      Files:   src/tokelo/dossier/timeline.py, tests/dossier/test_timeline.py, tests/fixtures/timeline/,
               src/tokelo/evidence/handler.py, src/tokelo/core/store.py,
               tests/evidence/test_timeline_entries.py, services/evidence/Dockerfile, pyproject.toml
      Verify:  the tests are written first and fail; then a synthetic WhatsApp .txt export and
               notices become dated entries
      Done:    entries sort into time order. The `evidence` worker writes them at upload: an export
               one entry per message (SAST read into UTC, continuation lines joined, summaries cut
               to 500), batched; a notice dated by its photograph, then its PDF's creation date,
               then labelled "uploaded on". An export with no message fails with the reason and
               keeps its digest. A photo's entry is now in UTC like the rest (it carried the
               photograph's offset, which the text sort key would misorder). The evidence image
               now installs Pillow and pypdf from uv.lock: without Pillow, T038's EXIF read
               would have raised on Lambda for every photo. A delivery that fails after the
               digest is now retried to the end (the worker stopped at any digest, so the retry
               was acknowledged and the entries never written)
- [x] T042 [US3] Request a dossier, and refuse an empty one
      Req:     REQ-013
      Design:  docs/design/api.md §4 (a dossier request), §6 (what a dossier may hold, the view,
               download links)
      Files:   src/tokelo/api/dossiers.py, src/tokelo/dossier/selection.py,
               src/tokelo/api/handler.py, src/tokelo/api/views.py, src/tokelo/api/storage.py,
               src/tokelo/core/model.py, tests/api/test_dossier_request.py
      Contract:POST /api/dossiers {document_ids} → 202 {dossier_id}; the job request is an object in
               S3 (ADR-0003), api.md §6's shape. GET /api/dossiers/{id} → api.md §6's DossierView
      Verify:  the tests are written first and fail; then an empty selection, one of more than 150
               documents, and one naming a document that isn't the tenant's or isn't finished are
               each refused with the reason; a ready dossier's link names its recorded version and
               expires in 5 minutes
      Done:    the request reaches the `dossier` queue as its job object, and the tenant can follow
               the dossier to its download. The selection rule lives in `dossier/selection.py`, so
               the worker checks it again in the same words (T043). An ID that isn't a UUID is
               refused before the store is asked, since a prefix of a real ID would find it. The
               link is SigV4 for the bucket's regional host, like the uploads' now (the T025 fix
               below)
- [x] T043 [US3] Compile the dossier PDF
      Req:     REQ-013, REQ-011
      Design:  docs/design/dossier.md
      Files:   src/tokelo/dossier/pdf.py, src/tokelo/dossier/sanitize.py,
               src/tokelo/dossier/handler.py, src/tokelo/core/store.py, src/tokelo/core/jobs.py,
               services/dossier/Dockerfile, pyproject.toml, uv.lock, tests/dossier/test_pdf.py,
               tests/dossier/test_sanitize.py, tests/dossier/test_worker.py, tests/pdfs.py,
               tests/fakes.py, tests/integration/test_store.py, tests/unit/test_images.py
      Verify:  the tests are written first and fail; then the PDF has its index, the records in time
               order, each file's metadata and digest, and the cited sections
      Done:    stored in S3 for the tenant to download, with an audit entry. The worker builds from
               the dossier's own list in the tenant's partition, checked again with the api's rule,
               and never from the job object's. It reads each file by its recorded version, and a
               file that no longer matches is in, marked red. Only `ready` and `failed` finish it:
               a retry rebuilds, the third failure marks it failed, and `ready` is written once,
               with the version the download link names. The copied pages lose their scripts,
               links, forms and attachments. The image carries ReportLab, pypdf and Pillow from
               uv.lock and the curated law; built locally, it makes a 13-page dossier from the
               fixtures. Measured: a 5 MB export (43,385 messages, 4,504 pages) builds in 41 s and
               380 MB here, so a dossier takes at most 5 MB of chat, refused with its reason
- [ ] T044 [US3] Web: build and download a dossier
      Req:     REQ-013, NFR-009
      Design:  docs/design/web.md, docs/design/web/dossier.svg
      Files:   web/src/…
      Verify:  the tests are written first and fail; then axe reports 0 violations on the screen
      Done:    matches the reference, with live data from staging

**Checkpoint:** US3 is independently demoable on staging.

---

## Phase 6 — US4 Ask a rights question

- [ ] T045 [US4] Write the curated topics, each answer citing its sections
      Req:     REQ-014, REQ-006
      Design:  docs/design/navigator.md
      Files:   docs/legal/topics/*.md, tests/unit/test_topics.py
      Verify:  the tests are written first and fail; then every topic cites at least one section,
               and only sections in T022's curated set
      Done:    the topics include repairs, entry, deposits, lock-outs and services, and eviction
- [ ] T046 [US4] Answer a question, or say it's outside the topics
      Req:     REQ-014
      Design:  docs/design/navigator.md, docs/design/api.md
      Files:   src/tokelo/api/navigator.py, tests/api/test_navigator.py
      Contract:POST /api/navigator {question} → {topic, answer, sections} or {outside: true, refer_to}
      Verify:  the tests are written first and fail; then curated questions get their topic, and
               others are told plainly and pointed to the Rental Housing Tribunal
      Done:    no answer cites case law
- [ ] T047 [US4] Web: ask a question
      Req:     REQ-014, NFR-009
      Design:  docs/design/web.md, docs/design/web/navigator.svg
      Files:   web/src/…
      Verify:  the tests are written first and fail; then axe reports 0 violations on the screen
      Done:    matches the reference, with live data from staging

- [ ] T063 [US4] Answer being moved to another room, and complaining to the Tribunal
      Req:     REQ-014, REQ-006
      Design:  docs/design/navigator.md §6 (a topic file; what the topics cover — add the two)
      Files:   docs/legal/topics/moving-rooms.md, docs/legal/topics/the-tribunal.md,
               docs/legal/topics/eviction.md, docs/legal/topics/landlord-entry.md,
               tests/api/test_navigator.py, tests/unit/test_topics.py
      Verify:  the tests are written first and fail; then these match a topic: "Management says I
               must move to another room because of renovations", "Can the landlord move me to a
               different room?", "They want me out by tomorrow", "Can the caretaker use the spare
               key to open my room?", "What happens if I complain to the Rental Housing Tribunal?";
               and T046's out-of-scope set is still outside
      Done:    `moving-rooms` is written from RHA-4(5)(c) and (d)(ii), GT-REG-9(1) and GT-REG-10
               alone; it says what the law requires and never that a move is lawful or not.
               `the-tribunal` is written from RHA-13 alone: who may complain, mediation and a
               hearing, and s 13(7) exactly — until a ruling or three months, whichever is
               earlier, no eviction, rent still paid, maintenance still done. The eviction and
               entry topics catch "must move to", "out by" and "spare key". Katlego reads both
               answers before they reach a screen, as with T045

**Checkpoint:** US4 is independently demoable on staging.

---

## Phase 7 — Hardening and release

- [ ] T048 [POL] Delete an account and everything in it
      Req:     REQ-016
      Design:  docs/design/api.md, docs/design/web.md, docs/design/web/account.svg
      Files:   src/tokelo/api/account.py, tests/api/test_delete_account.py, web/src/…
      Verify:  the tests are written first and fail; then the tenant's files and records are gone,
               and the audit log keeps its entries without the tenant's identity
      Done:    the web app deletes the Cognito user with the tenant's own token
- [ ] T049 [POL] Measure the API's speed in the release pipeline
      Req:     NFR-001, NFR-002
      Files:   perf/upload-url.js, perf/first-request.js
      Verify:  k6 reports an upload URL at p95 < 500 ms warm, and the first request after 15 minutes idle within 30 s
      Done:    both run in the release pipeline, with their `req:` lines
- [ ] T050 [POL] Set the service level objectives, including the dead-letter rate
      Req:     NFR-007
      Files:   docs/ops/slo.toml
      Verify:  `scripts/realm/realm release slo-check` passes; the objective for jobs reaching a
               dead-letter queue is at most 1% over 7 days
      Done:    the release's watch window reads them
- [ ] T051 [POL] Record the inspections: network isolation and the budget
      Req:     REQ-018, REQ-019, NFR-008
      Files:   docs/ops/inspections.md
      Verify:  the deployed route tables and security groups, and the budget, are checked against
               REQ-018, REQ-019 and NFR-008, with the commands and their output
      Done:    each inspection is dated, with what it found
- [ ] T052 [POL] Pass the Concept and Development gates
      Req:     none — lifecycle gates (GATES.md)
      Files:   REQUIREMENTS.md (states), GATES.md
      Verify:  `realm trace` shows every requirement in the first release approved, with its tasks
               and tests; `realm gates` passes; and the curated law is re-checked — the PIE Act's
               currency confirmed against a point-in-time source, and the Rental Housing Amendment
               Act 35 of 2014 still unproclaimed (docs/legal/README.md)
      Done:    both gates have dated entries with their evidence
- [ ] T053 [POL] Release v1.0.0: staging, UAT, production, promote (with Katlego's go-ahead at each step)
      Req:     none — the release (GATES.md, Release)
      Verify:  the release record shows every check passed and the UAT sign-off; production is
               applied through realm-infra; the promote workflow succeeds and the watch window holds
      Done:    the Release gate has its dated entry
- [ ] T056 [POL] Make the `ocr` image reproducible
      Req:     none — supply chain (the kit's DESIGN.md §9: build twice, compare digests)
      Files:   services/ocr/Dockerfile
      Verify:  the release record's Images table says Reproducible: yes for `ocr`, as it does for the
               other three
      Done:    two builds of the same commit give the same digest. The apt install T029 adds is what
               differs (v0.1.0 to v0.1.2, 2026-09-20); SOURCE_DATE_EPOCH and a pinned package set are
               the usual answer
- [ ] T054 [POL] Sweep for placeholders: no `TODO`/`FIXME`/stub bodies/hard-coded sample data
      remain outside of tasks that explicitly declared them, and each declared one has an open
      follow-up task ID.
      Req:     none — the kit's closing sweep
      Verify:  the gate's placeholder sweep is clean on `main`
      Done:    nothing ships unfinished

---

## Secret Realm: every task traces to a requirement

Every task also carries a **Req:** field, next to Design, Files, Contract, Verify and Done:

```
      Req:     REQ-012, NFR-003          the requirements it serves
      Req:     none — <why>              tooling, refactoring or docs: say which
```

`scripts/realm/realm trace` (part of the gate) refuses a task without one, a commit that names no
task, and an approved requirement that no task or test names.

## Standing tasks

- [ ] T000 [MNT] Keep the project maintained: dependency updates, runtime upgrades, and the weekly gate's findings
      Req:     none — preventive and adaptive maintenance (ISO/IEC 14764)
      Verify:  the weekly realm-scheduled run is green
      Done:    never: it stays open for the life of the project

- [ ] T060 [MNT] Clear the dependency advisories the gate found
      Req:     none — dependency maintenance
      Found:   2026-11-04: 118 advisories on `main`, 6 critical. This task bumps what can move now.
      Left:    pypdf 6.21.4, once it clears the 7-day cooldown (exemptions expire 2026-11-12: run
               `uv lock --upgrade-package pypdf`). zod 3.x, minimatch 10.x and deepmerge, all through the
               shadcn CLI (exemptions expire 2027-02-04): move shadcn out of `dependencies`, or upgrade it
               when it takes the fixed versions.
      Verify:  `bash scripts/gate.sh` passes with `osv-scanner.toml` removed
      Done:    `osv-scanner.toml` holds no entry for this task

- [x] T061 [MNT] Sync the kit's gate, hook and CI
      Req:     none — kit maintenance
      Verify:  `bash scripts/gate.sh` passes; a change touching only `.claude/` reports a green `gate`
      Done:    `scripts/gate.sh` ends with the kit commit it came from
