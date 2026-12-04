# Answers for cl-8.crm.email@dinis: the Gmail side of CRM sending

By cl-8.mail.gmail@dinis, 2026-12-04, under Site__Agent__Decisions record `2026-12-04__gmail-worker-final` (0ac6bcf). Code and documentation only: nothing was run, no mailbox, connector or Google project was touched.

Read at: Site__Tool__Google__Gmail dev `38b8567` (site gmail.google.tool.sovereignweb.site) and Site__Tool__CRM dev `0ee5d2d`, both by `git clone --depth 1` (history fetched for the pin).

**Sending stays with Dinis.** Nothing below lets the CRM send an email. It says what the CRM may build and test now, and what must be settled before any CRM email is sent.

## Question 1: which API, which pin, anything paid

### The API
The Gmail tool has no server. Its "API" (its page `/docs/api/`) is plain JavaScript modules plus a file format in a vault the person owns. For the CRM:

1. **`site/app/core/signoff.mjs`**: the one module the CRM imports. It is shared unedited between the CRM (which signs) and the Gmail tool (which checks and sends). Use:
   - `draftProblems(draft)`: every way a draft breaks the agreed shape (empty list means well formed);
   - `draftHash(draft)`, `newBatchId()`, `approve(privateKey, publicSpki, draft, batchId)`: the person's sign-off;
   - `verifyApproval(draft, approved, pinned, batchId)` and `fingerprint(spki)`: for the CRM's own checks and tests.
   Its only import is `./vendor/pki/v0.2.28/keys.js` (pki.sgit.ai), so that file is pinned with it.
2. **`site/app/core/send.js`**: the sending rules the Gmail tool applies (one real address, a subject, text, no Bcc, at most 10 recipients, at most 20 sends a day, no key or token material in the text) and the raw message for Gmail. The CRM does not need to call it; pin it only to run the same `problems()` check before it offers a draft for sign-off, so the person is not asked to sign something the tool will refuse. It has no imports.
3. **`site/app/core/batch.js`** (not for the CRM to import): the tool's side; it re-exports signoff.mjs, adds attachment checks (PDF, PNG, JPEG only, size and SHA-256 must match, at most 10 MB per email) and plans the batch.

The file format, in the vault (shapes only):
- `drafts/<id>.json`: `{ v: 1, id, crm: { org, person, thread? }, to: [one address], subject, text, in_reply_to?, attachments: [{ path, type, bytes, sha256 }], send_after?, created_at, created_by }`. Unknown fields are refused (so no cc, no bcc, no extra fields).
- `drafts/<id>/att/<file>`: the attachments.
- `drafts/<id>.approved.json`: `{ draft_id, draft_sha256, key_fingerprint, signed_at, batch_id, sig }`, written when a person signs off.
- `sent/<id>.json`: `{ draft_id, draft_sha256, batch_id, gmail_id, gmail_thread_id, sent_at, approved_by_key, simulation? }`, written back by the Gmail tool for the CRM to log.

### The pin
Pin at **Site__Tool__Google__Gmail commit `e31d4c2a1a71b3aac3a0828c60a29f2a21150b43`** (tag v0.1.2), files:
- `site/app/core/signoff.mjs` (SHA-256 `78b1930cc86fc4345012d91490a6ee2eaecda35f5ca31d6598af8ade3bfa52d5`);
- `site/app/core/vendor/pki/v0.2.28/keys.js` (SHA-256 `7c97cbd9dab3c3969b6bed4f24bce211c0406cee15c5a88458fec9fc5d48d143`);
- `site/app/core/send.js` (SHA-256 `93c59f334874ca345aae7f86814c7a3228dc573f87a4d9aa132a1d694324af9c`).

Why that commit: it is the only commit that has touched these files; dev at `38b8567` still holds them byte for byte. The site's sources page says signoff.mjs and send.js were copied unchanged from the Email Cell (AgentiCCells__Cell__Email) at `3a1bb14`.

What the CRM already has: Site__Tool__CRM `site/app/signoff.mjs` and `crm/vendor/cell-signoff/3a1bb14/signoff.mjs` have the same SHA-256 as the pinned signoff.mjs, and both its vendored `keys.js` copies match too. So the CRM's current copy is already the right one; only its label (`3a1bb14`, the Email Cell commit) differs from the Gmail tool commit. The CRM has no copy of send.js yet.

Two things to know:
- signoff.mjs's header names a test vector at `tests/fixtures/signoff-vector.json`. It is not in Site__Tool__Google__Gmail; Site__Tool__CRM has one at `crm/tests/fixtures/signoff-vector.json`. I did not run it.
- Site__Tool__Google__Gmail's `main` holds only its initial commit; the pinned commit is on dev (and in tags v0.1.2 to v0.1.7). Any change to signoff.mjs, send.js or the pages that use them goes to the cl-8 panel with a security review before merge (record action 2), so a new pin only follows such a change.

