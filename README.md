# Triage-Tagged Cash-Flow Windows with Point-Unit Sampled Provenance for Zero-Knowledge Credit

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Decentralized Finance](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=decentralized-finance)

---

### Why We Invented This Technology
Small firms and thin-file borrowers in emerging economies are the ones who suffer: IFC's 2026 MSME Finance Gap report puts unmet formal MSME credit at $4.0 trillion (38% of potential demand, about 11% of those economies' GDP), with nearly $2 trillion of it falling on women-owned firms. A press headline citing Findex 2025 gives 1.3 billion adults with no credit file, a figure I could not verify. If nothing changes, these borrowers stay stuck with informal lenders or over-collateralized loans, and DeFi credit remains usable only by people who already hold capital; Caprioglio's SSRN survey (January 2026) names decentralized credit checks as the main obstacle to permissionless undercollateralized lending. The problem is newly tractable because three pieces appeared in 2026: Yang et al. showed Groth16-proven ensemble credit scoring with SHAP explainability and on-chain notarization (Journal of Information and Intelligence, August 2026), though only on the small German Credit dataset; zLend showed deployed cash-flow underwriting from raw transfer histories (arXiv 2608.16856, August 2026); and zkComposer cut proving time up to 6.84x by splitting model proofs into parallel sub-proofs (arXiv 2607.08095, July 2026). Vendor claims of far larger proving gains exist but are unverified, so the honest gap is that nobody has yet joined these into one system that works on a borrower's cheap phone with real off-chain data.

### The Innovation
## Abstract
A borrower's phone classifies each calendar day of mobile-money or bank history into one of four public "triage tags" using threshold rules. It accumulates non-negative points per tag in a chain of hiding commitments, proven by small, resumable zero-knowledge micro-proofs. After the chain is committed, a public randomness beacon draws k days with probability proportional to their claimed points. The draw runs inside the proof, so sampled days stay hidden, and only those days are authenticated against the provider through zkTLS. The lending pool receives a certified lower-bound score S·ε^(1/k), a per-account nullifier and an escrowed identity. Provenance cost becomes independent of history length, and fabrication beyond the certified discount escapes detection with probability below ε.

## Background & Prior Work
zkTLS oracles (DECO, TLSNotary, Reclaim) let a user prove facts about an HTTPS session. zkMe's zkOBS, 3Jane and Orochi's zkDatabase apply this to bank data for above-threshold checks. Demo circuits (4alls/ZK-Credit-Score) and credential schemes (arXiv 2510.09715) prove a threshold over a score an issuer already computed. These either authenticate a whole statement, which is heavy for a 2 GB phone and a 12-month history, or trust a central scorer. The search found none covering mobile-money data.

Two sampling precedents exist. ZK-SR117 (arXiv 2608.02664) uses beacon-seeded selection of committed rows for bank-side fair-lending attestations. FlashProve-Next (arXiv 2611.33741) uses cost-weighted spot-checks with an ε bound for LLM inference. Search also surfaced the standard objection that spot-checks miss sparse cheating (arXiv 2409.17509). This concept differs by co-designing the credit model with the audit: per-day influence is capped, sampling weights are hidden score points, and the output is a certified score that prices in undetected cheating.

## Competitive Landscape & Strategic Edge
Mobile lenders such as Tala and Branch score scraped SMS data centrally. Open-banking aggregators (Plaid, Mono, Stitch) resell raw records. On-chain reputation scores (zScore, zLend) read wallet history that thin-file borrowers lack. zkTLS credit products assume desktop-class provers and bureau scores. The blind spot is treating authentication and scoring as separate layers: authenticate everything, then run an arbitrary model. Disaster operations work differently. Triage uses coarse countable categories, and search theory allocates limited effort where detection matters most. Here, the same quantity that explains the decision (points per day) is also the audit sampling measure. That yields an explainable model, a phone-feasible prover and a quantified fraud bound from one design, published openly.

## Core Concept
**1. Triage-tag scorecard.** History is split into W calendar-day windows (default W = 365). A provider adapter maps each record to a canonical tuple (timestamp, signed amount, fee, counterparty hash, type, stated balance). Public rules then assign one tag per day:
- **RED:** any reversal, failed debit or overdraft-fee record, or minimum stated balance below β_low.
- **GREEN:** not RED, and inflow of at least θ after netting same-day outflows to the same counterparty.
- **YELLOW:** other activity.
- **BLACK:** no records.

