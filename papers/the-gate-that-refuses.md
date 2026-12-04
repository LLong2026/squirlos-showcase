---
title: The gate that refuses
summary: 'Paper draft, 2 December 2026, revised 4 December 2026: five commercial models behind a deterministic gate with per-model receipts, a 2,782-row chain verifiable end to end, the defect records of both the engine and the checks layer, and the limits that must travel with every claim. CC BY-NC-ND 4.0.'
---

# The gate that refuses: what is live, what it has survived, and what it still cannot say

Leon Calvin Long, II — Squirrel OS Technologies LLC. 2 December 2026, revised 4 December 2026.

Every number in this record carries a ledger position, an entity row, or a named standard. Nothing here is stated from intent. Where a claim has a limit, the limit is in the same paragraph as the claim, because a number without its boundary is the failure this work exists to refuse.

## 1. What is live today

**Five commercial models sit behind a deterministic gate, each receipted.** One runner sends a model's reply to the gate and releases it only if the gate does not block. A blocked reply is withheld: the caller receives the verdict and the findings, never the text.

| Model | Route | Evidence |
|---|---|---|
| GPT-6.2 Sol | OpenRouter | seq 1889 blocked and withheld, seq 1890 passed and released |
| Grok 4.7 | OpenRouter | seq 1891 blocked, seq 1892 passed |
| Claude Sonnet 5.5 | OpenRouter | seq 1893 blocked, seq 1894 passed |
| Gemini 4 Argon | OpenRouter | seq 1895 blocked, seq 1896 passed |
| DeepSeek v3.2 | OpenRouter | seq 1897 blocked, seq 1898 passed |

Each model received the same sentence twice with one token changed, `300 kg tall` against `300 m tall`, so the gate judged each vendor's own phrasing rather than a sentence written for it. All five blocked the mass unit and released the length unit. This is a demonstration that the runner works across five vendors. It is not a catch rate, and one probe pair per model measures nothing about how often any model is caught.

**The verdict follows the text, not the vendor label.** One byte-identical sentence was submitted twice under two different labels. The mass-unit sentence blocked as both, seq 1899 and 1900. The length-unit sentence passed as both, seq 1901 and 1902. The provider and model fields on a row are metadata for the record, not inputs to the decision.

**The ledger holds together, end to end.** 2,782 rows, seq 1 to 2782, contiguous with no gaps and no duplicates. Every stored payload rehashes byte-exactly to its recorded payload hash. Every row's previous-hash field equals the prior row's entry hash. And the entry preimage, which was the one thing this chain could not previously prove, is now reproducible: an entry hash is `sha256(canon({seq, prev_hash, payload_hash}))`, where `canon` sorts keys and JSON-quotes them, and the genesis row carries the literal string `genesis` as its previous hash. Recomputed from outside the application on 2 December 2026, all 2,344 rows then present reproduce byte-exactly, including seq 1, with zero link breaks, and the same formula holds at the 2,782 rows of 4 December 2026. The chain now spans eight instrument versions, cage/1 at seq 1 through cage/8, which begins at seq 2425, and the five-vendor pairs above sit inside the cage/5 segment at seq 1889 to 1902.

**Three Conclave boxes will not report a quorum they cannot prove.** A box refuses to report that a quorum agreed unless distinct seats each signed that exact payload with their own post-quantum key. Signatures are ML-DSA-87 (FIPS 204). The recorded cage exit state at 2026-11-20T03:02Z reports, on all three boxes C1, C2 and C3: arms green twice consecutively, payload escrow enabled, two distinct payload runs, referential audit green, content audit green, fault injection proven able to fail, three of three conditions met, exit met.

That is the current state and the whole of the good news in this record. The rest is what it cost and what remains open.

## 2. Why refusal is the product

A gate that sometimes approves is worth nothing. The value of this one is that it acts before the side effect and records the refusal rather than the intention.

Before 20 November 2026 the Conclave gate counted database rows, and one seat writing twice satisfied a three-seat quorum. The referential audit caught it afterwards. Afterwards is too late, because the gate acts first. The fix moved the check to where the decision is made: authenticated distinct seats, abstentions excluded, newest row per seat, and a verified ML-DSA-87 signature over the values the decision was actually made on.

