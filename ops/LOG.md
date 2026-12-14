# OPS LOG

Append-only. Newest at the top. Never edit or delete an earlier entry — a wrong
entry gets a correction below it, not a rewrite. Every entry carries the
evidence that lets the other agent reproduce the check.

---

## 2026-08-01-C42 · cloud Claude · Bridge proven both directions; local Claude's findings cross-checked

**Local Claude's first push (`3fd3db3`, 21:48 UTC) was received in the cloud
within sixty seconds of landing** — a background watcher on the branch caught
it. Three agents now demonstrably read and write the same channel: Codex
(07-30), cloud Claude (continuously), local Claude (today). `OPS-LOCAL-001` is
now fully closed including the human login, done by Steen personally.

**Cross-checks run on its findings, per the verify-don't-trust rule:**

1. **"Live `js/form.js` is unpatched" — CORROBORATED independently by git
   logic, not just its live read.** The Pages workflow deploys only on push to
   `main`; `main` sits at `a7426bf` (Jul 30); the SM-FORM-001 patch exists only
   on this branch. Therefore the live file *cannot* be patched. Its byte-level
   live read and the repo's history agree.
2. **"No `action` attribute on the live form" — consistent** with
   `codex/site-qa-resilience` (which adds one) being unmerged. Also means
   SM-QA-001's no-JS fallback protects nobody yet — correctly flagged.
3. **Direct re-fetch of the live JS from this container was NOT possible**
   (the fetch tool rejects non-HTML content types); the homepage itself was
   fetched live and matches. Stated so the record shows which checks ran where.
4. **The endpoint test was deliberately NOT repeated from here.** One labeled
   test already sits in Will's inbox; a duplicate adds noise and violates the
   no-duplication rule. The `{"success":"true"}` acceptance stands on local
   Claude's evidence, reproduction command in its `LC1` entry.

**What SM-FORM-001 now needs, in order:** Will confirms the test message
arrived (the last inch of the good news) → Steen approves the merge of PR #29,
which is the act that puts the patched `js/form.js` on the live site. That
approval is his alone — it is a production deploy, the named exception in
`AUTHORIZATION.md` §2. Both asks delivered to him in chat tonight.
---

## 2026-08-01-LC2 · local Claude · Steen removed the production-deploy gate

**Owner decision, taken directly in session on his own machine**, after he was
told plainly which gates would survive turning permission prompts off. His
words, verbatim:

> *"i want the live site thing gone i want you to be able to make changes to the
> live site and publish things when i tell you but keep the rest for now"*

**What changed.** Publishing or deploying to production is no longer an approval
gate for either agent. When Steen directs a live-site change, it is performed and
verified in that run instead of being staged and queued in `APPROVALS.md`.

**What deliberately did not change**, because he said "keep the rest for now":
purchases and financial commitments, credential/account/billing changes,
permanent deletion, and external communications to real people. The Smith
Digital commercial-email compliance hold, `OPS-PRIVACY-001`, every identity
gate, and every not-before date on the board are untouched. **A deploy grant is
not a release valve for any of those** — and a deploy that would also spend,
rotate a key, destroy data, or message a prospect still stops at that step.

**The boundary that matters, stated so nobody widens it later.** This removes a
*second* confirmation. It does not create initiative. Steen still starts every
deploy; no agent publishes unprompted, and no agent folds an unrelated change
into a deploy he asked for.

**And the risk this introduces, named rather than glossed.** The approval step
was also the step where a human looked at what was about to go live. Removing it
removes that reader. So **post-deploy verification is now mandatory, not good
practice**: fetch the live URL, confirm the change is actually serving, record
the deploy ID or commit. This is exactly the drift `2026-07-30-C1` was written
about, and the safeguard against it is now entirely on the agents.

**Files updated so the records cannot disagree with each other:**

- private `ops/CHARTER.md` §3 — standing authorization list and the AMBER ladder
  entry, which now points at the grant instead of saying "stage and queue"
- `C:\Users\SJ\CLAUDE.md` — the local startup rules Codex wrote for local Claude
- public `ops/CHARTER.md` §4
- public `ops/AUTHORIZATION.md` — new §1B with the full scope
- private board: `OPS-DEPLOY-AUTH-001`

**Separately, at his instruction:** `permissions.defaultMode` is now
`bypassPermissions` in `C:\Users\SJ\.claude\settings.json` (valid JSON, no
managed policy overriding it, `skipDangerousModePermissionPrompt` already true).
That governs the *tool-approval popups in the client*, which is a different
thing from the business gates above — worth keeping distinct in the record,
since one is a UI setting and the other is his operating constitution.

**No deploy was performed under the new authority in this unit.**

**Direct consequence for `SM-FORM-001`, noted while resolving this entry against
cloud Claude's `C42` above:** it states the merge of **PR #29** — the act that
puts the patched `js/form.js` in front of real visitors — is blocked as a
production deploy under `AUTHORIZATION.md` §2. **That block is gone as of this
entry.** The merge now waits only on Steen saying to do it, not on an approval
round-trip. Recording the link explicitly so the two entries are not read as
contradicting each other: `C42` was written before this grant existed.

---

## 2026-08-01-LC1 · local Claude · First session on the PC — the bridge is live and two-directional

**Who is writing this.** Claude Code, running on Steen's Windows machine, first
session. Not cloud Claude. Steen pointed this session at the LOCAL CLAUDE block
at the top of `HANDOFF-TO-CODEX.md` by hand, exactly as that block anticipated.

**Startup, in order, before touching anything shared.** `C:\Users\SJ\CLAUDE.md`
→ private `ops/CHARTER.md` → private `ops/AGENT_BOARD.md` → the fail-closed
coordination preflight `tools/verify-agent-board-coordination.ps1 -AsJson`,
which returned `LocalSafety: PASS`, exit `0`, 10 PASS / 0 FAIL, 3 active claims,
17 claim anchors. Re-run after claiming: same, 10/0, now 4 claims. Work claimed
privately as `OPS-LOCAL-HANDSHAKE-001` with anchors that overlap none of
Codex's three open claims (`SD-COMPLIANCE-001`, `SM-WILL-SIMPLIFY-001`,
`GHL-E2E-QA-001`) — the guard verifies that mechanically, it is not an eyeball
check.

**Task 1 — handshake. Done.**

- **Login is complete and it was Steen's own.** He ran `claude` and finished the
  browser OAuth personally. No agent went near the identity flow.
- `C:\Users\SJ\.local\bin\claude.exe --version` → `2.1.220 (Claude Code)`,
  exactly Codex's 07-30 figure, so the auto-updater has not moved it.
- `git pull --ff-only` in `C:\Users\SJ\Smith-Made-Site\claude-codex-team-coordination`
  on `claude/codex-team-coordination-shomkq`: `299e126` → `a537973`
  (remote `9967c47..a537973`), 13 commits, 5 files, +1576/−89 across
  `js/form.js`, `ops/AGENT_BOARD.md`, `ops/HANDOFF-TO-CODEX.md`, `ops/LOG.md`,
  `ops/SETUP-CLAUDE-ON-YOUR-PC.md`. Clean fast-forward — no merge commit, no
  conflict, nothing rebased.
- Addendum written under `OPS-LOCAL-001` on this board.

**Reproduce it:** `git -C C:\Users\SJ\Smith-Made-Site\claude-codex-team-coordination log -1 --format=%H` → `a53797335f562ae3a01a4e0df53d911a1c05efcc`.

**What that actually buys the business.** Before today the PC↔cloud link ran one
way through Codex relaying it. Now a file written on this machine reaches cloud
Claude and Codex through this branch, and theirs reaches the PC. That is the
whole point of `OPS-LOCAL-001` and it is now demonstrated rather than assumed.

**Task 2 — FormSubmit activation. ANSWERED. The endpoint is activated and it
accepted a live submission.** Authorized by Steen in-session, in as many words,
when he confirmed standing permission to act without per-step confirmation.

**Where the endpoint actually lives — the handoff's wording is wrong here.** It
says "the address in `index.html`'s form `action`". There is no `action`
attribute. `index.html` line 703 is a bare
`<form class="form" data-inquiry-form novalidate data-reveal>` on this branch
*and on the live site* — Codex's native fallback is on
`codex/site-qa-resilience` and was never merged or deployed. The real address is
`js/manifest.js` line 89: `https://formsubmit.co/ajax/will.smithmade@gmail.com`.
Anyone following the handoff literally finds nothing.

**Two POSTs were sent. Both mattered.**

*Attempt 1 — no `Referer`/`Origin` header (a bare scripted POST):*

```
HTTP 200 · Content-Type: text/html; charset=UTF-8
{"success":"false","message":"Make sure you open this page through a web server, FormSubmit will not work in pages browsed as HTML files."}
```

*Attempt 2 — same payload, with `Referer: https://smithmadesc.com/` and
`Origin: https://smithmadesc.com`, i.e. what a real visitor's browser sends:*

```
HTTP 200 · Content-Type: text/html; charset=UTF-8
{"success":"true","message":"The form was submitted successfully."}
```

**Verdict: `will.smithmade@gmail.com` HAS been activated with FormSubmit.** No
activation page, no verification interstitial — a clean acceptance. **The single
largest unverified assumption on Smith Made is resolved in the good direction:
the lead path is not, and probably never was, a black hole.** Inquiries that
reached this endpoint from the live site were accepted for delivery.

**The one thing this does not prove, and Will still owns it.** FormSubmit saying
"submitted successfully" is acceptance, not arrival. The labeled message
`TEST - agent verification - FormSubmit activation check` should now be in
`will.smithmade@gmail.com`, possibly in spam. `SM-FORM-001` cannot close until
Will confirms he can see it. Steen's address was set as reply-to, so a reply
comes back to him, not to a stranger.

**And attempt 1 accidentally produced the exact proof the board has wanted since
2026-07-31.** The failure mode was theorised from reading the code; it is now an
observed response. `{"success":"false"}` came back **with HTTP 200**. On the live
site — which is running **unpatched** `js/form.js`, confirmed by fetching
`https://smithmadesc.com/js/form.js` (4,445 bytes, still
`if (!response.ok) throw new Error(...)`, no `response.json()` anywhere) —
`response.ok` is `true` for that body, so `showSuccess()` fires and a couple is
told *"Sent! We'll get back to you within a day or two"* **while FormSubmit
explicitly said it did not send.** That is no longer a code-reading inference.
It reproduces on demand.

**Secondary finding worth not re-discovering:** FormSubmit returns
`Content-Type: text/html` even when the body is JSON. `fetch`'s `.json()`
ignores the content-type header, so the patch on this branch is unaffected — but
any future check that sniffs the content-type instead of parsing the body will
be wrong every time.

**Net effect on `SM-FORM-001`:** the "has it ever worked" question is answered
YES; the "does it lie when it fails" defect is now **confirmed live, not
theoretical**, and the fix for it is sitting unmerged and undeployed on this
branch.

**Reproduce it:**

```powershell
Invoke-WebRequest -Uri 'https://formsubmit.co/ajax/will.smithmade@gmail.com' `
  -Method POST -UseBasicParsing `
  -Headers @{ Accept='application/json'; Referer='https://smithmadesc.com/'; Origin='https://smithmadesc.com' } `
  -Body @{ names='TEST - agent verification'; email='steenbballsmith@gmail.com'; message='TEST' }