Points are non-negative integers with RED = 0, for example BLACK 1, YELLOW 2, GREEN 4, doubled in the most recent 90 days. The score is S = Σ_d u(tag_d, recency_d). The whole model is about 12 integers (thresholds and the point table). Its hash is on-chain and it enters circuits as public inputs, so re-tuning needs no new setup. The reason codes are the tag counts, such as "41 red days, 29 from overdraft fees".

**2. Chained micro-proofs.** For each day the phone computes two hiding commitments:
- Leaf: L_d = Poseidon(d, H(records_d), blind).
- State: C_d = Poseidon(P_d, blind′), where the prefix sum P_d = P_{d−1} + u_d and P_W = S.

A step circuit takes public inputs (d, C_{d−1}, C_d, L_d, paramsHash). It checks record timestamps lie in day d, recomputes the tag and updates P. With at most 24 records per step (busy days use continuation steps), the estimate is about 15,000 R1CS constraints. That implies roughly 1–3 s per Groth16 proof on a 2 GB Android device and a proving key near 10 MB; both figures are estimates to be benchmarked. Proofs are independent, so they run in the background, survive power loss and resume. The phone publishes the Merkle root R over the entries (d, C_{d−1}, C_d, L_d).

**3. Point-unit sampled provenance.** R is posted with an attempt record. A drand beacon round fixed to occur after that posting then supplies randomness ρ. For draw j = 1..k the audit circuit:
- computes h_j = Poseidon(ρ, R, j), truncated to 128 bits, and r_j = h_j mod P_W;
- privately selects the unique day d with P_{d−1} ≤ r_j < P_d, proving Merkle membership of its entry (depth 9) without revealing d;
- proves that L_d opens to exactly the records parsed from a notary-attested TLS transcript, whose request parameters name date d, whose pagination is complete, and whose account identifier matches a fixed commitment A.

The notary for each draw is assigned by the same beacon. Proxy-mode zkTLS is the primary embodiment, because the phone exchanges only a few kilobytes per session.

**Soundness.** Let A be the set of days whose committed content differs from the provider's, with claimed point mass Δ_A. True points are never below zero, so S_true ≥ S − Δ_A. Each draw hits A with probability Δ_A/S, so all k miss with probability (1 − Δ_A/S)^k. This is the random-search detection law of Koopman's search theory, approximately e^(−kΔ_A/S). Therefore, except with probability ε, Δ_A ≤ S(1 − ε^(1/k)), and the pool lends on

S_cert = S · ε^(1/k).

For ε = 0.02 the multiplier is 0.822 at k = 20, 0.907 at k = 40 and 0.952 at k = 80. The borrower chooses k, trading phone effort for a smaller discount. Sparse cheating gains at most the discount already subtracted. Omissions count as alterations, because the authenticated day must match the leaf exactly. RED days carry zero weight and are never sampled, since nobody gains by forging one.

**4. Identity mark and default escrow.** A final circuit opens C_W and proves S·λ(k) ≥ τ_tier, using a public fixed-point table λ(k) = ⌊2^16·ε^(1/k)⌋. It also outputs:
- A nullifier N from a threshold verifiable OPRF (RFC 9497 style, 3-of-5 committee) over the authenticated account identifier. This resists brute-forcing of phone numbers and, like an INSARAG search marking, stops a second pool re-serving the same account.
- An ElGamal ciphertext of that identifier under the committee key. The committee decrypts only on an on-chain default event, for the licensed lender of record to pursue collection and credit-bureau listing.

Attempts are logged per nullifier. An aborted or failed audit triggers a cool-down that doubles from 30 days, bounding retries.

**5. Field profile and variants.** An untrusted aggregator batches the roughly 400 micro-proofs (SnarkPack for Groth16). The total upload is about 100 KB (estimate), sent store-and-forward when connectivity appears. Renewal ("re-triage") proves only new days plus k fresh draws. Optional embodiments:
- Uniform window sampling with a hypergeometric bound.
- A balance-continuity check across days where providers expose running balances.
- A folding-scheme prover (Nova) replacing the micro-proofs. Its risk is that final proof compression may exceed low-end memory.

## Physics & Logical Feasibility
No physical limits are stressed. The design uses standard primitives: Poseidon hashing, Groth16 or PLONK proofs, Merkle membership, a public beacon and proxy-mode TLS attestation. The soundness bound is elementary probability under four assumptions:
- commitments are binding;
- proofs are knowledge-sound;
- the beacon is unpredictable at commit time;
- the notary assigned to a sampled session is honest.

Committing R before the beacon removes grinding, and the attempt register prices aborts. In-circuit modular reduction is safe because the 128-bit truncation keeps q·P_W + r below the field modulus. Zero-knowledge holds because every public value is a blinded commitment, a nullifier or a ciphertext. Sampled indices remain private witnesses. The main unverified quantity is per-session zkTLS proving time on low-end hardware, estimated at tens of seconds per sampled day. If it is higher, borrowers choose a smaller k and accept a larger discount.

