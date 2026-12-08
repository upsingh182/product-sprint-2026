# Security guardrails (shared)

Every agent reads this file at the start of every session, before its own guardrails, playbook and lessons. Each rule comes from a Security finding. Rules are never deleted: a rule that proves wrong is marked "retired" with the evidence, and a replacement rule links to it.

Status: **approved** (the project owner approved it, with date), **proposed** (awaiting approval) or **retired**.

## Data and privacy
| # | Rule | Status |
|---|---|---|
| R1 | Public privacy claims match what the system actually logs and stores. Never promise "nothing stored" when logs exist. | approved (Dec 3, 2026) |
| R2 | The model never receives raw text from external data feeds (weather, air quality). Code turns feeds into typed values first. | approved (Dec 3, 2026) |
| R6 | Retired for P1: replaced by R11. (Original: no GPS, address, neighbourhood or IP stored; location at city level.) | retired |
| R7 | Health mentions (pain, injury, illness, medication, pregnancy) in user text get a fixed referral from code and are redacted from logs. Not applicable to P1 (no user text reaches a model). | approved (Dec 3, 2026) |
| R11 | Postal codes use the first 3 characters (FSA) only. Coordinates and FSA stay on the device. | approved (Dec 3, 2026) |
| R12 | No user data is sent to OpenStreetMap services. | approved (Dec 3, 2026) |

## AI and model use
| # | Rule | Status |
|---|---|---|
| R3 | Every safety threshold is enforced in code. A prompt may restate it but never enforces it. | approved (Dec 3, 2026) |
| R4 | AI output is rendered as text or sanitised markdown only. Never `innerHTML` or raw HTML. | approved (Dec 3, 2026) |
| R5 | Only the server-side pipeline calls Claude. The browser never does. The production key lives only in the hosting provider's secret store. The eval key lives in its own capped workspace and never runs on pull requests from forks. | approved (Dec 3, 2026) |
| R20 | Code, not the model, decides publish status ("confirmed", "unconfirmed", legitimacy signals). | approved (Dec 3, 2026) |

## Crawling and third-party data
| # | Rule | Status |
|---|---|---|
| R9 | A platform deny-list is checked on every candidate URL, fetch and redirect target. | approved (Dec 3, 2026) |
| R10 | Check each site's terms and robots.txt before crawling it, and log the check. | approved (Dec 3, 2026) |
| R13 | Never store search-engine results without a licence that allows storage. | approved (Dec 3, 2026) |
| R14 | Common Crawl is for URL discovery only, through its URL index. Its page copies are never read. Published facts come only from a live, permitted fetch of the organiser's own site. | approved (Dec 3, 2026) |
| R15 | Follow Common Crawl's fair-use and rate rules. | approved (Dec 3, 2026) |
| R16 | Race Roster is link-only: no automated fetches without written permission. | approved (Dec 3, 2026) |
| R17 | Block server-side request forgery: public http(s) addresses on ports 80 and 443 only, at most 3 redirects, each hop re-checked. Pin the resolved IP, or where the platform can't, use the approved compensating controls (fetcher isolated with no secrets or bindings, DNS check on every hop). | approved (Dec 3, 2026) |

## Site, code and supply chain
| # | Rule | Status |
|---|---|---|
| R8 | No new dependency without checking the official registry, maintenance, licence and a pinned version. | approved (Dec 3, 2026) |
| R18 | The site makes no third-party browser requests. Analytics are counted on our own server: a fixed list of event names, no parameters, no IP. | approved (Dec 3, 2026) |
| R19 | GitHub Actions are pinned to a commit SHA and run with least privilege (`contents: read` by default). No `pull_request_target` with secrets. | approved (Dec 3, 2026) |