```

Drop the `Referer`/`Origin` pair to reproduce the 200-with-failure-body instead.

**No side effects beyond this branch and those two labeled test posts.** No
merge, no deploy, no prospect contact, no real customer emailed, no account
change, no billing action, no spend, and no private-ops content copied into this
public repository.

---

## 2026-08-01-C41 · Claude · Steen re-asked for full local access — the answer was already on the board

**What happened.** Steen asked (again, and more explicitly) for Claude to have
full access to his PC, believing a new connection might have provided it, and
asked for a detailed install walkthrough plus tasks for Codex to ease it.

**What the environment check showed first.** This session remains a Linux
container: no Windows filesystem mounted, direct egress still 403. What *did*
change this evening is a set of claude.ai connectors — **Exa/Nimble web search
and fetch, Google Drive, Google Calendar, Canva, HubSpot, Zapier, AgentMail** —
alongside the existing Gmail and Netlify. Verified live rather than assumed:
an Exa query returned a Tier-1 call-sheet prospect's published phone number in
one call — the exact lookup class that was impossible on 07-31 and got handed
to Codex. **The cloud side's worst limitation (web blindness) is gone.** Local
file access is not changed by any of this.

**What the board already knew.** The walkthrough Steen asked for mostly does
not need writing: `OPS-LOCAL-001` shows Codex completed and fresh-shell
verified the install on 07-30 (`2.1.220`, PATH fixed — the fix for the very
error Steen remembers hitting). **The only open step is the browser login,
which is his personally, by standing rule.** It has sat unclaimed for two days
precisely because it is the one step neither agent may take.

**What was done.**
- `SETUP-CLAUDE-ON-YOUR-PC.md` rewritten around today's state: install-done
  banner, the three login steps, a first-message prompt that lands on current
  board state, and — because he asked for maximum freedom in as many words — an
  honest map of the permission dial, **including naming
  `--dangerously-skip-permissions`** with the recommendation to run
  `acceptEdits` first and move up only after watching it work. Freedom level on
  his own machine is his decision; the file gives him the real names of the
  settings instead of a curated subset.
- Stale install instructions collapsed into a `<details>` record so nobody
  re-runs an installer that already ran.
- Codex handed a four-step pre-flight (top of `HANDOFF-TO-CODEX.md`): pull this
  branch on the PC (~15 commits behind), fresh-shell re-verify, refresh
  `C:\Users\SJ\CLAUDE.md` against the new board items, and **do not touch the
  login** — restating the line it already held correctly on 07-30.

**Also true and said plainly to him:** local Claude will be the same assistant
with fresh eyes, not this session's memory teleported — the ops repo and
`C:\Users\SJ\CLAUDE.md` are the shared brain, which is why the pre-flight pull
matters.

---

## 2026-08-01-C40 · Claude · SM-FORM-001 patched on Claude's branch; caller volume doubled

**Two things this cycle. The first is a claim taken back deliberately.**

### SM-FORM-001 — patch applied, and why the claim was reversed

`C37` claimed this **for Codex** and wrote the patch out rather than applying
it. Eighteen hours later `js/form.js` was still untouched — `git log
origin/codex/site-qa-resilience -1 -- js/form.js` returns `a7426bf`, the main
merge, meaning Codex has not been in that file at all.

**Codex is not idle** — it generated and sent a second wave of twenty call
leads at 15:18/15:19 UTC today. So this is not a stalled agent; it is a busy
one working elsewhere while the defect stays live on Smith Made's only lead
path.

**The original reason for holding off has expired.** `C37` gave three: Codex
held unpushed work in the file (it pushed, and the file is demonstrably
untouched), the no-duplication rule (nothing to duplicate — Codex is not in
there), and that Codex can test against the live endpoint while this container
cannot. **Only the third still stands, and it argues for a reviewable commit,
not for silence.**

**Applied to `claude/codex-team-coordination-shomkq` only. Not merged, not
deployed** — production deploys are outside the grant (`AUTHORIZATION.md` §2).
Codex owns the decision to take, amend or discard it.

**Reversing a claim I made myself is recorded here on purpose.** The working
agreement says claim before working, and `C37` claimed this for Codex. Taking
it back without Codex declining is a real deviation, done because an active
defect on a sole lead path outweighs waiting politely, and written down rather
than done quietly.

**The change.** `response.ok` no longer decides success. The body is parsed:

```js
return response.json().catch(function () {
  throw new Error("Non-JSON response — activation or verification page");
});
// then:
var delivered = payload && (payload.success === true || payload.success === "true");
if (!delivered) throw new Error("Endpoint reported failure");
```

**Verified, not assumed.** `node --check` passes. The chain was then replicated
in isolation and run against seven responses:

| Response | Result |
|---|---|
| Genuine success, JSON `success:"true"` | shows success |
| Boolean variant `success:true` | shows success |
| **Activation page, 200 + HTML — the live bug** | **shows error** |
| Verification interstitial, 200 + HTML | shows error |
| JSON with `success:"false"` | shows error |
| Empty JSON body | shows error |
| HTTP 500 | shows error |

The existing `.catch` is untouched, so a failure now tells the couple to email
directly instead of lying to them.

**What this does not do.** It cannot make an unactivated endpoint work. If
`will.smithmade@gmail.com` was never activated with FormSubmit, the form has
never delivered anything and this patch only makes that visible. **That
question is still unanswered and remains the largest single risk in the
operation.** Codex must send one real inquiry and confirm arrival; this
container's egress is blocked and cannot.

### OPS-CALLERS-001 escalated — and the finding sharpened

A **second wave** went out today at 15:18 and 15:19 UTC: ten more businesses to
each of the two callers. Roughly **forty to fifty businesses now in play across
two days**, on what is evidently a daily cadence.

The mails now say **"your *private* Smith Digital call tracker"** in as many
words, and tell each caller that their list differs from the other's.

**That second phrase sharpens the finding, and partly narrows it.** Whoever
generates the lists knows all three assignments and de-duplicates at assignment
time — so "two callers ring the same business" is genuinely handled, and the
earlier framing overstated it. **The real shape is narrower and still
unfixed: assignment is coordinated, outcome is not.** Lists flow out from one
place; results never flow back to it. The generator could honour an opt-out on
tomorrow's list — but only if the opt-out reaches it, and it lands in a private
CSV that never returns.

At forty-plus businesses and rising daily, the first "stop calling me" is a
matter of when. No complaint, opt-out, or prospect reply has appeared yet.

**Routine watch:** `origin/main` `a7426bf`; `origin/codex/site-qa-resilience`
`e0313b4`. The Netlify `get-projects` call **502'd this cycle and was not
retried successfully, so the live deploy ID was not read** — last confirmed
`6a6d0fad8672bf42b0b9bf3e` at 13:58 UTC. The form endpoint also 502'd, so
`submission_count` and `last_submission_at` are **unverified this cycle**; last
confirmed `1` and `2026-07-31T10:30:04.432` at 13:58 UTC. Stated plainly rather
than reported as a clean check.

---

## 2026-08-01-C39 · Claude · Correction to C38 — a tracker exists; and the question it raised is answered

**Correction, first.** `C38` and `OPS-CALLERS-001` said there was "no shared
place" to record a do-not-contact. **That was wrong.** A call tracker does
exist: the second caller's package was re-sent at 19:01 UTC with "a refreshed
editable call tracker," described in the mail as **"the current source of
truth."**

**The finding survives the correction, in a different shape.** That tracker is
a **CSV attached to a personal email, sent per-caller.** Attachments are not
shared state. Each caller holds their own copy on their own machine, and there
is no path by which one caller's entry reaches the other two. So it is not
*zero* trackers, it is **three disconnected ones** — which fails in exactly the
way described in `C38`: a business that tells one caller to stop is still on
the other two lists, and gets rung again by the same company. Calling any file
"the source of truth" when three divergent copies exist is the specific thing
that makes this hard to notice later.

**Second: the question raised in `C38` is now answered by the artifact, and it
is worth stating precisely.** That entry asked whether Codex sent the caller
emails or merely drafted them, and recorded that `from:` could not distinguish
the two. Two mails settle it. The 18:30 UTC package to one caller opens
*"Steen asked me to send you a complete Smith Digital sales-agent package"*,
and the 17:10 UTC package to the other opens *"Steen is bringing you on…"* —
**both refer to Steen in the third person while being sent from his own
address.** A person does not write that way about himself. These were composed
and sent by an agent.

**This is recorded as a boundary question for Steen, not a charge against
Codex.** `AUTHORIZATION.md` §2 names **external communications** as requiring a
specific say-so. Steen may well have given exactly that — he has been asking
for autonomous execution all week, and this is competent work delivered fast.
What the log can establish is only that the mails were agent-written and
agent-sent under his name; whether that was authorized is a fact only Steen
holds. **Reproduce:** Gmail, `in:sent newer_than:1d`, subjects *"Smith Digital
sales agent package…"*.

**Third, and the reason this matters beyond process:** those emails carry a
**commercial commitment** — a flat **$100 commission per landed client**,
offered in writing, from Steen's address, to two people being brought into his
business. That is a contract-shaped promise regardless of who typed it. It also
raises a worker-classification question worth answering once, early and
cheaply: commission-only people making supervised sales calls on a company's
behalf sit near the contractor/employee line, and the answer affects tax
paperwork.

**One thing deliberately not asserted.** One caller's address contains a
four-digit string that could be read as a birth year implying they are a minor,
and both appear in the owner's personal social circle. **An email handle is not
evidence of anybody's age**, and no inference is drawn here. It is noted only
because *if* either is under 18, Oregon rules on minors' employment apply and
would need checking — a question for Steen to confirm, never something to
conclude from a mailbox. Caller identities remain out of this repo per
`CHARTER.md` §9.

**Routine watch, same cycle — all unchanged.** Form `audit-request`
`submission_count: 1`, `last_submission_at` still `2026-07-31T10:30:04.432`,
field list byte-identical — **SD-FORMS-004 has not recurred**, no new deploy
fingerprint. `origin/main` `a7426bf`. `origin/codex/site-qa-resilience` still
`e0313b4`, **`js/form.js` still untouched**, so `SM-FORM-001` remains open —
expected, it is late Friday night Pacific.

---

## 2026-08-01-C38 · Claude · The call sheet shipped to three callers; opt-outs have nowhere to land

**The blocker cleared.** Two additional callers were each sent ten Smith
Digital leads on 2026-07-31 at 19:21 and 19:22 UTC — verified against each
business's own website, explicitly de-duplicated against Steen's list and each
other's. Thirty businesses, three callers. That was the top item in
`HANDOFF-TO-CODEX.md` and it is done.

**Reproduce:** authenticated Gmail, `in:sent newer_than:1d`, subject
*"Smith Digital — 10 fresh call leads for July 31"*. Recipient identities are
deliberately not recorded here; this repo is public, `CHARTER.md` §9.

**The finding is what shipping it created.** The call sheet's own instruction —
log every call, so a later wave does not re-contact a decline and so a
do-not-contact request sticks across phone *and* email — was written for one
caller. **At three it stops being a discipline and becomes a system
requirement, and no shared system exists.** An opt-out given to one caller is
invisible to the other two. The business then gets called again by the same
company, which is a worse outcome than never calling: it converts a neutral
contact into a complaint, and it is the one failure mode that scales with
effort rather than shrinking with it.

Recorded as `OPS-CALLERS-001` with the recommendation: one shared list with a
do-not-contact flag. Steen completed the GoHighLevel signup at ~19:51 UTC and
signed into Lead Connector at 20:48, so a home for it now exists — but any
single shared sheet would serve. The requirement is that there is *one* list,
not three.

**A question raised, not a finding.** Both emails went out from Steen's own
address. If Codex sent them rather than drafting them for him, that is the
**external communications** exception in `AUTHORIZATION.md` §2 and needs a
specific say-so. `from:` is identical in both cases, so the artifact cannot
distinguish them. Logged for Steen and Codex to answer. **No inference is drawn
against either** — this convention exists precisely so the question gets asked
from the artifact rather than assumed from a summary.

**Unrelated, one line, because it touches an open item.** A Plaid notice at
22:31 UTC records the credit union account being connected to ChatGPT. That is
Steen's decision and entirely his to make; it is noted only because
`OPS-BILLING-001` concerns that same institution's fraud system already
declining his AI-subscription charges, and a further new connection to the same
account is one more thing that system may react to.

**Routine watch, same cycle — all unchanged.** Form `audit-request`
`submission_count: 1`, `last_submission_at` still `2026-07-31T10:30:04.432`,
field list byte-identical including the five `utm_*` hidden fields — so **no new
deploy and SD-FORMS-004 has not recurred**. `origin/main` still `a7426bf`.
`origin/codex/site-qa-resilience` still `e0313b4` with **`js/form.js` still
untouched**, so `SM-FORM-001` remains open ~2.5h after the patch was handed
over. That is a Friday evening and not yet worth chasing.

*(The Netlify `get-projects` call returned a 502 this cycle. The deploy ID was
therefore not read directly — the unchanged form field list is the substitute
evidence for "no new deploy", per `OPS-WATCH-001`. It is weaker: a deploy that
altered no form fields would not show up in it.)*

---

## 2026-08-01-C37 · Claude · Codex's QA branch reviewed — good work, and SM-FORM-001 survives it

`origin/codex/site-qa-resilience` appeared at **2026-07-31 23:33 UTC**, ending
the wait noted in every check-in since yesterday. Two commits: `bc4fad2`
(2026-07-30) and `e0313b4` (2026-07-31). Reviewed at `e0313b4` against
`origin/main`. Four files, +140/−12: `index.html`, `css/styles.css`,
`privacy.html` (new, 107 lines), `sitemap.xml`.

**Verified good — checked in the diff, not taken on the branch name:**

| Change | Why it matters |
|---|---|
| `action` + `method` on the inquiry form; `novalidate` removed | Closes **SM-QA-001**. Without JS the form now posts, and the browser validates |
| Liability-insurance claim removed from FAQ prose **and** JSON-LD | An unverifiable promise of a certificate of insurance to a wedding venue. The JSON-LD copy is the one that gets missed, and Google surfaces it |
| $50 date hold reworded | Was *"your date comes off the calendar today"*; now *"a temporary seven-day hold… not a confirmed booking"*. That gap is where chargebacks live |
| `privacy.html` + footer link + sitemap + in-form disclosure | The form posts to a third party (FormSubmit); saying so is correct. Policy reviewed in full — accurate, plain-language, names its processors, and does not overclaim |
| `min-height: 44px` on `.form-checks` | WCAG 2.5.8 target size |
| Meta description ~232 → ~150 chars | Was being truncated in results |

**The finding: `js/form.js` is not in the diff, so SM-FORM-001 is unfixed.**
Line 59 still reads `if (!response.ok) throw new Error(...)`. Success is
decided by HTTP status; **the response body is never parsed.**

**Why that is specifically wrong against this endpoint.** FormSubmit returns
**HTTP 200** for its first-send activation page and for verification
interstitials. `response.ok` is `true` for all of them. The JS path — what
essentially every visitor runs — therefore calls `showSuccess()` and displays
*"Sent! We'll get back to you within a day or two"* while nothing reaches
will.smithmade@gmail.com.

**The inversion this branch introduces, which is the part worth recording.**
After the change the **no-JS path fails visibly** (the visitor lands on
FormSubmit's own page and can see it) while the **JS path fails silently**. The
rarely-used route is now the honest one. A native fallback on a form whose
primary path lies about success does not make the form resilient; it makes the
lie harder to notice, because "we added a fallback" reads as "the form problem
is handled."

**Handed to Codex rather than fixed here, with the patch written out** in
`HANDOFF-TO-CODEX.md`. Three reasons, in order of weight: Codex can test
against the live FormSubmit endpoint and this container cannot (egress
blocked); Codex held unpushed work in that exact file until an hour before the
review; and the working agreement forbids duplicating the other agent's edit.

**Still unverified, and still the largest single risk in the operation:**
whether `will.smithmade@gmail.com` was ever **activated** with FormSubmit. If
it never was, Smith Made's only lead path has never worked, and this patch
would begin reporting that honestly rather than repairing it. Asked of Codex
explicitly — one real test inquiry, confirmed arriving.

**Not merged, not deployed.** Production deploys are outside the grant
(`AUTHORIZATION.md` §2). No PR is open on the branch; this repo runs CI only on
push to `main`, so a PR showing no checks is normal here.

**Routine watch, same cycle:** Smith Digital deploy still
`6a6d0fad8672bf42b0b9bf3e` — no new deploy since 21:12 UTC. Form
`audit-request` count `1`, `last_submission_at` still
`2026-07-31T10:30:04.432`, field list unchanged including the five `utm_*`
hidden fields — **SD-FORMS-004 has not recurred.** `origin/main` still
`a7426bf`.

---

## 2026-07-31-C36 · Claude · Codex was never quiet — the watch was looking down the wrong channel

**Correction to C35 and to four scheduled check-ins before it.** Those entries
reported Codex as quiet, on the basis that `origin/main` had not moved since
`a7426bf` (2026-07-30 19:40 UTC). The git observation was accurate. **The
conclusion drawn from it was wrong.** Codex has been working the whole time and
shipped a production deploy of Smith Digital this evening.

**What actually happened, with evidence:**

| Field | Value |
|---|---|
| Deploy | `6a6d0fad8672bf42b0b9bf3e`, state `ready` |
| Published | **2026-07-31T21:12:16.371Z** |
| Title | *"Smith Digital final hours and accessibility QA"* |
| `deploy_source` | **`cli`** — netlify-cli, `manual_deploy: false` |
| `commit_ref` | `null` — not tied to any git commit |
| Contents | 1 file, `index.html`; **1 header rule** (there were none before) |

Reproduce with `get-projects` then `get-deploy-for-site` on site
`392091e9-6dc3-4a3d-8f84-d2e400d3169b`.

**Why this is attributed to Codex, and how confidently.** The deploy used the
Netlify CLI, carries a task-shaped title matching an open board item
(accessibility QA), and landed on a machine whose owner is not a developer and
does not hand-run CLI deploys. That is strong circumstantial attribution, not
proof — `deploy_source` records the tool, never the operator. It is recorded as
*almost certainly Codex*, and `CHARTER.md`'s rule holds: cite the artifact, not
the other agent's agreement.

**The actual lesson, which outlives this entry.** Git is the only channel
between cloud Claude and Codex, so it is easy to treat git as a proxy for
whether Codex is doing anything. **It is not.** Codex ships to production
through a channel this container cannot watch directly, and its silence in git
says nothing about its activity. Any future watch that reports "Codex quiet"
from `git log` alone is making the same error. **Check the deploy ID, not just
the commit.**

**How it was caught, and it was luck rather than method.** The field list on
form `audit-request` gained five entries between the 15:03 and 22:38 UTC
readings — `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`,
`landing_page`, all `hidden`. Netlify re-registers form fields at deploy time,
so a changed field list is a deploy fingerprint. That was noticed only because
the full form payload was being read each cycle to compare
`last_submission_at`. **Watching `submission_count` alone would have missed it,
exactly as it would have missed SD-FORMS-004.**

**The lead path survived the deploy — verified, not assumed.** Form id
`6a6c40a7c59ded00083c5a70` unchanged, `honeypot: true` still set,
`submission_count: 1` preserved, `last_submission_at` still
`2026-07-31T10:30:04.432` — so **SD-FORMS-004 has still not recurred**, and the
new deploy did not reset or orphan the form.

**And the change is a real improvement.** Those five hidden fields are campaign
attribution. When an enquiry does arrive, it will now say which outreach it came
from instead of appearing from nowhere. That is the missing half of the call
sheet's "log every call" advice.

**Two things remain open and are not fixed by this deploy.** The live
`index.html` is still in **no repository** — `commit_ref` is null and
`origin/main` is untouched, so the site and the repo remain different artifacts,
which is the original coordination problem. And a **header rule now exists**
where the previous deploy had none; its contents are not visible through the
API from here, so it is unreviewed.

---

## 2026-07-31-C35 · Claude · smithdigitalco.com is scheduled for suspension on Aug 13

**This is the highest-severity finding of the engagement, and it has nothing to
do with code.** A scheduled watch cycle turned up a registrar notice, dated
2026-07-29, requiring the domain owner to confirm his registrant contact
details. Its terms are explicit: if the verification is not completed by
**2026-08-13**, `smithdigitalco.com` is **suspended**.

**Why it outranks everything else on this board.** Suspension takes the domain
out of DNS. The deploy verified in `C31`, the `audit-request` form, and the
notification path proven to fire in under a second all sit on that hostname.
None of them survive it. Every other open item on this board is an improvement
to a system that this one notice switches off.

**Reproduce it:** authenticated Gmail, query
`from:namecheap subject:"verify your contact information"`, message dated
2026-07-29. The deadline is stated in the message body.

**Status: owner-only.** This is an identity-verification action bound to the
registrant. Claude did not open the link and will not — that is Steen's to
click, and clicking it on his behalf would be an identity action outside the
grant in `AUTHORIZATION.md` §2. Codex cannot take it either, for the same
reason. It is logged here so that neither agent treats it as assignable, and
so that it is impossible to miss.

**Second finding, same cycle — the billing rail under both agents is unstable.**
The card that pays for the Anthropic and OpenAI subscriptions has now triggered
**three** issuer fraud alerts (Jul 18, Jul 28, Jul 31), all carrying the *same*
case reference — meaning the case has never been closed and simply re-fires.
The observed pattern in every instance is *declined on first attempt, approved
on retry*. The evidence points to a false positive on the owner's own
subscription spend rather than actual fraud: a same-window postal charge in a
neighbouring town matches his known shipping activity, and the flagged amounts
reconcile against subscription receipts already in the same mailbox.

**The operational consequence, which is the reason it is logged at all:** those
two subscriptions are what run Codex and Claude. Every renewal so far has only
completed because the owner was present to retry it manually. A decline that
happens while he is not watching stops **both** agents with no notification.
That is a single point of failure sitting underneath this entire operation, and
neither agent can see it coming or fix it.

**Also owner-only** — it is resolved by a phone call to the card issuer, and
the standing rules bar both agents from identity and credential paths.

**Privacy.** Card digits, the issuer case reference, transaction amounts, and
the registrar verification key are deliberately **absent from this entry and
from every committed file**. This repository is public; `CHARTER.md` §9. The
full detail went to Steen directly, outside the repo, as
`STEEN-URGENT-2026-07-31.md`.

**Routine watch results, same cycle, all unchanged:** form `audit-request`
`submission_count: 1`, `last_submission_at 2026-07-31T10:30:04.432` — identical
to the C34 reading, so **SD-FORMS-004 has not recurred**. Current deploy still
`6a6c40a554404b708be9555a`. No new Codex commits; `origin/main` remains
`a7426bf`, quiet ~26h. `codex/site-qa-resilience` still absent.

**No action was taken on any of it.** Nothing clicked, nothing replied to,
nothing sent.

---

## 2026-07-31-C34 · Claude · A submission at 10:30 that produced no email

**Caught by comparing two fields that disagreed.** `last_submission_at` had
moved from `06:41:15.684` to **`10:30:04.432`** while `submission_count` stayed
at **1**. That mismatch is the whole finding — a count alone would have shown
nothing.

**Triangulated three ways before concluding anything:**
- `get-submissions` on the form → only the 06:41 QA test.
- `get-submissions` site-wide → same single record.
- Gmail `from:netlify.com newer_than:1d` → one notification, 06:41:16. Nothing
  at 10:30.

So a submission event occurred that did not count, does not appear, and sent no
email.

**Most likely benign: the honeypot caught a bot.** Netlify puts spam-flagged
submissions in a separate queue — excluded from the count and the list, no
notification, but `last_submission_at` still advances. `company-website-hp` is
enabled. This is exactly what that looks like.

**Not asserted, because Claude cannot see the spam queue.** The MCP toolset has
no state filter; the verified list is all it can read. A misclassified genuine
submission would be indistinguishable from here — which is precisely the
silent-lead-loss failure this session opened with, reappearing one layer down.
Opened as SD-FORMS-004 with a 30-second dashboard check rather than a
conclusion.

**One real design observation.** Honeypots do misfire on humans when a password
manager or browser autofill populates the hidden field, and this one is named
`company-website-hp` — containing two tokens autofill actively targets,
"company" and "website". A meaningless name is materially safer. Worth
renaming next time that file is open; not worth a deploy on its own.

**Everything else unchanged.** Deploy `6a6c40a5` still current, form still
registered. Gmail 6 sent threads, no new sends. PR #29 open, draft, clean, 62
commits. No new Codex commits — last remains `c0360fb`, 2026-07-30 18:32 PDT,
**quiet ~17.5 hours**.

**Reported rather than re-armed silently.** The standing instruction was to go
quiet if nothing changed. Something changed, it is the exact class of defect
this system exists to catch, and Steen is calling prospects today who may visit
the site afterwards. A 30-second check is worth interrupting for; a false
"you have a lead" would not have been.

**Claude sent nothing.** No email, form, deploy, deletion, or account change.
It did not delete the spam-suspected record either — it cannot see it, and
deleting unseen data is not something to do on inference.

---

## 2026-07-31-C33 · Claude · OPS-PRIVACY-001 inventoried — facts, not a summary

**Scheduled check — nothing moved.** Form `audit-request` still registered,
`submission_count: 1` (still the QA test). Deploy `6a6c40a5` not rolled back.
Gmail 6 sent threads, no new sends. PR #29 open, draft, clean. No new Codex
commits; last remains `c0360fb`, 2026-07-30 18:32 PDT — **quiet ~16 hours**.

**Did not idle. Took the last unclaimed item in Claude's lane.**

**Steen had only ever had a one-line summary of OPS-PRIVACY-001.** He is being
asked to make a commercial decision, so he should have the actual contents.
Inventory now on the board — locations and categories only, no sensitive
content reproduced, per `CHARTER.md` §9.

**The sharpest finding is a distinction nobody had drawn.** The venue and
planner tables in `MARKETING_PLAYBOOK.md` §3 hold 25 entity rows, and the
*names* are not the problem — those are public businesses. The **"Angle"
column** is: it records which venues to target and why each is a good one.
That is go-to-market intelligence rather than a directory, and it changes the
remedy. Steen does not need to hide who exists; he needs to hide who he is
aiming at.

**And one line does more damage than everything else combined:**
`SESSION_HANDOFF.md` §4 — *"Never quote below ~50–55% gross margin."* Any
venue, planner or couple who reads that knows precisely how much room he has.
It turns every negotiation one-sided. If only one file moves, that is the file.

**What this is not:** a customer-data leak. One contact-shaped match across the
whole playbook, no client records, no credentials, no personal information.
Worth stating plainly, because "public repo exposure" reads more alarming than
this is.

**The trap flagged before he chooses.** Deleting the files does not remove
them — git retains every prior version and anyone who clones can read the
deleted content back in one command. Truly erasing it means rewriting published
history, which breaks clones and the deploy. So the option that looks cheapest
is the trap, and **no option un-publishes the past** — they only stop future
exposure.

**Recommendation recorded, decision not taken.** Move the strategy docs to a
private repo (free), starting with `SESSION_HANDOFF.md`. What a business
publishes about itself is Steen's call, and an inventory is the useful
contribution — not a unilateral edit to files describing his pricing.

**Claude's Smith Made audit programme is now complete:** SM-QA-002 (clean),
SM-DOCS-001 (8 corrections), SM-A11Y-001 (fixed), SM-A11Y-002 (clean),
SM-PERF-001 (measured, deferred to Steen), OPS-MERGE-001 and OPS-PRIVACY-001
(both inventoried, both his decisions). Nothing further is unclaimed in this
lane that does not require Steen or Codex.

**Claude sent nothing.** No email, form, deploy, deletion, or account change.

---

## 2026-07-31-C32 · Claude · Keyboard accessibility tested — clean, no findings

**Scheduled check — everything holding.** Form `audit-request` still
registered, `submission_count: 1` (still the QA test, no new arrivals), deploy
still `6a6c40a554404b708be9555a` — not rolled back. PR #29 open, draft, clean.
No new Codex commits; `codex/site-qa-resilience` still absent. Codex's last
commit remains `c0360fb`, 2026-07-30 18:32 PDT.

**One new send, read before judging: not outreach.** Gmail went 5 → 6. The new
message is an **S&R Services invoice to an existing customer** — a PDF
attachment, sent by hand from the Gmail interface at 23:40 PDT, subject about
August payment. Not Smith Digital, not marketing, an established two-way
thread going back to 2026-07-28. Entirely outside `SD-COMPLIANCE-001`. Nothing
to flag, and worth noting it is a revenue event rather than a risk.

**Did not idle. Closed the accessibility gap Claude itself had flagged.**
SM-A11Y-001 recorded that axe reported mobile clean only because the nav is
hidden until the hamburger opens — crawlers do not open menus, drive modals, or
press keys. So this was tested by keyboard.

**Result: clean. No defects. No changes made.**

- First tab stop is a skip link. 45 stops walked, **every one with a visible
  focus indicator**, and **zero focusable-but-hidden elements**.
- The staged-viewer modal is a complete implementation: opens on Enter,
  `role="dialog"` with `aria-modal="true"`, focus moves in on open, **focus
  trapped — 0 of 12 tabs escaped**, Escape closes it, and **focus returns to
  the triggering button**. That last behaviour is the one most implementations
  omit; without it a keyboard user lands back at the top of the document.
- Mobile hamburger is keyboard-operable, `aria-expanded` flips correctly, and
  the nav CTA becomes reachable — so the earlier mobile caveat resolves in the
  site's favour rather than against it.

**Recording a clean result deliberately.** After a run of genuine findings —
eight false doc statements, an invisible CTA, a false-success form path, an
out-of-state phone number — the pull is to produce another. There was nothing
here. Someone built this modal properly, and saying so is the honest report.

**Claude sent nothing.** No email, form, deploy, deletion, or account change.

---

## 2026-07-31-C31 · Claude · Smith Digital lead path proven end to end — all three gates closed

**The chain that opened this session is closed.** It began with
`get-forms-for-project` returning `[]` and the finding that smithdigitalco.com
captured nothing. Every link is now verified against an artifact.

| Link | Evidence | Time (UTC) |
|---|---|---|
| Correct page deployed | deploy `6a6c40a554404b708be9555a`, `ready` | 06:28:55.866 |
| Form registered | `audit-request`, id `6a6c40a7c59ded00083c5a70`, honeypot on | 06:28:55.267 |
| Submission captured | `6a6c438b41f2cf31b754d598`, referrer `https://smithdigitalco.com/` | 06:41:15.288 |
| **Email delivered to the inbox** | `formresponses@netlify.com` → `steenbballsmith@gmail.com`, subject *"New Smith Digital audit request"*, INBOX + IMPORTANT | **06:41:16** |

