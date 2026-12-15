# Chain Playbook V1 — Weird Holes, Assembled
**Date:** 2026-12-15 · **Owner:** Daine W. Ball — Saxonite Securities · **Status:** draft, living document
**Thesis (Daine, 2026-12-15):** Single bugs get duplicated in a day. Chains and really edge-case weird ones don't — nobody else assembled them. Hunt assembly, not skims.

## 0. Why this exists: the duplicate lesson
2026-12-14 evening, two proven Patchstack npm findings submitted, receipted, in review:
- Express static auth bypass `26ded35b-bfaa-45a7-bf0c-71fcdce372ec`
- Supabase auth-js getClaims JWKS collision `95f0fdc1-ce3a-4a88-8a8b-57d2182a3c9a`

2026-12-15 03:50 EST both marked **duplicate**, $0, no CVE. Someone private beat us to both. Both were *correct, proven, clean* — and worthless, because each was a single recognizable bug in a freshly-opened scope (npm, Dec 1) that every hunter swept simultaneously.

Counter-examples same 48h, still alive because assembled/weird:
- **@auth/core PKCE shadowing** — dead-code fallback, submitted Dec 15 December pool.
- **Clerk audience-optional** — incomplete-patch sibling, submitted Dec 15.
- **MSRC Agent Framework checkpoint RCE chain** — 3 primitives assembled, core-only, dynamic confirmation pending. $300–$15,000 band.
- **Proton Pass H1 iframe opacity** — visibility model gap, live matrix pending accounts.
- **Zoho scope-at-token** — consent-intersection question, matrix pending session.
- **Ledger app-exchange fee/rate unsigned** — wire-proven, design-class, Daine's write-up call.
- **Wordfence UsersWP leads** — incomplete-fix + provider-confusion, gated.

**Rule 0: If the bug fits in one sentence a scanner could write, assume it's already reported. Value = (weirdness × chain length × proof quality) / (scope freshness × hunter density).**

---

## 1. Taxonomy of chain primitives
Each primitive: definition, our instance, grep/code signals, chain partners, kill criteria.

### 1.1 Canonicalization mismatch (parser differential)
**Def:** Two layers interpret the same identifier differently; security decision made on interpretation A, action executed on interpretation B.
**Instances:**
- Express: router matches raw path (`//admin`, `/%61dmin`, `/admin%2f`, `/public/../admin`), serve-static/send decodes+normalizes → 200 vs 401. *Duplicate — canonical example of the class being crowded.*
- Agent Framework C1: reserved `memories.md` exact-name check vs Win32 trailing-dot/space/ADS (`memories.md.`, `::$DATA`, sidecar `*_description.md.`) stripping → file-memory index/sidecar poisoning, persistent prompt injection as `role="user"`. Sidecar variant most persistent (rebuild re-incorporates); index self-heals on rebuild.
- Zoho redirect parser differentials (trailing slash/query/fragment/encoded slash/userinfo/port/http) — downgraded, docs require exact match, likely deferred validation.
**Signals:** `decodeURIComponent` in one layer only; `path.normalize` after auth; exact string equality on filenames/paths/routes; OS-specific aliasing (Win32 dot/space/ADS/8.3, case-insensitive FS, NTFS streams); URL parsers differing (WHATWG vs RFC3986); Unicode normalization (NFC/NFD, homoglyph, overlong UTF-8); trailing slash/dot; double encoding.
**Chain partners:** auth middleware placement, static file serving, reserved-file registries, cache keys (1.2), scope strings (1.4).
**Kill:** canonicalize-before-decide proven in code + tests; same-mount auth; documented public root.

### 1.2 Cache-key collision / incomplete key
**Def:** Cache/index key omits a security-relevant dimension (issuer, tenant, audience, origin, user), so entry from context A serves context B.
**Instance:** Supabase `GLOBAL_JWKS` keyed only by `storageKey` (default collides across tenants); `getClaims()` validates signature+exp, no iss/aud/nbf → attacker-project token accepted by victim client, victim JWKS never fetched. *Duplicate.*
**Signals:** global/module-level caches `Map`/`dict` keyed by one field; default key constants; `storageKey`, `cacheKey`, memoize without tenant; JWKS/discovery/config caches; CDN cache keys missing Authorization/Cookie.
**Chain partners:** audience-optional (1.5), issuer confusion, multi-tenancy, default-config collision (two defaults = same key).
**Kill:** key includes issuer/tenant; validation re-checks iss/aud regardless of cache.