## Added at gate 6
| # | Rule | Status |
|---|---|---|
| R21 | Code never fetches a URL the model produced. | approved (Dec 3, 2026) |
| R22 | Every device downloads the same data files. Location never appears in any path, query or hash. | approved (Dec 3, 2026) |
| R23 | No person names in the store, the output or eval logs. | approved (Dec 3, 2026) |
| R24 | The fetcher is callable only through its binding: no public route, no secrets, no bindings of its own. | approved (Dec 3, 2026) |
| R25 | Health signals carry no secrets, figures or URLs. | approved (Dec 3, 2026) |
| R26 | A change of registration-URL host holds the race for review. | approved (Dec 3, 2026) |

## Added after Option B (no live AI)
| # | Rule | Status |
|---|---|---|
| R27 | Invisible page markup (such as schema.org data) never confirms a fact on its own: it must match the page's visible text, or a second organiser source must agree. | approved (Dec 3, 2026) |
| R28 | The published-data pointer moves last, only if it hasn't changed since the build started, and its generation number only goes up. | approved (Dec 3, 2026) |
| R29 | Every published fact has a maximum age; older facts become unknown. | approved (Dec 3, 2026); amended for P1 v1, see A-R29/R48 (Dec 7, 2026, K for U) |
| R30 | Evals that read web pages run with no file-writing, shell or network tools. | approved (Dec 3, 2026) |

## Added at gate 7
| # | Rule | Status |
|---|---|---|
| R31 | Data a user creates stays on their device unless a named security requirement allows otherwise. Each saved item lists its fields and how long it is kept. | approved (Dec 3, 2026) |
| R32 | Every endpoint that accepts writes from users takes fixed-choice fields only, stores counts only, and changes nothing automatically. | approved (Dec 3, 2026) |

## Added at gate 8
| # | Rule | Status |
|---|---|---|
| R33 | CI test workflows run repo code only, with the runner's preinstalled interpreters: no installs, no network fetches, no secrets. Any test that runs a build script runs it on a temporary copy. | approved (Dec 5, 2026, K) |
| R34 | CI browser tests serve on 127.0.0.1 only, use a temporary Chrome profile with background networking off and the sandbox on, and pass only when the result line shows at least one test passed and zero failed. | approved (Dec 5, 2026, K) |

## Added at gate 9
| # | Rule | Status |
|---|---|---|
| R35 | Scanners never print a matched value or the pattern that matched. The private blocklist reports a count only. | approved (Dec 5, 2026, K) |
| R36 | Every scanner has a self-test with synthetic values built at runtime, and a canary that must hit. | approved (Dec 5, 2026, K) |
| R37 | No manifest, lockfile, off-site script or style, or non-stdlib import without an R8 review recorded in the dependency allowlist. CI enforces it. | approved (Dec 5, 2026, K) |
| R38 | A required check never passes by being skipped. A job that can't run (missing secret, fork) fails with a reason. | approved (Dec 5, 2026, K) |
| R39 | A committed script checks workflows: SHA pins, permissions, timeouts, no `pull_request_target`/`workflow_run`, no event text in `run:`. | approved (Dec 5, 2026, K) |
| R40 | Docs never say CI "prevents" leaks. CI detects after the push. Prevention is the local hooks and push protection. | approved (Dec 5, 2026, K) |
| R41 | Scanners list tracked files from git and never skip a tracked file. | approved (Dec 5, 2026, K) |
| R42 | CI shell steps use pipefail and tell "no match" apart from "error". | approved (Dec 5, 2026, K) |
| R43 | Every value read from storage or a data file is type- and range-checked before use, with a safe default. | approved (Dec 6, 2026, K) |
| R44 | Generated files (.ics or any export) strip CR, LF and control characters from every field and build each line from a fixed property list. | approved (Dec 6, 2026, K) |
| R45 | The data build rejects or nulls any URL that isn't https and any id outside `[a-z0-9-]`. | approved (Dec 6, 2026, K) |