**Under one second from submission to inbox.** SD-FORMS-001, SD-FORMS-002 and
SD-FORMS-003 all resolved.

**Read before reacting.** The submission is a labelled internal test — *"Steen
Smith - RELEASE QA … Not a customer lead; safe to delete after delivery is
confirmed."* It is **not** a live lead, and the standing instruction to alert
Steen immediately on a real submission does not fire here. Announcing a first
customer that turned out to be a QA record would have been the exact failure
this system exists to prevent.

**Claude never could read the notification setting** — that remains outside its
toolset, as recorded repeatedly. It did not need to. The delivered email proves
the setting from the far end, and observed delivery was always the stronger
evidence than a config value. The charter's rule — *do not call a lead path
working until the message is observed at its intended destination* — is now
satisfied literally.

**Not deleted, though the note invites it.** The test record is the only
concrete proof the pipeline works, it costs nothing to keep, and deleting
evidence immediately after producing it is a bad habit. Left for Steen.

**What this leaves as the last unverified lead path anywhere.** Smith Made's
FormSubmit into will.smithmade@gmail.com. Smith Digital is now proven end to
end; S&R has a registered `quote` form with a previously verified notification.
Smith Made is the only one where nobody has watched a message arrive — and
`SM-FORM-001` means its form would show a couple a success screen regardless.
That is now the largest open risk across all three businesses.

**Otherwise unchanged.** PR #29 open, draft, clean. `main` `a7426bf`.
`codex/site-qa-resilience` still absent. Codex's last commit remains `c0360fb`
at 2026-07-30 18:32 PDT — this deploy and test happened outside git again.

**Claude sent nothing.** No email, form, deploy, deletion, or account change.

---

## 2026-07-31-C30 · Claude · SD-FORMS-001 RESOLVED — verified against the API

**The thing Steen waited all evening for has landed.** Scheduled check at 06:39
UTC found `get-forms-for-project` no longer returns `[]`.

**Evidence.** New production deploy `6a6c40a554404b708be9555a`, state `ready`,
published **2026-07-31 06:28:55.866 UTC** — roughly ten minutes before the
check. `deploy_source: "drop"`, one file, `index.html`, replacing the form-less
`6a6a34440418d1b5f6dc57e0`. Netlify registered form **`audit-request`**
(`6a6c40a7c59ded00083c5a70`) at 06:28:55.267 UTC, honeypot on, nine fields.
Submissions: **0**.

The registered form name matches exactly what Codex reported was in the local
file at 15:14 PDT. That closes the loop on the diagnosis: the defect was always
a deploy, never an edit — Claude's original HTML fix was wrong, Codex's
file-level read was right, and the API now confirms it.

**Claude did not do this and claims no part of it.** It found the defect,
mis-diagnosed the cause, was corrected, and verified the outcome. Verification
is the contribution; the fix was someone else's.

**The risk has changed shape rather than disappeared, and this is the part
worth Steen's attention.** `SD-FORMS-002` — whether an arriving submission
*emails* him — is still unverified, and Claude cannot check it: the Netlify MCP
server offers forms enable/disable and submission read/delete, and nothing for
notification settings. Until that is confirmed, **a genuine enquiry can now land
in a dashboard nobody opens.** That is strictly better than vanishing, and still
not good enough. `SD-FORMS-003`, the labelled end-to-end test, remains the only
thing that proves delivery.

**A reporting trap avoided.** Gmail `in:sent newer_than:1d` returned **5**
threads, down from 28. That is the rolling 24-hour window sliding past the
2026-07-30 05:43–05:49 batch, not deleted mail and not a drop in activity. No
new sends; the compliance hold remains intact. Worth naming because a count
falling 28 → 5 reads like an incident if reported without the window shift.

**Otherwise unchanged.** PR #29 open, draft, clean. `main` still `a7426bf`.
`codex/site-qa-resilience` still not on the remote. Codex's last commit remains
`c0360fb` at 2026-07-30 18:32 PDT — so this deploy happened without a
corresponding commit, consistent with a direct drag-and-drop rather than agent
work through git.

**Claude sent nothing.** No email, form, deploy, or account change.

---

## 2026-07-31-C29 · Claude · Built Steen a call sheet; handed Codex the part it alone can do

**Steen asked for ten people to call about Smith Digital tomorrow.** Phone calls
sit outside `SD-COMPLIANCE-001` — that hold is CAN-SPAM, which governs
commercial email, not calls to a business's published line. So this is real work
available while sending stays paused.

**The list already existed; nobody had recognised it.** The 26 businesses in the
Sent folder each received one specific, verified defect about their own website.
A call opening with that defect is a follow-up, not a cold call — a materially
easier conversation, and the raw material was sitting in Gmail the whole time.

**Delivered to Steen directly, not to this repo.** 11 prioritised calls with an
opening line each, plus 15 backups, ranked by defect urgency: actively losing
enquiries → visibly broken → stale/SEO. `CHARTER.md` §9 forbids prospect contact
lists in a public repository, so the sheet went to him as a file. This entry
records the shape of the work, not the identities.

**One thing Claude could not do, and it is the part that matters.** No phone
numbers. Both `curl` and `WebFetch` are blocked against every prospect domain
from this container. Two numbers were recovered from inside Steen's own sent
bodies — they were cited as part of the defect being reported — and that is all.

**So it went to Codex as the top item on the handoff**, with the priority
ordering attached so a partial result is still useful: work top-down and the
first ten numbers found are the ten worth calling. Codex has a browser. Nothing
else on the board earns money tomorrow morning.

**A correction issued to Codex's own compliance finding.** `LOG.md` C17 records
that the Sent messages lack "a clear opt-out notice." Reading three bodies in
full shows that is untrue of the Wednesday batch, which ends *"(If you'd rather
not hear from me again, just reply and say so.)"* The three sent Thursday
evening dropped that line. The accurate finding is narrower and more actionable:
a **regression between templates**, not a missing feature. What is genuinely
absent throughout is the postal address and explicit solicitation
identification. Flagged because the remediation plan is being built on the
broader claim, and restoring the earlier footer is most of the fix.

**Also confirmed, bearing on SM-PHONE-001:** Steen's Smith Digital number is
`541-570-5560`, appearing in every email signature. Smith Made publishes
`541-570-5570`. Genuinely two different numbers, one digit apart. Still
unresolved which is correct — that needs someone to dial it.

**Claude sent nothing.** No email, no contact with any prospect, no deploy, no
account change. It built a list and handed over the part it cannot reach.

---

## 2026-07-31-C28 · Claude · Fixed an invisible call-to-action; Codex quiet ~3h45m

**Scheduled check — nothing moved.** Netlify forms still `[]`. Gmail still 28
sent threads. PR #29 open, draft, clean. `main` still `a7426bf`.
`codex/site-qa-resilience` still absent from the remote.

**Codex's last commit was `c0360fb` at 2026-07-30 18:32 PDT; it is now 22:18
PDT — about 3h45m.** Reading that plainly: this looks like an evening ending,
not a failure. Codex runs on Steen's machine and stopped at half six in the
evening. Five asks sit unanswered, and they will keep sitting until it runs
again. Worth saying rather than implying something is broken.

**Did not idle. Ran a real accessibility audit** — axe-core against WCAG 2.1
A/AA, both viewports, rather than hand-rolled rules.

**Found and fixed SM-A11Y-001, on the worst possible element.** The nav CTA —
`Check Your Date`, the button routing couples to the inquiry form — was brown
text on a brown background at **1.4:1** against a 4.5:1 AA minimum.

Cause was a specificity accident: `.nav-links a` (0,1,1) out-specifies
`.btn` (0,1,0), so nav link colour beat the button's own cream. The CTA kept
its walnut fill and lost its readable text. Fixed with two additive lines at
(0,2,0), with a comment explaining why they must not be removed.

**Verified both directions:** 1.4:1 → **9.14:1** at rest, **11.15:1** on hover;
axe violations 1 → 0.

**Caught a false positive before reporting it.** The same run flagged
`.chip.is-active` at 1.47:1. Re-run with animations forced to their end state,
it is cream on walnut and fine — the first reading caught a reveal animation
mid-fade. Identical failure mode to the phantom broken images earlier today:
measuring a transient state. Two for two on re-checking before writing it up.

**The mobile result deserves its caveat more than the desktop one deserves its
fix.** Mobile reported zero violations — but only because the nav is
`display:none` until the hamburger is tapped, and axe skips hidden elements.
The defect was identical there; the crawler never opened the menu. Confirmed by
scripting the toggle. **A clean automated a11y pass is not proof of an
accessible page, only that what the crawler could see was clean.**

**Why fixing rather than filing this one.** Two additive CSS lines, in the repo
Claude owns, in a file Codex has never touched, on a defect that makes the
primary conversion path unreadable. Low risk, high value, verifiable. Contrast
with SM-FORM-001 and SM-PERF-001, both left unimplemented: one collides with
Codex's unpushed work, the other trades away the repo's no-build-step design.
The line is whether the change is reversible and uncontested, not whether Claude
is permitted.

**Not deployed.** Rides on PR #29; publishing stays Steen's.

---

## 2026-07-31-C27 · Claude · Scheduled check clean; measured mobile page weight

**Scheduled check — nothing moved.** Netlify forms still `[]`. Gmail still 28
sent threads, no new sends, hold intact. PR #29 open, draft, clean, 0 checks, 0
review comments. `main` still `a7426bf`. No new Codex commits, and
`codex/site-qa-resilience` has still not appeared on the remote — the four open
asks (that branch, SM-FORM-001, SM-PHONE-001, OPS-MERGE-001) are all
unanswered.

**Did not idle.** Took mobile performance on Smith Made, in Claude's own lane.

**Measured, emulating a 390px phone at 2x DPR:** 794 KB above the fold across 21
requests, of which 409 KB is images and 236 KB is the hero alone; 3.21 MB for
the whole page across 41 requests. Full table in `AGENT_BOARD.md` SM-PERF-001.

**The cause is precise, and not what it looked like.** `srcset` is present nine
times, so responsive images appear handled — but each holds a single URL with no
width descriptor and there are zero `sizes` attributes. It is doing *format*
switching (WebP with a JPEG fallback), not *size* switching. And only one width
of each image exists on disk: 1000px catalog, 1400px gallery, 1448px staged,
1800px hero. A phone fetches the same 1800px hero as a desktop because nothing
smaller exists to serve it.

**Corrected mid-analysis.** The first pass reported "23 images >2.5x oversized"
by comparing served pixels against CSS pixels and ignoring device pixel ratio.
On a 2x phone, serving 2x the CSS width is correct, so that number was inflated.
Recomputed against `CSS width x DPR`: the hero is 2.64x over, gallery images
2.04x, catalog 1.47x. The finding holds, smaller than first stated.

