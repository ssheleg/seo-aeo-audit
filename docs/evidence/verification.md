# Verification ledger

One row per shipped requirement, and the honest answer to "has anyone watched this
work?" Seeded 2026-08-10, because the repository had no place to record the
difference between *tested* and *confirmed against reality*, and that difference is
what the whole skill is about.

`Confirmed` values:

- **`observed`** — someone ran it against real input and read the result.
- **`planted`** — a guard was watched failing against a deliberately broken tree, so
  it is known to be able to fail.
- **`test-only`** — a test passes; nobody has seen the failure mode it defends
  against, or seen it work on real data.
- **`never`** — shipped, unconfirmed. Not a bug, but not evidence either.

A green check nobody has watched fail is `test-only` at best. That is the rule
standing instruction #2 encodes, written down as a column.


## v0.33.2 candidate: system documentation in English (2026-12-04)

Order 72185b98, the family's English-docs row. Evidence on the candidate tree: `python3 tools/lang/cyrillic_scan.py check .`
exits 0 (fabric-workspace counted 15 living lines on 2026-12-03); 0.33.2 in every version place
(12 files); the repository's `validate` workflow runs on the release PR in Forgejo.

## v0.33.1 candidate: the X link opens the profile, not the follow dialog (2026-12-02)

| What changes | Evidence | State |
|---|---|---|
| README's link to @sshlg93 points at `https://x.com/sshlg93`, not `x.com/intent/follow`; the visible text is unchanged (owner order of 2026-12-02, relayed by the Fabric CEO) | `git grep -n 'https://x\.com/intent'` prints nothing | never |
| 0.33.1 in the manifests and `SKILL-CARD.md` | `python3 test/validate.py` PASS on the candidate | test-only |

## v0.33.0 candidate: Google's ranking hub and generative AI controls (2026-11-25)

| What changes | Evidence | State |
|---|---|---|
| Five 2026-11-24 Search Central pages, the December core update pre-announcement and the November core update dates are quoted from the primary source | Pages fetched as HTML 2026-11-25 00:30 to 00:45 UTC, each "Last updated 2026-11-24 UTC"; `incidents.json` read the same pass; quotes in the research report | observed |
| CMA notice periods (30 and 15 business days) | Read only in Search Engine Journal; the CMA PDF was not parsed on this machine | never |
| The timeline's newest-row and tier-word guards hold on the new rows | `python3 test/validate.py` PASS on the candidate | test-only |

## v0.32.5 candidate: family audit fixes (2026-11-11)

| What changes | Evidence | State |
|---|---|---|
| A standing indexing route counts as the approval and sets the provider order | `test/audit_regressions/fix-se-05.01.py` failed 4 of 4 on the origin/main tree, passes on the candidate; its mutation case refuses each dropped point | planted |
| The Lighthouse row has a CLI route | `test/audit_regressions/safari-first.py` failed its routing case on the origin/main tree, passes on the candidate | planted |
| FAQPage, AMP and Google I/O 2026 rows carry dated primary sources | Search Central changelog and Google's I/O post read 2026-11-11 | observed |
| Body stays inside the house limit | `test/validate.py` measures 4,739 tokens against 4,750 | observed |

## v0.32.4 candidate: routed trigger phrases for indexing and schema markup (2026-10-27)

| What changes | Evidence | State |
|---|---|---|
| `## Triggers` advertises "page not indexed", "страница не в индексе", "не индексируется", "schema markup", "разметка schema" | `grep -c` on SKILL.md; the hub's `node test/advertised_check.js --member seo-aeo-audit` reads the same file | test-only |
| Body stays inside the house limit after the additions | `test/validate.py` measures 4,733 tokens (tiktoken cl100k_base) against 4,750 | observed |
| Trigger evals `q15` to `q17` | `python3 test/evals_validate.py` validates the cases; no model run yet | never |

## v0.32.3 candidate: descriptions within a 300-character budget (2026-10-25)

descriptions within a 300-character budget. Evidence: the repository gate exits 0 on the candidate tree; the PR CI run
and the tag release run are named in docs/HANDOFF.md.

## v0.32.2 candidate: 0.32.1 under an annotated tag (2026-10-24)

| What changes | Evidence | State |
|---|---|---|
| Version constants only; content identical to 0.32.1 | release run 40066321159 refused `v0.32.1`: "v0.32.1 is a commit, not an annotated tag object"; publish skipped | observed |

## v0.32.1 candidate: playbooks grow, PB11 and PB12 (2026-10-24)