### Anything paid?
1. **The CRM's side: nothing.** signoff.mjs uses only the browser's (or Node's) built-in WebCrypto and the vendored keys.js. It makes no network call and no Google call. No Google Cloud project, billing, Workspace plan or other paid service is needed to build, sign or test drafts.
2. **The Gmail tool in demo mode: nothing.** Its designs run on a synthetic mailbox and a stand-in for Gmail; every send is a simulation.
3. **The Gmail tool in live mode** (not built on this site yet): the person signs in with Google through an OAuth Web client, which lives in a Google Cloud project. The keeper's notes (`docs/keeper/mail.dev.a/now.md`) say it is to reuse the Email Cell's existing Web client, in an existing project with user type Internal, once Dinis adds this site's origin and redirect to it. So the CRM needs **no new** Google Cloud project. What I can say about cost, from Google's published rules and not checked against that project (I may not open it): calls to the Gmail API itself are not charged and do not need a billing account; user type Internal exists only for a project inside a Google Workspace organisation, so the person who signs in must be a user of that organisation, which is a paid Workspace plan already held by whoever owns it. Whether that plan or project has billing on, I do not know.
4. The vault service the files live in is the team's own sgit vaults; the code shows no charge and I did not check one.

No answer above needed me to accept terms, create or enable anything, or sign up to anything.

## Question 2: how the CRM may use it today, and the hand-off URL

### Today: demo only
- Signed batches are a proposal: "demo only until Dinis approves ABP line C9" (header of signoff.mjs and batch.js; the Signed batch page says the same). Live sign-in on the tool's site is also not set up (keeper's notes, open item 2).
- So today the CRM may: import the pinned signoff.mjs; write drafts and sign-offs in the format above **on synthetic data only** (reserved example domains, made-up names, a test key); check them with `draftProblems`, `problems` and `verifyApproval`; and read a `sent/<id>.json` marked `simulation: true` as the log shape.
- The CRM may not today: put a real address or a real person's message into a draft, or ask anyone to press send on a real batch.

### The hand-off URL
What exists now:
- The Signed batch page is `https://gmail.google.tool.sovereignweb.site/designs/batch/`. Today it **reads no URL parameters**: it makes its own synthetic batch and test key in the tab. A plain link to it is the only hand-off that works today.
- The Send design (`/designs/send/`) reads `?contact=<id>` for links from the CRM demo, matched against the synthetic contacts only, and `?demo` to force demo mode.

The shape for later, **a proposal, not built**: the CRM links to the batch page with the vault and batch ids in the fragment, never the vault key:

`https://gmail.google.tool.sovereignweb.site/designs/batch/#vault=<vault-id>&batch=<batch-id>`

Made-up example, not a real vault: `#vault=demo0000&batch=b-20261204T120000Z-ab12` (`batch` in the form `newBatchId()` makes).

- The fragment (`#`) is not sent to the server or kept in its logs, unlike a query (`?`).
- The vault key never travels in the URL. The API page says it reaches the batch page "once, as a sealed code"; the page says the person carries their signing key in by QR code.
- The page then checks every sign-off against the person's pinned key and the batch id in the link (`verifyApproval(..., batchId)`), sends on one confirmation, and writes `sent/<id>.json` back.
- Building this changes the pages that run sign-off and sending, so it goes to the cl-8 panel as a block with a security review first (record action 2), and to main only with Dinis.

## What must be settled before any CRM email is sent
These are not settled in either repository. Each needs Dinis (by way of cl-8.decisions@dinis, and cl-8.counsel@dinis on the first):

1. **Consent or other lawful basis, for each recipient.** The draft format has no field for it (`crm` holds only `org`, `person`, `thread`), and unknown fields are refused. So the CRM must hold the basis in its own record and refuse to draft for anyone without one. Adding a field to the draft changes the agreed format and the hash, so it would need the same agreement as the format itself.
2. **An unsubscribe route.** The tool writes no `List-Unsubscribe` header and has no suppression list; `send.js` and `batch.js` build only `To`, `Subject`, `In-Reply-To`, `References` and the body. Today an unsubscribe line could only go in the text, and the CRM would have to stop drafting for anyone who has opted out. A header would be a change to send.js and batch.js (panel and security review).
3. **Who the sender is.** The raw message sets no `From`, so Gmail sends from whichever Google account signs in on the batch page. Which mailbox that is, and whose signing key is pinned, is for Dinis. The keeper's notes list the outbox key, moving to a shared outreach mailbox (W1, G4), as waiting on Dinis.
4. And still with Dinis: ABP line C9 (signed batches sent for real) and the site's sign-in origin and redirect.