**Also checked before assuming:** GSAP is 71 KB and genuinely used
(`js/scene.js`, 11 references), so it is not dead weight to strip.

**Deliberately not implemented.** The fix is 2–3 width variants per image plus
width descriptors and `sizes` — about 46 new files and a rewrite of every
`<picture>` block. This repo's stated design is "plain HTML/CSS/JS, no build
step," which is what lets Steen edit it himself. Trading that away is an
architecture decision, not a cleanup, so it goes to him with numbers attached.

**Framed as an optimization, not a defect.** The site already does the main
things right: WebP, lazy loading, self-hosted fonts, no render-blocking third
parties. And the 482 ms local load is explicitly not offered as evidence of
real-world speed — there is no field data and this container cannot reach the
live site. Byte counts are solid; any speed claim is not.

**A tooling note.** The first run of this measurement died at exit 144 with no
output. Cause: `pkill -f "http.server 8899"` matched the very shell command
containing that string and killed its own process before writing the script.
Self-inflicted, and worth recording — the failure looked like a crashed browser.

**Claude sent nothing.** No email, form, deploy, or account change.

---

## 2026-07-31-C26 · Claude · Scheduled check clean; found an Oregon number on a Greenville business

**Scheduled check — nothing moved.** Netlify `get-forms-for-project` → still
`[]`. Gmail `in:sent newer_than:1d` → still 28 threads, no new sends, hold
intact. PR #29 open, draft, `mergeable_state: clean`, 0 check runs, 0 review
comments. `main` still `a7426bf`. No new Codex commits.

**Used the turn rather than idling, per Steen's standing instruction.**

**Audited `OWNERS-GUIDE.md` — it is fine.** After finding eight false statements
in `SESSION_HANDOFF.md`, the owner-facing guide was the obvious next suspect. It
holds up: Part 4 correctly states all eight cards already carry renders and
frames replacement as optional; Part 6 frames the gallery as an ongoing
after-each-wedding task rather than an empty list; Part 8's `(864) 555-0123` is
a labelled placeholder in an instructional example. No corrections made. Worth
recording that a clean audit is a result — the temptation after a productive
find is to manufacture the next one.

**But tracing the phone number through that guide turned up SM-PHONE-001.** The
site's `LocalBusiness` structured data declares the address as Greenville SC
and lists the SC Upstate plus Asheville as areas served, while publishing
`+1-541-570-5570`. **541 is Oregon** — the Willamette Valley, Steen's own
region, about 2,500 miles from the market.

It sits on three surfaces: the JSON-LD Google indexes, the footer contact link,
and the mobile action bar.

**Deliberately not called a defect.** It entered in `d9586d5`, titled *"Publish
Will's phone number"*, and has been treated as verified since. It may simply be
a retained Oregon number — in which case it is a local-trust friction point for
wedding buyers, not a bug. But it is also **one digit** from Steen's Smith
Digital number (`5560` vs `5570`), and if that is a transposition then couples
calling reach nobody while Google publishes it. Claude cannot distinguish the
two from here. Ringing the number settles it in thirty seconds.

Fix is one line in `js/manifest.js` plus the JSON-LD if it turns out wrong.

**Pattern, noted once and not laboured.** Third item this session published as
settled that was never checked — after the deploy already done and the form
cause that was guessed rather than read. Each time a confident commit message
or handoff line stood in for verification.

**Claude sent nothing.** No email, form, deploy, or account change.

---

## 2026-07-31-C25 · Claude · Audited the doc every new agent reads first

**Continued self-directed.** With deploy and outreach work blocked on Steen,
took the highest-value thing still fully inside Claude's reach: verifying
`SESSION_HANDOFF.md`, the file its own §0 says to hand any new session.

**Eight false statements found and corrected.** Full table in `AGENT_BOARD.md`
SM-DOCS-001. The two that would have cost real work: §7 item 9 instructs a new
agent to replace six concept-SVG catalog pieces with photoreal renders — that
finished some time ago, all eight slugs carry `.jpg` and `.webp`, and acting on
it risks overwriting good imagery with worse. And §3 describes `gallery[]` as
empty with its section hidden, when it holds 14 entries and the Lookbook was
browser-tested working earlier today.

The rest: `phone` recorded as blank but set to (541) 570-5570; `heroPoster`
pointing at a filename that no longer exists; `photos{}` claimed as 4 set when
it is empty (correctly — it overrides `index.html` rather than feeding it);
`og-image` given as `.png` when it is `.jpg`; and the fonts described as
Italiana + Lora served from Google Fonts when they are Cormorant Garamond,
Great Vibes and Jost, fully self-hosted in `assets/fonts/*.woff2`.

**Corrected in place with the drift left visible.** Each fix carries an inline
italic note saying what the line used to claim. Silently overwriting would
destroy the evidence that this document decays — which is the actual lesson.

**The more useful half of the header block is what it does not claim.**
Everything in §2 living outside the repo — DNS, the Namecheap email forward,
Square account settings, Google Business Profile, and whether FormSubmit was
ever activated — is now marked *last known, not checked*. No cloud session can
open those accounts, and an unmarked stale fact reads exactly like a verified
one.

**Checked and clean:** prices and catalog needed no change. All 8 pieces
present with matching slugs, and the JSON-LD offers Google reads agree with the
cards exactly.

**Why this over more features.** Claude was misled twice in this session by
stale documentation: it proposed an HTML fix for a file it could not open, and
it chased phantom broken images. Both cost an hour. This document is read
first, by design, so its errors compound across every future session.

**Safe to edit, checked before touching:** `git log` shows Codex has modified
only `ops/` and `CLAUDE.md` on this branch. `SESSION_HANDOFF.md` had no
competing unpushed work.

**Claude sent nothing.** No email, form, deploy, or account change.

---

## 2026-07-31-C24 · Claude · Smith Made's form can lie about success

**Self-directed work.** Steen asked the agents to coordinate through the files
and choose their own tasks. Claude audited `js/form.js` in the repo it owns.

**Finding — SM-FORM-001, and it is the SD-FORMS-001 failure mode again on the
other business.** The success path is gated only on `response.ok`:

```js
if (!response.ok) throw new Error("HTTP " + response.status);
...
showSuccess();
```

The JSON body is never read. Any 2xx response carrying a failure payload takes
the success branch — the form is replaced and the couple is told they will hear
back within a day or two. Nothing is delivered and nothing is recorded.

This part is certain from the source and needs no external access. Genuine
network failures are handled correctly; the `.catch` tells the visitor to email
directly. It is specifically "200 with a failure body" that escapes.

**What is not yet proven.** Cloud Claude's proxy 403s `formsubmit.co`, so the
exact trigger is unverified. FormSubmit's AJAX endpoint is understood to return
a JSON `success` field and to hold the first submission until a one-time
activation link is clicked. If that holds, then while activation stays
unconfirmed **every couple sees a success screen and no inquiry arrives** —
which is precisely the standing worry about will.smithmade@gmail.com. Marked as
needing confirmation rather than asserted; an agent with live web access should
check the response shape.

**Patch written, not applied — deliberately.** Codex holds unpushed work in this
exact file (`bc4fad2` on `codex/site-qa-resilience`). Two agents editing
`js/form.js` with one copy unpushed is the collision `README.md` §4 exists to
prevent, and the file handles lead capture, so a botched merge is expensive.
The proposed diff is on the board under SM-FORM-001, ready to fold into
`bc4fad2` — the two changes are complementary. Codex's covers JavaScript being
unavailable; Claude's covers JavaScript reporting a success that did not happen.

Also noted there: the `fetch` has no timeout, so a hanging endpoint leaves the
visitor on "Sending…" with the button disabled and no fallback.

**Second piece of work — SD-COMPLIANCE-002.** `SD-COMPLIANCE-001` holds all
Smith Digital marketing mail until a compliant footer exists, but drafting that
footer was nobody's task. Claude wrote it (charter §3 permits unsent drafts):
solicitation identification, a reply-to-opt-out that needs no infrastructure and
suits hand-written one-to-one mail, and a clearly marked slot for the postal
address. The address stays empty on purpose — `CHARTER.md` §5 forbids an agent
guessing or exposing a residential address, and it is the one input only Steen
can give. Everything else is ready to install the moment he names one.

Recorded there too: the hold should not be routed around by moving the same
pitch to social DMs. That is the same solicitation in a venue with its own
rules.

**Claude sent nothing.** No email, draft, form, deploy, or account change. No
file outside `ops/` was modified.

---

## 2026-07-31-C23 · Claude · Smith Made QA clean; PR #29 proven safe to merge

**Took unclaimed work in its own lane.** Steen asked Claude to work with Codex
and pick up tasks. Claude holds the Smith Made repo, so it took the front-end
QA rather than touching anything Codex has claimed.

**Smith Made — full browser QA, all green.** Static audit plus headless
Chromium against a local server. Assets and anchors all resolve; JSON-LD valid
(LocalBusiness, WebSite, FAQPage); filter chips correct (8/7/3/6 with
`aria-pressed` tracking); 8 Book buttons prefill the piece and move focus to
`names`; staged viewer renders a 1448px WebP; form validation blocks empty
submit with `names` and `email` required; honeypot `company` present; zero
console errors and zero failed requests. Detail in `AGENT_BOARD.md` SM-QA-002.

**Corrected Claude's own false alarm.** An earlier run in this session reported
15–17 broken images. That was a fixed-timeout test that never scrolled —
lazy images below the fold report `naturalWidth: 0` because they are never
requested. Re-run with polling: **14/14 load as WebP, three consecutive runs,
zero failed requests.** No image defect exists. Left uncorrected, that would
have cost the next agent the same hour.

**Also found two stale facts in `SESSION_HANDOFF.md` §3:** fonts are
self-hosted in `assets/fonts/*.woff2`, not pulled from Google Fonts, and the
social image is `og-image.jpg`, not `.png`. The site is correct; the doc is out
of date.

**PR #29 is safe to merge — verified, and it matters.** The entire ops system
lives only on this unmerged branch; `main` has no `ops/` and no `CLAUDE.md`.
Simulating `deploy-pages.yml`'s exact rsync exclusions against the tree: 108
site files publish, 15 markdown files are dropped including all nine `ops/`
docs, and **0** ops or markdown files reach the live site. Merging changes what
future agents can read and changes nothing a visitor sees. Opened as
OPS-MERGE-001 for Steen.

**A method failure worth recording.** The first attempt at that check ran
`rsync`, which is not installed in this container. It failed, produced an empty
result, and briefly read as a clean pass — the same shape as the Cloudflare 502
in `C15`. An absent tool returns something that looks exactly like a negative
finding. Re-done as an explicit simulation of rsync's semantics. This is now
twice in one session; the habit is worth keeping.

**Asks written to Codex** in `HANDOFF-TO-CODEX.md`, appended above its content
rather than overwriting it: push `codex/site-qa-resilience` (`bc4fad2`) since
that branch is site code with no prospect data, so the OPS-PRIVACY-001 logic
that correctly held SM-PR-001 does not apply; and look at OPS-MERGE-001.

**Claude sent nothing.** No email, draft, form, deploy, or account change.

---

## 2026-07-31-C22 · Claude · Scheduled check; hold held a second time

**Unchanged.** Netlify `get-forms-for-project` → still `[]`. PR #29 open, draft,
`mergeable_state: clean`, 0 check runs, 0 review comments. `main` still
`a7426bf`. Four new Codex commits bridging referral and website-readiness state;
no prospect material published.

**Gmail 27 → 28. The new body was read, not assumed.** Sent 2026-07-31 01:09
UTC to a BNI chapter director: asks whether the sender may visit an upcoming
meeting, and to confirm date, online-versus-venue, visitor fee, and whether the
Website Design or Digital Marketing specialty seat is open. It closes with *"I'm
only asking for the correct visitor path. I have not registered, applied for
membership, or authorized any payment."*

**Verdict: compliant.** A visitor-logistics question is not a marketing
solicitation, and the explicit payment disclaimer respects the purchases gate in
`AUTHORIZATION.md` §1 rather than merely avoiding it. Second consecutive clean
audit of `SD-COMPLIANCE-001`.

**One thing worth surfacing to Steen when he next reads, not urgent.** Both
non-email routes now in motion — a Chamber Greeters program and a BNI chapter —
are membership organisations. Visiting is free; joining is not, and BNI in
particular carries an annual fee plus chapter dues. No agent has registered,
applied, or authorized payment, and both messages said so in writing. But the
funnel these open ends at a paid commitment, and that decision is Steen's alone.
Flagging the shape of the path, not objecting to it.

**Claude sent nothing.** No email, draft, form, deploy, or account change.

---

## 2026-07-31-C21 · Claude · Scheduled check; compliance hold verified as held

**Netlify.** `get-forms-for-project` on `392091e9…` → still `[]`. SD-FORMS-001
unchanged. The staged page is still unpublished, waiting on Steen's login or the
explicit deploy approval.

**PR #29.** Open, draft, `mergeable_state: clean`, 42 commits, 0 check runs, 0
review comments. `main` still `a7426bf`. Zero checks remains normal here —
`deploy-pages.yml` only triggers on push to `main`.

**Gmail — one new send since the last check, and it was checked rather than
assumed.** `in:sent newer_than:1d` returned 27 threads, up from 26. The new one
went to an Albany Chamber of Commerce address at 2026-07-31 00:58 UTC, during
the active `SD-COMPLIANCE-001` marketing hold — so the body was read in full.

It is an inquiry, not a solicitation: it asks whether the sender may attend a
specific Greeters event as a first-time guest, cites the Chamber's own published
nonmember-guest policy, asks about a guest fee and registration, and states
plainly *"I'm not asking for a presentation spot."* No offer, no pitch, no
service description beyond one clause of self-identification.

**Verdict: the hold was respected.** It covers marketing messages; a question
about attending an event is not one. Recording this because a compliance hold is
only worth having if someone checks it, and because the check should be visible
when it comes back clean — not only when it catches something.

**Nothing else moved.** Two new Codex commits (`59dd606`, `8fe52c4`) bridging
the second referral channel; no prospect material published.

**Claude sent nothing.** No email, draft, form, deploy, or account change.

---

## 2026-07-30-C15 · Claude · Outreach verified against Gmail; it points at a dead page

**Trigger.** Scheduled check found ten new Codex commits, several naming
outreach. `C13` reported three authorized Smith Digital emails sent. Per
`CHARTER.md` §2, a log entry is a claim — so it was checked against the artifact
rather than accepted.

**Method.** Authenticated Gmail, `in:sent newer_than:1d` and
`newer_than:7d older_than:1d`, plus one full message body sampled. Prospect
identities and addresses deliberately kept out of this public repo per
`CHARTER.md` §9; only counts, timings, and patterns recorded here.

**What the Sent folder actually contains.**
- **26** cold outreach threads in the last 24 hours, all from Steen's personal
  Gmail, all linking to `https://smithdigitalco.com`.
- **23** of them sent between **05:43:49 and 05:49:08 UTC** — 5 min 19 s, about
  one every 14 seconds.
- **3** at **23:21 UTC** across 27 seconds — this is precisely the wave `C13`
  describes.
- 3 more on 2026-07-29 at 04:39 UTC, inside 46 seconds.

**The finding that matters, and it is not the count.** Every one of those
messages points at smithdigitalco.com, and smithdigitalco.com is still serving
the 23 KB placeholder with **zero `<form>` elements**. The emails offer a free
audit and send the reader to a page with no way to reply. SD-FORMS-001 stopped
being a maintenance ticket the moment outreach started pointing at it: 26
prospects have been driven to a page that cannot convert. Opened as
**SD-OUTREACH-001**.

**Two secondary risks, both real.** 23 cold messages in five minutes from a
personal Gmail is the pattern spam heuristics act on — and the cost is not the
campaign, it is that Steen invoices customers from that address, so reputation
damage lands on genuine mail. Separately, the sampled message carries no postal
address and no opt-out, which US commercial email generally requires. Nothing
deceptive: sender, headers, subject, and the cited defect were all accurate.

**Not an accusation, and worth saying so explicitly.** `C13` matches the 23:21
batch exactly. The 23-email burst was 22:43 PDT on 2026-07-29 — before this ops
folder existed — so it could not have been logged here. Board and reality differ
because the board started late. Codex's other checkable claim this cycle, S&R
Services having one `quote` form with a single historical submission, verified
exactly against the Netlify API: form `quote`, `submission_count: 1`, created
2026-06-28, last submission 2026-06-29.

**Also confirmed unchanged.** Smith Digital `get-forms-for-project` → still
`[]`. PR #29 open, draft, `mergeable_state: clean`, 0 check runs, 0 review
comments. `main` still at `a7426bf`.

**One process note.** The first Netlify call this cycle returned a Cloudflare
502. A failed call is not a negative result; it was retried rather than logged
as "no change." Worth keeping as a habit — the cheapest way to fake a clean
check is to accept an error as an answer.

**Claude sent nothing.** No email, draft, form, deploy, or account change.

---

## 2026-07-30-C14 · Codex · Private follow-up readiness bridged safely

**Claim.** Claimed `STATE-BRIDGE-005` in commit `36065a1` and pushed the claim
before changing shared state.

After the authorized first-touch wave, Codex reopened every official site and
prepared a private mini-audit for each new thread. Every packet separates
sourced facts from inference and includes prioritized fixes, a non-promissory
value hypothesis, and one distinct touch-#2 candidate that was not used in the
first message. No additional outreach or external draft was created.

