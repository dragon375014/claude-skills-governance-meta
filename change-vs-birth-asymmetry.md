# Change-vs-Birth Asymmetry (governance guards edits, never first drafts)

**Almost every governance rule you own is phrased as a *change* guard: "before you modify X, check Y." Practically none is phrased as a *birth* guard: "before X exists for the first time, decide who owns it." But duplication does not accumulate through changes — it accumulates through births. Each new form, endpoint, adapter, or component is a *first draft* of something you already have, and first drafts pass through every net you own. The result: N divergent copies of the same concept, none of which ever triggered a rule, in a repo whose owner correctly believes the governance is strict.**

This is a *design-time* pattern (see [defensive-vs-offensive-governance](./defensive-vs-offensive-governance.md)).

> **Sibling axes.** This is the third instance of one meta-shape: *governance grows only along the axis its incidents happen to lie on.*
> - [forward-bias-and-the-reverse-organ](./scaffold/concepts/forward-bias-and-the-reverse-organ.md) — the **temporal** axis: every trigger fires *forward* ("before you ship X, check X"), none fires *backward* ("step back, look at the whole").
> - [forcing-function-asymmetry](./forcing-function-asymmetry.md) — the **value-direction** axis: forcing functions guard the *inward* family (correctness/safety), never the *outward* one (reach/convert/revenue).
> - **this doc** — the **lifecycle** axis: guards fire on *change*, never on *birth*.
>
> If you have already built the reverse organ and the outward organ, this is the third; the meta-shape is now confirmed three times on orthogonal axes.

---

## The mechanism: why birth events pass through every net

Look at the grammar of your rules. Nearly all of them start with a verb of modification:

| Typical rule phrasing | Fires on |
|---|---|
| "when you **rename/add/remove** a field, sync the layers" | change |
| "before **modifying** a node on this traced chain, list the chain" | change |
| "when you **alter** a function signature, drop the old one first" | change |
| "if you **touch** the pricing core, run the golden tests" | change |
| "*(consolidation playbook: how to merge N copies into one)*" | **after** the damage |

Every one of them presupposes **the thing already exists and has an owner**. That presupposition is exactly what a birth event violates:

```
birth event:  "I need a signup form"          → writes validation next to the input
              "add a field for tax ID"        → invents a label, a regex, a storage spot
              "wire up this third-party API"  → copies the adapter boilerplate
```

At birth there is nothing to be inconsistent *with yet* — from inside that task, writing the rule next to the input is locally correct, idiomatic, and what the framework's docs show you. **The gradient of every form library points at "put the rules beside the field."** Locally right, globally fatal.

And because no rule fired, nothing is logged. The second copy is written by someone who *reads the first one and copies it* — which feels like consistency, and is actually the creation of a second source of truth. By copy four, they have silently diverged, and there is no machine anywhere that knows they were ever supposed to be equal.

The self-reinforcing part: consolidation playbooks (the *cure*) are cheap to write and satisfying to run, so mature repos accumulate them. Cures make the owner feel covered. But a cure is not a vaccine, and the disease is transmitted exclusively at birth.

---

## The detect test (run it on your own repo, 5 minutes)

Pick **one shared-vocabulary field** — a field that appears in more than one form and has a *format* rule. Phone number, email, postal address, tax/VAT ID, national ID, currency amount, date-of-birth. Then:

1. **Count the rules.** Grep your codebase for validation of that one field. How many distinct regexes / validators / schema declarations exist?
2. **Count the labels.** How many distinct human-facing strings label the same field? ("Phone" / "Mobile" / "Contact number")
3. **Count the empties.** How many input surfaces write that field with **no validation at all**?
4. **Ask the data, not the code.** If the field has a storage home, query which of the candidate homes actually holds rows.

> **The tell:** if step 1 returns **more than one**, and none of those copies ever tripped a rule, you have the asymmetry. If step 4 shows the home with *real data* is **not** the home your UI reads — you have had it for a long time.

Two failure modes this test reliably surfaces, both invisible to change-guards:

- **The divergent copy that is also wrong.** Multiple copies means at least one is stale. In the case that produced this doc, most of the phone validators accepted only mobile numbers — while production data already contained landline numbers. The rule was *wrong about reality*, and only became visible when the copies were finally laid side by side. Note the ordering: the copies were not *found because* something broke; nothing had broken. They were found because someone finally counted.
- **The populated orphan.** A concept with several storage homes, where the one holding the real rows has **no UI reading it**, and the one the UI reads is empty. Code review cannot see this; only the data can.

### A counting trap that will corrupt your own audit

When you measure "how many rows actually have this field," **`count(column)` is not a fill rate — it only excludes NULL, not empty string.** A column reporting 62 non-null values can contain 47 empty strings and 15 real ones. Use `NULLIF(BTRIM(col), '') IS NOT NULL`. Getting this wrong poisons the denominator, and every conclusion built on it — backfill targets, consistency counts, "how bad is it" — is then wrong in a way that looks precise.

---

## The fix (a birth guard, in three layers)

The rule you are missing states an ownership invariant, not a procedure:

> **Any input surface that touches a shared-vocabulary field must import the project's field-contract module. Not importing it *is* the act of authoring copy N.**

That sentence is mechanically checkable, which is the whole point — a birth guard that relies on someone remembering is not a guard.

### Layer 1 — the contract artifact (must exist before the first form)

One named home for: canonical field key, label, placeholder, validator, normalizer, display formatter, and the write-allowlist. Start with only the fields you actually need; over-designing this is its own failure.

Also register it in a small machine-readable declaration (a JSON file naming the module paths) so the guard in layer 2 has something to check against. **Version-control that declaration.** If it lives only on one machine, a fresh clone or CI run silently degrades the guard from "you bypassed the contract" to "this project has no contract yet" — the defense downgrades itself without telling anyone.

### Layer 2 — the birth guard (the layer that actually changes behavior)

Two firing points, and the second matters far more than the first:

- **On intent** — when a developer/agent *declares* new-surface work ("I need a registration form", "add a field for…"), inject three questions **before the first input is written**:
  1. **Home** — where is the single storage home for this field? (a key inside a JSON/JSONB blob counts as a home)
  2. **Contract** — which *file* holds the label / validator / normalizer? *If the answer is "next to this input," that is the birth site of copy N — stop and go build (or find) the contract first.*
  3. **Reuse** — does the contract already define this concept under a different name? ("contact phone" this time, "mobile" last time)
- **On write** — after a file is created/edited, check it mechanically: is it an input surface, does it bind a shared-vocabulary field, does it import the contract? **This is the cheap moment.** Fixing it there is one import line. Fixing it after N surfaces exist is a migration, a data backfill, and a coordinated edit across N files.

### Layer 3 — the standing audit

A blocking check in CI/commit for the same invariant, plus an advisory `--scan` mode for the *existing* backlog. Prioritize the backlog by harm, not by tidiness:

1. surfaces that validate **but validate wrongly** (a functional bug, not an aesthetic one)
2. surfaces with **no validation** on a write path (dirty data entering storage now)
3. inconsistent labels/placeholders (user-experience noise)
4. duplicated display formatting (lowest)

---

## Precision is not optional (how this guard dies)

A birth guard runs on *every* edit, so its false-positive rate determines whether it survives. **A noisy guard trains its audience — human and model — to ignore the notice, which then also ignores the true positives.** Three concrete precision rules, each learned by getting it wrong:

- **Only include fields whose disease is *format contract*.** Currency amounts look like they belong in the vocabulary list; they don't. Their real disease is *calculation SSOT* (who computes the number, how many times, consistently?) — a different axis, usually already owned by another mechanism. Including them generated a dozen false hits on display-only surfaces on the first run.
- **Distinguish attribute-position from object-position.** `name="phone"` on an input is a field binding. `name: 'addresses'` inside a route table is not. Requiring a schema signal before trusting object-position keys removes an entire class of false hit.
- **Exclude non-source trees explicitly, and assert your scan floor.** Worktree copies, build output (including framework-specific output dirs — `.output`, `_nuxt`, `.next`, and `dist2` as well as `dist`), archived subtrees, minified vendor bundles. Two opposite failures share one root here: scanning stale worktree copies inflated one run by **more than an order of magnitude** (the overwhelming majority of hits were duplicates of the same handful of files), and an over-broad exclude in a sibling tool once skipped *every* file and printed a green "0 problems." A check that scanned nothing must not be able to look like a check that found nothing — assert a minimum file count and fail with a **distinct exit code** below it, so a log reader can tell "found nothing" from "looked at nothing."
- **Keep the guard portable — no repo-local imports.** If the guard is meant to be copied into other projects (and a birth guard should be), it cannot `import` a helper from the originating repo's `lib/`. Inline what it needs. This one failed loudly and instantly the first time it ran outside its home repo — which is the good kind of failure; the bad version is a guard that silently degrades to a no-op elsewhere.
- **Strip comments before matching.** Once you fix a surface, you will document the old rule in a comment ("was `/^09\d{8}$/`, mobile-only"). A naive matcher then flags your own documentation. This bites in the guard, in the test, and in any SQL self-assertion you write — three separate times in one day, in the case behind this doc.