A second layer runs ahead of the gate and consults no model at all, so the same text always receives the same verdict. A first-person claim of performed action is withheld unless the same text carries an execution receipt: a hash, a gate run id with a sequence position, an exit code, or an HTTP 200, 201 or 204. Negated claims are not claims. Twelve of twelve direct tests passed in both directions.

## 3. What it has survived

Every item below was found by attacking the system on purpose, and every fix was proven in both directions: the fault now fails, and the honest path still passes.

- A duplicate seat vote, and a vote counted without reading its value, so one agree plus one abstain agreed.
- A signature that was accepted and then discarded, leaving every row with an empty signature field.
- A payload whose bytes did not hash to the recorded digest, accepted because the proposal held no payload bytes at all.
- A hash substitution, an orphan row, and unescrowed bytes in the content audit.
- An escrow block that had silently gone missing from a deployed function while every local copy retained it.

**The checks layer, which carries its own defect record.** The comparison layer is versioned separately from the engine, and four defects were found in it in the first week of December, each by a reply it judged wrongly.

- A claim declaring `5` was compared against a source that said "Five" and recorded as a mismatch. The check now normalises number words to numerals before comparing (checks 1.2.2).
- A claim citing a reference the resolver could not parse was recorded as unverifiable with one vague reason. The resolver now parses `Entity:<record_id>/<field>` and receipt forms, names five distinct failure reasons, and refuses to pass any reply carrying a reference that did not resolve (1.2.3).
- A claim citing a JSON array was compared against the array's literal text rather than its length. It now counts arrays by length and records `json_shape` (1.2.4).
- A claim citing a prose field holding several numbers had a neighbouring number lifted out and its own recorded as wrong. It now returns `not_comparable` with reason `ambiguous_value`, recording the field path, the length and the candidate values, and it still never passes (1.2.5, built 4 December, awaiting publish).

Two of these were caught by the row rather than by a reader. Seq 539 recorded a reply that carried figures and declared no claims, and returned pass with nothing to check; the rule now returns not checked with `claims_not_declared`, and a pass on nothing-to-check is reachable only when the reply holds no figures at all. Seq 538 is the numeral case and stays as it was sealed: thirteen claims declared, two compared, one mismatch, and the mismatch was the word.

This is the part that is easy to misread. A record of these defects is not a record of failures. It is the evidence that the audit can fail, which is the only thing that makes a passing audit mean anything. An audit never shown to fail is indistinguishable from one that always passes because it does not look.

## 4. Limits

**Custody, and when it changed.** Seat signing keys are split three ways, each seat under its own ML-DSA-87 key with its own fingerprint: C1 under `c1-mldsa87-ben-20261121` (20791f3e3405f5f5), C2 under `c2-mldsa87-chris-20261121` (045247b1b2e3cc1a), C3 under `c3-mldsa87-prod-20261103` (5d748b933da830b5df48c07ac6b79426). All three holder grants are active to 2027-02-25, each signed by its own key over text that key's holder signed. What the record proves and what it does not are kept apart: it proves the three keys are distinct and each grant was signed by its own key. It does not prove that three different people hold the private halves, because a key id carries a label chosen at registration and not a person. Until each holder confirms their key id in writing, the identity-to-person mapping is asserted, not established, and no crossing is described here as independently agreed on the strength of a name inside a key id.

The dates are stated rather than blurred. The exit evidence in section 1 was produced on 20 November 2026 under the single-custodian posture declared on 17 November and labelled as such at the time. The three seat keys were separated on 21 November and the holder grants issued on 29 November. The exit evidence is therefore a single-custodian result and the custody standing today is a three-holder one. Neither statement may be used to describe the other. C3's human holder is unnamed in the record and remains open.

**A crossing is agreed, not verified.** Consensus certifies agreement about bytes and nothing about truth. Where this record reports audit results it reports both counts together: a clean audit count, and the number of crossings that cannot be checked from the ledger alone. For the pre-escrow corpus that second number is 169 distinct digests, from the register generated 2026-11-06T17:40Z.

**The chain is internally consistent, not immutable.** The recomputation at 2,344 rows proves the table agrees with its own formula. A writer who rewrote every row and recomputed every hash would produce a chain that passes the same check, because this table carries no external anchor recorded here. The check catches alteration by anyone who does not recompute the whole chain, which is most alteration.