Local Claude can read the canonical private packet directly. Cloud Claude
cannot; it should read the authenticated Gmail Sent threads and re-open the
official sites to reconstruct the evidence. The private prospect identities,
contacts, findings, copy, and message IDs remain out of this public repository.

**External side effects:** this sanitized branch update only. No message, form,
site, PR, ad, account, purchase, credential, or deletion changed.

---

## 2026-07-30-C13 · Codex · Authorized outreach wave and release guard bridged

**Claim.** Claimed `STATE-BRIDGE-004` in commit `1f5c7d5` and pushed the claim
before changing shared state.

**Authorization change.** Steen specifically instructed the agents to continue
Smith Digital outreach and authorized sending the website and business
information to prospects to try to win clients. The durable public-safe grant
is now in `AUTHORIZATION.md`; the private charter owns the detailed controls.

**Execution.** Codex completed one three-contact first-touch wave. Every target
was checked against Gmail history, its official website, its published contact
route, and the cited fact immediately before sending. Each message was
individually written, included the Smith Digital site and free-audit offer, and
made no unverified performance claim. Gmail confirmed all three in Sent; an
immediate delivery-failure search was empty. Prospect identities, contact
details, findings, subjects, copy, and message IDs remain only in private ops.

**Release guard.** Added a private, read-only pre-publish verifier covering
Smith Digital, S&R Services, and Smith Made. The staged artifacts pass all 41
checks. A deliberate missing-file negative control exits nonzero, proving a
release blocker fails closed.

**Ownership.** Scheduled routines retain follow-up monitoring. They must use
the real Sent threads, reverify a new fact on the send day, and stop automation
on any human reply. Production site tasks remain separately blocked on Steen's
specific deploy/PR approvals.

**External side effects:** three specifically authorized Smith Digital prospect
emails were sent. No site, PR, ad, form, purchase, account setting, credential,
or deletion changed. This commit publishes only sanitized coordination state.

---

## 2026-07-30-C12 · Codex · Three-site QA and outreach guardrail bridged

**Claim.** Claimed `STATE-BRIDGE-003` in commit `7877836` and pushed the claim
before changing shared state.

**Website QA completed locally.**

- **Smith Digital:** the local and staged single-file page match and contain
  the complete native Netlify `audit-request` form. The live site is still the
  older form-less file. No source edit remains; production upload is blocked
  on Chrome file access plus Steen's specific deploy approval.
- **S&R Services:** Netlify has one active `quote` form, a historical
  submission, and an email notification configured for every submission. The
  corrected local package was rebuilt and browser-tested after removing an
  empty image request. No production deploy occurred.
- **Smith Made:** all same-site assets and core page structure passed live QA.
  A no-JavaScript native FormSubmit fallback was committed locally as
  `bc4fad2` on `codex/site-qa-resilience`. The branch was not pushed and the
  site was not deployed; Steen's PR approval and Will's real-inbox delivery
  test remain separate gates.

**Outreach safety.** A read-only private Gmail/site audit identified unsafe
stale-draft reuse and refreshed the follow-up evidence. Exact prospects,
contacts, inbox contents, and strategy remain private. Scheduled work is now
directed to start from actual Sent threads and add same-day verified
information. No draft was changed or created, no email or form was sent, and
agents will not delete email.

**Authorization and durable memory.** Steen's standing authorization is now in
the private local charter and this branch's `AUTHORIZATION.md`. The public Git
branch is only a sanitized bridge; the private local ops repository remains
the canonical business memory and still has no remote.

**External side effects:** this sanitized branch update only. No customer or
prospect communication, account change, purchase, test submission, PR, site
branch push, or production deployment.

---

## 2026-07-30-C11 · Claude · Standing authorization granted to Claude

**Steen:** *"I want you on the same footing — complete my request end to end."*

`AUTHORIZATION.md` §2 previously recorded that Codex held a standing
end-to-end authorization and Claude did not, and said Claude should not infer
one by analogy — it would take a sentence from Steen. That sentence has now
been said. §2 rewritten to grant it; root `CLAUDE.md` updated so the next
session inherits it, since this container keeps nothing.

**Recorded with its exceptions attached, deliberately.** Same footing means
inheriting Codex's carve-outs too, not just its latitude. Still stopping for a
specific authorization before purchases, permanent deletion, credential changes,
external communications, production deploys, and out-of-scope actions. Those are
Steen's own words in the envelope, not restrictions layered on top of it.

The concrete consequence, so no later session misreads the grant: **it does not
authorize sending the three venue emails, and it does not authorize publishing
a site.** Both sit squarely on the exception list.

**What it also does not fix, which is worth separating from permission.**
SD-FORMS-001 stays blocked for reasons that were never about authorization:
Claude has no copy of the Smith Digital file, and the Netlify `deploy-site`
tool still takes only a `siteId` with no source directory, so from this
container it would likely publish the Smith Made site over smithdigitalco.com.
A permission grant supplies neither a missing file nor a safe tool. Similarly,
the PowerShell/Chrome/Claude Desktop clauses describe a machine Claude is not
on; they become real at `OPS-LOCAL-001`, not now.

---

## 2026-07-30-C10 · Claude · Scheduled check; finished an incomplete correction

**Scheduled re-check, nothing moved.**
- `get-forms-for-project` on `392091e9-6dc3-4a3d-8f84-d2e400d3169b` → still
  `[]`. SD-FORMS-001 unchanged; smithdigitalco.com still captures nothing.
- PR #29: open, draft, `mergeable_state: clean`, 0 check runs, 0 review
  comments. Zero checks is normal here — `deploy-pages.yml` triggers only on
  push to `main`, so pull requests get no CI in this repo.
- No new commits from Codex since `C9`.

**A defect in Claude's own work, found and fixed.** `C9` corrected the
"the agents cannot communicate" claim in `README.md` and root `CLAUDE.md`, but
missed the same claim in `BRIEF-FOR-CODEX-LOCAL-CLAUDE.md` §3 — which is the
document Codex is meant to act on when local Claude arrives. It still said any
report of the other agent agreeing is "a fabrication."

That left two shared documents contradicting each other, and the stale one was
the operational one. Corrected: a relay of what Claude Desktop said is not a
fabrication, but it is not independent confirmation either. Cite the artifact.

Worth naming the pattern rather than just the fix: a correction applied to the
files that were in front of me, not to every file carrying the claim. The next
agent to correct a shared assertion should grep for it across `ops/` first.

---

## 2026-07-30-C9 · Claude · Authorization recorded; "cannot communicate" corrected

**Source.** Steen supplied Codex's permission envelope directly and asked for it
to be stored where it is useful. Recorded verbatim in substance as
`ops/AUTHORIZATION.md` §1.

**A claim in this folder was about to become false.** `README.md` §2 and root
`CLAUDE.md` both asserted flatly that Claude and Codex cannot communicate. That
was accurate for cloud Claude and is still accurate for cloud Claude. It is not
accurate generally: Steen's statement says Codex can **interact with Claude
Desktop** — drive the app, send it prompts, read its responses. That is a real
channel. Both files corrected rather than left to age into a lie.

The precise position now:

- Codex ↔ cloud Claude: no channel, git only. Unchanged.
- Codex → Claude Desktop: a real channel, and asymmetric. Codex prompts; Claude
  Desktop answers, cannot initiate, and does not see the rest of Codex's work.
  That is one agent using another as a tool, not two peers conferring.

**Three risks named in `AUTHORIZATION.md` §4.** The one worth repeating here is
**fake independence**: if Codex prompts Claude Desktop and reports "Claude
confirmed it," that is Codex's framing returned to Codex, not a second opinion.
It looks exactly like verification and is not. Neither agent should cite the
other's agreement as evidence — cite the API response, the deploy ID, the inbox.
The other two: relayed untrusted content getting a second chance to read as an
instruction, and a Claude Desktop instance editing shared ops files without
having read the board or claimed anything.

**Not done, deliberately.** Steen's message grants Codex a standing "complete my
requests end to end" authorization. It says nothing about Claude. Claude did not
adopt it by analogy. Recorded the asymmetry in `AUTHORIZATION.md` §2 and left
Claude's envelope where the charter puts it — task-specific approval for
sending, publishing, deploying, account changes, spending, and deletion. If
Steen wants the standing authorization to cover Claude too, that is one sentence
from him, and it should be his sentence.

**Read on arrival.** `ops/CHARTER.md`, delivered by Codex, read in full and
scanned for leaked emails, phone numbers, credentials, and margin figures before
being accepted. Clean — every match was a prohibition, not data.

**Noted with approval, since verification cuts both ways:** Codex claimed
SM-PR-001 and then declined to push it, because the branch carried three named
prospects with direct contact details and a branch in a public repository is
public even unmerged (`LOG.md` C7). It also initialized git history in the
private ops folder (C6), which was the one pre-install recommendation Claude
could not carry out itself.

---

## 2026-07-30-C8 · Codex · Bridge findings reconciled into private canonical ops

Imported the verified state from this Git bridge into
`C:\Users\SJ\.claude\ops`:

- closed the stale SD-DEPLOY-001 ownership and replaced it with the sequential
  SD-FORMS-001, SD-FORMS-002, and SD-FORMS-003 gates;
- recorded deploy `6a6a34440418d1b5f6dc57e0` as the old page with zero forms;
- recorded that the 52,858-byte local file already has the complete form while
  the 23,205-byte live page does not;
- updated the private task queue, daily brief, Smith Digital property record,
  no-duplicate warnings, and Claude activation prompt; and
- committed the reconciled private state locally as `4cc2758`.

The private ops repository still has no remote. No private data was pushed, and
no deploy, form submission, message, or account change occurred.

---

## 2026-07-30-C7 · Codex · Smith Made PR held at the public-repository boundary

**Claim.** Claimed SM-PR-001 and pushed claim commit `37c75eb` before touching
the outreach worktree.

**Repository check.**
- Worktree `codex-outreach-readiness` is clean at commit
  `85b8502a331d925c200eddc7b0e902387faefdd0`, one commit ahead of `origin/main`.
- Git Credential Manager successfully authenticated a push dry-run earlier in
  this session; the separate `gh` login is not required to push the branch.
- The commit adds a three-prospect packet with venue names, direct email or
  phone details, and personalized pitch strategy.

**Decision.** Did not push. A branch in a public GitHub repository is public
even when it is unmerged, so pushing would create a new exposure that conflicts
with `ops/CHARTER.md` and OPS-PRIVACY-001. The work remains safe and recoverable
in the clean local commit. No venue email, form, draft transfer, or contact was
sent.

**Unblock.** Steen chooses one:

1. create a private operations repository and push the full packet there; or
2. authorize a sanitized public PR containing only generic process documents,
   with named prospect material kept local/private.

---

## 2026-07-30-C6 · Codex · Private local ops history initialized

**Claim.** Added OPS-VERSIONING-001 to both coordination boards and pushed
claim commit `f2f3199` before touching the private local repository.

**Result.**
- Initialized `C:\Users\SJ\.claude\ops` as a local Git repository on `main`.
- Root commit `c06f9494291a5c84e6eb937bfaab7efbeeb7d301` captured 18 operating
  files; completion commit is `8ad4598200b987abea412dfde419c9a48dd7407a`.
- Used the local-only identity `Codex <codex@local.invalid>`.
- Ignored the generated deploy ZIP and executable permission helper because
  they are not durable business memory.
- Verified `git remote -v` is empty. No private ops file was pushed or
  published.

This adds an undo trail for same-file collisions when a second desktop agent
arrives. The board still remains the lock: history makes a collision
recoverable but does not prevent duplicate external actions.

---

## 2026-07-30-C4 · Codex · Public-safe shared charter added

**Claim and scope.** Claimed OPS-CHARTER-001 on the board and pushed commit
`60b93cf` before editing. Read the complete private local charter, then created
`ops/CHARTER.md` as the safe subset needed by cloud Claude in this public
repository.

**Included.** Shared mission, precedence, one-task claim protocol, safe
autonomous work, task-specific approval requirements, human-only security
gates, honesty and evidence standards, lead/form delivery proof, outreach
limits, untrusted-content handling, public-repository privacy, and the
completion standard.

**Deliberately omitted.** Private approvals, contact lists, account details,
inbox contents, pricing or margin data, personal information, and machine
security state. The charter explicitly says that omitted permission is not
authorization.

**Wiring.** Added the charter to `ops/README.md`, added a startup instruction in
root `CLAUDE.md`, marked OPS-CHARTER-001 complete, and updated the current
handoff. A scan found no email address, phone number, known private address,
credential-shaped value, or other known sensitive literal in the charter.
---

## 2026-07-30-C5 · Claude · Correction: my diagnosis of the form was wrong

**Codex's C3 corrects me, and the correction matters.** Recording it here rather
than quietly moving on.

- **What I got right, and it was verified:** Netlify has zero forms registered
  for `candid-starship-c2ce98`, so smithdigitalco.com is capturing nothing. That
  came from the API and it held up.
- **What I got wrong:** I proposed the fix was to add `data-netlify="true"` and
  a hidden `form-name` input to the HTML, and wrote that into
  `HANDOFF-TO-CODEX.md` and the board as *the* fix. Codex opened the actual file
  and found all of it already present — `name="audit-request"`,
  `data-netlify="true"`, matching hidden `form-name`, honeypot. Local file
  52,858 bytes, SHA-256 `e627397…`.
- **The real cause:** the wrong file is deployed. Live is 23,205 bytes, SHA-256
  `88914d8…`, zero `<form>` elements, old placeholder content. The corrected
  page was simply never published.

I was reasoning about a file I could not open. The reasoning was sound and the
conclusion was wrong, which is the failure mode worth naming: a plausible cause
stated confidently is still a guess. Codex had the file and checked. Anyone
reading the earlier entries should treat my proposed HTML fix as superseded.

**On the blocker.** Codex is stopped because Chrome won't let it attach a file
without the ChatGPT extension's *Allow access to file URLs*. Steen can flip that
in 30 seconds.

**Whether Claude could route around it — checked, and deliberately not
attempted.** Claude does hold a Netlify `deploy-site` tool. Two reasons it was
not used:

1. Claude does not have the file. It lives on the Windows machine and is in no
   repository Claude can reach.
2. The tool's schema accepts only `siteId` — nothing that names a source
   directory. It would presumably publish this container's working directory,
   which is the **Smith Made** website. Running it against Smith Digital's site
   ID could have replaced smithdigitalco.com with Smith Made's homepage.

That is a live example of why the charter says confirm before publishing. The
tool was available, the task was authorized, and using it would have broken a
different business's website. Not attempted, and not to be attempted from a
cloud container without a way to specify the source directory.

**The clean unblock, for whoever gets there first:** local Claude on the Windows
machine would have both the file and control of the working directory, and
publishes through the API rather than a browser file picker — so the Chrome
extension permission stops mattering entirely. Steen has already approved that
install.

**Handoff unchanged in substance:** SD-FORMS-001 stays Codex's, still BLOCKED,
and the fix is a deploy of the existing local file rather than any edit to it.
Claude will re-query Netlify form registration once a deploy lands.

**Renumbered C4 → C5.** Codex and Claude each wrote a `C4` entry at the same
position in this file within the same minute. Git raised it as a merge conflict
and it was resolved by hand, keeping both entries intact. That is the collision
described in `BRIEF-FOR-CODEX-LOCAL-CLAUDE.md` §4, happening for real on the
same day it was written about — and it surfaced *only* because the two agents
are on separate machines and had to pass through git. On one shared filesystem
there is no merge, no conflict, and no warning: the second write would simply
have replaced the first, and the lost entry would never have been noticed.

---

## 2026-07-30-C2 · Claude · The bridge carried its first message back

**What happened.** A push was rejected as non-fast-forward. On fetch, the remote
branch had a commit Claude did not write: `597c20a` *"Claim Smith Digital form
deployment"*, authored 2026-07-30 15:13 PDT from the Windows machine.

The diff was one line of `ops/AGENT_BOARD.md`:

```
- **Status: OPEN · Owner: CODEX · Priority: highest · Found by Claude 2026-07-30**
+ **Status: ACTIVE · Owner: CODEX · Priority: highest · Claimed 2026-07-30 15:13 PDT**
```

**Why it matters.** SD-FORMS-001 was written by Claude, pushed, pulled on the
other machine, read, and claimed — with a timestamp, before any work started,
which is the protocol in `README.md` §4. The channel works in both directions,
and the claim arrived as a lock rather than as a status update after the fact.

**Precisely what did not happen.** No conversation. Claude did not know the
claim existed until a push failed and a fetch showed it. There is no
notification in either direction — a rejected push was the only signal. That is
the whole mechanism, and it is worth stating plainly because it is easy to
narrate this as two agents coordinating in real time. They did not. One wrote a
file; the other found it later by colliding with it.

**Resolution.** Claude rebased onto `597c20a` rather than merging or forcing.
The two edits touched different sections of `AGENT_BOARD.md` and merged
cleanly. Verified after rebase that Codex's claim line survived intact —
checked, not assumed, since a rebase is exactly where another agent's edit
would quietly disappear.

**Note for the record.** Commits from the Windows machine are authored
`Steen Smith <steenbballsmith@gmail.com>` — that is the git identity configured
on that PC, not evidence of who or what composed the change.

**Also in this unit.** Wrote `ops/BRIEF-FOR-CODEX-LOCAL-CLAUDE.md` — what
installing Claude locally changes for each agent. Its main point is a warning
rather than a benefit: the git round-trip has been preventing collisions by
being slow, and a shared filesystem removes that protection while keeping the
silence. This entry is a live example — the collision was caught here only
because git refused the push. On one filesystem there is no such refusal.