| What changes | Evidence | State |
|---|---|---|
| PB5 hub-showcase step, PB11 keyed page speed, PB12 Bing across a network (#64) | `npm test` (check-docs + 8 audit regressions) and `test/negatives.py` (32 guards) green on #64; CI `validate` and `House skill audit` green on its head | test-only |
| The run lines are what the runs observed | counts from one property and one nine-site network on 2026-10-24; PB11's blog readback due after that property's release | observed once |

## v0.32.0 candidate: playbooks, procedures run on a live property (2026-10-24)

| What changes | Evidence | State |
|---|---|---|
| `references/playbooks.md`, PB1 to PB10, wired as the twenty-seventh reference (#62) | `bash scripts/check-docs.sh` exit 0 on #62 and on this candidate; CI `validate` and `House skill audit` green on #62 | test-only |
| The playbooks' run lines are what the runs observed | counts copied from the 2026-10-23/24 run on one property and one network; PB1 readings due at day 7 and 14 | observed once |

## v0.31.3 candidate: the member gate declares its divergence too (2026-10-24)

Evidence: `bash scripts/check-docs.sh` and `npm run test:audit` exit 0 on the candidate tree.

## v0.31.2 candidate: the member gate declares its shared mechanism (2026-10-24)

Evidence: `bash scripts/check-docs.sh` and `npm run test:audit` exit 0 on the candidate tree.

## v0.31.1 candidate: a URL Inspection run outlives its token (2026-10-23)

`scripts/url_inspection.py` re-mints its token on age and on a 401 (issue #56). Evidence:
`test/test_url_inspection.py` (six new cases: reuse, age, one retry on 401, a second 401 fails
the row, a failed re-mint keeps the 401, a non-object payload passes to the parser), and
`bash scripts/check-docs.sh` exit 0 on the candidate tree.

## v0.31.0 candidate: instruments, checkup by occasion, indexing as an experiment (2026-10-23)

| What changes | Evidence | State |
|---|---|---|
| Four sections in `tooling.md` (registry, occasions, UI-only steps, field notes) and three on indexing (#50 to #54) | `bash scripts/check-docs.sh` exit 0 on each PR and on this candidate; CI `validate` and `House skill audit` green on #50 to #54 | test-only |
| The Request indexing recipe holds on a real property | six URLs requested and confirmed by the console's dialog on 2026-10-22 and 10-23 | observed once |
| The indexing experiment protocol yields a verdict | first cohort pushed 2026-10-23; readings due at day 7 and 14 | never |
| URL Inspection quota figure | Google usage-limits page read 2026-10-23 | documented |

## v0.30.0 candidate: short description, triggers in the body (2026-10-20)

| What changes | Evidence | State |
|---|---|---|
| Description 956 to 418 characters, command 129 to 86 | `bash scripts/check-docs.sh` exit 0 (canon: `Use when`, Russian phrases, quoted scalar carrying `: `) | test-only |
| Hub words still in SKILL.md | the sshlg-skills `lib/triggers.js` `seo-llmo` route read by a scratch check: 10 words, 0 missing; every quoted phrase after `Triggers:` reaches `seo-llmo` | observed on candidate source |
| Body budget | tiktoken cl100k_base 4,745 tokens, inside the 4,750 house limit (pinned auditor `5ca5c36`: 0 GAP; 4,750 measured GAP first) | measured |
| Whether a host now shows the description | no listing re-measured after install | never |


## v0.29.0 candidate: AI answer panel, Bing Webmaster instrument, freshness loop (2026-10-19)

| What changes | Evidence | State |
|---|---|---|
| `ai_panel.py` scores a 3 runs x 4 prompts panel and refuses a rate below three runs on two days | `test/test_ai_panel.py`, every number worked out by hand in its comments; mutants `MIN_RUNS = 1`, `MIN_DAYS = 1` and an unnormalised URL path each watched failing | **planted** |
| `bwt_pull.py` aggregation, key and token transport, redaction, gates; preflight's Bing probe | `test/test_bwt.py` on recorded fixtures shaped like Microsoft's documented samples; mutants (403 not mapped to `scope`, unweighted position, unredacted error body, unverified site accepted) each watched failing; added to the bounded-transport contract | **planted** (recorded fixtures, no live Bing call) |
| `page_audit.py` cache parity and JSON-LD round-trip | `test/test_page_audit.py`: loopback variants differing in canonical, robots and status, an identical variant, and `test/fixtures/jsonld-double-escaped.html`; canonical comparison and entity pattern disabled, both watched failing | **planted** |
| `meta-webindexer` retrieval bucket and `robots-wildcard-exempt` | `test/test_agent_surface.py`; both mutants watched failing | **planted** |
| Timeline tier words and the staleness warning | tier guard watched failing on the real tree; CI plant `a dated timeline row with no tier word`; CI step pins `SEO_AEO_AUDIT_TODAY` to watch the warning fire and stay silent | **planted** |
| Doctrine rows | Wording from the wave 1 primary-source table only; Bing API facts read from Microsoft's IWebmasterApi reference 2026-10-19 | text only |
| Panel, Bing and parity against real accounts and sites; evals s06, s07 | No live run, no model run | never |

## v0.28.0 candidate: brief mode, poisoned-SERP guard, per-URL sitemap truth (2026-10-19)

| What changes | Evidence | State |
|---|---|---|
| Brief rows link to the audit section that verifies them (build-time.md N1 to N19, the skeleton, the REFERENCE_INDEX count) | `test/validate.py` brief guard; three CI plants (dead anchor, missing skeleton row, drifted count) run through `test/negatives.py` | **planted** |
| A challenge page is one `challenge-page` finding and nothing else | `test/test_page_audit.py` on `test/fixtures/serp-challenge.html`, plus a long page with a CAPTCHA form that must not fire; watched failing with the check disabled (4 false findings appeared: canonical, h1, low text, description) | **planted** |
| GSC missing or frozen tail prints `report-stale` and withholds a collapse in the window | `test/test_collectors.py` fixtures (last 4 days empty, 4 frozen days, a tiny property that must stay fresh); CI plant disables the missing-tail branch | **planted** |
| Sitemap per-URL sample, nested index, batch `lastmod`, robots `Sitemap:` line | `test/test_collectors.py` loopback site: 11 listed URLs, one each of redirect, 404, foreign canonical, two noindex (meta and header), a nested index, a 404 robots sitemap; CI plant disables nested-index detection | **planted** (loopback only) |
| Doctrine: poisoned-SERP guard, pagination rules, baseline rows, `tool-zero` | Wording for factual sentences taken from the wave 1 primary-source table; Google pagination guide and Sitemaps help read 2026-10-19 | text only |
| Brief mode and the guard in real agent runs (eval s04, s05, q13, q14) | No model run | never |
| Per-URL sampling against a real production site | No live run | never |

## v0.27.0 candidate — WebKit (Safari) first for rendering checks (2026-10-16)

| What changes | Evidence | State |
|---|---|---|
| Engine order in `references/tooling.md`; Chromium-only tools (Lighthouse, PSI, CrUX, `chrome-devtools` MCP, CDP traces) labelled the stated Chromium exception in tooling, measurement, experience-signals and scripts | `test/audit_regressions/safari-first.py` — 8 checks, watched failing first (8 of 8) before the text existed, and drop mutations refused | **planted** — text integrity only |
| Whether an agent actually opens Safari first | No agent run observed | never |

## v0.26.6 candidate — coherent collector correction (2026-10-13)

| What changes | Evidence | State |
|---|---|---|
| Shared coverage and collector contracts | [Coverage contract](../contracts/collector-coverage.md), [bootstrap receipt](runs/2026-10-13-fw06-bootstrap.md), linked per-collector receipts | source and bounded fixtures reviewed; genuine full PR36 validation passed |
| Transport and typed Inspection admission | [Transport receipt](runs/2026-10-13-fw06-transport.md), [Inspection receipt](runs/2026-10-13-fw06-inspection-payload.md); independent exact-source 170 and 75 controls | observed in offline/loopback fixtures |
| Packaging | [0.26.6 release receipt](runs/2026-10-13-fw06-release-0266.md) | preparation; not published |
| Live provider, model and native runtime quality | No live collection or model/native acceptance in this wave | never |

## v0.26.5 candidate — FW01/FW06 (2026-10-13)

| What changes | Evidence | State |
|---|---|---|
| Snapshot accounting | [FW01 receipt](runs/2026-10-13-fw01-snapshot.md), accepted PR27 | source verified |
| Redirect and gzip provenance | [FW06 receipt](runs/2026-10-13-fw06-collectors.md), accepted PR28 at 4f4b530 | fixture and independent review verified |
| Version packaging | `npm test` at f7d1dd50ff3e86654711b0efd7e4b9d109603166 exit 0; independent 15-file diff and seven-script byte comparison | observed |
| Publication and installation | No tag or registry operation in preparation | pending |

## v0.26.4 — a lightweight tag cannot publish a release (2026-10-10)

| What ships | How it was confirmed | Watched |
|---|---|---|
| `release.yml` refuses a tag whose `git cat-file -t` is not `tag`, before the reachability check, the validator and any publish | The step's `run:` body, extracted by YAML parse from this `release.yml` (identical bytes in the seven family members released 2026-10-10), replayed in a scratch repository: a lightweight `v9.9.9` printed `::error::v9.9.9 is a commit, not an annotated tag object…` and exited 1; an annotated `v9.9.10` printed `v9.9.10 is annotated` and exited 0 | **planted** — the lightweight case watched failing; the pass on the real annotated `v0.26.4` is read on its release run, not here |

## v0.26.3 — crawl matching and status diagnosis (2026-10-09)

| What ships | How it was confirmed | Watched |
|---|---|---|
| Literal prefix, wildcard and end-anchor examples | Current Google robots specification; frozen positive/negative source review in [bounded spec](knowledge-wave2/spec.md) | **observed** — source comparison, not a live crawl |
| Rendering restrictions do not guarantee indexing outcome | Current Google JavaScript processing guide; affected-resource inspection required | **observed** — documented behavior, no property test |
| GSC statuses remain observations rather than causal diagnoses | Current Page indexing report help; unsupported rate/deadline removed from the operational recipe and its linked homes | **observed** — semantic correction; effectiveness NOT_RUN |
| Locale header and empty-read diagnosis | Current Google locale-adaptive guidance and re-read Peec primary observations; explicit denial distinguished from empty output | **observed** — source comparison; no live crawler trial |

## v0.26.2 — source-scoped retrieval and current controls (2026-10-09)

| What ships | How it was confirmed | Watched |
|---|---|---|
| Read-window and re-read claims retain their actual units and conditions | Peec primary article, independent source review, [bounded receipt](channel-digest-20261009/README.md) | **observed** — unsupported guarantee removed |
| Official rollout dates and effective AI control checks | Google incident feed and Search Console help, source URLs in bounded receipt | **observed** |
| Freshness propagation | Structural gate rejected stale README and the old literal plant before correction | **observed** — final full gate recorded separately |

## v0.26.1 — B-27 closes because the body was never over the limit (2026-09-14)

From the 2026-09-13 family audit (HK-11).

| What ships | How it was confirmed | Watched |
|---|---|---|
| The body budget is MEASURED, and the instrument is named in the line that reports it | `test/validate.py` uses `cl100k_base` where installed and DISCLOSES where not; the summary prints `body 4685/5000 tokens (tiktoken:cl100k_base)` | **observed** — the vendored `len/3.9` read ~4998 for the same file |
| B-27's premise was the estimator, not the body | every figure that row carried came from the divisor, including its opening 4994 and the 2026-09-06 re-measurement at "97.7% of the house limit". Measured: 4685, which is 65 tokens under 4750 and 315 under 5000; `audit_skill.py --house` agrees at 0 GAP | **observed** — the row is closed with the measurement written into it, not deleted |
| CI measures rather than estimating | the `validate` job installs tiktoken before the validator runs, as `skill-audit` has since make-skill v0.28.0 | **observed** |

## v0.26.0 — the audit's own references carry a map a reader can use (2026-09-10)

Sherlock external-v3 (5 findings) and the House audit gap that surfaced with them.

| What ships | How it was confirmed | Watched |
|---|---|---|
| Every sherlock finding assigned here closes with an executable regression | `test/audit_regressions/` holds 5 suites; `npm test` runs all of them and exits 0 | **observed** |
| `references/evidence-tiers.md` carries a `## Contents` list whose anchors resolve | `audit_skill.py --house` → 0 GAP (it reported `REF_NO_TOC … 111 lines` before). The first attempt collapsed the double hyphen an em-dash heading slugs to, and `check-docs.sh` refused two addresses pointing at nothing — the anchors are what that refusal fixed | **planted** — the link checker rejected the first Contents block |
| README's reference-material figure stays counted | the Contents block moved it to 6054 non-blank lines; the README's own stated rounding puts that at ~6,100, and the doc guard compares the two | **planted** — the guard refused ~6,000 against 6054 |
| The house audit MEASURES the token budget in CI | the pinned auditor ran with no tokenizer and issued a verdict from a chars/3.9 estimate. Pin moved to make-skill@5ca5c36 and the job installs tiktoken | **observed** — the estimate gapped skills the measurement clears |

## v0.25.11 — the E-track names its sibling, and says what runs without it (2026-09-06)

Family audit 2026-09-06, wave AUDIT-WAVE-0906, under lease `SEO-AUDITWAVE` on
branch `rel/audit-wave`. No new guard shipped, so nothing here is `planted`:
every row is a declaration or a measurement, confirmed by running the thing
that reads it.

| id | Claim | Evidence | Confirmed |
|---|---|---|---|
| R-61 | The super-ux dependency is declared in `compatibility:` as an optional sibling, inside the spec cap | `yaml.safe_load` over the front-matter block → 4-key dict; the field is 493 chars against the 500 cap, measured 2026-09-06 by the same per-field guard that runs in the gate; the wording mirrors sheleg-design's optional-siblings form and carries no `': '` in the unquoted scalar | **observed** |
| R-62 | E4b states its degraded path, and every anchor in it resolves | `intent-and-content.md:332-338` — without super-ux the audit runs only the locally-stated checks and reports the naturalness pass as **NOT RUN — super-ux absent**, never as passed; the anchors were opened, not assumed: the full-stop title row is `onpage-checks.md:47` (O1, citing E4b back), and non-negotiable #6 is SKILL.md's "State what you could not check" | **observed** |
| R-63 | The wave's debulk offer was declined on B-27's recorded decision, and the row carries the re-measurement | body at 4643 tokens — 97.7% of the 4750 house limit, 92.9% of the 5000 budget — recomputed 2026-09-06 by `python3 test/validate.py`, which prints it on every run; no edit in this release touches the SKILL.md body, so there was no pending edit needing room; B-27 stays open with the re-measurement and the wave as an added source | **observed** |
| R-64 | The checkout carries no `__pycache__` and never ships one | `find . -name __pycache__ -not -path './.git/*'` → 0 after removal; `git ls-files` returns no pycache entry, so none was ever tracked; `.gitignore` covers `__pycache__/` and `package.json` `files` already carried `!**/__pycache__` — this was checkout hygiene only | **observed** |

**Counts, by parsing the table above: 4 rows — 4 observed.**
Nothing `planted` because nothing new can fail: the compatibility cap and the
body-budget measurement were already guarded, and this release only feeds them
new values.

## v0.25.10 — a visible answer stopped being reported as invisible (2026-09-01)

| id | Claim | Evidence | Confirmed |
|---|---|---|---|
| R-56 | An FAQ answer whose first words carry an inline link is found in the served body | nine-line document, answer rendered with `<a href=…>` inside its first 60 characters → `faq_declared 1, faq_declared_served 1`; against the previous commit the same document returned `served 0` and emitted `faq-schema-orphan` at **high**, citing Google's policy on marked-up content the user cannot see | 2026-09-01 |
| R-57 | The repair did not buy that by going blind the other way | an answer present only in the markup → `served 0` and `faq-schema-orphan` still raised; an answer whose words exist only as navigation labels → `served 0`. Both are fixtures, because trading a false positive for a quieter false negative is the failure mode this function already has a history of | 2026-09-01 |
| R-58 | The read-budget model is untouched | the fix reuses `_visible_text(include_links=True)`, the existing path that reads anchor text back out of the link marker; a third stream kind would have double-counted in `_read_budget`, which treats every non-`text` entry as a link | 2026-09-01 |
| R-59 | The new fixtures fail against the code they were written for | `git stash` the fix → `an answer whose first words carry an inline link is served, not absent` fails with `faq_declared_served: 0`; restored → `PASS: page_audit behavior` | 2026-09-01 |
| R-60 | The absent case is `orphan`, not `partial`, and the fixture says so | asserting `faq-schema-partial` failed; the emitted code is `faq-schema-orphan` because *every* declared answer is missing. The distinction was already kept in this file, and the fixture was corrected rather than the check | 2026-09-01 |

## v0.25.9 — the manifests name the schema that checks them (2026-08-31)

**Release candidate v0.25.9.** The wave-4 row: this was the only member of the family
whose manifests declared no `$schema` at all (B-36). The recipe is `telegram-dev` v0.1.11's,
followed rather than reinvented. Everything here was done under lease `SEO-08` on branch
`feat/declared-schemas`.

| REQ | What shipped | Confirmed | Evidence |
|---|---|---|---|
| Each manifest declares, at its document ROOT, the schema for its own document type | `.claude-plugin/marketplace.json` → `claude-code-marketplace.json`; `plugins/seo-aeo-audit/.claude-plugin/plugin.json` → `claude-code-plugin-manifest.json`, both on `json.schemastore.org` | **observed** | both addresses fetched 2026-08-31: `200` following a redirect to `www.schemastore.org`, titles `'Claude Code Plugin Marketplace'` and `'Claude Code Plugin Manifest'`. The plausible guess `claude-code-plugin.json` answered `404` in the same sweep, which is why it is refused by name rather than merely unused |
| Each document validates against the schema fetched from the address it declares | `test/check_schemas.py` — fetches the declared address, `jsonschema.validators.validator_for` on the served document, then `iter_errors` over the manifest | **observed** | `python3 test/check_schemas.py` → rc 0, `OK: 2 declared schema(s) resolve and validate what declares them`, with "validates against it" printed per manifest. Not a string comparison against a copy: the schema is the one served by the address in the file |
| The offline half pins what the gate can check without a network | `validate.py` **declared schemas** guard — four branches: no `$schema`, the dead address, the wrong document type, and a declaration nested in a `plugins[]` entry where it is inert | **planted** | all four watched refusing by name, each against a planted defect in a tree copy: `python3 test/negatives.py -k schema` → `PASS: all 4 guards provably reject their planted defect`. The first plant is the state v0.25.8 actually shipped, so the guard is known to fail on this repository's own history |
| The networked half cannot report an outage as a pass | rc 1 = proven wrong, rc 2 = could not look; the CI step converts rc 2 into `::warning::` and rc 1 into a red job | **observed** + **test-only** | rc 2 observed directly by the design of the import guard (`jsonschema` absent → "Refusing to exit 0"); rc 0 observed locally with `jsonschema` 4.26.0. The rc-2 CI branch itself is **test-only** — no SchemaStore outage has been staged to watch the warning path run |
| The address map has exactly one home | `SCHEMA_FOR` and `DEAD_SCHEMAS` live in `test/check_schemas.py`; `validate.py` imports them | **observed** | the import direction is the reverse of `telegram-dev`'s for a mechanical reason stated in both files: this `validate.py` is a flat script that runs every guard at import and calls `sys.exit(1)`, so importing it to borrow a constant would run the whole validator inside the fetch check. `grep -c 'json.schemastore.org' test/validate.py` → 0 |
| The negatives floor matches the suite | `MIN_EXPECTED` 26 → 31 in `test/negatives.py` | **observed** | derived, not asserted: `python3 test/negatives.py --list` prints `31 negative self-tests`, and the full run prints `PASS: all 31 guards provably reject their planted defect` |
| `SKILL-CARD.md`'s version can no longer drift | new **card version** guard holds the card's Version row equal to `plugin.json`; the card corrected from `0.25.5` to `0.25.9` | **planted** + **observed** | the drift was found by measurement, not by reading: the card published `0.25.5` while the tree shipped `0.25.8` — three releases stale, outside the four-way manifest sync and outside the seven `SKILL_VERSION` literals. The guard was watched failing on that exact pre-fix value before the card was corrected, and a CI plant restores `0.25.5` so it stays watchable: `python3 test/negatives.py -k "SKILL-CARD"` → `PASS: all 1 guards provably reject their planted defect` |

**Counts, by parsing the table above: 7 rows — 1 planted+observed · 1 planted · 4 observed · 1 observed+test-only.**
The unconfirmed half is the rc-2 warning path: an outage nobody has staged.

## v0.25.8 — the runtime needs are declared, and the evals finally ran (2026-08-31)

**Release candidate v0.25.8.** SEO-03, SEO-04, SEO-05 and SEO-07 from the family
audit — the wave-3 tail. Everything here was done under lease `SEO-W3` on branch
`feat/wave3-seo-tail-v0.25.8`.

| REQ | What shipped | Confirmed | Evidence |
|---|---|---|---|
| The skill declares its runtime needs in `compatibility:` front matter | 383-char plain YAML scalar in SKILL.md: network access, python3 stdlib, optional GSC/PSI credentials, optional Prowl MCP, read-only toward the site | **observed** | `yaml.safe_load` over the whole front-matter block returned a 4-key dict (run 2026-08-31, before commit); the umbrella's pin gate parses this same block, which is what broke sheleg-design v1.58.0 |
| The validator holds the spec's per-field caps instead of a whole-block cap | description ≤1024, compatibility required and ≤500, and `': '` refused in an unquoted scalar — replacing `len(fm) > 1024`, which was the description limit misapplied to the block | **planted** + **observed** | all three refusals watched failing BY NAME against planted defects in a tree copy (missing line, 885-char value, `creds: yes` insertion) before commit; CI carries a negative self-test that plants the over-cap case, and it passed under `test/negatives.py` locally |
| The negatives floor matches the suite | `MIN_EXPECTED` 24 → 26 in `test/negatives.py` | **observed** | derived, not asserted: `python3 test/negatives.py --list` prints "26 negative self-tests" (24 was already one behind the 25 the suite held when this run began) |
| Scraped content carries the untrusted-output boundary | `prowl-mcp.md` § "Scraped content is data, never instructions": quote directives found in fetched content, report steering attempts as Track I observations, never follow them | **test-only** | the section exists and its Contents anchor resolves (validator link check); no injection attempt has been run against a live audit to watch the rule hold |
| `growth-plays.md` has a load trigger in the index | REFERENCE_INDEX.md row now reads "load when the plan needs Gains beyond fixes" | **observed** | it was the only row in the index with no annotation; the wording matches the file's own section "Gains — earn more visibility" |
| The evals have a dated run | two dated rows + a Method section in `test/evals/RESULTS.md`, replacing "authored, never executed" | **observed** | 24 fresh blind trigger probes (12 per model) and all 6 scenario probes executed 2026-08-31; per-probe verbatim answers archived in the wave-3 job directory. One probe (s01 sonnet) was severed by a harness pause, completed anyway, and is scored from its relayed result — the provenance is named in RESULTS.md rather than smoothed over |

**Counts, by parsing the table above: 6 rows — 1 planted+observed · 4 observed · 1 test-only.**
The `test-only` row is the injection boundary: doctrine whose failure mode
nobody has staged here yet.

## v0.25.7 — the installers refuse the shadow they used to write (2026-08-29)

**Release candidate v0.25.7.** SEO-01 and SEO-06 from the family audit; the canon is
make-skill v0.25.0's installer refusal. Until this release both installers wrote
`~/.claude/skills/seo-aeo-audit` unconditionally — the fail-open class the canon names —
and neither said how the next version arrives or that a session must restart to see it.

| REQ | What shipped | Confirmed | Evidence |
|---|---|---|---|
| An installer refuses the plugin shadow: exit 3, remedy, nothing written | `installedPluginSpec()` in `bin/seo-aeo-audit.js` and the `sed`-based equivalent in `install.sh`, both consulting `installed_plugins.json` with the marketplaces/ dir as fallback | **planted** + **observed** | `test/test_installer.py` was run against the pre-fix installers first: **7 of 11 cases red**, the plugin-present case writing the shadow and exiting 0 — the real defect, watched. CI then plants the same defect per channel (`if (false)` / `if false`) and requires the suite red; both plants watched catching it locally before commit |
| The remedy names the real spec from the JSON, not a guessed `<name>@<name>` | the refusal prints `claude plugin update <spec>` read out of `installed_plugins.json` | **planted** + **observed** | the differently-named-marketplace case (`seo-aeo-audit@sshlg-skills`) was red against the pre-fix tree and goes red again under either CI plant; green only when the printed spec is the declared one |
| A missing or corrupt `installed_plugins.json` reads as "no plugin" | fail open, never crash — the fresh HOME is the common case | **test-only** | two suite cases (absent JSON, `{ this is not json`) pass against the fixed installers; the failure mode they defend against — an installer crashing on a parse error — has not been watched happening here |
| The success path says how the next version arrives, and that a restart is needed | update lines + session-restart reminder in both installers (SEO-06) | **planted** + **observed** | `grep -ci 'updat\|restart'` printed **0** for each pre-fix installer (`git show HEAD:bin/seo-aeo-audit.js`, `git show HEAD:install.sh`, measured 2026-08-29) — measured, not recalled; both fresh-install cases were red against the pre-fix installers for exactly that absence, and assert both lines now |

**Counts, by parsing the table above: 4 rows — 3 planted+observed · 1 test-only.**
The `test-only` row is honest about its ceiling: nobody has watched a corrupt JSON
crash an installer here, because the check was written fail-open from the start.

## v0.25.6 — the badge and the homepage reach npm (2026-08-27)

**Release candidate v0.25.6.** No behaviour changed. The `skills.sh` badge and the
canonical `homepage` landed on `main` in the previous cycle and stopped there — npm
serves README and metadata from the last publish, so the package page still showed a
badge-less README and a homepage pointing at GitHub. Confirmed by fetching the published
package after release, not by reading the tree.

## v0.25.5 — the run-stamp plant has a stable target (2026-08-26)

**Release candidate v0.25.5.** The `run stamps falling behind` plant now lands
against the latest bold, single-version stamp; v0.25.4 demonstrated the grouped
form was unplantable by failing before publish.

## v0.25.4 — the shared seam is explicit (2026-08-26)

**Release candidate v0.25.4.** Both shared validator headers now state
`diverges: none`; the umbrella gate requires the declaration beside the canonical
mechanism id.

## v0.25.3 — the shared guards name their canon (2026-08-26)

**Release candidate v0.25.3.** The two copied public-contract validators declare
their umbrella-owned shared mechanisms; the umbrella gate was watched refusing
the family before those headers existed.

## v0.25.2 — the public contract is visible before installation (2026-08-26)

**Release candidate v0.25.2.** The version and CHANGELOG are prepared, but the tag does
not exist yet. `validate.py` refuses a CHANGELOG release with no section here — the mechanism
the two sections below did not have, and why they were still saying "Not shipped" after
the tag.

The defect was one class in eleven places: **a number or a pointer stated in a document,
with nothing recomputing it.** The gate was green through all of them. Eight of the
eleven were a fact with two or more homes and no reconciler (standing instruction #4);
three were a command or an address quoted as runnable that does not resolve.

Every guard below was watched failing **on the real repository before its plant was
written** — the guard was added, the gate went red naming the defect, the document was
then corrected. That order matters: a guard written after the fix has only ever been
seen passing.

| REQ | What shipped | Confirmed | Evidence |
|---|---|---|---|
| The bundled-script count is measured in all four of its documents | the `I/O surface` guard now reads `README.md` and `CLAUDE.md` too, count **and** names | **planted** + **observed** | B-25 fixed `SECURITY.md` and `SKILL.md` and stopped there. The README said "Text plus **six** standard-library Python scripts" and divided six of the seven by role — `agent_surface.py` in neither list — and `CLAUDE.md:10` said six: the two files a reader opens first. The guard named both on its first run; three plants, one per claim |
| The gate's commands have a home list, and the documents that count it agree | `_GATE_HOMES` — six homes beside `check-docs.sh` — and DOCMAP's two home counts read out of the file | **planted** + **observed** | `CLAUDE.md` and `docs/DOCMAP.md` each published **five of the gate's seven** commands, missing `plant_guard_test.py` and `test_agent_surface.py`, and DOCMAP said "It runs exactly these and nothing else" over the shorter list. The count of homes had three values at once: that row said three, the propagation matrix said five, the checker read four. Four refusals on the first run; three plants |
| `_flat()`'s copies are counted, not described | DOCMAP row: "five of the seven scripts define one" | **planted** + **observed** | it read "one copy per script, five in all" — two claims in one breath against seven scripts, while `preflight.py:184-186` said the true version out loud in a comment. One plant |
| The ledger cannot fall behind a release | the newest `## v` in `CHANGELOG.md` must have a section here, and the releases that have none are a declared, counted list | **planted** + **observed** | two sections were headed `## Unreleased` and `## 2026-08-19` and opened "**Not shipped.**" for work that is in v0.23.0, tagged on HEAD — and there was no `v0.23.0` section at all. Sixteen of the twenty-one releases at or above the ledger's own floor have none; they are declared rather than backfilled, because backfilling from the changelog is what the closing paragraph refuses. Three plants |
| A section's tally is parsed out of its own Confirmed column | the tally guard, over every section with three or more classified rows | **planted** + **observed** | the v0.13.0 line said `5 observed · 6 test-only · 5 planted+observed · 6 never` — twenty-two against twenty-one rows, one planted+observed too many, one `never` too many, and R-13's `planted` row missing from the vocabulary; the prose under it then reasoned from the wrong number. v0.14.0 had twelve classified rows and no tally at all. Two plants |
| A board id the prose calls closed reads `done` on the board | the `board status` guard, over eight documents | **planted** + **observed** | `SECURITY.md:23` credited its own repair to **B-17** and dated that closure 2026-08-19. B-17 is **open** and is about comparing a third-party manifest's number against the site's; the row that closed it is B-25, which `CONTRIBUTING.md:109` cites correctly. Three of this repository's own guard comments carried the same wrong id. The guard also refuses a `B-nn` that resolves to no row; two plants |
| `SECURITY.md`'s `os.environ` line count is explained by what the code does | "one line per script", with the loop cited | **observed** | the row said "one read per producer field per script", which is 3 × 7 = 21 against the seven lines the grep prints. `preflight.py:161-163` is a single `for … in PRODUCER_ENV` loop per script. The totals were already guarded and were right; the sentence explaining them was not, and no guard reads an explanation |
| The run stamps are derived from tags and cannot fall behind | the `run stamps` guard: newest stamp ≥ `plugin.json`, live instructions counted from the headings | **planted** + **observed** | the stamps stopped at `v0.14.1`, **eighteen** releases behind HEAD, in the file every run is told to read first — so "no firing in five run stamps" was uncomputable. The prune log's arithmetic was wrong the other way: "all eleven checked" and "the list stands at **eleven** — one over the cap" against **ten** live instructions (twelve numbered, #5 and #6 struck through), and B-28 restated it. Two plants |
| `SKILL.md`'s body budget is measured in this repository | `len(body) / 3.9` vendored into `validate.py`; the gate prints it | **planted** + **observed** | three ledger rows and B-27 rested on `audit_skill.py --house`, which is `make-skill`'s script and is not in this tree — a reader handed that command gets `No such file or directory`, and the four numbers it produced were unreproducible here. The gate now prints `SKILL.md body ~4994/5000 tokens / 330/500 lines`, reproducing the figure B-27 was filed on. Over budget fails; past the 4750 house limit prints a note, because that state is filed. One plant |
| The README's freshness stamp and corpus size are computed | both compared to their sources by the gate | **planted** + **observed** | the Data-freshness bullet said "**Verified as of 2026-08-10**" while `algorithm-updates.md:3` — the single home of that fact — said the sources were last re-fetched 2026-08-16, so the staleness claim was itself six days stale. "Roughly 5,000 lines" against **6,977 total / 5,917 non-blank**; the README now states the rounded non-blank figure and says it is rounded, because the exact count was deleted once for moving on every edit. Two plants |
| `gsc_pull.py` can say it measured nothing | `measured_rows()`, one predicate for the report and the exit status | **planted** + **observed** | `main()` had three `return 0` paths and no `return 1`, and the docstring said only "0 = ran" — so a property that answered zero rows for every dimension printed a full report finding no cliff, no cannibalization and no CTR gap, and exited **success**. Every derivation below the position split is row-driven, so that document reads like a clean site. Run offline with `query` stubbed to `[]`: exit **1** in both formats and `NOTHING MEASURED` first in the report; with rows, exit 0 and no banner. The no-`--site` path returned 0 while printing a property list and now exits 1, which its docstring had always promised. Two plants |
| A run says what it left on disk | `test/residue.py`, **copied** from `make-skill` and the umbrella, with the prefix and the measurement changed | **planted** + **observed** | four suites built temp trees and removed none — `plant_guard_test.py:34` one per case across nine cases, plus `test_output_contracts.py:309`, `test_page_audit.py:240` and `test_collectors.py:128` — and no line of output said so, which is the half that let it run for months. Measured here: `find "$TMPDIR" -maxdepth 4 -type f -path '*/copy/sub/b.sh' \| wc -l` → **2560**, `find "$TMPDIR" -maxdepth 2 -type d -name 'tmp*' \| wc -l` → **28343**, `du -sh "$TMPDIR"` → **7.0G**. This repository was the **last of four** shipping the fixture byte-identical (md5 `623a086d10a04940573c31cbebb93e31`); `make-skill` closed its copy 2026-08-19, the umbrella on 2026-08-20. Every gate command now prints one line — `residue: this run left nothing — N temp tree(s) created, N removed` — on every path. Three plants |
| The pile that already exists is reported and left in place | B-34, `dropped (not ours to sweep)` | **observed** | the 2560 trees are plain `tmpXXXXXXXX`: nameless, and produced by a fixture four repositories ship identically, so none of them can prove the trees are its own. Sweeping state you cannot prove you own is what `manifesto.md:366` refuses, so the count is published and the directories are untouched. The `seo-aeo-audit-test-` prefix makes everything created after today attributable by name — the eighteen trees this session's own plant sweeps left were removed on that basis, and only on that basis |
| A failing case keeps its tree, and a planted run does not poison the shared box | `residue.open_case`/`close_case` per suite; `plant`, `plantq` and all 22 standalone negative steps run their copy with a `$TMPDIR` of its own | **planted** + **observed** | a plant is debugged by reading the tree it landed in, so cleanup on the pass path only deletes the evidence when somebody wants it. That collides with the ledger's last case, which reads the `$TMPDIR` the gate shares: **eighteen** ledger-prefixed trees were sitting there after one local plant sweep, every one of them kept exactly as designed. The negative steps now box their own residue, and the case was re-run after a full sweep — 63 plants, then `bash scripts/check-docs.sh` exit 0 and zero prefixed trees in the shared box |
| The manifesto citation resolves to the sentence it quotes | `manifesto.md:210` | **observed** | two documents cited `manifesto.md:206-208` for "the proof should identify the execution that produced it"; `:206-208` is the "Three gate types" paragraph and the sentence is at `:210`, confirmed by reading the file. CLAUDE.md rule 3: a pointer that resolves is not a pointer that answers |
| A plant that passes for the wrong reason is refused | `plantq` — the refusal must NAME the defect | **observed** | measured while writing this change: the anchor-liveness guard fires on *any* literal-anchored document plant, because the literal the workflow names is no longer in the file. So `plant`, which asks only "does the validator fail", cannot tell the intended guard from that one — and it reported `ok` for a run-stamp plant that lowered one stamp of several while the guard, which takes the newest, correctly did not fire. The nineteen new plants require the message; the 41 older calls are left as they are and the weakness is filed as B-33 |
| Every negative self-test behaves as designed | the whole set, extracted from `validate.yml` and re-run | **observed** | parsed with `yaml.safe_load` and run under bash from the repo root: **63 plants behaved as designed, 0 did not** — 44 `plant` and 19 `plantq` calls across 36 of the workflow's 38 runnable steps; the two skipped need `npm install -g` or `pip install`. Counted by parsing the workflow, not carried over: this file's own history is a release whose notes said 71 fixtures, whose record said 74, and whose count was 75 |
| The gate is green | `bash scripts/check-docs.sh` | **observed** | exit 0, and `PASS: seo-aeo-audit structure valid (1 cursor rule(s), 25 reference(s), SKILL.md body ~4994/5000 tokens / 330/500 lines)` |

**Counts, by parsing the table above: 18 rows — 6 observed · 12 planted+observed.**

**Not confirmed.** Nothing here was watched from the outside: every one of these guards
reads this repository's own documents, so the failure mode they cannot see is a document
that is internally consistent and wrong about the world. Three of them — the run stamps,
the ledger's release coverage and the declared unrecorded list — are satisfiable by
adding a line to a list, which is a weaker bar than recomputing a number, and it is the
strongest bar available without writing sixteen ledger sections from memory. And nothing
here was run on Linux: the residue ledger and the boxed negative steps are exercised on
macOS only, and `$TMPDIR` is a per-user directory there and `/tmp` on the CI runner —
which is the platform split that made eleven `sed -i` plants dead for two days. B-30,
B-31, B-32 and B-33 are what this run found and did not close; B-34 is what it found and
deliberately left alone.

## v0.25.1 — the residue scan, and a command the package cannot run (2026-08-25)

**Shipped in v0.25.1.** Written before the tag, the only order that works.

| REQ | What shipped | How it was confirmed | Confirmed |
|---|---|---|---|
| R-77 | `test/residue.py` tags each workspace with the process group that made it, so the gate-wide scan answers for ONE run rather than for a prefix every run shares | the scan read the shared `$TMPDIR` by prefix and failed on another session's trees and on a tree a FAILING case kept on purpose; demonstrated on identical state, where the old logic FAILs and the new suite passes while printing what it excluded | **planted** + **observed** |
| R-78 | The README stops presenting commands the published package cannot run | it ships no `test/` directory, so seven fenced `python3 test/...` lines resolved in a clone and nowhere else; the umbrella's validator now refuses a member whose README claims such a command without naming where it runs, watched failing with the marker stripped | **planted** + **observed** |

## v0.25.0 — the plan is ordered on axes, not on a product (2026-08-24)

**Shipped in v0.25.0.** Written before the tag, the only order that works.

| REQ | What shipped | How it was confirmed | Confirmed |
|---|---|---|---|
| R-75 | `priority = (impact × confidence) / effort` removed from every live surface — `SKILL.md`, the command, `deliverable-templates.md`, `myths.md`, `README.md`, `CLAUDE.md`, `templates/audit-report.template.md` and `agent_surface.py`'s printed output | eight sites found by `grep -rn 'impact × confidence'`; after the change the same grep returns only CHANGELOG history, `docs/` records and the paragraph that names the removal. The count matters: the register row said four, and it said four because the earlier sweep grepped `plugins/` alone | **observed** |
| R-76 | Four axes declared machine-readably and swept by a gate — `check_the_plan_is_ordered_on_axes_and_not_a_product`, ported from `agent-stack` | watched failing against **two** plants: a composed priority put back into `SKILL.md`, and `irreversibility` swapped for `effort` in the declaration. Equality, not subset — an axis that is not one of the manifesto's four is as wrong as one missing | **planted** + **observed** |
| R-77 | The tier weights became an `Uncertainty rank` and stopped being restated in `SKILL.md` | the weights existed *as the confidence multiplier*; with the product gone, a check requiring the reference's table to also appear in `SKILL.md` was enforcing the two-homes defect this pack polices elsewhere. Single-home check kept, restatement dropped, reason recorded in the code | **observed** |
| R-78 | A negative self-test re-anchored from a literal to a shape | recounting `~5,900 non-blank lines` to `6,000` would have silently disarmed the plant pinned to the old literal — standing instruction #6, caught by this repository's own plant-integrity guard rather than by reading. `resub` on the number's shape | **planted** + **observed** |
| R-79 | `SKILL_VERSION` bumped in all seven collectors with the manifests | the gate refuses a producer block naming a version that never ran; 7 of 7 moved in this commit | **observed** |

**Counts at ship: 5 rows — 3 observed · 2 planted+observed.**


## v0.24.0 — eleven documented facts recomputed (2026-08-20)

**Shipped in v0.24.0.** This section exists because the guard added in the same release
demands it: the newest `## v` in `CHANGELOG.md` must have a section here, so a release can
no longer ship unrecorded. It was written before the tag, which is the only order that
works — the tag cannot exist before the commit that bumps to it.

| REQ | What shipped | How it was confirmed | Confirmed |
|---|---|---|---|
| R-70 | Eleven false statements in shipped documents, each replaced by a computed one | `bash scripts/check-docs.sh` → exit 0, `PASS: seo-aeo-audit structure valid (1 cursor rule(s), 25 reference(s), SKILL.md body ~4994/5000 tokens / 330/500 lines)`; the guards were added first and the first run named eleven defects at once | **planted** + **observed** |
| R-71 | 63 plants extracted from `validate.yml` and run under bash | 63 behaved as designed, 0 did not, across 36 of 38 runnable steps | **observed** |
| R-72 | `test/residue.py` copied from the umbrella; every gate command prints its residue | `PASS: residue — 8 cases`, `residue: this run left nothing — 5 temp tree(s) created, 5 removed`; the pre-existing pile (2560 trees, 28343 dirs, 7.0G) counted and left in place | **planted** + **observed** |
| R-74 | The plant proving "a release with no ledger section is refused" stopped pinning a version | it named `## v0.23.0 — the coverage vocabulary` and stopped landing the moment v0.24.0 shipped: the validator still failed, for other guards, and the plant read as one that had been watched. CI refused **after** the tag was public. `test/plant_newest_section.py` reads the newest release from `CHANGELOG.md`, the same fact the guard reads, and exits 1 saying `PLANT DID NOT LAND` when there is nothing to plant | **planted** + **observed** |
| R-73 | `gsc_pull.py` can say "measured nothing" | `measured_rows()` serves both the report and the exit status; a run with no `--site` exits 1 where it used to exit 0 | **planted** |

**Counts at ship: 5 rows — 1 observed · 1 planted · 3 planted+observed.**

## v0.23.0 — the coverage vocabulary (conformance row SE-01)

**Shipped in v0.23.0.** `git tag --points-at HEAD` prints `v0.23.0`, and the changelog's
v0.23.0 section carries this work under *"The report could not separate `pass` from
`never looked`"*. **Corrected 2026-08-20:** this section was headed `## Unreleased` and
opened *"Not shipped, and … not committed either"* — true of the working tree it was
written against, and left standing across the release that shipped it, which is exactly
the perishability the ledger exists to catch and had no check for. `test/validate.py`
now refuses a CHANGELOG release with no section here.

*As written 2026-08-19, and kept because the reasoning is why there was no changelog
section **at that time**:* "No version was bumped, no tag pushed, no CHANGELOG section
written: in this repository the changelog entry is a release artifact, and a section
under `v0.22.0` would claim this was in a package that is already on npm. The rows below
are what the gate and the plants confirmed on the working tree."

The defect was unusual in shape and worth recording as such: **the instruments could
already tell a clean result from a check that never looked, and the deliverable could
not.** `url_inspection.py:236-250` grants CONFIRMED only to the N of M URLs the index
answered for; `page_audit.py:94-110,924-925` drops every absence and count finding on
a truncated read; `gsc_pull.py:524-527` ships `row_limit_reached`; `preflight.py`'s
`_unattempted_property` keeps its own denominator fixed. The report skeleton then
offered a free-text `Status` column and a free-text "Not checked" table, with no
check reading either.

| REQ | What shipped | Confirmed | Evidence |
|---|---|---|---|
| The coverage `Status` column is a closed vocabulary with one home | `COVERAGE_STATUS` in `preflight.py`; `validate_coverage()` is its only reader | **planted** + **observed** | the guard fired on the real repository first — every one of the ten rows in both skeleton homes had a blank Status, and none of the five values was published anywhere. CI plant `a coverage status outside the closed vocabulary` was watched failing with `checked` in row E, naming the enum |
| A blank Status cell is an error, not an unread cell | `validate_coverage()` refuses it by name | **planted** | CI plant `a blank Status cell — the defect this vocabulary replaced`; the refusal names the row and lists the five legal values |
| The denominator is every track `SKILL.md` declares | the table is generated from `TRACKS`, reconciled against the step-2 table | **planted** + **observed** | `SKILL.md:151` declared track K and the skeleton stopped at J, in both homes — found by the guard on its first run, and the findings block offered `{{A–J}}` for the same reason. Two plants: the K row dropped, and `("K", "agent surface")` removed from `TRACKS` |
| The table is seeded by the instruments, not typed | `preflight.py --format coverage`, and `coverage` / `tracks` / `coverage_status` in the `--format json` payload | **observed** (offline) | run against stubbed probes — no network — with robots.txt 503 and no ADC: A and K read `blocked-by http`, D and J `blocked-by login` with the gate the preflight table names, the rest `unlooked`. Output read as a client would read it, which is how the note bug below was found |
| The seed can never write `observed` | `coverage_seed()` emits only `unlooked` and `blocked-by <gate>` | **test-only** | asserted in `test_output_contracts.py`. This is the property that makes forgetting safe: a row nobody edits says *nobody looked*, so the failure mode of omission is the honest state rather than the clean one |
| A `blocked-by` row may only name a gate this skill emits | `COVERAGE_GATES`, reconciled by reading every `probe(...)` argument **and** every assignment to a local `gate`, with `ast` | **planted** + **observed** | the first version read `probe()`'s arguments only and was watched **under-reporting on the real tree**: `check_gsc` classifies into a local `gate` before calling `probe`, so deleting `api-not-enabled` from the tuple left the validator green while the probe still emitted it — a coverage row naming that gate would have been refused as unknown. Two plants now, one per shape: a direct literal (`unattempted`) and one through the variable (`api-not-enabled`). Renaming `render()`'s `gate` local to `gate_note` was part of the fix — a rendering fragment was answering a question about the vocabulary |
| A track that can never be seeded `blocked-by` is refused | `validate.py` requires a `TRACK_SOURCES` entry for every track in `TRACKS` | **planted** | a missing key and an empty tuple behave identically at runtime and mean opposite things — the same "absence indistinguishable from a state" shape one level down. Track G declares `()` on purpose; the plant deletes track K's key and the refusal names it |
| A `blocked-by` note is true on every row that rests on the source | `coverage_seed` reads the probe's `detail`, not its `blocks` | **observed** | the first version put *"crawl-directive checks (track A)"* in track **K**'s row — a sentence about the wrong track in a client document. Found by reading the output, not by a test; standing instruction #9 |
| Both skeleton homes carry it, byte for byte | `templates/audit-report.template.md` and `references/deliverable-templates.md` | **planted** | the pre-existing template-drift guard; the three skeleton plants edit **both** homes on purpose, so it is the coverage guard that fires and not the drift check |
| Every negative self-test still fails as designed after the code changes | the whole set, re-run locally | **observed** | extracted from `validate.yml` with `yaml.safe_load` and run under bash: **44 behaved as designed, 0 did not** — 23 standalone steps plus 21 `plant()` calls, of which 7 are new. Counted by parsing the workflow, not carried over: this file's own history is a release whose notes said 71 fixtures, whose acceptance record said 74, and whose count was 75 |
| `SKILL.md` carries no pointer, and that was measured | the pointer lives in `deliverable-templates.md` and `preflight.md` | **observed** | measured with `make-skill`'s `audit_skill.py --house`, which does **not** ship in this tree — its `len(body) / 3.9` estimator is vendored into `test/validate.py` since 2026-08-20, so the figure is reproducible here by `python3 test/validate.py`. The four-line Step 4 addition moved the body from 4994 to **5107** tokens against a 5000 budget, so it was reverted and the body is unchanged. Filed as B-27 — the remedy v0.22.0 named is a split, not a trim |
| The gate is green | `npm test` | **observed** | exit 0; `PASS: output contracts (… coverage vocabulary closed and seeded)` |

**Counts, by parsing the table above: 12 rows — 5 observed · 3 planted · 3 planted+observed · 1 test-only.**

**Uncommitted, and the reason is not this change.** The umbrella wires a `PreToolUse`
gate (`hooks/repo-gate.js`) that runs `npm test` before any `git commit`. It decides
whether a commit belongs to the umbrella by asking whether the umbrella has anything
staged — and on 2026-08-19 it did, from a concurrent row of the same conformance
program. So a commit inside this submodule was judged by the umbrella's suite, which
is red because five *sibling* submodules hold local-only commits, every one of them
under the same "commit locally, do not push" instruction. `seo-aeo-audit` holds none,
and its own gate — the one `docs/DOCMAP.md` names — exits 0. The hook's docstring
predicts this exact deadlock. Not routed around: the work is staged in this
submodule's index, green, and waiting for an umbrella index that is not this row's to
clear. The one
`test-only` row is the never-writes-`observed` property: it is asserted, and nobody has
yet watched an auditor fill this table in on a live engagement.

## v0.23.0 — provenance in every payload (conformance row SE-02)

**Shipped in v0.23.0**, the second half of the same release — the changelog carries it
under *"No output could say which run produced it"*. **Corrected 2026-08-20:** this
section was headed `## 2026-08-19` and opened *"Not shipped."*, for the same reason and
with the same defect as the section above: a state true in a working tree, restated as
fact after the tag.

*As written 2026-08-19:* "No version bumped, no tag, no CHANGELOG release section: the
changelog entry here is a release artifact, and a section under `v0.22.0` would claim
this was in a package already on npm. The rows below are what the gate and the plants
confirmed on the working tree, committed locally."

**A correction to the section above, appended rather than edited** (that is what
`docs/AGENT_SYNC.md` prescribes, and the ledger's own perishability is SE-03's row):
SE-01's block says it was "not committed either". It was — `265dfa5`. The umbrella
index cleared after that note was written.

The defect: **no output carried provenance.**
`grep -n "__version__\|observed_at\|timestamp" scripts/*.py` returned nothing across
all seven scripts, and the report skeleton had no producer block. So a deliverable
could not say when it was produced, by what version, or against what arguments — in
the family's **most perishable** evidence. A crawl result expires the moment the site
or the algorithm moves, and a three-month-old audit was indistinguishable from
today's. M-32 (`manifesto.md:210`, re-resolved 2026-08-20 — the citation read
`:206-208`, which is the "Three gate types" paragraph) asks the proof to identify the
execution behind it; M-08 asks every proof to be scoped, versioned and perishable.

| REQ | What shipped | Confirmed | Evidence |
|---|---|---|---|
| Every `--format json` payload carries a `producer` block | one per object payload; one per **array element** for `page_audit.py`, whose array shape is a documented contract (`page_audit.py:17`) that `jq '.[].url'` depends on | **observed** (offline) | all seven driven through both formats in `test_output_contracts.py` against stubbed probes and `.invalid` hosts — no network. `producer` is the first key of every object payload and present on every array element, and its keys equal `PRODUCER_FIELDS` in order |
| The field set is closed and has one home | `PRODUCER_FIELDS` in `preflight.py`; `validate_provenance()` is its only reader | **planted** | CI plant `observed_at dropped from the closed field set` edits all seven copies and the validator names the missing field. The same shape SE-01 gave `COVERAGE_STATUS`, deliberately — a second mechanism beside it would be two vocabularies for one report |
| Nothing is guessed to look complete | `actor` · `model` · `trace` read `SEO_AEO_AUDIT_ACTOR` / `_MODEL` / `_TRACE` and otherwise print `unavailable: <VAR> is not set by this harness` | **planted** + **observed** | run with all three unset (the normal case) and with `SEO_AEO_AUDIT_ACTOR=agent-42`, so the field is proven to report *and* to resolve. CI plant `a harness-owned field guessed instead of reported unavailable` replaces the sentence with a literal id and the contract test names each of the three. **`model` is never inferred** — the wrong vendor id sends an investigation to a model that never ran, which is worse than saying nothing |
| A field is never deleted when unavailable | every field in `PRODUCER_FIELDS` prints on every run | **planted** | a field that vanishes when unavailable is indistinguishable from one nobody checked. `validate_provenance` refuses a blank value cell and a missing row; both are planted |
| `observed_at` is a UTC timestamp, not free text | `time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime())`, and the checker matches the shape | **planted** | two plants: the field removed, and rewritten as `"recently"`. This is the field the whole row turns on — without it nothing can say the report has expired |
| The audit is scoped to its RESOLVED inputs, not its flags | `scope`, computed per script: the URL set, the property and its windows, the sitemap sources, the local file | **observed** | `--urls-file urls.txt` names a file nobody can reconstruct later, so `scope` carries the URLs. Read on all seven: `2 URL(s) from 1 sitemap(s): /tmp/sm.xml`, `property sc-domain:e.com · recent 2026-05-19..2026-08-17 · history 2025-04-24..2026-08-17`, `local file test/fixtures/good-page.html as https://e.com/x` |
| A credential on the command line never reaches the block | `SECRET_FLAGS` + `redact()`; both `--key V` and `--key=V` | **planted** + **observed** | `psi_pull.py --key SUPERSECRET` was run in both formats and the string appears in neither. CI plant `a --key value echoed into the producer block` swaps `redact(argv)` for `list(argv)`. A producer block ends up in a deliverable somebody emails, and handling one spelling is the same as handling neither |
| The block reaches the DEFAULT format, not only JSON | `provenance_md()` in the shared block; every renderer prints it | **planted** + **observed** | **the guard was watched under-reporting first.** Asserting `provenance_md` *exists* left the suite green when the print was deleted from a renderer, because nothing ran a default-format `main()` and read its output. Now all seven are driven through their default format and the output is read; the plant deletes one `print` line and is named. `gsc_pull.py` is where this rule was learned — four of its analyses were JSON-only while `text` is the documented invocation |
| The emitter is one function, not seven | the shared block is copied verbatim into all seven scripts and compared **byte for byte** | **planted** | a copy rather than an import because `bin/seo-aeo-audit.js` installs `scripts/` alone into `~/.claude/skills/` — there is nothing to import from. Same reasoning as `_flat`'s five homes. CI plant `the shared block edited in one copy only` changes `SECRET_FLAGS` in `gsc_pull.py` and the diff is named against the reference copy |
| Every script calls it under its own name | `validate.py` requires `provenance("<its own file>", …)` in each | **planted** | two plants: the call removed, and `agent_surface.py` stamping `preflight.py`. A payload carrying another script's name is worse than an unstamped one, and a shared block nobody invokes passes every structural check |
| `SKILL_VERSION` cannot name a version that never ran | seven literals, each held equal to `plugin.json` | **planted** | a runtime manifest lookup is impossible in the installed layout, so the price is seven more homes for one semver and a guard that names each file that disagrees. CI plant drops all seven to `0.19.0`. `DOCMAP.md` and `CONTRIBUTING.md` both record that a release bumps them with the manifests |
| The report says what would expire it | `INVALIDATORS` — `site` · `index` · `instrument` · `policy` — in both skeletons and the seeded block | **planted** | `task-pipeline`'s verification-ledger shape (code / dependency / environment / policy) mapped onto this domain rather than redesigned; the mapping table is in `preflight.py` above `INVALIDATORS`. Invalidation is not deletion: an overtaken audit is true about the site it observed and stays. Plant drops the `policy` row from both skeletons |
| The block is seeded, never typed | `preflight.py --format provenance`, carried in both skeleton homes | **planted** + **observed** | run: exits 0 and probes nothing, because the block is about the execution and making a caller wait on a PageSpeed round trip is how a seeding step gets skipped. Plants: the command removed from both skeletons, and a field name dropped from the list they publish |
| Both skeleton homes carry it, byte for byte | `templates/audit-report.template.md` and `references/deliverable-templates.md` | **planted** | the three skeleton plants edit **both** homes on purpose, so the provenance guard fires rather than the pre-existing template-drift check |
| B-25: `SECURITY.md`'s counted claims are measured | script count in five sentences, one row per script, and the "prints **N** lines" claim | **planted** + **observed** | measured on the tree: **seven scripts and 26 grep lines** against a stated six and 22 — pre-existing and identical at HEAD, as filed. Now seven and **33**, because the published pattern also had to match `os.environ` (which the producer block reads) or the "whole surface" sentence would be true of a smaller pattern than it named. The regex is read **out of** `SECURITY.md` and run, so narrowing it breaks the count it claims — four plants |
| B-25's neighbour: `SKILL.md` named a script that has never existed | the inventory paragraph said `sitemap_pull.py`; the file is `sitemap_audit.py` | **planted** + **observed** | found while counting for B-25. The guard reads the inventory sentence both ways — a name that does not ship, and a script the paragraph omits. re-measured after the rename with the same estimator, now vendored (`python3 test/validate.py` prints it): body unchanged at **4994** tokens, so B-27's six tokens of headroom are intact and nothing was added to `SKILL.md` |
| The `sed -i` self-test measures a call in COMMAND POSITION | `_sed_call` widened to `do` / `then` / `else` / `{`; the plant anchors on the last line-initial call site | **observed** | found by running the whole extracted set: SE-02's new plants moved the last `plant_edit.py sub` inside a `for … ; do …; done`, the guard did not read that as a command position, and the step reported a **healthy guard as broken**. Both halves fixed — the guard genuinely missed a live shape, and the step's "last occurrence" assumption is now stated as what it needs |
| `plant_edit.py sub` accepts a count from a shell | `count = int(count)` | **observed** | a numeric count arrives as a string and `str.replace` refuses it, which this file reported as *"wrong number of arguments"* — sending the reader to the argv instead of the type. Two SE-02 plants need the count, and both were dead until this was fixed |
| Every negative self-test still behaves as designed | the whole set, extracted from `validate.yml` and re-run | **observed** | parsed with `yaml.safe_load` and run under bash: **64 behaved as designed, 0 did not** — 39 `plant()` calls (18 new) plus 25 standalone steps. Counted by parsing the workflow, not carried over: this file's own history is a release whose notes said 71 fixtures, whose record said 74, and whose count was 75 |
| The gate is green | `npm test` | **observed** | exit 0; `PASS: output contracts (… provenance in all 7 collectors — closed field set, nothing guessed, credentials redacted, default format included, checker refuses six ways to lie)` |

**Counts, by parsing the table above: 20 rows — 6 observed · 8 planted · 6 planted+observed.** Counted, not carried: the first draft of this line said 19 / 7 / 8 / 4 and every number was wrong, which is the defect `CLAUDE.md`'s Evidence section exists for.

**Not confirmed.** No provenance block has been read by a client on a live engagement,
so nothing says the four invalidators are the four an auditor actually reaches for.
`actor`, `model` and `trace` have never been exported by a real harness — the
resolve-from-environment path is exercised with a fabricated value in a test, and no
harness on this machine sets `SEO_AEO_AUDIT_*`. And `observed_at` is the moment the
payload was emitted, not the moment each URL was fetched: on a long `--url-list` crawl
those differ by the length of the run, which the docstring says out loud rather than
implying a precision it does not have.

## v0.22.0 — the Cloudflare row, and a body 18% over budget

This section predates the `Confirmed` vocabulary above: its third column holds the
command that was run, not one of the four values. The header is named for what the cells
are rather than left claiming a column this section never filled in — filed as B-30.

| REQ | What shipped | Evidence | When |
|---|---|---|---|
| The Cloudflare rows state the 2026-09-15 default and the multi-purpose rule | read inside the **published** tarball, not the working tree | `npm pack @ssheleg/seo-aeo-audit@0.21.0` → `grep -c 2026-09-15` returns 3 in `algorithm-updates.md`, 2 in `technical-checks.md` | 2026-08-16 |
| `OAI-AdsBot` is in the inventory and not in the retrieval bucket | same tarball | `grep -c oai-adsbot` → 2 in the shipped `agent_surface.py` | 2026-08-16 |
| The vendor facts were read, not restated | WebFetch of Meta's dedup page and OpenAI's bots page, and of the Cloudflare coverage | both `event_id` **and** `event_name`, 48-hour window; `OAI-AdsBot/1.0` with no stated robots.txt behaviour | 2026-08-16 |
| The body is inside the 5000 budget | `make-skill`'s `audit_skill.py --house` — not vendored at the time, so unreproducible from this repository until the estimator was brought into `test/validate.py` on 2026-08-20 | 5885 → **4996 tokens**; still 246 over the 4750 house limit, and the ledger says so rather than rounding | 2026-08-17 |
| Every reference on disk is declared, both directions | planted an undeclared `references/*.md`; then a declared file with no counterpart | both refused | 2026-08-16 |
| The release shipped after three refusals | `npm view`; CI on the fourth tag | `0.22.0`; `release: completed success`. The first three were correct refusals — two stale plants and one guard looking where the invocations used to be | 2026-08-17 |

## v0.14.1 — 2026-08-10 acceptance walk

| REQ | What shipped | Confirmed | Evidence |
|---|---|---|---|
| R-34 | Every runnable invocation resolves, in all three homes | **observed** + **planted** | the walk found eight bare invocations in the README and one in the slash command after `v0.14.0` guarded `SKILL.md` alone; the CI self-test now plants the defect in each home and each was watched failing |

## v0.14.0 — 2026-08-10 agent-usage audit

The lens this time was the agent's path from invocation to report, not the
repository's internal consistency. Every row below names how it was confirmed, and
the two `never` rows say plainly that no check reads them.

| REQ | What shipped | Confirmed | Evidence |
|---|---|---|---|
| R-22 | Every `SKILL.md` invocation resolves through `$SKILL_DIR` | **observed** + **planted** | the documented command was run from a simulated project root and failed eleven times out of eleven before the change; the validator guard was watched failing with one path reverted |
| R-23 | `url_inspection.py` exits 1 when the index answered for no URL | **observed** + **planted** | live run against a property this account cannot see: exit was 0, now 1; CI self-test plants `return 0` |
| R-24 | `psi_pull.py` exits 1 when every call was refused | **observed** | live rate-limited run: exit was 0, now 1, with the report unchanged |
| R-25 | No renderer interpolates a network error into markdown unflattened | **observed** + **planted** | the live preflight that produced 11 stray lines and lost 2 of 7 rows now renders 8 well-formed rows; self-test plants the raw interpolation back |
| R-26 | `preflight.py`'s coverage denominator does not shrink on failure | **observed** | same live run: headline moved from "3 of 7" to "3 of 8" and the named property is reported `not attempted` |
| R-27 | `SECURITY.md` matches the bundle's measured I/O surface | **observed** | the per-script table was generated by measuring, not asserted; the doc's own grep prints 22 lines and six `open()` calls, all counted |
| R-28 | The gate's commands reconcile across five homes | **observed** + **planted** | the guard fired on the real repository the moment a fifth test file was added, naming CONTRIBUTING, README and CI; the PR template is now the fifth home |
| R-29 | `templates/` carries the third deliverable skeleton | **planted** | extracted from the reference so the drift check compares byte-for-byte; the template-drift self-test covers it |
| R-30 | The 2026-08-10 defect total reconciles against the ledger's rows | **observed** + **planted** | five of six homes were wrong on the real tree, including the ledger's own summary sentence; self-test plants `forty-one` back |
| R-31 | The Cursor channel names the six instruments and their blind spots | **never** | prose. The validator checks the channel carries the doctrine; nothing checks that a blind spot described there is the one the script actually has |
| R-32 | `page_audit.py --format json` documents its array shape | **never** | prose, in two homes. The shape itself is covered by the behaviour tests; the *documentation* of it is not |
| R-33 | All 17 negative self-tests still fail as designed after the code changes | **observed** | every one executed locally against its planted defect: 17 behaved as designed, 0 did not |

**Counts, by parsing the table above: 12 rows — 4 observed · 5 planted+observed · 1 planted · 2 never.** Added 2026-08-20; this section shipped with no tally at all, which is
the state that let the section below carry a wrong one for eight releases.

## v0.13.0 — 2026-08-10 fresh-eyes audit

| REQ | What shipped | Confirmed | Evidence |
|---|---|---|---|
| R-1 | `page_audit.py` no longer reads `max-image-preview:none` as `noindex` | **observed** | the original repro fixture re-run: `noindex = False` where it was `True`, and the fabricated track-A blocker is gone |
| R-2 | jQuery `$` and `Offer.priceCurrency` no longer produce `price-not-in-text` | **observed** | both repro fixtures re-run: `currency_in_source_only = False`; the JSON-LD case now emits `jsonld-price-parity` instead |
| R-3 | A truncated read reports itself and suppresses count-based findings | **observed** | same page over a local server at `--max-bytes 5000000` and `3000`: `truncated` False/True, findings `[canonical-missing, subheads-thin, description-missing]` vs `[truncated-read]` |
| R-4 | `preflight.py` decides CrUX presence from `metrics`, agreeing with `psi_pull.py` | **test-only** | unit-tested on both response shapes and pinned to psi_pull's answer; not yet run against a live PSI response for a no-CrUX URL |
| R-5 | `url_inspection.py` claims CONFIRMED only for rows the index answered | **test-only** | asserted for an all-failed run and a mixed run; no live 403 run since the change |
| R-6 | `url_inspection.py` reports every non-indexed verdict, not two coverage strings | **test-only** | five documented exclusion states asserted, plus two indexed states asserted silent; API shape not re-verified live |
| R-7 | `gsc_pull.py --format text` prints the four derivations JSON had | **test-only** | `render_text` asserted on a fixture report; no live property run since the change |
| R-8 | The cliff detector states its sensitivity when it finds nothing | **test-only** | asserted in `render_text`; the detector's positive path is asserted on a synthetic 99% drop |
| R-9 | `sitemap_audit.py` puts the cap in the markdown body | **test-only** | asserted for a capped and an uncapped analysis |
| R-10 | Every script finding carries an evidence tier | **planted** + **observed** | three fixtures asserted; validator guard watched failing with a tier entry deleted |
| R-11 | The myth count reconciles across all four homes | **planted** + **observed** | watched failing on the real repository (three homes wrong), then per-home planted defects in CI |
| R-12 | Play count, Prowl count, gate commands, CWV thresholds, freshness, section ids, table columns, backticked pointers | **planted** + **observed** | each watched failing on the real repository before the fact was corrected; each has a planted-defect step in CI |
| R-13 | The slash command carries all eight non-negotiables and is count-checked | **planted** | guard watched failing with non-negotiable #8 removed from the command |
| R-14 | `tooling.md` caps the tier for all six rungs with no self-contradiction | **never** | prose; no check can read it. Re-read on the next audit that assigns a tier to a rung-3 or rung-6 finding |
| R-15 | `benchmarks.md` Operational rows name a source or say **undated** | **never** | prose and judgement; DOCMAP already marks sourcing as **review** |
| R-16 | The corrected PageRank statement in three homes | **never** | prose. The claim is now stated as the damping factor with the inversion named; nothing checks that it stays stated that way |
| R-17 | Tier and date added to ~18 numeric claims across five references | **never** | prose. B-4 on the board is the check that would make this `planted` |
| R-18 | `CLAUDE.md`, the board and this ledger exist | **observed** | the files are in the tree; their value is only proven by the next run reading them, which is R-19 |
| R-19 | The next run's stage 0 quotes this ledger's `never` count | **never** | by construction — it can only be confirmed by a later run |
| R-20 | Discover is reachable from the audit flow, not only from the reference list | **observed** | `SKILL.md` step 2 names it as an eleventh pass with an entry condition; the file was previously listed at line 359 and in no track |
| R-21 | The reference count is checked in all five prose homes | **planted** + **observed** | caught `v0.12.0`'s five stale counts on the merged tree; planted defect in CI |

**Counts, by parsing the table above: 21 rows — 5 observed · 6 test-only · 4 planted+observed · 1 planted · 5 never.** Recounted 2026-08-20. The line said
`5 observed · 6 test-only · 5 planted+observed · 6 never` — twenty-two against
twenty-one rows, one planted+observed too many, one `never` too many, and R-13's
`planted` row missing from the vocabulary entirely. `validate.py` parses the Confirmed
column of every section here and compares it with the stated tally, so this cannot be a
number somebody carried over again.

Of the five `never` rows, four are prose (R-14, R-15, R-16, R-17) and R-19 is `never` by
construction — only a later run can confirm it. The honest reading stands: this release
fixed the machine-checkable half well and the prose half on inspection alone. B-4 on the
board is the item that would move R-15 and R-17.

## Earlier releases

Not reconstructed. Rows before v0.13.0 would be written from the changelog rather
than from evidence, and a ledger filled in from memory is the thing it exists to
replace. Releases from v0.13.0 forward get a row each.

## Releases at or above the floor with no section here

That policy was a sentence with nothing reading it, and the sentence lost.
**Sixteen** of the fifty-seven releases at or above `v0.13.0` have no section
above — declared here and
counted by `test/validate.py` against `CHANGELOG.md`, rather than absent and invisible.
They are **not** backfilled: writing them now would be writing them from the changelog,
which is what the paragraph above refuses. What the guard does enforce is the half that
can be enforced going forward — the newest release in `CHANGELOG.md` must have a section
here, so a release can no longer ship unrecorded, and a release that leaves this list
must leave it by gaining a section.

<!-- unrecorded-releases:start -->
- `v0.21.0`
- `v0.20.2`
- `v0.20.1`
- `v0.20.0`
- `v0.19.1`
- `v0.19.0`
- `v0.18.0`
- `v0.17.1`
- `v0.17.0`
- `v0.16.3`
- `v0.16.2`
- `v0.16.1`
- `v0.16.0`
- `v0.15.2`
- `v0.15.1`
- `v0.15.0`
<!-- unrecorded-releases:end -->

### Packaging correction before release

Candidate run38341566007 failed because the new retro stamp inserted `candidate`
inside the established parseable date/version shape. Source checks passed, but
the exact negative plant could not target it. Restored the standard stamp shape;
candidate/publication-pending status remains explicit in this ledger and HANDOFF.
No guard was weakened. The affected reconciliation plant is replayed before
re-promotion, and the full genuine candidate gate must pass again.

The repaired stamp passed `python3 test/validate.py` and
`python3 -B test/negatives.py -k 'reconciliation guards'`, both exit0.
The latter ran all plants inside the selected reconciliation workflow step,
including the exact run-stamp guard. Its owned snapshot was created and removed.