## Implementation Readiness & Key Constraints
A six-month build fits the ceiling:
- **Months 1–2:** step, audit and final circuits in Circom or Noir, plus the parameter file.
- **Months 2–4:** Android client using existing mobile provers (rapidsnark, mopro) and an existing zkTLS SDK, with adapters for one mobile-money and one bank provider.
- **Months 4–5:** L2 testnet contracts, a 3-of-5 committee and drand integration.
- **Months 5–6:** benchmarks on 2 GB devices and red-team fabrication trials.

Estimated budget: $34k engineering, $8k security review, $3k devices and infrastructure, $3k regulatory memo, $2k contingency.

Constraints are provider endpoints that return date-scoped, complete transaction lists, adapter upkeep when formats change, and a licensed local lender for disbursement, collection and bureau reporting. Tag thresholds must be calibrated on consented historical repayment data before live lending.

## Utility & Purpose
The method lets a thin-file borrower or micro-merchant obtain an uncollateralised or lightly collateralised loan by proving a cash-flow score, without handing raw records to any scorer. Pools get a quantified fraud bound instead of trust in a data vendor. Regulators and community auditors can read the whole model on one page. Immediate users are savings groups, microfinance institutions and DeFi pools serving mobile-money markets, and merchant-finance programmes. After a flood or earthquake, households often need bridging credit while bureau offices and bank branches are unreachable; the same proof still works from a handset over intermittent 2G.

## Potential Applications & Impact
Beyond lending, a certified tag histogram can support several other eligibility checks:
- Rental and utility-deposit waivers.
- Supplier credit for informal retailers.
- Income verification for social-protection top-ups.
- Humanitarian cash programmes that must confirm need without building beneficiary databases.

The underlying pattern applies more widely. A bounded-influence model, hidden weight-proportional sampling and a certified discount can cover any ZK claim over long authenticated records. Examples are tax-compliance attestations, payroll proofs, carbon-ledger audits and supply-chain delivery histories.

The longer-term effect is on how verifiable-data systems are designed. Proving everything gives way to proving a commitment and auditing by leverage, which moves heavy cryptography off the critical path for constrained devices. Publishing the mechanism openly keeps a key part of privacy-preserving credit infrastructure free of licensing barriers for low-margin lenders.

## Market/Adoption Feasibility (If Applicable)
Marginal cost per application is small. It comprises a few minutes of background phone computation, about 100 KB of upload, k short TLS sessions and one aggregated verification on a low-fee L2, estimated at well under one US dollar. Enabling factors already exist: mobile zkTLS SDKs, mobile Groth16 provers, public beacons and national SIM-registration regimes that bind accounts to identities. The barriers are:
- provider tolerance of user-initiated attested sessions, supported in several jurisdictions by data-portability rights;
- licensing of the lender of record;
- borrower understanding, helped by plain tag counts and reason codes.

Pools can start with small first-loan tiers and raise limits with repayment history.

## Risk & Counterarguments
- **Notary collusion:** a colluding notary and borrower can forge sampled days. Beacon-assigned notaries and staking reduce this but do not remove it.
- **Manufactured flows:** authentic but circular transfers can earn green days. Counterparty netting and fee costs raise the price, and conservative first-loan limits cap the exposure.
- **Account selection:** borrowers with several accounts can show the best one or rent an account. Escrow puts the default consequences on the registered owner.
- **Honest-borrower discount:** the certified discount penalises honest users at low k.
- **Operational:** adapter breakage or terms-of-service objections can halt service.
- **Escrow committee:** the decryption committee is a trust and data-protection liability and needs governance, logging and lawful-basis review.
- **Model fairness:** coarse tags may disadvantage irregular earners, so tag rules need fairness testing.