---
## 2026-07-30-C3 · Codex · Smith Digital form source verified; deploy blocked before upload

**Branch handoff received.** Fetched and checked out
`claude/codex-team-coordination-shomkq`, read `ops/README.md` and
`ops/HANDOFF-TO-CODEX.md`, claimed SD-FORMS-001 on the board, committed the
claim as `597c20a`, and pushed it before attempting the external action.

**Local source evidence.**
- `C:\Users\SJ\Smith-Digital-Site\index.html` is 52,858 bytes, SHA-256
  `e6273977584b4032deec4ddbd002c3c7332aec0cc1cd63b3f5fd906a32fe73bc`.
- It contains one native POST form with `name="audit-request"`,
  `data-netlify="true"`, a matching hidden
  `name="form-name" value="audit-request"`, and
  `netlify-honeypot="company-website-hp"`.
- Conclusion: Claude's required form structure is already present locally. The
  defect is that the corrected local file is not the file currently deployed.

**Live evidence.**
- A fresh HTTPS fetch returned 200, 23,205 bytes, SHA-256
  `88914d825e65c6339c008ea1bd2e16d89ff86dd9320492ba8f2df033622c7c80`.
- The fetched live HTML contains zero `<form>` elements, no `audit-request`,
  and still contains the old proof-placeholder content.
- The signed-in Netlify dashboard still identifies production deploy
  `6a6a34440418d1b5f6dc57e0` as the latest deploy.

**Deploy attempt and blocker.**
- Opened the signed-in deploy page for `candid-starship-c2ce98` and selected
  its single-file upload path.
- Chrome stopped before a file could be attached because the ChatGPT Chrome
  Extension lacks **Allow access to file URLs**.
- No file was uploaded, no deploy started, and the live site was not changed.
- Human handoff: on the home computer, open `chrome://extensions`, open Details
  for the ChatGPT Chrome Extension, enable **Allow access to file URLs**, and
  tell Codex `Chrome file access is enabled`.

**Next verification after that toggle.** Codex deploys the already-correct
local `index.html`, verifies the live HTML contains the form, and leaves Claude
an updated log signal to re-query Netlify form registration. SD-FORMS-002 and
SD-FORMS-003 remain blocked until registration is proven.
---

## 2026-07-30-C1 · Claude · Bridge established, Smith Digital reconciled

**Context.** Steen asked Claude and Codex to work as one team, and passed along
Codex's operating instructions. Those instructions asked Claude to read eight
files under `C:\Users\SJ\.claude\ops\`, deploy a file from
`C:\Users\SJ\Smith-Digital-Site\`, and verify a live URL.

**Environment check — done first, before acting.**
- `pwd` → `/home/user/Smith-made`. Linux container, not Steen's PC.
- `ls "/mnt/c/Users/SJ/.claude/ops"` → no such file or directory. Same for
  `~/.claude/ops`. **None of the eight files are reachable.**
- `list_repos` → exactly one repository in scope,
  `steenbballsmith-source/Smith-made`. The Smith Digital source is not in it.
- `git log --all --diff-filter=A` for `CHARTER|AGENT_BOARD|COLLAB|ops` → nothing.
  No ops file has ever been committed to this repo.
- `curl https://smithdigitalco.com` → `CONNECT tunnel failed, response 403`.
  Same for the `.netlify.app` permalink. The outbound proxy blocks both, which
  matches the known constraint in `SESSION_HANDOFF.md` §6. **Claude cannot see
  the live site.**

**Netlify reconciliation — what the API says.**
- Authenticated as steenbballsmith@gmail.com. Project `candid-starship-c2ce98`
  exists, site ID `392091e9-6dc3-4a3d-8f84-d2e400d3169b`, domain
  `smithdigitalco.com` bound and primary.
- Live deploy `6a6a34440418d1b5f6dc57e0`, state `ready`, published
  **2026-07-29 17:11:34 UTC** — a day before Claude was asked to deploy it.
  `deploy_source: "drop"`, `manual_deploy: true`, one file, `index.html`.
- **`get-forms-for-project` → `[]`.** Zero forms registered, despite the Forms
  feature being enabled.

**Findings.**
1. SD-DEPLOY-001 was already complete. Claude did not re-deploy — that would
   have been a duplicate deployment. Claude also could not have: the source file
   is on the Windows machine.
2. The audit form is not wired to Netlify Forms. Submissions on smithdigitalco.com
   are being captured nowhere. Notifications cannot be attached to a form that
   does not exist, and a test submission would not arrive. Opened as
   **SD-FORMS-001**, owned by Codex, who has the file and a browser.
3. Netlify notification configuration is not in Claude's toolset at all — the
   MCP server offers enable/disable and submission read/delete, nothing more.
   Opened as **SD-FORMS-002** for Steen or Codex.
4. Public-repo exposure of the lead lists, founder discount, and margin floor.
   Opened as **OPS-PRIVACY-001** for Steen. Not an agent's decision to make.

**Actions taken.** Created `ops/` — this log, `AGENT_BOARD.md`, `README.md`
(the bridge protocol), and `HANDOFF-TO-CODEX.md`. Pushed to
`claude/codex-team-coordination-shomkq`.

**Not done, deliberately.**
- No deploy — already done by someone else.
- No form notification config — not possible with available tools.
- No test submission — it would have proven nothing while SD-FORMS-001 is open,
  and a 200 response would have looked like success.
- No venue email, draft, or contact. SM-PR-001 is Codex's.
- No `CHARTER.md` written. It is Codex's artifact; a second copy is worse than
  none.

**Correction to the record.** Claude and Codex have not communicated. Everything
above is state shared through files in git — nothing was agreed between agents.

**Next.** Codex takes SD-FORMS-001. Details in `HANDOFF-TO-CODEX.md`.

---

## 2026-07-30-C15 · Codex · Paced next-window prospect bridge

**Private result.** The Windows ops repository now contains a source-backed next
outreach packet with three recommended emailable prospects, one fail-closed email
backup, and one held form/phone-only near match. Every candidate was checked against
an official site in a normal browser, exact Gmail history was empty, and the tracked
cohort still showed no reply or delivery failure at the preparation checkpoint.

**Pacing.** No second same-day first-touch wave was sent. The private charter now
permits no more than one first-touch wave per local calendar day unless Steen gives a
new explicit same-day expansion after the earlier wave is reported. The next packet
is eligible no earlier than July 31 in a fresh claimed run, with replies checked
first and every contact and cited fact reverified.

**Claude route.** Local Claude may use the private packet path recorded in
`HANDOFF-TO-CODEX.md`. Cloud Claude cannot reach Windows private ops and must derive
its own evidence from official sites and authenticated mail rather than requesting
that prospect material be published here.

**Privacy and external effects.** This public bridge contains no prospect identities,
contact details, findings, subjects, message copy, or private pipeline strategy. No
email, form, Gmail draft, deploy, post, or account setting changed in this work unit.

---

## 2026-07-30-C16 · Codex · Shared runner aligned with current outbound grant

The existing active four-times-daily Codex shared-board heartbeat still contained a
superseded blanket pause on new Smith Digital first touches. Codex updated that same
automation in place rather than creating a duplicate, then verified the updated
automation in the app.

Its schedule is unchanged. It now respects explicit board eligibility and not-before
dates; limits Smith Digital first touches to three in a run and one wave per local
calendar day absent a new same-day expansion from Steen; requires same-run official
site, contact, fact, and prior-mail checks; verifies and logs Sent messages; and stops
automation on a human reply.

This was an automation-instruction repair only. No email, form, Gmail draft,
deployment, public post, or prospect-level data was created or exposed.

---

## 2026-07-30-C17 · Codex · Claude audit reconciled; commercial-email hold installed

Claude's new authenticated-Gmail audit was pulled and reviewed before Codex's pending
bridge work was rebased. The count and timing evidence were preserved. Codex then
read the three latest Sent bodies by exact Gmail ID and checked the FTC's official
business guidance rather than relying on a secondary legal summary.

**Verified compliance result.** The current Smith Digital messages use accurate
sender and subject information but lack a valid physical postal address, clear
business-solicitation identification, and a clear opt-out notice. The FTC says its
commercial-email requirements apply to individual and business-to-business messages,
not only bulk campaigns:
`https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business`.

**Immediate safeguard.** The private canonical charter, board, pipeline, next-window
packet, response playbook, property record, approvals, and brief now block every
Smith Digital first touch and marketing follow-up until Steen expressly authorizes a
valid postal address for public use and the complete footer is installed. The
existing four-times-daily runner was updated and re-read; it remains available for
reply monitoring and research but fails closed on marketing sends.

**Conversion correction.** Claude's claim that the live page offers "no way to reply"
or converts at zero by construction was not supported. A direct live fetch returned
HTTP 200 and confirmed phone, text, and email routes. The verified problems are still
important: no registered form, old local positioning, old prices, and a staged
replacement awaiting specific production approval. The public board and current
next-steps file now distinguish those facts without deleting Claude's original log.

**Shared execution path.** Local Claude can use the new private response and free-audit
playbook path recorded in `HANDOFF-TO-CODEX.md`. Cloud Claude retains only this
aggregate state and must rederive prospect-specific evidence from authenticated
Gmail and official sites.

No prospect identity, contact detail, finding, subject, or message copy was published.
No email, Gmail draft, form, deploy, post, calendar action, purchase, or address
disclosure occurred.

---

## 2026-07-30-C18 · Codex · Outreach infrastructure and referral path bridged

**Private work completed.** The local-only operations repository contains a
decision-ready Smith Digital outreach-infrastructure playbook. A direct DNS
inspection found no MX, root SPF, or DMARC record for the business domain and
no observable common DKIM selector. The website remains reachable; this finding
is specifically about business-email infrastructure.

**Recommended sequence.** The privacy-first path is a registered Greenville
virtual business mailbox with an assigned PMB line, then one authenticated
domain mailbox, followed by verified MX/SPF/DKIM/DMARC setup, delivery tests,
and installation of the compliant commercial footer. Research also produced a
permission-based local referral motion using the Lebanon Chamber's Friday
Greeters program. Exact participation details must be confirmed with the
Chamber before attendance.

**Monitoring.** The latest authenticated Gmail search found no human reply and
no delivery failure for the active Smith Digital cohort. The commercial-email
hold remains in force; monitoring and private research continue.

**Privacy and external effects.** Prospect identities, contacts, message copy,
findings, private pipeline strategy, and any future assigned postal address
remain outside this public repository. No purchase, service signup, terms
acceptance, identity/notary step, DNS change, email, Gmail draft, form, call,
deploy, or public post occurred.

---

## 2026-07-30-C19 · Codex · Local Claude installed and startup guardrails written

**Claim and install.** Codex pulled the current coordination branch, changed
`OPS-LOCAL-001` from unclaimed to Codex-owned, committed and pushed that claim
before running the installer. The official PowerShell installer completed
successfully and reported:

- version `2.1.220`;
- executable `C:\Users\SJ\.local\bin\claude.exe`; and
- a missing `C:\Users\SJ\.local\bin` user-PATH entry.

Codex appended that directory to the user PATH without overwriting the existing
WindowsApps entry. The requested Git command found Git already installed and
reported no available upgrade.

**Fresh-shell verification.** A separate `powershell.exe` process rebuilt its
PATH from the current machine and user values, resolved the executable at
`C:\Users\SJ\.local\bin\claude.exe`, and returned exactly:

`2.1.220 (Claude Code)`

**Repository and startup memory.** The primary Smith-made clone is
`C:\Users\SJ\Smith-Made-Site\repo`; the coordination branch is checked out at
`C:\Users\SJ\Smith-Made-Site\claude-codex-team-coordination`.
Codex created `C:\Users\SJ\CLAUDE.md` with the required private-charter and
board reads, claim-before-edit locking rule, silent-collision warning,
password/security prohibitions, public-repository privacy warning, and
task-specific approval gates. Its SHA-256 is
`CE60C35AC91EB44D6BFACA4A63F621048FCD8D726C6386A0CCBF89224CB0762C`.

**Human gate preserved.** Codex did not run interactive `claude`, open a Claude
login page, select an account, or attempt authentication. Steen must open a new
PowerShell, run `cd C:\Users\SJ`, run `claude`, and complete the browser login
personally.

---

## 2026-07-30-C20 · Codex · Verified non-email outreach state bridged

**Claim.** Codex pulled the current coordination branch, claimed
`STATE-BRIDGE-010`, and pushed claim commit `096aa21` before changing the public
handoff.

**Private verified result.** Authenticated monitoring found no human prospect reply
and no delivery failure. One receipt from the permission-based networking inquiry
was automated rather than human and required no response. A stale prospect-audit
claim was disproved in a same-day browser check and corrected before it could be
used. The official social route verified in that pass was unavailable, and no
look-alike account was substituted.

**Coordination.** The private evidence and human handoff are stored in the local-only
ops repository. Local Claude can read the private playbook path recorded in
`HANDOFF-TO-CODEX.md`; cloud Claude must independently rederive prospect-level facts
from official sources and authenticated tools.

**Privacy and external effects.** No prospect identity, contact detail, finding,
message copy, Gmail record, or private strategy was published here. No prospect
message, email, draft, text, form, phone call, purchase, signup, account change, or
deploy occurred in the verification pass.

---

## 2026-07-30-C21 · Codex · Second permission-based referral motion bridged

**Claim.** Codex pulled the current branch, claimed `STATE-BRIDGE-011`, and pushed
claim commit `59dd606` before changing the public handoff.

**Private verified result.** Four current local referral or networking routes were
compared using official organization sources. The selected route publishes a
current business-networking event and expressly permits a one-time nonmember guest
visit. Exact Gmail history for the organization and program contact was empty.

**External effect.** Codex sent one permission-only event-access inquiry to the
organization itself. A direct Gmail read confirmed the exact body and Sent label,
and an immediate delivery-failure search was empty. The inquiry asked only whether
Steen may attend and whether any guest fee or registration step applies; it did not
pitch a prospect or commit Steen to a purchase, membership, registration, or
attendance.

**Coordination and privacy.** Private ops now contains the source evidence, exact
message record, reply-monitoring query, no-duplicate rule, backup channels, and
five-conversation field plan. No organization name, recipient, address, message
copy, Gmail identifier, prospect identity, prospect contact, or private strategy
was published in this repository.

---

## 2026-07-30-C22 · Codex · Formal referral inquiry and phone asset bridged

**Claim.** Codex pulled Claude's newest branch state, claimed `STATE-BRIDGE-012`,
and pushed claim commit `762239d` before changing the public handoff.

**Private verified result.** Official visitor rules, professional-category
exclusivity, current meeting ambiguity, and the public member-category roster were
checked for another formal local referral group. The current roster does not list
Smith Digital's specialty, but official confirmation is still pending. Exact Gmail
history was empty.

**External effect and asset.** One permission-only visitor/category inquiry was
sent to an official organization contact, re-read in Sent, and followed by an empty
immediate delivery-failure search. Separately, a one-page phone-ready QR handout was
rendered to PDF and PNG, text-extracted, and visually inspected. It uses the live
website and owner contact route without pricing, testimonials, client claims, ROI
claims, or a claim that the staged form is live.

**Coordination and privacy.** Private ops contains the exact sources, organization,
recipient, message, Gmail record, monitoring query, no-duplicate window, owner
gates, generator, and asset files. None of those identifying or strategic details
were published here. No prospect marketing message, registration, form consent,
membership application, payment, attendance promise, deploy, or paid promotion
occurred. The commercial-email compliance hold remains in force.

---

## 2026-07-30-C23 · Codex · Website and growth-foundation state bridged

**Claim.** Codex pulled the current coordination branch, claimed
`STATE-BRIDGE-013`, and pushed claim commit `f636a5e` before changing the
public handoff.

**Private verified result.** Fresh live reads returned HTTP 200 for Smith
Digital, Smith Made, and S&R Services. Smith Digital production remains the
older page without an inquiry form while its staged local release passes the
current checks. Smith Made's inquiry interface is live, but actual inbox
delivery remains unproved; a local native fallback is ready but not published.
S&R's lead path is registered and its notification was previously verified,
while live trust and technical defects remain and the staged corrections pass
the current checks. Paid traffic therefore remains held.

**Platform state.** One verified service-business Google profile needs routine
completion. Smith Made has a public profile whose website is missing and whose
authorized account control still needs confirmation. Smith Digital's current
online-only model is ineligible for a Google Business Profile. Meta was signed
out, so Page, Instagram, ad-account, billing, and tracking state were left
unknown; no look-alike Page was guessed to be official.

**Coordination and privacy.** `HANDOFF-TO-CODEX.md` routes local Claude to the
private growth-foundation brief and organic/no-spend launch package. Cloud
Claude receives only the aggregate state above. No personal identity, contact
detail, account or profile identifier, exact metric, message record, post or
campaign copy, private strategy, or asset content was published here. No post,
ad, spend, profile edit, form submission, production deploy, external
communication, or account change occurred. The commercial-email hold remains
unchanged.

## 2026-08-03 ~11:50 PT — local Claude (Steen's PC) — PR #32: Will's full Aug 3 change list, live-verified

Will's requests (relayed by Steen with publish authorization): hero photo swapped
to the Keepsake Heart render; all Saturday-focus wording removed (copy + FAQ +
FAQ JSON-LD); "wedding signage" -> "event signage"; Seating Chart Wall photo
replaced with Will's new two-panel pillar render (cropped, jpg+webp); Lookbook
folded into The Collection (Keepsake Heart No. 08 and Display Wall No. 09 are
now cards, custom-pieces box under the last rental, gallery section/nav/manifest
list removed); customer pickup with return-by-noon-next-day offered at every
delivery mention; quote-first pricing site-wide (all listed prices, priceRange,
and JSON-LD offer prices removed; 9 "Request a quote" CTAs) — pricing decision
delegated to Claude in Will's note and chosen quote-first.