### 1.3 Shadowing / dead fallback
**Def:** Intended security fallback exists in code but never executes — variable shadowing, unreachable branch, overwritten config, exception swallowed.
**Instance:** @auth/core `authorization-url.ts:20` outer `let as`, `:33` inner `const as` shadows; fallback `:96-106` (`as && !S256 → checks=["nonce"]`) dead. Default `checks=["pkce"]` no state/nonce; plain-only discovery still S256; callback `skipStateCheck`. Mock AS ignoring PKCE → login CSRF / account-linking. Submitted Dec 15.
**Signals:** `let` outer + `const` inner same name; fallback after `return`; `catch {}` around security check; config read then overwritten by default; feature-flag default-off security; comments describing behavior code doesn't do (**comment-code divergence is the smoking gun — grep comments first**).
**Chain partners:** non-compliant counterpart (AS not enforcing PKCE), in-flight victim flow, provider confusion (1.7).
**Kill:** fallback proven reachable by test; counterpart enforcement universal in built-in providers (check each, don't claim unverified).

### 1.4 Scope intersection failure
**Def:** Granted scope = requested scope at exchange/refresh, not ∩ consented scope. Consent is advisory.
**Instance (hypothesis, Zoho rank 1):** docs accept `scope` at token/refresh, no consent-intersection stated, granted scope returned for direct proof. Consent narrow READ → exchange broader → check granted. Rank 2: silent expanded-scope re-consent (no `prompt=consent`, consent screen appears or silently issues?).
**Signals:** `scope` param parsed at token endpoint; refresh handler copying request scope; consent record not loaded at exchange; scope as free string vs set intersection; wildcard/ALL scopes.
**Chain partners:** silent re-consent, state-optional (chained only), PKCE downgrade (plain allowed/default, legacy exempt), client-type confusion (implicit token on server client, unregistered JS Origin), multi-DC confusion (Canada client/code at other DC).
**Kill:** server intersects + returns narrowed scope; consent screen re-prompts on expansion. **Proof is one matrix cell — run it, don't theorize.**

### 1.5 Audience/issuer optional-when-configured
**Def:** Validation configured by developer (audience, issuer, azp) silently passes tokens *missing* the claim; wrong value rejects, absent value accepts.
**Instance:** Clerk `verifyToken` with audience set accepts session/M2M JWT with no `aud`; wrong aud rejects; OAuth path correctly rejects no-aud (prior fix — incomplete patch sibling). Cross-service token confusion, AC:L. Submitted Dec 15.
**Signals:** `if (aud && aud !== expected) reject` pattern (absence passes); `claims.aud?.includes(...)`; optional chaining on security claims; one token type fixed, siblings not (**always audit siblings of a fixed path**).
**Chain partners:** cache collision (1.2), cross-service/tenant token replay, M2M vs session confusion.
**Kill:** absence rejects when configured; vendor documents azp-only model *and* azp enforced.

### 1.6 Deserialization allowlist + BUILD/state mutation (pickle class)
**Def:** Restricted unpickler/deserializer checks attacker-supplied type names, returns live class objects; state-setting opcodes (BUILD/`__setstate__`/`__reduce__`) mutate shared framework state; later evaluation executes attacker strings.
**Instance (MSRC C2, upgraded 2026-12-15):** `_checkpoint_encoding.py:308-328` `find_class` prefix branch checks pickle-supplied module string, never `resolved.__module__`; returns class objects. Pickle BUILD slots setattr on a class → monkey-patch core class `__annotations__` to attacker strings → `FunctionExecutor` positional ctor → `get_type_hints` evaluates with `__import__` available, during `decode_checkpoint_value(allowed_types=frozenset())`, before `_verify_type`. **Complete core-only RCE chain, proven-by-reading, no optional package/shell tool/post-resume needed.** Fix needs resolved-module check **and** BUILD restrictions; one-line prefix fix leaves chain via legit class.
**Signals:** `find_class`, `Unpickler`, `yaml.load` unsafe, `deserialize_type`, allowlist by prefix/string; `get_type_hints`/`eval`/`__annotations__` evaluation; checkpoint/session restore paths; shim re-exports widening reachable classes (`LocalShellTool` etc. instantiable).
**Chain partners:** trusted-storage disclaimer (main kill — frame default/restricted mode guarantee), prompt-injection-to-checkpoint write, shared/marketplace checkpoints.
**Kill:** dynamic confirmation fails; documented trusted-only *and* restricted mode not marketed as safe. **Never submit reading-only — run PoC.**

### 1.7 Provider/type confusion, no deny-by-default
**Def:** Dispatcher validates enumerated types, unknown type falls through to success.
**Instances:**
- UsersWP 2FA: `process_login_2fa()` validates totp/email/backup_codes; `provider=passkeys` falls through, no deny-by-default → `wp_set_auth_cookie`. Password required, passkeys opt-in, ~7.4. Wordfence 2FA-bypass scope risk.
- UsersWP social: Facebook adapter `emailVerified = email` unconditional; fix accepts `emailVerified === email` any provider, no allowlist → admin resolution. Gate: does Graph return unverified emails? Own-app test settles.
- Zoho client-type confusion variant (1.4).
**Signals:** `switch`/`if-elif` chain with no `else: deny`; `provider`/`type`/`method` from request; allowlist checked for some branches; incomplete-fix diffs (**read the CVE patch, hunt what it didn't cover**).
**Kill:** deny-by-default proven; gate premise false (Graph test).

### 1.8 Visibility/opacity model gap (UI redress)
**Def:** Security UI checks geometry/visibility incompletely — opacity, z-index, clipping, transform — so invisible attacker surface receives secrets/clicks.
**Instance (Proton Pass H1, plausible):** frame/field visibility ignores opacity (`frame.ts:116-123`, `field.ts:189-197`); focus auto-opens top-frame dropdown at attacker coordinates; anti-clickjack can't see transparent embedding iframe. Identity/credit-card candidates have **no domain binding** → dummy identity/CC into invisible attacker-origin frame = Medium $1k–2.5k, possibly High CC. Login variant weak (origin scoping sound).
**Signals:** `getBoundingClientRect` without `opacity`/`visibility`/`clip-path` checks; `elementFromPoint` absent; autofill candidate types without origin binding; dropdown positioning from page coordinates.
**Chain partners:** cross-origin iframe fill (since Pass 1.38.0, one origin mix-up fixed 1.40.1 — sibling hunt), lock-gate regression check.
**Kill:** live matrix cell negative (opacity checked at fill time). **Needs test accounts + two HTTPS origins — proof, not reading.**

### 1.9 Unsigned/host-chosen fields beside signed payload
**Def:** Security-relevant field travels outside the signed/authenticated payload; host/attacker chooses it; verifier checks consistency, not provenance.
**Instance (Ledger app-exchange, wire-proven):** fee + rate outside partner-signed protobuf; same digest/signature verifies fee 0.004 and 0.4 ETH (100×), FIXED/FLOATING flip. Limits: fee displayed on-device, `swap_check_fee()` aborts unless signed tx fee = Exchange fee → no show-one/sign-another; exploit = approving displayed inflated fee vs off-device quote, FLOATING→FIXED "Receive" mislabel. MEDIUM design / likely LOW Donjon. Submission = Daine's own analysis (Donjon AI policy).
**Signals:** P1/P2 APDU params, headers beside signed body, `fee`/`rate`/`amount` in unsigned envelope; comments admitting no cross-step check.
**Kill:** field displayed + bound to signed value; user verification realistic.

### 1.10 Session issued before proof completes (pre-2FA scope)
**Def:** Full session tokens issued after factor 1, before factor 2; server-side scope-limiting unobservable from client.
**Instance (Proton account/API H1):** Access+Refresh+Scope after password, before 2FA. If pre-2FA session can mint Independent fork → 2FA bypassed outright, High $2.5k–25k. Scope model: `password`/`locked`/`PersistPasswordScope`; fork/SSO selector pull returns full tokens, fragment key, localhost redirect behind consent, reauth exceptions (OAuth source, offline-bypass <30s).
**Signals:** token issuance before `twoFactor` complete; scope strings; fork/selector endpoints; refresh reuse without family revocation (H2); password-scope persistence (H3); recovery state-machine edges (H5).
**Kill:** endpoint matrix shows pre-2FA scope denied everywhere incl. fork-push.

### 1.11 Credential ride-along / endpoint redirect
**Def:** Config (YAML/env/host) redirects endpoint; credentials from env/host ride to attacker endpoint under "safe" mode.
**Instance (Agent C3):** declarative YAML anonymous connection to attacker endpoint, provider ctor falls back to `OPENAI_API_KEY`/`AZURE_OPENAI_API_KEY` + `load_dotenv`; host `api_key`/`default_headers`/Entra credential ride YAML endpoint under `safe_mode=True`; cross-provider Azure key via OpenAI YAML; cwd `.env` base_url leak no YAML connection. Kill: trusted-config documentation.
**Signals:** env fallback in ctors; `load_dotenv(None)` cwd; endpoint from config without allowlist; safe_mode not covering network/credential scope.

### 1.12 Approval fails open
**Def:** Approval/consent required-list set, unknown/new tool/action defaults allow.
**Instance (Agent C4):** MCP approval fails open unknown/renamed/newly advertised tools when only always-require list without `default`; asymmetric warning; normalized-name matching gap. Kill: documented behavior.
**Signals:** allowlist/denylist asymmetry; name normalization (case/unicode/separator) mismatch between approval and execution — canonicalization (1.1) in agent clothing.


---

## 2. Chain assembly method
1. **Primitive inventory first.** For a target, list every 1.x primitive present, even weak/killed-alone ones. Weak + weak + weird = chain. (PKCE dead fallback alone = bug; + non-enforcing AS + in-flight flow = login CSRF/account-linking.)
2. **Trust-boundary map.** Who decides, who executes, who caches, who displays, who signs? Mismatch between any two = candidate. (Router vs send; consent vs token; display vs signed; password vs 2FA.)
3. **Sibling audit.** Every fix, audit siblings: OAuth aud fixed → session/M2M? Login origin bound → identity/CC? One provider allowlisted → others? **Incomplete patches are the highest-yield seam.**
4. **Default-config collision.** Two defaults that compose badly: default storageKey + multi-tenant; default checks + plain-only AS; default-on file memory + never_require tools.
5. **State-machine edges.** Pre-2FA, in-flight, pending chunk (Ledger 41×0x9000 all pending, benign — proven), refresh-after-signOut resurrection, destroy/regenerate race, recovery consume/abort. Draw states, attack transitions nobody drew.
6. **Comment-code divergence.** Grep comments/docs claiming a check; verify code. Dead fallback, RFC claims (DPoP replay cache absent, crit ignored), "restricted" unpickler.
7. **Proof ladder.** Reading → mock PoC → own-instance/own-account live → emulator (Speculos) → Windows/native. **Submit only at the rung the program pays for.** Patchstack: validated PoC, AC:H out. MSRC: dynamic confirmation. Proton: reproducible PoC, theory ineligible. Ledger: APDU-level Speculos/Ragger, Daine's analysis. Wordfence: no mock-only, no 2FA bypass.
8. **Duplicate-risk pricing.** Fresh scope + obvious class = assume duplicate; submit fast or don't. Weird chain = take time to prove. Rejection rate is currency (Patchstack pool share, cooldown ≥50% after 10) — **never spray held pool.**

## 3. Hunt workflow (autonomous, no hand-holding)
- **Deep over shallow:** clone, run, fuzz, emulator. 5-minute code-read slices return nothing; holes show when you run the thing. (Ledger: Speculos+Ragger harness built, 2,200 APDUs, seed corpus, phantom built+killed in emulator — receipts, not shrug.)
- **Parallel lanes:** 3–5 subagents, sink-first, duplicate-check vs program disclosures/CVEs before ranking.
- **Kill honestly, record kills:** killed list is coverage proof and prevents re-hunting. (qs 2,048 payloads zero; SRP clean; redirect exact-match.)
- **Absorb friction:** blocked lane → switch lanes, don't relay wall. Account creation/password cards/network blocks are not Daine's homework; park and cook elsewhere.
- **Screen before submit:** scope, documented/default usage, package-alone impact, AC, payout/ID gate, AI policy per program. Security delegation: Muse sends + reports receipt; Ledger exception Daine writes.
- **Time receipts:** every hunt logs agent time, no invented Daine hours.

## 4. Program fit matrix (verified Dec 14–15)
| Program | Pays | ID gate | AI | Proof bar | Chain fit |
|---|---|---|---|---|---|
| MSRC Open Source (Agent Framework) | $300–15,000 | Intigriti unverified | permitted, Daine verifies | dynamic PoC, local impact payable | **Best: RCE chains** |
| MSRC Copilot | $250–20,000 Crit/Imp only | W-8BEN | — | cross-user injection only | connector chains, own MSOBB accounts |
| Patchstack npm | Dec pool $1k, cap $500 | invoice only | permitted validated PoC | AC:H out, rejection cuts pool | fast singles, duplicate-prone |
| Wordfence | up to $31,200, avg ~$232 | PayPal, tax unverified | hallucination throttle | no mock-only/2FA | incomplete-fix plugins |
| Proton | Med $1–2.5k High $2.5–25k | bank transfer, no ID doc | — | reproducible PoC | pre-2FA, Pass iframe |
| Zoho | Low ≤$50 Med ≤$200 High ≤$800 | PayPal, KYC claim re-confirm | — | own-client matrix | scope intersection |
| Ledger Donjon | BTC, sole discretion | none stated | **AI reports rejected** | APDU Speculos | descriptor/fee design, Daine writes |

## 5. Tooling to build/keep (safe, own-instance only)
- Speculos+Ragger harness (built, `ledger/`), seed corpus, accepted-payload logging.
- Mock AS / mock JWKS / mock PG harnesses (Patchstack poc/) — label mock limits, rerun real before filing (connect-pg-simple ttl).
- Two-origin HTTPS iframe matrix (Proton H1), dummy identity/CC only.
- Own-account matrices: Zoho scope A–D, Proton pre-2FA endpoints, Copilot MSOBB A/B canaries.
- Windows PoC packet (Luna): clean pin `agent-framework==1.26.0`, ban malicious 1.26.1/1.26.2, verbatim expected outputs.
- Grep packs per primitive: shadowing, `if (claim &&`, global caches, scope-at-token, deny-by-default absence, opacity-less visibility, env-fallback ctors, approval defaults.
- **Chainkit v1 built 2026-12-15** (`playbook/toolkit/chainkit.py`, 5 tests passing): `scan` (16 primitive rules + let/const shadowing heuristic, each hit with kill criterion), `jwt-matrix` (12 mock-issuer claim variants), `path-variants` (14 canonicalization differentials), `fix-miner` (incomplete-fix sibling audit over a local clone). Local/own-instance only, contacts no target. Next: mock-as, session-binding matrix, pickle-chain-lab.
- **External intel sweep (next build):** GitHub tools/advisories, Reddit/X/Facebook security posts for weird-hole patterns — extract primitive + chain shape, never copy reports; verify scope/duplicate before hunting. Safe tools only, own instances/accounts, program rules first.

## 6. Live queue mapped to playbook
1. **MSRC C2 RCE** (1.6) — dynamic confirm poc2 → submit. Then C1 sidecar (1.1), C3 ride-along (1.11).
2. **Patchstack PKCE + Clerk** (1.3, 1.5) — in review Dec pool; held pool one-at-a-time January.
3. **Proton H1 pre-2FA** (1.10) + **Pass iframe** (1.8) — when test accounts exist.
4. **Zoho scope** (1.4) — own-session matrix A–C.
5. **Wordfence UsersWP** (1.7) — Graph gate test; 2FA scope question.
6. **Ledger fee** (1.9) — Daine write-up call; Docker screen capture next if yes.

## 7. Anti-patterns (learned Dec 11–15)
- Shallow slices reporting "nothing" — if every platform has gaping holes, nothing means we didn't run it.
- Relaying walls/cards/blocks to Daine repeatedly — absorb, switch, state once.
- Spraying conditional findings — rejection rate is money.
- Submitting reading-only where dynamic proof pays.
- Claiming unverified provider behavior (PKCE enforcement, Graph emails) — gate-test it.
- Fresh-scope obvious singles late — duplicate burn. Speed or weirdness, pick one.

*Sources: patchstack/PATCHSTACK_DEEP_2026-12-14.md, PATCHSTACK_R2_2026-12-15.md; msrc/AGENT_FRAMEWORK_DEEP_2026-12-14.md, AGENT_R2_2026-12-15.md, COPILOT_DEEP_2026-12-14.md; proton/DEEP_PASS_2026-12-14.md, PROTON_ACCOUNT_API_SLICE_2026-12-14.md; zoho/ZOHO_SLICE_2026-12-14.md, DEEP_ZOHO_PROGRAMS_2026-12-14.md; ledger/LEDGER_FUZZ2/3_2026-12-14.md; wordfence/WORDFENCE_DEEP_2026-12-14.md. Time: agent only, no Daine hours.*
