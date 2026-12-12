# Legal, licensing and attribution

Nothing here is legal advice. It is a plain description of how this project is
licensed, what it claims, and what it deliberately does not claim. If AliasWatch
ever earns revenue or receives a legal complaint, a qualified lawyer in the
operator's jurisdiction should review this page. For the Groq Services Agreement
that currently governs the measured API, the counterparty's governing law is
California and controlling United States federal law, with exclusive venue in
Santa Clara County, California (see §5). That is the law most likely to apply
to a dispute with Groq; it is not automatically the law that would apply to a
defamation claim by a third party.

---

## 1. Licensing

| Component | Licence |
|---|---|
| Source code (`aliaswatch/`, `web/`, `tests/`, `build_battery.py`) | MIT - see `LICENSE` |
| The prompt battery (`battery/v1.json`) | CC0 1.0 - see `LICENSE-DATA` |
| The published record (`results/`, `log.jsonl`) | CC0 1.0 - see `LICENSE-DATA` |
| Documentation (`*.md`, site prose) | CC BY 4.0 |

The record is CC0 deliberately. A public measurement that people are asked to
cite must be free to copy, quote, re-host and build on without asking. Placing
any restriction on it would defeat its only purpose.

### Third-party code

The runtime has **no third-party dependencies**. The harness uses only the
Python standard library. The website ships no external scripts, stylesheets,
fonts, analytics or trackers.

`cryptography` is an optional accelerator for Ed25519 signing; when it is
absent, a vendored pure-Python implementation is used instead. Nothing in the
verification path requires it. `playwright` is a development-only tool for
screenshot review and is not needed to run or verify anything.

Because there are no bundled third-party components, there is no third-party
licence text to reproduce. If a dependency is ever added, its licence must be
recorded in `NOTICE` before the commit that adds it.

---

## 2. Trademarks and nominative use

AliasWatch measures commercial services. It names them because a measurement
that will not say what it measured is useless.

Model names, product names and company names are the trademarks or registered
trademarks of their respective owners. They are used here solely to identify
the services being measured - nominative fair use. Specifically:

- AliasWatch is **not affiliated with, endorsed by, sponsored by, or connected
  to** any AI provider.
- No provider's logo, wordmark, brand colour, typeface or other brand asset is
  reproduced anywhere in this project. Providers are referred to in plain text
  only.
- Share cards and pages carry a visible statement of non-affiliation.
- The project name and domain do not incorporate any provider's mark, and no
  provider's mark appears in any package name, repository name, or social
  handle used by this project.

### Our own name

"AliasWatch" was chosen after checking npm, PyPI, crates.io and GitHub for
collisions, and after rejecting an earlier working name ("Tremor") on
discovering it is a CNCF project whose trademarks are held by the Linux
Foundation. That check should be repeated before any commercial launch, and a
proper trademark search (USPTO/EUIPO/UKIPO, as applicable) should be run before
any paid tier opens.

---

## 3. What AliasWatch asserts, and what it does not

This section is the substance of the legal position, not boilerplate. The
project's exposure is almost entirely defamation-shaped: publishing that a
company's product got worse.

**AliasWatch asserts only this:** on a given date, a fixed and publicly
published set of prompts, sent to a named public API endpoint under stated
parameters, produced outputs that a fixed and publicly published set of
deterministic graders scored differently than on prior dates, by a margin
exceeding a pre-registered and publicly documented threshold.

That is a statement of measured fact, and every input to it is published so that
anyone can check it.

**AliasWatch does not assert, and must never be worded to imply:**

- that a provider replaced, downgraded, quantised, or "nerfed" a model;
- that any change was intentional, concealed, or deceptive;
- that a provider misrepresented its product;
- that a model is worse, degraded, or of lower quality;
- any explanation whatsoever of *why* a measurement moved.

**Why the distinction is load-bearing.** AliasWatch measures an *alias* - a
name pointing at a serving stack. A routing change, an infrastructure change, a
hidden system-prompt change, a serving-quantisation change and a weight change
all produce identical evidence here. Claiming to know which occurred would be an
assertion of fact the project cannot support, and it would be the sentence a
lawsuit is built on.

### Editorial rules enforced in code and review

1. Share cards never contain the words *nerfed*, *degraded*, *worse*,
   *downgraded*, or *broken*. This is stated in `aliaswatch/card.py` and is
   checked by the test suite.
2. Site copy states changes in the measured voice: "14 of 30 items in
   `refusal_rate` moved beyond the floor," never "the model got worse."
3. Any published flag links to the raw archived outputs for that day.
4. Corrections are published in place, logged, and never made silently.
5. Providers may request the raw data for any flagged day and receive it
   immediately; it is already public.

---

## 4. Terms of use (the site)

The site is provided **as is, without warranty of any kind**, express or
implied, including but not limited to warranties of merchantability, fitness for
a particular purpose, accuracy, or non-infringement. To the maximum extent
permitted by applicable law, the operator is not liable for any direct,
indirect, incidental, special, consequential or exemplary damages arising from
use of, or reliance on, this site or its data.

The measurements are a research and transparency artifact. They are **not**
advice - not procurement advice, not investment advice, not a certification, not
a benchmark of model quality, and not a service-level guarantee. Do not make
purchasing, financial, safety-critical or clinical decisions on the basis of
this record.

Statistical detection produces false positives at a measured, published rate.
That rate is on the methodology page and is not hidden.

---

## 5. Provider terms of service

AliasWatch calls provider APIs under paid or free accounts held by the operator,
in the ordinary documented manner, at low volume (roughly 166 short requests per
model per day). It does not scrape, does not circumvent rate limits, does not
attempt to extract weights or training data, does not use undocumented
endpoints, and does not evade any technical protection measure.