---

## Why it is worth building (the cost asymmetry)

The vaccine and the cure are not the same order of magnitude:

| | Cost |
|---|---|
| **Vaccine** — build a contract module with a handful of exports, before the first form | minutes |
| **Cure** — consolidate N surfaces later | schema migration + data backfill of existing rows + coordinated edits across N surfaces + new tests + a new audit to stop recurrence — and every surface may be in live use while you do it |

The real case behind this doc: one shared field, spread across a **double-digit number of input surfaces**, required three schema migrations, a backfill of existing customer and order rows, four stored-procedure signature changes, three new shared components, and a full day of work — to reach a state that a five-minute artifact at the start would have made unreachable.

The strategic point is not the hours. It is that **the cure is only ever available after the damage, and the damage is invisible until you count.** The birth guard is the only layer that can act while the cost is still one import line.

---

## Does the test actually find anything? (five codebases, measured)

A lens is worth publishing only if its detect test returns signal on repos other than the one it came from. So the test was run, unchanged, against **five unrelated codebases** on the same machine — different frameworks (Vue SPA, Nuxt), different domains, different ages, none of which had a field-contract module:

| Codebase | Result |
|---|---|
| A (Nuxt, two deployed variants of one product) | 🟡 **phone bound in 10 separate input surfaces**, address in 2, URL in 2 — and **not one phone validator anywhere in the project.** The mobile-only convention lived in a `placeholder`, not in a rule. |
| B (Vue SPA, small) | 🟡 email in 2 surfaces, no shared home |
| C (Vue SPA) | 🟢 true green — verified by independent grep: no phone/email input surfaces at all |
| D (small storefront) | 🟢 true green — two vocabulary concepts present, each in exactly **one** surface (no split yet; correctly silent) |
| E (learning app) | 🟢 true green |

**Two of five had the disease; three were correctly silent; zero false positives.** Codebase A is the most instructive: it is *pre-divergence*. The ten copies are probably still consistent, because they were copied from each other. Nothing has broken yet. That is precisely the window in which a birth guard is cheap and a consolidation is unnecessary — and precisely the window in which no change-guard will ever fire.

### The version of this test that did *not* work (worth knowing)

The first implementation gated Case-B on "does this file declare a validation rule?" — reasoning that a file writing its own regex is the birth site of a copy. Run against the same five codebases, it failed in **both** directions:

- **It missed the worst surfaces.** Codebases B and D collect phone/email with **zero validation**, so there was no rule declaration to detect, so they reported green — while "no validation on a write path" is item 2 in this doc's own harm ranking. The detector was blind to one of the things it claimed to catch.
- **Its one hit was luck.** Codebase A tripped on a `/[",\n]/` regex — CSV escaping, unrelated to any field. A vocabulary binding and an unrelated regex merely co-occurred in one file.

The root error is worth stating because it is easy to repeat: **the symptom is duplication, not the presence of a rule.** One surface collecting a phone number — even with no validation at all — is not yet a divergence. The *second* surface is. Counting surfaces per concept fixes both failure modes at once, and needs no regex heuristic.

If you build this guard, resist the version that looks for rules. Count homes.

---

## When *not* to reach for this

- pure styling / copy edits / typos
- fixing a known bug **without** adding an input surface or a field
- read-only/display components that collect nothing
- the field genuinely has no shared vocabulary (a domain-specific enum used in exactly one place — though note this is how every shared field starts, so re-check when the second use appears)

When ambiguous, trigger it. Three questions cost two minutes; the consolidation costs a day.