## Added for the AI spike (gate 10)
| # | Rule | Status |
|---|---|---|
| R46 | Tool-less evals prove it from the session's own report: init shows no tools and no MCP servers, zero tool calls per case, no saved session, prompt on stdin. The session that runs or reads the harness sees only scorer counts, never raw model output or page text. | approved (Dec 6, 2026, K) |
| R47 | Shipped answers are typed fact values in code templates, plus the saved date and the organiser link from our data. No copied page sentences, no model-written text. | approved (Dec 6, 2026, K) |
| R48 | Each allow-listed fact type declares its type, length cap and maximum age in one config. The build turns older facts into unknown, with a test. | approved (Dec 6, 2026, K); amended for P1 v1, see A-R29/R48 (Dec 7, 2026, K for U) |
| R49 | Third-party page text goes to a model provider only after the account's model-training setting is confirmed off and the date recorded. | approved (Dec 6, 2026, K) |
| R50 | Every injection probe set ships with a scorer self-test: an output that follows each injection must hard-fail. | approved (Dec 6, 2026, K) |

## Added for postal-code area search (gate 10)
| # | Rule | Status |
|---|---|---|
| R51 | Location the user enters or the device provides (postal-code area, coordinates) lives in memory only. It never appears in a URL, history state, page title, form submission, storage, log, analytics event or export, unless a named security requirement allows it with a field list and age. | approved (Dec 6, 2026, K) |
| R52 | Geographic points (postal-code area points, venue points) come only from official open datasets, are built offline, rounded to 2 decimals and shipped with the licence's attribution. No third-party geocoding API without a Security review. An ambiguous match becomes unknown. | approved (Dec 6, 2026, K) |
| R53 | Distances shown to users state their basis and precision (area centre to town, rounded). | approved (Dec 6, 2026, K) |

## Added at gate 11 (launch)
| # | Rule | Status |
|---|---|---|
| R54 | Production never falls back to sample or fixture data. If real data fails to load, the page says so. | approved (Dec 6, 2026, K) |
| R55 | "Clear my data" removes every key the app writes, and the privacy notice lists every key with its fields and when it's deleted, stated as it actually happens. | approved (Dec 6, 2026, K) |
| R56 | Host and edge features that inject scripts, beacons or cookies stay off. A launch check compares the served HTML with the repo file. | approved (Dec 6, 2026, K) |
| R57 | A deploy publishes an allowlisted file set only. Tests, fixtures, build scripts and private data never ship, and unknown paths return a real 404. | approved (Dec 6, 2026, K) |
| R58 | Server functions set their own security headers in code, read no IP and no headers beyond those their security requirement names, never log request data, and are limited to their own routes. | approved (Dec 6, 2026, K) |
| R59 | Every SQL statement a Function runs is executed in CI against the committed schema with Python's `sqlite3` before any storage binding is created. | approved (Dec 6, 2026, K) |
| R60 | A write endpoint gets its storage binding only after the UI that calls it and the privacy text that describes it ship together. | approved (Dec 6, 2026, K) |
| R61 | A client send helper whose result the user sees returns the real outcome. | approved (Dec 6, 2026, K) |
| R62 | Every server-side header check has a real-browser test that sends the request the way the shipped client does. Fake requests with hand-set headers never prove a header check. Security requirements are checked as a set against the browser standard and the host's behaviour. | approved (Dec 6, 2026, K) |

## Added at gate 11, round 2
| # | Rule | Status |
|---|---|---|
| R63 | Every view that sends data to our server links to the privacy page, and the privacy page names every event and stored key the release can send or write. | approved (Dec 6, 2026, K) |
| R64 | A server allowlist holds only the event names the shipped client can send. Names for features that haven't shipped are added when the feature ships. | approved (Dec 6, 2026, K) |
| R65 | A CI step that reads a test summary requires at least 1 passed, and 0 failed, 0 skipped and 0 todo. | approved (Dec 6, 2026, K) |
| R66 | An amended review or requirements document keeps the full text of every requirement it still uses. It never replaces that text with "unchanged from the earlier version". | approved (Dec 6, 2026, K) |