Provider terms change. Before launch and periodically after, the operator must
re-read the terms of every measured provider for clauses covering benchmarking,
comparative publication, and publication of outputs. Some providers have
historically restricted publishing comparative benchmarks. **Where a provider's
terms prohibit publishing comparative results, that provider must be removed
from the public index rather than measured in violation of its terms.** This is
a launch blocker, not a nicety.

For a hosted third-party model, "the provider" is two parties. The host's
services agreement is not the last word: Groq's §4.1 requires compliance with
the applicable AI Model Terms, which control solely with respect to use of that
model. Adding a model therefore means reading (1) the host agreement, (2) any
AUP incorporated by reference, and (3) the model publisher's own licence and
usage policy. A benchmarking restriction in (3) would override (1).

Model outputs are archived and republished as evidence. That is only lawful
where the operator holds the rights in those outputs. This must be confirmed
per provider before that provider is added; the Groq confirmation is below.

### Groq (the current index) — read 8 September 2026

The public index is two Groq-hosted OpenAI open-weight aliases:
`openai/gpt-oss-120b` and `openai/gpt-oss-20b`. Groq's website Terms of Use
govern groq.com, not GroqCloud. The documents that apply are:

| Document | Where | Role |
|---|---|---|
| Groq Services Agreement (last modified 22 June 2026) | [console.groq.com/docs/legal/services-agreement](https://console.groq.com/docs/legal/services-agreement) | the customer contract |
| Acceptable Use & Responsible AI Policy (effective 15 October 2025) | [console.groq.com/docs/legal/ai-policy](https://console.groq.com/docs/legal/ai-policy) | incorporated; ranks above the Agreement on conflict (Agreement §17.11) |
| gpt-oss AI Model Terms | Apache 2.0 + [USAGE_POLICY](https://github.com/openai/gpt-oss/blob/main/USAGE_POLICY) | control for use of these two models (Agreement §4.1) |

Groq defines AI Model Terms as living at `console.groq.com/docs/models`. That
page, and the per-model pages for both gpt-oss aliases, are a catalogue: they
do not contain licence text or a link to OpenAI's terms. The terms that
actually govern the weights are OpenAI's, published with the models.

**Comparative publication.** None of the three documents prohibits benchmarking
or publishing comparative results. That is the clause that would have removed
Groq from the index, and it is not there.

**Output rights (the assignment §5 requires).** Inputs and Outputs are Customer
Data (Agreement definitions). As between the parties, Customer retains all
Intellectual Property Rights in Customer Data, including Inputs and Outputs
(§8.1). Groq may not use Inputs or Outputs to train or fine-tune any AI Model
Services or other models unless Customer explicitly grants permission (§4.2).
Archiving and republishing the raw responses as evidence is supported by that
text. gpt-oss itself is Apache 2.0; its USAGE_POLICY is one sentence requiring
compliance with applicable law. Neither restricts publication of generated
text.

**AUP.** No benchmarking or publication ban. The clauses that do apply: do not
exceed published rate limits or register multiple accounts to do so; do not
burden or interfere with the service; do not circumvent abuse protections.
The daily run is sized to stay inside Groq's documented free-tier and RPM
budget (25 requests/minute, 166 items × two models).

**Noted, not currently fatal.**

- **§6.3(e) (competition).** Customer will not use the Cloud Services to
  develop or improve offerings that are similar to or compete with the Cloud
  Services. The free public index is a measurement record, not an inference
  service. Revisit this clause before any paid AliasWatch tier that itself
  sold inference, which SETUP.md already flags for a trademark search.
- **§6.3(d)(iii) (fee avoidance).** Customer will not access the Cloud Services
  in a manner intended to avoid incurring Fees. That targets metering
  circumvention, not advertised free-tier use; §5.1 expressly contemplates
  fee-free access based on usage limits. The daily job is a production
  workload run indefinitely on the free tier, sized to remain inside those
  limits. That is not a breach as written. It is recorded here so the
  sentence is thought about in advance, not in a reply.
- **§6.3(f) (provenance).** Customer must not alter watermarks, digital
  signatures, or other provenance metadata on Output. AliasWatch stores the
  API response verbatim, so this is met by construction.

**Governing law.** For a customer domiciled in the Americas, Asia, or Oceania,
the Groq Contracting Party is Groq LLC; governing law is California and
controlling United States federal law; exclusive jurisdiction is the state and
federal courts in Santa Clara County, California (§16.2). That is the
counterparty's forum, and it is the one most relevant to §3 if Groq were the
complainant.

Re-read these three documents before adding any further Groq-hosted model, and
on any material update to the Services Agreement, AUP, or gpt-oss licence.

---

## 6. Privacy

AliasWatch collects nothing. See `PRIVACY.md`. In summary: no accounts, no
cookies, no analytics, no trackers, no third-party requests, no server-side
logging of visitors beyond whatever the static host records by default. The one
piece of browser storage is a colour-theme preference held in `localStorage`,
which never leaves the device.

Because no personal data is collected or processed, GDPR/UK-GDPR data-subject
obligations do not arise for site visitors. If analytics are ever added, this
page and `PRIVACY.md` must be updated *before* deployment, and a cookie/consent
mechanism added if the tooling requires one.

---

## 7. Contact

Security reports: see `SECURITY.md`.
Corrections, disputes, and takedown requests: open a public issue, or email the
address in `.well-known/security.txt`. Disputes about a specific day's numbers
are handled by publishing the dispute alongside the data, not by removing the
data.