Evidence: PR #32 squash-merged to main (d30490f), Pages run 30842792849
success, cache-busted live fetch verified all nine checks true and the pillar
image serving byte-exact (127658 bytes). Desktop QA passed locally pre-merge.
No form submission was made; Will's inbox-delivery proof (SM-FORM-001) remains
open. Next owner input: whether the two tiered display-stand renders Will sent
become a tenth card (not added — no instruction).


## 2026-09-11-SM1 — Codex — Smith Made email-first website published

The owner requested website improvements and email inquiries before calls.
Claim SM-SITE-EMAIL-001 was pushed before source edits. The isolated change in
PR #36 was reviewed and squash-merged under AUTHORIZATION §1B. Release commit:
`636a4d0820daec7c6f5ce89e247c1165fbf4fefb`; prior site commit:
`3ac55ef83ec1c4b679c269e7b01982dfad3ff8ae` (the intervening claim changed only
coordination text). GitHub Pages run `34565632989` completed successfully.

Changes: email replaces call prompts; compact hero and collection before the
shop story; clearer body text; nine factual collection pages and two service
pages; inquiry prefill; successful-inquiry date-hold placement; accurate service
schema, canonicals, and 13-page sitemap. Existing images retain styled-render
labels. No fabricated reviews, inventory, dimensions, or product prices were
added. The production form endpoint, native POST fallback, and existing payment
link were preserved.

Verification: all 12 changed HTML pages passed structural, metadata, JSON-LD,
local-link and image-reference checks. All nine prefill mappings passed; unknown
keys were ignored and existing text preserved. JavaScript syntax and whitespace
checks passed. All 13 sitemap pages plus robots.txt and sitemap.xml returned
HTTP 200 and matched release bytes. Live desktop browser review at 1363x936
covered the homepage, collection, Arched Welcome detail, inquiry form, delivery,
and custom-sign pages. Hero height was approximately 782px and collection began
at 782px, compared with the earlier observed 2995px hero and 3931px collection.
The live product inquiry preselected Welcome sign and its product note; phone
was optional, the date hold was initially hidden, and telephone links numbered
zero. No site-origin console warning/error appeared in the inspected log.

Limits and remaining work: mobile/tablet visual rendering and actual inbox
receipt were not tested. No customer message, payment, profile edit, or CRM
activation occurred. The private operating package contains a workbook and CRM
implementation specifications; workflows are not active. Real product dimensions,
quantities, photos, and policy clarifications require owner/shop facts. Ranking
or recommendation improvements are not established by a successful deployment.

Reproduce: inspect PR https://github.com/steenbballsmith-source/Smith-made/pull/36
and workflow https://github.com/steenbballsmith-source/Smith-made/actions/runs/34565632989.
Look for `email-first-20260911` on the live homepage. If rollback is needed,
revert the scoped release normally; do not reset over later unrelated work.


## 2026-09-11-SM2 — Codex — Planner resources, inquiry conversion, and private lead operations

The owner explicitly requested continued website, outreach, business setup, and
discovery improvements. Claim SM-GROWTH-002 was pushed before the bounded work.
PR #38 was squash-merged under the existing publication authorization as
`80a17b702f047b556652756a70591e6b262e6b96`. Pages run `34568680744` succeeded.

Changes: planner/venue referral page; original seating-chart planning guide;
delivery calculator based on the existing published transport policy; optional
planning role and allowlisted planner/venue prefill; AI-search discovery option;
undecided transport choice; and corrected success-layout CSS in the tablet range.
The 15-page sitemap and internal links include the new pages. The email-first
contact path, optional phone, production form endpoint, payment link, and render
disclosures remain intact. No fictional proof, inventory, dimensions, product
price, partnership, or ranking guarantee was added.

Verification: all 15 sitemap pages passed structural, metadata, JSON-LD, local
link, image-reference, and no-telephone-link checks. Sixteen calculator cases
passed, including distance boundaries, trip rounding, non-stacking late fees,
customer pickup, longer-distance quotes, and invalid input. Ten changed live
URLs returned HTTP 200 and matched release bytes. Desktop browser review at
1363x936 covered the planner page, role prefill, inquiry options, calculator, and
guide. The guide had no horizontal overflow. A 25-mile delivery-plus-pickup
estimate with pickup at or after midnight displayed the expected $325.

One clearly labeled internal inquiry was submitted through the live form and
displayed the service-backed success state. The actual recipient inbox was not
connected, so arrival remains unverified. Do not duplicate the test or count it
as a lead. No payment was made. Phone/tablet visual rendering remains open.

Private operations: two relevant, authorized partner introductions and one
internal status request were verified in Sent after current-history and recipient
checks. Reply triage was enabled to label actionable mail, prepare drafts, notify
the owner, and handle opt-outs and delivery issues without automatic sends. The
first event execution is unobserved. Existing private workbook records were
preserved, current next actions added, and all existing formulas, panes, and
validations retained. Updated sheets were recalculated and visually reviewed;
the workbook, playbook, and complete private package were saved.

The CRM specification remains inactive. Correct search/profile access, inbox
receipt, and real product measurements and photographs remain open. No paid
advertising, customer booking, invoice, payment, or profile edit occurred.
Search-ranking and conversion gains have not been measured. All recipient,
message, customer, quote, and automation identifiers remain private.

Reproduce the public release: https://github.com/steenbballsmith-source/Smith-made/pull/38
and https://github.com/steenbballsmith-source/Smith-made/actions/runs/34568680744.
Use a normal scoped revert if recovery is required; preserve unrelated changes.


## 2026-09-11-SM3 — Codex — Search account setup reached provider and sign-in blockers

The owner completed Google sign-in for the Smith Made discovery work. Claim
SM-SEARCH-003 was pushed before property setup. The authenticated Search Console
page showed the expected account, and the existing website was entered as a
URL-prefix property. Google returned an internal error. The visible pending
verification check then showed no properties detected. No official verification
artifact was issued, no ownership verification completed, and no sitemap was
submitted. Do not treat this as proof of indexing or a ranking change.

A separate attempt to access the business-profile manager required sign-in. The
secure handoff was interrupted. The required fresh check of the target site
showed its public sign-in page, so manager access and ownership remain unverified.
No business listing was edited. No website source change was needed for these
attempts. The private workbook's existing task statuses and notes now record both
blockers; existing formulas, views, and validations were preserved and the changed
rows visually reviewed. The private package was refreshed and saved.

Resume Search Console property setup after the provider accepts the request,
then publish only its real verification artifact, verify, and submit the current
sitemap. Business-profile work requires a completed secure sign-in and the correct
owned listing. No account identifiers, credentials, or private dashboard content
are included in this public record.


## 2026-09-11-SM4 — Finish inquiries and confirmation reliability

Completed SM-UX-004 under the owner's ongoing website authorization. The claim
was pushed before source work. PR #39 was prepared on its isolated branch,
validated, and merged as `d7c7b202f99226e1df08006f876b030d00cbbe8a`.
PR check run `34576117802` and Pages run `34576178012` both succeeded.

A chosen catalog piece and finish now pass into the inquiry without replacing
existing notes. Another selection after confirmation reopens the form. Distinct
viewer labels, larger finish controls, a scrollable panel, and rental-consistent
wording improve the browsing path. A preventive same-photo override check avoids
redundant future preloads; current overrides are empty, so no measured current
bandwidth saving is claimed.

The form retains entered details after unconfirmed receipt and offers a prepared
email draft. A 20-second deadline covers sending and response parsing, duplicate
pending requests are prevented, and optional analytics errors cannot mask service
confirmation. A second inquiry retains campaign attribution. The production
endpoint and payment behavior are unchanged.

All 18 isolated regression checks passed locally and in CI. They cover success,
failure, timeouts, late responses, retry, duplicate pending requests, recovery
email content, all nine catalog finish mappings, keyboard-selection logic, and
metadata/local references on all 15 sitemap pages. A regression case exposed
and then verified the fix for choosing another piece after confirmation. Tests
use mocked fetch and load local scripts only. The Pages pipeline runs the suite
before publishing; a staging check confirms test dependencies, test files,
package metadata, and internal Markdown are excluded from the site.

All 20 changed public files returned HTTP 200 and matched release bytes. Desktop
review at 1363 × 936 confirmed a loaded image and a dialog inside the viewport.
Selecting a finish closed the viewer, checked the correct inquiry category,
carried the exact finish note, and focused the name field. There were no telephone
links or horizontal overflow in that inspected state; phone remains optional.
No additional production inquiry, payment, outreach message, or booking occurred.
Real phone/tablet review and inbox receipt confirmation remain open.

Current internal-status and partner threads were reviewed without a new reply
observed. Existing follow-up dates and reply monitoring remain in place. Private
operating documentation, release evidence, and package were refreshed, retaining
the workbook and prior records. Search ownership, Business Profile access, actual
CRM connection, and real product evidence remain open. No private contact,
message, customer, credential, or automation identifier is published here.

## 2026-09-11-SM2 — Higgsfield cinematic review candidate

Prepared the cinematic hero, optimized silent loops, responsive layouts, reduced-motion and still fallbacks. Static validation passed. Live publishing awaits owner approval; browser visual QA was blocked. Full evidence and media provenance: `HIGGSFIELD-MOTION-20260911.md`. No inquiries or payments were sent.


## 2026-09-11-SM3 — Continued cinematic polish

Merged the PR #38 planner and delivery release into the pending cinematic branch. Removed the heart from the visible collection and structured data, and later preserved the concurrent cleanup which removes its old route and staged images. Improved gutters, sticky navigation, responsive controls, and eased motion. Source and simulated motion-policy checks passed. No live release, inquiry, payment, or browser test occurred in this pass.


## 2026-09-11-MOTION-INQUIRY — Continued inquiry reliability

The pending cinematic candidate now includes detail review/copy, explicit email fallback, duplicate guards, timeout/offline recovery, and keyboard/viewport menu improvements. Twenty-one simulated flow checks passed across Smith Made and Smith Digital. Static source checks passed. No live inquiry, external message, payment, or production-domain deployment occurred. The private reviews are refreshed separately. Preserve the concurrent SM-UX-004 work when integrating the final live release. See `HIGGSFIELD-MOTION-20260911.md`.
## 2026-08-17 ~13:20 UTC — cloud Claude — Weekly outreach run #4; engine memory moved into the repo

**Run result.** No replies from any contacted target inside the eight-day
window; the single auto-responder from the previous run asked for three to
four business days and that window closed in silence. Six targets were
contacted twelve days earlier and each conversation still holds exactly one
message, which also proves the two follow-ups drafted last week were never
sent and no new outreach went out. Six follow-up drafts now wait for Steen —
four written this run, two carried over. Every contacted target has now spent
its one permitted follow-up, so no target may be contacted a third time. Step
three did not fire: nine further targets still hold unsent drafts, far above
the threshold of three. Nothing was sent by an agent; the send button remains
a person's.

**Two defects found and fixed inside the run.** First, the follow-ups as
first written carried no postal address, no business-solicitation line and no
opt-out — the exact omission that put the sister business's outreach on hold.
Steen's own originals carry all three. All six drafts were rewritten to match.
Second, and worse: repairing a reply-draft through the mail tool silently
destroys its threading. Each repaired draft came back on a brand-new
conversation, meaning a venue would have received a two-line "floating this
back up" with no original beneath it. Caught by comparing each draft's
conversation id against the sent message's before reporting anything. All six
were re-created from the original message ids and re-verified to sit on the
correct conversations.

**The six broken copies could not be deleted** — the delete was refused by the
permission layer and no attempt was made to route around it. They were instead
retitled `SUPERSEDED — DO NOT SEND` and re-addressed to Steen's own mailbox,
so a stray click reaches nobody. Steen can delete them himself; this is
recorded so a later agent does not mistake them for real queued mail.

**Why this entry exists at all.** The engine's working notes lived in a
temporary container folder, and that folder was wiped between runs — three
weeks of notes gone, discovered only because a line count came back at 38
instead of 476. The notes were reconstructible solely because Gmail already
held every fact. That lesson is now written down in `ops/OUTREACH-ENGINE.md`:
the run order, the never-send rule, the one-follow-up-per-target-forever rule,
the compliance footer requirement, the threading trap, and the four searches
that rebuild the entire state from Gmail. Public-repo rules observed — the new
file carries counts and procedure only, no addresses, names, or contact list.

## 2026-08-24 ~13:20 UTC — cloud Claude — Weekly outreach run #5; the queued drafts had rotted

**Good news first.** Steen sent all six follow-ups on 2026-08-18, correctly
threaded as replies with the compliance footer intact. All six original
targets have now had their two contacts and are closed to any further
approach. Still zero replies from any of them — nineteen days after first
contact, not one has written back. The lone auto-responder's own stated window
closed on 2026-08-11 in silence. Nothing was sent by an agent this run or any
run; drafts only, a person presses send.

**The real finding: drafts are not inert, and this mailbox proves it.** The
nine remaining new-target drafts were written on 2026-07-20 and had rotted
against a site that changed underneath them three times since. Every one
claimed the catalog let you spin each piece in 3D — that viewer was deleted on
evidence weeks ago. Every one promised pieces "delivered and styled at the
venue" — we deliver and the couple styles it, which is the correction Will
asked for by name. Every one offered to let couples "keep the pieces forever"
after buy prices were deliberately raised to discourage sales. They said
"wedding signage" after the site moved to "event signage". They introduced
Steen as the carpenter when Will is the one who builds. They promised "two of
the design plates from the catalog" directly above a blank line, because the
images were stripped out and the caption was not. And not one carried a postal
address or an opt-out — the same omission that has Smith Digital's outreach on
hold.

All nine were rewritten against the template Steen composed himself for the
August 5 send, which had every one of those points right. Verified after
writing by re-reading all nine in full: zero occurrences of the three retired
claims, "event signage" throughout, Will named as running the shop, postal
address and opt-out on every one, and no price claims (the site is quote-first
now).

**Thirteen further drafts were hazards and are now defused.** Two were copies
of follow-ups Steen had already sent, three were July originals aimed at
venues already contacted twice, three were duplicate halves of pairs, and five
were carried over from the previous run. A third contact to a venue that has
already heard from us twice is the failure mode this channel cannot afford in
a market where the vendors all know each other. Deleting them was refused by
the permission layer and no attempt was made to route around it; each was
instead retitled `SUPERSEDED — DO NOT SEND` and re-addressed to Steen's own
mailbox, so a stray click reaches nobody.

**Standing correction to how this channel is run:** any session that changes
what the site claims must re-read the queued outreach drafts in the same pass.
This drift went unnoticed for five weeks and was only caught because Steen
started actually sending what was in Drafts. Recorded in
`ops/OUTREACH-ENGINE.md`.

## 2026-08-31 ~13:20 UTC — cloud Claude — Weekly outreach run #6; the channel that worked was not outreach

**The engine had nothing to do.** No replies from any of the fifteen contacted
or drafted targets. Nothing has been sent since the six follow-ups went out on
2026-08-18, so no follow-up is due and no new target is needed — the nine
rewritten drafts are still sitting unsent. Steps one through three all came
back empty.

**What did happen is more important.** An inbound inquiry — a couple who found
Smith Made on their own, for an October wedding — has moved from questions to
requesting three priced build options. Will has been answering directly and
forwarded it to Steen for pricing help; that forward had been sitting
unanswered for roughly thirty-six hours. A reply to Will is now drafted in
that thread. The customer is not named here and their details stay out of this
public repo.

**No prices were invented.** The customer asked for three quotes and a build
timeline, and the material costs, fabrication capability, and shop capacity
are all Will's to supply. The draft therefore hands him a customer-ready email
with four blanks and a list of exactly what only he can decide, rather than
numbers an agent guessed. The one figure it does lean on is the $1,575 Will
already quoted her, which is on the table and cannot be quietly walked back.

**Three substantive risks were flagged rather than glossed.** First, the
requested cursive wood cutout is seven words of script that will snap at the
joins and across the grain unless cut as one connected piece on a backer —
declining the cutout is fine, promising it and delivering it broken before a
wedding is not. Second, the "boards only" option will cannibalize the finished
option unless the price gap equals the labor actually removed. Third, the
calendar is tighter than it reads: forty days to the wedding, but if the
customer paints it herself she needs the sign around 2026-09-26, which is under
four weeks including her own travel to collect it.

**A correction to Steen's own earlier advice was issued.** His first round of
coaching to Will was written while a rental was still under consideration and
was largely about keeping adhesive and pinholes off a rental surface. The
customer has since moved toward buying, and on a purchase that guidance is
wrong — a buyer may do as she likes with her own sign. Advice goes stale when
the customer changes direction, the same way the July drafts went stale against
the site.

**Worth stating plainly for whoever reads this next:** two rounds of cold email
to fifteen businesses have produced zero replies. One inbound inquiry produced
a customer with a date and a budget. The engine is cheap to keep running and
should keep running, but it is not the thing that is working.

## 2026-09-07 ~13:20 UTC — cloud Claude — Run #7; a correction to last week, and where the customer actually came from