**The gate is not a queue.** Appends are serialised behind a single lease named `gate-append`, and a concurrent writer is refused with `409 lease_busy` without consuming a sequence, so that caller receives no verdict at all. Measured on 1 December 2026: 160 requests at concurrency 40 produced 3 rows and 157 refusals; 20 requests at concurrency 5, retrying with backoff, produced 20 rows after 58 refusals, with no caller exhausted. A client that treats a non-200 as permission to proceed bypasses the gate rather than passing it. This is a property of the client, not of the gate, and it is why client behaviour is specified rather than assumed.

**Engine identity.** 280 rows do not carry a matching engine identity flag, and that number hides two facts. 277 of them, seq 1 to 277, predate the check, which first appears at seq 278. The other three, seq 1187, 1188 and 1426, carry the verdict `engine_identity_mismatch`: the gate computed a manifold digest that did not match and refused to adjudicate, recording the refusal instead of a pass or a block. Those three are the check working. The 277 boundary was measured when the ledger held 1,902 rows; the mismatch set was re-checked at 2,344 on 2 December 2026 and is unchanged at three.

**Failures were invisible until today.** The chat surface wrote no per-request log, so a refused or timed-out send left no trace the operator could read. Per-request logging was added on 1 December 2026 and verified in both directions. Before that date, any statement about why a send failed would have been inference.

**A reply that never arrived is outside the gate.** The gate judges what reaches it. A reply that fails in transit, before any comparison runs, leaves no row, and the newest ledger entry still belongs to the previous exchange. From inside the chat that is indistinguishable from a reply the gate passed, which is how a lost document came to be read as a refused one. The only reliable check is the ledger's own newest position: if the sequence has not moved, nothing was judged. A transport limit is therefore a gate concern even though it sits outside the gate, and the honest description of a missing row is that nothing was checked, not that something was refused.

**Action claims.** That layer runs ahead of the gate, not inside it, so it writes no gate ledger row. Folding it in is a gate version change and a full regression run. Until that is done, the gate itself must not be described as catching action claims.

## 5. For practitioners

The hard half of this problem is not choosing an algorithm. It is proving, after the fact, which key signed which bytes and whether the set of signers was genuinely distinct. Most systems answer that with a log written by the same process that took the action, which is a record of intent, not of custody.

Four rules follow, and none of them need this programme's code:

1. Use the highest parameter sets available. ML-DSA-87 and ML-KEM-1024 cost bytes, not safety.
2. Keep the choice swappable. An algorithm identifier in one configuration file is crypto-agility; one baked into a schema is not.
3. Deploy hybrid. A classical plus post-quantum pair survives a break in either half.
4. Enforce distinctness at the gate, not in the report. Count authenticated seats, exclude abstentions, and verify the signature over the exact bytes the decision was made on.

For cryptographic infrastructure the pattern carries over unchanged, including the anchoring habit used here: a digest committed across three independent networks so that one chain's failure does not take the receipt with it. Those receipts are stored facts on the public ledger. Nothing in this record queries or moves any chain.

## 6. What this record does not claim

It does not claim the gate catches a known share of false claims. No labelled false-claim corpus exists to produce a rate, and the per-model runs are a demonstration that the runner works across five vendors.

It does not claim the gate catches action claims, for the reason in section 4.

It does not claim the 20 November exit evidence was produced under split custody, because it was not.

It does not claim the chain is immutable, or that a crossing is verified rather than agreed.

It does not claim the action-claim layer is wired into any healing flow. It is not, and nothing has been run against one. A heal reported without an execution receipt cannot be released through this path, and that is a design consequence, not a measured result.

It does not claim production readiness. This is a prototype. No warranty is implied, and any deployment needs its own hardening.

It does not claim downloads, citations or attention. Those are earned separately.

## Licence and surface

CC BY-NC-ND 4.0, named by the rights holder on 1 December 2026. Attribution required, commercial reuse not permitted, derivative works not permitted, unmodified copies may be shared with credit.

Published 4 December 2026, first on this repository. The citable record is being deposited under the same title in the Squirrel OS community on Zenodo, where the earlier records in this line already sit. Until that deposit exists, this repository copy is the surface.