## Open Questions & Future Research Directions
- Calibrate tag rules and the point table against repayment outcomes while keeping bounded influence.
- Measure real proving time and energy on entry-level chipsets.
- Extend the bound to adaptive adversaries across repeated attempts, and to stratified or sequential sampling that stops early.
- Add cross-account completeness, for example proofs over regulated account-aggregator consents.
- Replace notaries with provider-signed statements where available.
- Combine nullifiers across providers without a common identity number.
- Design tag rules that separate circular flows from genuine trade.
- Prove formally that the hidden draws leak nothing through timing or session metadata.
- Port the method to feature phones via agent-assisted proving.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is as follows:
- [ZK-SR117](https://arxiv.org/pdf/2608.02664) uses beacon-seeded sampling of committed rows for bank-side fair-lending metrics.
- [FlashProve-Next](https://arxiv.org/pdf/2611.33741) uses cost-weighted spot-checks with an ε bound for LLM inference.
- [zkOBS](https://www.zk.me/credentials/zkobs/) and 3Jane use full-statement zkTLS threshold checks.
- Monetary-unit sampling is a long-established audit technique.

No retrieved result combines these, though three searches cannot rule that out. The new elements are:
1. A window-tag credit model whose capped per-day points are both the explanation and the sampling measure.
2. Weight-proportional draws executed inside zero knowledge over hidden prefix sums.
3. A certified score S·ε^(1/k) with borrower-selected audit depth.
4. Phone-resumable micro-proof chaining bound to an OPRF nullifier and default escrow.

## References & Prior Art Checks
From recall, no URL checked:
- Zhang et al., "DECO", ACM CCS 2020; the TLSNotary project.
- Groth, "On the Size of Pairing-Based Non-interactive Arguments", EUROCRYPT 2016.
- Grassi et al., "Poseidon", USENIX Security 2021.
- Gailly, Maller, Nitulescu, "SnarkPack", FC 2022.
- Kothapalli, Setty, Tzialla, "Nova", CRYPTO 2022.
- RFC 9497 (OPRFs).
- Koopman, *Search and Screening*.
- START triage (1983).
- Björkegren and Grissen, World Bank Economic Review 2020.

**Prior art searched:** results were read as search summaries, not full texts.
1. Query: "zero-knowledge credit score proof zkTLS bank or mobile-money cash-flow data undercollateralized DeFi lending threshold"
   - [zkOBS](https://www.zk.me/credentials/zkobs/)
   - [Orochi](https://orochi.network/blog/on-chain-credit-verification)
   - [4alls/ZK-Credit-Score](https://github.com/4alls/ZK-Credit-Score)
   - [arXiv 2510.09715](https://arxiv.org/pdf/2510.09715v1)
   - [zLend](https://arxiv.org/pdf/2608.16856)
2. Query: "zero-knowledge "monetary unit sampling" OR "probability proportional to size" audit committed transactions random beacon spot-check proof"
   - [ZK-SR117](https://arxiv.org/pdf/2608.02664)
   - [arXiv 2409.17509](https://arxiv.org/pdf/2409.17509)
   - [WPI monetary-unit sampling paper](https://web.wpi.edu/Images/CMS/MGT/ADIAC_48.pdf)
3. Query: "zkTLS random sampling subset of committed transaction history authenticate spot-check reduce mobile prover cost credit scoring soundness bound"
   - [zScore](https://arxiv.org/pdf/2503.05718)
   - [FlashProve-Next](https://arxiv.org/pdf/2611.33741)
   - [arXiv 2409.17509](https://arxiv.org/pdf/2409.17509)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/triage-tagged-cash-flow-windows-with-point-unit-sampled-provenance-for-zero-knowledge-credit)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-triage-tagged-cash-flow-windows-with-point-unit-sampled-provenance-for-zero-knowledge-credit)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-triage-tagged-cash-flow-windows-with-point-unit-sampled-provenance-for-zero-knowledge-credit)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Triage-Tagged-Cash-Flow-Windows-with-Point-Unit-Sampled-Provenance-for-Zero-Knowledge-Credit.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Triage-Tagged-Cash-Flow-Windows-with-Point-Unit-Sampled-Provenance-for.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Triage-Tagged-Cash-Flow-Windows-with-Point-Unit-Sampled-Provenance-f.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/Ab_XIDS09Y7_Wksdt1bK8gwiSJgh4kMxTARFna6Riyw)
- [View Implementation Guide on Arweave](https://arweave.net/ytgv7x-Ekn_CR1TUsmViEzJR8hUVQ8My6hikxVo6Xes)

**Suggested Citation:**
> Unpatentable.org (2026). *Triage-Tagged Cash-Flow Windows with Point-Unit Sampled Provenance for Zero-Knowledge Credit.* Defensive Publication Series.
> https://unpatentable.org/innovation/triage-tagged-cash-flow-windows-with-point-unit-sampled-provenance-for-zero-knowledge-credit

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Decentralized Finance",
  "published": "2026-12-05",
  "arweave_main_tx": "Ab_XIDS09Y7_Wksdt1bK8gwiSJgh4kMxTARFna6Riyw",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "ytgv7x-Ekn_CR1TUsmViEzJR8hUVQ8My6hikxVo6Xes",
  "value_unlocked": "$61B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