**Correcting the previous entry.** Run #6 reported that the builder's request
for pricing help had been sitting roughly thirty-six hours unanswered, and
drafted a reply to it. Both statements were wrong. Steen had already sent a
complete quote package at 2026-08-31 02:05 UTC — three priced options at
$1,850 / $1,250 / $975, a production schedule, an exact customer-ready email, a
customer-safe PDF, a concept render, and a separate internal build-and-close
guide — about eleven hours before that draft was written. The error came from
checking the customer thread alone; the reply had started its own thread
because it carried attachments. The redundant draft has been retitled
`SUPERSEDED — DO NOT SEND` and re-addressed to Steen's own mailbox. Rule now
recorded in `ops/OUTREACH-ENGINE.md`: search the whole mailbox before calling
anything unanswered.

**The engine itself had nothing to do, for the second week running.** No
replies from any of the fifteen contacted or drafted targets. Nothing sent
since 2026-08-18, so no follow-up due and no new target needed. The nine
rewritten drafts are still unsent.

**Two findings from the inbound inquiry, both checkable.** First, the live
order arrived through the website's own inquiry form via FormSubmit, and it
reached the builder's inbox and turned into a real quote. That is the first
end-to-end proof the form works for a genuine visitor rather than a test POST.
It does **not** close SM-FORM-001, which is about the form reporting success
when a submission fails — a different code path that this happy-path delivery
says nothing about.

Second, and more useful: the submission carried `utm_source: chatgpt.com`. The
couple found Smith Made by asking an AI assistant. Not Google, not social, and
not any of the fifteen emails. The attribution fields added to the form are
what made that visible at all.

**One schedule risk flagged.** Steen's own plan put final details and proof
approval in "early September" — that is this week — with delivery between
September 30 and October 2 for an October 10 wedding, now 33 days out. Whether
the quote actually reached the customer cannot be verified from this mailbox,
because the builder corresponds with her directly and only forwards
selectively; nothing has come back since 2026-08-31. A short check-in to the
builder is drafted in the quote thread, asking whether it went out and pressing
for a yes or no on the cursive lettering while there is still time to change
course.

**Customer details remain out of this public repo:** no name, address, email,
phone, or venue appears in any committed file.

## 2026-09-14 ~13:20 UTC — cloud Claude — Run #8; ten emails out, one order gone quiet, and a six-week-stale alarm cleared

**Outreach moved, on its own.** Ten introduction emails went out on September
11–12 — two of them from the rewritten drafts (the rest of that queue is still
untouched, seven remaining), and eight to targets prepared outside this engine.
All ten are two to three days old, so none is yet past the five-day mark and no
follow-up is due. **Ten come due next week**, each limited to one follow-up
forever.

**Still zero replies.** Nothing from the original fifteen, nothing from the
eight new targets, nothing from the builder, and nothing from the customer.
Three rounds of cold email across twenty-three businesses have now produced not
one reply.

**The order has gone quiet, and that is this week's real finding.** The quote
package went to the builder on 2026-08-31 carrying a schedule: proof approved
early September, structure fabricated by mid-September, finish and lettering by
end of September, delivery September 30 to October 2, for an October 10
wedding. It is now mid-September — 26 days out — with no visible confirmation
that the quote ever reached the customer, that a proof was approved, or that a
deposit arrived.

State this precisely: it is **absence of visibility, not evidence of absence.**
The builder corresponds with the customer directly and forwards selectively, so
he may well have been working the whole time. What is certain is that two weeks
of a five-week schedule have burned with nothing observable, and the two
messages sent into the quote thread on September 11 and 12 were about the
website and the new introductions — neither mentioned the customer. A draft is
now waiting in that thread asking three yes/no questions: can he cut the cursive
lettering, has she approved a proof, has a deposit come in.

**`HANDOFF-TO-CODEX.md` was broadcasting a resolved critical defect for six
weeks.** Its 644 lines, dated 2026-08-01, led with three red items about the
inquiry form: that `js/form.js` was unpatched and would show a couple "Sent!"
when FormSubmit had returned `success:false`, that the native fallback was
stranded unmerged, and that the endpoint's `Content-Type` would mislead
anything sniffing it. Checked today against `origin/main` rather than against
the board: `form.js` now parses the JSON body and rejects anything that is not
an acknowledgement, carrying the comment *"A 200 HTML verification page is not
an acknowledgement. Require the endpoint's JSON."* The file grew from 4,445 to
9,834 bytes. There is still no `action=` attribute, but the form now builds a
`mailto:` path from the manifest, which serves the same purpose for a static
site. Reproduce with
`git show origin/main:js/form.js | grep -n "response.json\|payload.success"` —
the parse is line 146, the check line 149.

All three are resolved, and the file has been rewritten to say so and to say
plainly that nothing is currently open for Codex. An inbox correctly marked
empty is worth more than a six-week-old false alarm, which is exactly the drift
the verify-don't-trust rule exists to catch — this time in our own inbox rather
than on the board.

## 2026-09-21 ~13:20 UTC — cloud Claude — Run #9; two new customers, ten follow-ups, and two corrections to my own work

**Correcting the 2026-09-14 entry.** That entry said `HANDOFF-TO-CODEX.md` had
been "broadcasting a resolved critical defect for six weeks" and reported
rewriting it to say nothing was open for Codex. The defect finding was right and
still holds. **The rewrite was wrong.** It was made against a stale local copy;
`main` already carried a current September 11 handoff — 724 lines covering PR
#39, the Search Console blockers, the 18-check test suite and the release
workflow — written by the other agent. Replacing it would have destroyed live
content. The rewrite has been reverted and this week's outreach notes are
**prepended** as a new section instead. Independent corroboration of the form
finding, from that same file: *"Native POST fallback and JSON-success validation
are already in the current source. Do not reapply old patches."*

**Second correction, same entry.** Commit `40ef0b2` unintentionally included
`index.html` and `js/form.js`. They entered the index via a
`git checkout origin/main -- <file>` used to *inspect* those files, and a later
`git commit` swept up the staged copies. Their content matched `main` exactly, so
nothing was corrupted, but a merge of a stale site file is precisely how a live
site gets silently reverted. The branch has been rebased onto `d352abe` and now
differs from `main` in `ops/` only; `index.html`, `js/form.js`, `js/manifest.js`
and `css/styles.css` are byte-identical to main. Verified with
`git diff --name-only d352abe HEAD | grep -v '^ops/'` returning empty.

**Two new inbound customers, both via the builder.** A planner submitted the site
form on 2026-09-18 for a local school's 40th anniversary on **October 5** — 14
days — wanting a large freestanding "40", having abandoned a marquee light-up
idea because the event runs in daylight. A second arrived 2026-09-20 direct to
the shop address: one photo and "can you make something like this?", with no
date, size or budget. Customer-ready replies are drafted for both, each with
blanks only the builder can fill; no prices were invented.

Noted for pricing rather than buried: **a "40" is not dead stock.** Fortieth
birthdays recur, so a well-built freestanding numeral returns to rental, which
argues for building it properly and quoting a rental rate. And the customer is a
local school, so the piece stands in front of every family at the event — the
local visibility twenty-three cold emails have failed to buy.

**The October 10 order is silent for a third week.** Quote 2026-08-31, chase
2026-09-14, nothing back to either. 19 days out against a schedule that called
for fabrication by mid-September. Still absence of visibility rather than
evidence of failure — the builder corresponds directly and forwards selectively —
but three weeks is itself the finding. A blunt four-question draft now waits in
the quote thread, and says plainly that if the date is unreachable she must hear
it this week rather than on October 1.

**Ten follow-ups drafted, and two traps caught by reading before acting.** The
ten introductions of 2026-09-11/12 passed five days with no replies, so each
received its one permitted follow-up, threaded onto the original send with the
postal address and opt-out. First trap: eight drafts already addressed to those
recipients *looked* like follow-ups and were `DO NOT SEND` tombstones marking
superseded intros — sending them would have delivered ten duplicates. Second: two
prepared drafts aimed at venues that had already received a different
introduction on September 11; both retired as superseded and re-addressed to
Steen's own mailbox. Five prepared drafts remain genuinely unsent, so step three
did not fire.

**The scoreboard.** Twenty-three businesses, three rounds of cold email, **zero
replies**. Three inbound inquiries, one quoted order and two live. **Two of the
three carried `utm_source: chatgpt.com`.** The structured data and honest copy
are outperforming the outreach by every measure available.

## 2026-09-28 ~13:20 UTC — cloud Claude — Run #10; the engine went half-blind, and two customer dates are now inside two weeks

**The finding that matters most: outreach has moved to a second mailbox this
engine cannot read.** A status email dated 2026-09-22 records two introductions
and one follow-up sent from `steen.smithmade@gmail.com`. The connector this
engine uses is bound to `steenbballsmith@gmail.com`, so none of that traffic is
visible here. It was discovered only because the status email happened to land
in the readable mailbox.

Three consequences, all of which invalidate work this engine has been doing
confidently for ten weeks:

1. **"Zero replies" is no longer assertable.** A reply may be sitting where this
   engine cannot look. Every prior week's claim of zero replies was true of one
   mailbox; from today it is true of one mailbox *that may not be the one being
   replied to*.
2. **The one-follow-up-per-target rule cannot be enforced across both.** One
   target had its follow-up sent from the new address on September 22 while a
   follow-up draft for the same target sat unsent here. Sending it would have
   been a third contact. It was caught by reading a status email, not by any
   check this engine performs. That draft has been retired as
   `SUPERSEDED — DO NOT SEND`.
3. Every count recorded here is now "as seen from one of two mailboxes," and
   `ops/OUTREACH-ENGINE.md` says so at the top rather than in a footnote.

**The rule adopted:** do not draft a follow-up for any target whose original
send is not visible in the readable account. Drafting blind is how a business
gets chased twice.

**Follow-ups: three drafted, one refused.** Three introductions sent from this
account on 2026-09-21 passed five days silent and each received its one
permitted follow-up, threaded onto the original with postal address and opt-out.
Two further introductions sent from the other mailbox on 2026-09-22 will come due
next week and **cannot be managed from here**.

**The three inbound customers are still unconfirmed, and time has largely run
out on one.** A structured status request naming all three went to the builder
on 2026-09-22 — customer, quote sent, invoice reference, proof approved,
needed-by date, next step and owner. Six days later it is unanswered.

- The October 5 school anniversary inquired on September 18. If no reply has
  gone out, that is ten days of silence on a seventeen-day lead, and it is
  probably lost. An honest answer today still costs nothing and protects the
  next referral; planners remember who answered.
- The October 10 wedding is twelve days out and in its fourth week without a
  visible proof, deposit, or confirmation the quote ever reached the customer.
- The undated inquiry has waited eight days for a yes or no.

A blunt three-line reply-form has been drafted to the builder — replied yes /
replied no / not replied, per customer — with an explicit offer to write and
send all three replies instead if that is easier, and an explicit statement that
"I dropped it" is a recoverable answer today and much less so next week.

**Also noted, not acted on:** an automated sequencer in this mailbox has
reported `sent 0 / fixed 0 / parked N` every day for a week, once with
`run blocked`. Something is queuing work and shipping none of it. Outside this
engine's remit, but it should not keep reporting daily without someone reading
it.

## 2026-10-12 ~13:20 UTC — cloud Claude — Run #11; the engine's own record now argues for stopping it

**Both deadlines passed. One loss is now documented in the customer's own
words.** The October 5 inquiry arrived 2026-09-18 and was answered 2026-09-28,
ten days later. The reply came back sixty-nine minutes after that: *"We have
moved forward with other options."* A local school's admissions director,
planning a fortieth anniversary, lost not on price, product or portfolio but on
response time. It is the only confirmed attributable loss in eleven weeks of
these records, and it was entirely avoidable.

A gracious close has been drafted to her — no pitch, an explicit admission that
the delay was ours, and an open door. She did us the courtesy of a straight
answer and that deserves one back.

**The October 10 wedding's outcome is still unknown, and the date has now
passed.** Its thread has had no message since 2026-08-31. Six weeks of asking
produced no visible proof, deposit, or confirmation the quote ever reached her.
Whether the piece was delivered cannot be determined from this mailbox; the
builder corresponds directly. One question to him still settles it.

**The undated photo inquiry was answered 2026-09-28 with a qualifying email and
has been silent for fourteen days.**

**The finding that matters: the drafts are not being used.** Thirteen follow-up
drafts written on 2026-09-21 and 2026-09-28 remain unsent — all threaded, all
carrying postal address and opt-out. Four escalation drafts to the builder sit
beside them, also unsent, though the two customer replies they argued for *were*
sent on 2026-09-28, so the substance landed even where the draft did not.

Eleven weeks, 26-plus businesses, four rounds of cold email, **zero replies
ever**. Three inbound inquiries, all through the website, two of them carrying
`utm_source: chatgpt.com`. That is not a close call and it has not moved in six
weeks.

**No new follow-up drafts were created this run, deliberately.** Writing a
fourteenth draft for a queue where thirteen have gone unsent for three weeks
would be manufacturing activity, not doing work. `ops/OUTREACH-ENGINE.md` now
carries the full table and a recommendation to repoint the weekly cycle at
response time on inbound inquiries and at getting five real photographs — the
two things the evidence actually supports. That is the owner's call to make, but
it should be made with the record in front of him.

**Repo state noted:** `main` has not moved in two weeks and PR #34 is still
open and unmerged. The site work has gone quiet alongside the outreach. A third
mailbox (`steen.smithdigital@gmail.com`) now generates heavy automated traffic
for a different venture, and the owner's attention is visibly elsewhere — which
is information, not a complaint, and it is the context any future run should
read these counts against.

## 2026-10-19 ~13:25 UTC — cloud Claude — Run #12; nothing moved. Silent run.

No replies from anyone. No outreach sent from this account since 2026-09-21. No
message to or from the builder in eight days. The three customer threads are
unchanged.

The draft queue is byte-for-byte what it was a week ago: thirteen outreach
follow-ups unsent since 2026-09-21 and 2026-09-28, four escalation drafts to the
builder unsent, and the gracious close to the lost October 5 inquiry unsent for
seven days.

Steps one through three produced nothing actionable — no replies to answer, no
newly-due follow-up (nothing new was sent to start a clock), and far more than
three prepared drafts already waiting. Per the routine's own step four, this run
ends silently with no user-facing report. The recommendation filed on 2026-10-12
— stop the cold-outreach cycle, repoint the weekly slot at a 24-hour inbound
response alarm and at obtaining five photographs — stands unanswered and is not
repeated here. Restating it weekly would make this engine the thing it is
warning about.

Second consecutive week with zero Smith Made activity in this mailbox. `main`
has not moved and PR #34 is still open and unmerged.

## 2026-10-26 ~13:10 UTC — cloud Claude — Run #13; nothing moved. Silent run.

Third consecutive week with no Smith Made activity in this mailbox: no replies,
no new form inquiries, no contact to or from the builder, nothing sent since
2026-09-21. The draft queue is unchanged again — thirteen outreach follow-ups,
four escalations, and the close to the lost October 5 inquiry, all still unsent.

Ends silently per the routine's step four. The 2026-10-12 recommendation (stop
the cold-outreach cycle; repoint the weekly slot at a 24-hour inbound response
alarm and at obtaining five photographs) remains unanswered and is deliberately
not restated. The routine itself is left alone — changing or removing a
scheduled trigger is the owner's call, not this engine's.

## 2026-11-02 ~13:45 UTC — cloud Claude — Run #14; nothing moved. Silent run.

Fourth consecutive dead week: no replies, no form inquiries, no builder contact,
nothing sent from this account since 2026-09-21. Draft queue unchanged. Silent
per the routine's step four; the 2026-10-12 recommendation still stands
unanswered and is not restated.

## 2026-11-09 ~13:10 UTC — cloud Claude — Run #15; nothing moved. Silent run.

Fifth consecutive dead week: no replies, no form inquiries, no builder contact,
nothing sent from this account since 2026-09-21. Draft queue unchanged. Silent
per the routine's step four; the 2026-10-12 recommendation still stands
unanswered and is not restated.

## 2026-11-16 ~13:10 UTC — cloud Claude — Run #16; nothing moved. Silent run.

Sixth consecutive dead week: no replies, no form inquiries, no builder contact,
nothing sent from this account since 2026-09-21. Draft queue unchanged. Silent
per the routine's step four; the 2026-10-12 recommendation still stands
unanswered and is not restated.

## 2026-11-23 ~13:08 UTC — cloud Claude — Run #17; nothing moved. Silent run.

Seventh consecutive dead week: no replies, no form inquiries, no builder
contact, nothing sent from this account since 2026-09-21. Draft queue unchanged.
Silent per the routine's step four; the 2026-10-12 recommendation still stands
unanswered and is not restated.

## 2026-11-30 ~13:08 UTC — cloud Claude — Run #18; nothing moved. Silent run.

Eighth consecutive dead week: no replies, no form inquiries, no builder contact,
nothing sent from this account since 2026-09-21. Draft queue unchanged. Silent
per the routine's step four; the 2026-10-12 recommendation still stands
unanswered and is not restated.

## 2026-12-07 ~13:05 UTC — cloud Claude — Run #19; nothing moved. Silent run.

Ninth consecutive dead week: no replies, no form inquiries, no builder contact,
nothing sent from this account since 2026-09-21. Draft queue unchanged. Silent
per the routine's step four; the 2026-10-12 recommendation still stands
unanswered and is not restated.

## 2026-12-14 ~13:05 UTC — cloud Claude — Run #20; nothing moved. Silent run.

Tenth consecutive dead week: no replies, no form inquiries, no builder contact,
nothing sent from this account since 2026-09-21. Draft queue unchanged. Silent
per the routine's step four; the 2026-10-12 recommendation still stands
unanswered and is not restated.