## Added at gate 11, round 3
| # | Rule | Status |
|---|---|---|
| R67 | When privacy text ships ahead of the feature it describes (R60), the page says nothing a reader can't see or use for longer than a stated time box. Then the feature goes live, or the text is pulled. | approved (Dec 7, 2026, U) |
| R68 | Every contact route a public page offers accepts the kind of message it's offered for, with no required fields meant for another purpose. It warns what becomes public (text and username), and someone is notified of new messages. | approved (Dec 7, 2026, U) |
| R69 | An edge or zone setting that can set a cookie, inject content or challenge visitors (bot protection, attack mode, challenges, tag managers, browser monitoring) is turned on only in the same change that updates the privacy page. A live check confirms no `Set-Cookie` after any zone change. | approved (Dec 7, 2026, U) |
| R70 | Every contact or reporting route a public page promises is switched on and opened signed out before the deploy that publishes it. | approved (Dec 7, 2026, U) |
| R71 | Every retention promise has a mechanism (a scheduled job, or a dated recurring reminder with an owner) in place before the first row is stored. | approved (Dec 7, 2026, U) |
| R72 | Every public file or setting with an expiry date has a dated renewal reminder with an owner, at least 30 days before it expires. | approved (Dec 7, 2026, U) |
| R73 | Lowering a CI test floor is its own commit, with the reason and the list of removed tests, and gets Security review. | approved (Dec 7, 2026, U) |
| R74 | A CI step that reads a tool's summary line requires exactly one such line of each kind, checked by both a total count and a presence check for each kind, so something a test prints can't stand in for the summary. | approved (Dec 7, 2026, U) |
| R75 | A date that controls freshness (checked or saved dates) is rejected or nulled if it is later than the build date. | approved (Dec 7, 2026, U) |
| R76 | A waiver of an approved rule records its scope, owner, end date and safeguards, and each safeguard has a working mechanism before the waiver takes effect. The waiver shows in the rule's status cell. | approved (Dec 7, 2026, U) |
| R77 | Date and ID regexes in Python use `[0-9]` or `re.ASCII`, never a bare `\d`. | approved (Dec 7, 2026, U) |
| R78 | A regex that stands in for an HTML tokenizer uses the spec's exact character sets (end-tag whitespace is tab, LF, FF, CR, space), never `\s`. A browser-accepted form the regex misses gets a planted test. | approved (Dec 7, 2026, U) |

## Waivers
**A-R29/R48 (waiver, P1 v1 only).** Approved by the CEO (K for U, Dec 7, 2026), issue #47 option B. On the P1 v1 race page, listing facts older than 14 days stay visible instead of becoming unknown. The page adds "Last checked on <Mon D, YYYY>. Details on organiser's website" after Race facts. The link is the race's https organiser site; with no safe link, the text is plain. The date is the race's `checked_on` (U's own re-check), else the public saved-on date; the listing's own date never counts, and the source line calls it "listing dated <date>". With no valid date, no line is shown and nothing is invented. Dates are kept only as real ASCII YYYY-MM-DD values (build and app).
- **Safeguards:** facts stay labelled Unconfirmed; the Terms say to confirm on the organiser's site; the build drops `checked_on` dates later than the saved-on date and refuses a future saved-on date. U re-checks organiser sites every 2 weeks; the recurring reminder for this is deferred by U (Dec 7, 2026) and is not yet in place.
- **Scope:** P1 v1 static listing facts only. It does **not** cover v1.1 typed answers (R47 and R48 still apply in full), forecasts, legitimacy signals, or any fact shown as confirmed.
- **Ends:** when v1.1 ships or on Mar 1, 2027, whichever comes first, unless U renews it in writing.
- **Owner:** U. **Evidence:** issue #47; PR #53; Security and Tech panel reviews (Dec 7, 2026).
