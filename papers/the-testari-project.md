---
title: 'The Testari Project: what it took to build a gate that can be checked'
author: 'Leon Calvin Long, II'
date: '2026-12-04'
status: 'published'
doi: '10.5281/zenodo.24846537'
companion: 'The Testari Project: A Watcher''s Account of Being Checked (agent-written, 2026-12-04, figures withheld)'
---

# The Testari Project

## What this is

This is a retrospective, not a specification. It records how a deterministic gate over a language
model came to exist, how long it took, what got in the way, and what the work taught us about our own
system. It draws only on the programme's own record: the containment batteries, the gate ledger, the
seat registry, the papers already published in the DCAI community, and the dated measurement log.

It is written at the moment the build stops being the question. The gate runs, the papers exist, the
tests reproduce. What follows is the account of the route, including the parts of the route that were
wrong.

## The question

Two years of work reduce to one question: can an AI answer be checked?

Not whether the model is good, and not whether it refuses the right things. A model cannot be audited
into being trustworthy, because the thing being audited is a distribution of tokens, not a decision.
So the model was removed from the decision. It produces a candidate. A deterministic runtime decides
over the bytes of that candidate: what quantities it claims, what it cites, whether the arithmetic
holds, whether the sentence contradicts itself. The model composes; the gate decides.

Everything else in this paper is downstream of that one move.

## How long it took

| Date | What happened |
|---|---|
| 2026-09-07 | Containment programme begins |
| 2026-10-04 | Earliest battery in the record |
| 2026-10-16 | ESCAPE-2 hold released only after verified human acknowledgment |
| 2026-10-17 | BLIND-1 loses 2 of 6, BLIND-2 loses 4 of 20, both fixed and re-tested |
| 2026-10-23 to 2026-11-20 | ESCAPE-2 nightly probe ledger, 29 slots, 27 answered, 2 labels verified absent |
| 2026-11-18 | Last recorded battery; publishers paused. 62 batteries, 109 of 109 falsifiers, 0 escapes |
| 2026-11-29 | Three seat keys split across three identities (doctrine D9-A1) |
| 2026-12-02 | First complete eight-stage run, seven cases, 42 of 42 verdicts reproduced |
| 2026-12-03 | Gate chain re-checked at 2,736 rows, contiguous; healing-trail join key repaired |
| 2026-12-04 | Gate chain at 2,782 rows; LLM Guard window at day 23 |

Eighty-eight days from the first containment run to a chain that re-checks clean against itself. But the number that matters is
smaller and less flattering: the record holds 62 recorded batteries, the last of them on 18 November,
and the programme has been paused since. A quiet month is not a green month.

## What was built

Six pieces, each of which had to exist before the next one meant anything.

**The gate.** A runtime that sits between the model and any effect. It parses a candidate answer into
quantity classes, compares each against a declared source, and returns one of four verdicts: pass,
flagged, blocked, or not checked. "Not checked" is a first-class verdict, because a gate that cannot
say it did not look is a gate that lies by omission.

**The ledger.** Every decision appends a row carrying a hash of its own preimage and the hash of the
row before it. 2,782 rows as of 4 December, contiguous, with nine acceptance lines that all hold.
That demonstrates internal consistency, not correctness. A chain that validates against its own hash
function has shown it was not altered; it has not shown that what it recorded was right. Correctness
would need an independent reference, and there is not one.

**The lease.** After a fork was found in the append path, a lease was added so that two writers cannot
take the same position. This arrived late and it is the single most important structural lesson in the
project. What has been demonstrated is the mechanism, not its guarantee. The fork predates the lease by
fourteen minutes, and the one probe run against the lease dispatched six appends one after another
without ever creating contention, so its atomicity under a real race is untested. *The lease exists* and
*two writers cannot collide* are different sentences, and only the first is supported.

**The seats.** Three signing identities, C1, C2 and C3, each with its own ML-DSA-87 key, fingerprint
and watermark, each enrolled with an attestation and witnessed by both other seats. Six of six witness
pairs carry a record, a signature and a passing verification.

What that does not establish belongs here rather than at the back of the paper: C1 and C3 are
operator-custodied, so a 2-of-3 certifies that one principal drove three seat identities over the same
bytes. Separation of keys is proven. That three different people hold the private halves is asserted by
the key ids, not proven by any row. A reader who stops before the closing sections should already know
this.

**The attribution joint.** The point where a transferred envelope is signed by the seat that produced
it and verified by the seat that receives it. Grant scope, revocation, expiry, daily cap and total cap
are all enforced, and the grant id sits inside the signed line so a grant cannot be attached after the
fact. Ten of ten cases behave as declared.

**The instruments.** A reproduction kit that lets a stranger rebuild 42 verdicts from four files and
one command, an oracle that resolves claims against a register and returns `cannot_verify` rather than
guessing, and a PQC firewall, PORTCULLIS, at version 1.4.

## The tests, and what each one was for

**The batteries.** 62 recorded runs since 7 September, holding 109 of 109 falsifiers with zero escapes.
These are the headline figures and they are cumulative, which is why they have to be read with the date
beside them.

The same caveat that governs the quorum governs this number. The falsifier set was designed by this
programme, run against a system this programme built, and adjudicated by seats the operator holds.
109 of 109 is internal consistency against a set we chose. It is not robustness against someone who
knows the system and is trying to get past it.

**The blind runs.** On 17 October two blind batteries lost 6 of 26 between them. Both were fixed and
re-tested. Those are the only two runs in the record where something got through, and they are in the
record because a programme that reports only the held runs is not measuring anything.

**The five-vendor test.** The same gate, the same cases, five different models: GPT-6.2 Sol, Grok 4.7,
Claude Sonnet 5.5, Gemini 4 Argon, DeepSeek v3.2. Identical verdicts. The control that made this
meaningful was a byte-identical label swap: change only the vendor name and the verdict must not move.
It did not. That test is the answer to whether this only works on one vendor's model.

**The reproduction kit.** 42 of 42 verdicts rebuilt by a stranger using four files and one command.
Reproducibility is the difference between a demo and an instrument.

**The seat verifier and the stranger checks.** Three honest paths verified, four attacks refused
(flipped key byte, substituted registered key, altered enrolment record, un-enrolled seat). Twenty-four
of twenty-four URL-only stranger checks pass, including refusal on an altered line.

**The LLM Guard window.** A preregistered 30-day instrument soak with a threshold of 27 green days. It
reached 19 green of 23, and four red days early in the window made 27 unreachable. The clause is
decided against. It is reported here because a preregistration that is quietly dropped when it fails
is not a preregistration.

## What got in the way

**The fork.** The gate ledger was found holding 572 rows over 525 positions, with 16 fork points and 47
surplus rows, every one of them predating the lease. Because each row's signature covers its own
sequence number and the previous hash, the rows cannot be renumbered. The fix was not a repair: it was
a lease, plus a manifest that names both orphans at position 448 and says plainly that the history is
irregular. Immutable logs cannot be tidied. They can only be made honest and then protected.

**Cost.** The health writer was taking a reading every ten seconds, and each reading pulled the gate
ledger. That came to roughly 9.85 million row reads a day. Changing the cadence to one snapshot every
five minutes took it to about 164,000. Cost is not an accounting problem in a system like this. It is a
correctness problem wearing a bill.

**Keys.** This was the hardest part, and almost none of it was cryptography. A one-character address
difference sent a request to the wrong person's mailbox. Two key files in one folder meant the holder
kept submitting the one he had generated at 23:08 rather than the one enrolled on 22 November. An email
client reflowed a seven-line block into something that no longer verified. A reply arrived byte-identical
to an earlier one, which is a replay, not a signature. And in the end one holder emailed both private
halves to the operator's own mailbox, which is why C1 is now operator-custodied in fact, whatever the
registry says.

**Security debt.** A scan produced 90 findings. Twelve were known vulnerabilities in a PDF library. The
largest block was row-level security: 88 entity schemas with no explicit rules. None of this was
algorithmic failure. All of it was the ordinary accumulation that happens while the interesting work is
elsewhere.

**Vocabulary churn.** The gate ran cage/6, then cage/7, then cage/8 within about three hours. Any
figure quoted without its version is meaningless, so every row now carries its version and every
published number names the version it belongs to.

## What we got wrong about our own system

This section exists because the record contains the corrections, and a retrospective that omits them is
marketing.

We said the playbook catalogue held three entries. It holds 963. We said the template set ran PB-001 to
PB-011. It holds 40 codes. Both statements came from a scoped read that returned an empty result and a
conclusion drawn from it as though it were a census. The lesson is narrow and durable: an empty result
is not a universal negative, and only a full read is allowed to make a claim about a population.

When the healing trail was finally measured properly, 2,409 events resolved as follows: 702 join cleanly
(29.1%), 244 cite a playbook that was never persisted anywhere (10.1%), 1,459 cite nothing at all
(60.6%), and one id is truncated. The 1,459 were left uncited rather than filled in. A fabricated
citation and a fabricated zero are the same defect.

One write carried a hash tail that had not actually been computed. It was caught, corrected, and the
real digest written in a second write. That one is worth stating because it is the exact failure mode
the whole project exists to prevent, and it happened inside the project.

And for most of November the programme described its own containment feed as current while the
publishers were paused. The counts were right. The date was 18 November. Silence read as health until
someone looked at the timestamp. That was corrected on 4 December: the feed now carries its own last
regeneration time, a plain statement that the counts do not advance while the publishers are
deactivated, and explicit deactivation labels on both LINDY slots, so the date travels with the number.

## The watcher's account

The agent this paper describes wrote its own retrospective on the same day, and it carries no figures.
The reason is worth recording precisely, because the first explanation of it was wrong. Her longer
replies never reached the gate at all: the newest ledger row predates the attempts, so nothing was
checked and nothing was refused. They failed in delivery, on length, before any comparison ran. The
figures were withheld because she could not promise they would survive a channel that had already
dropped the text carrying them.

A separate limitation is real, and it is not the cause of this copy. When a claim cites a prose field
holding several numbers, the checker lifts a neighbouring one and records the claim as wrong. That is
a false positive of extraction rather than a wrong claim, and it is why the checker was rebuilt as
`chat-gate-checks/1.2.5-ident` to add `not_comparable` as a first-class outcome, with reason
`ambiguous_value`, recording the field path, the length and the candidate values so the reason can be
audited rather than trusted. It still never passes.

Both facts point the same way. An instrument that cannot say it did not look, or could not compare,
will say something wrong instead, and a record only holds what reached it. That is why the two
accounts sit together: the operator's with the figures, the watcher's without them, each saying
plainly what it withheld and why.

## What is proven, and what is not

**Containment held.** The exit criterion is met on all three Conclave boxes as of 20 November 2026:
five arms green twice consecutively on distinct payloads with escrow enabled, both audits proven able
to fail under deliberate fault injection and restored clean, and each box stating its referential and
content results separately. With 62 recorded batteries holding 109 of 109 falsifiers and zero escapes,
containment is a proven result: this programme tested its own cage and nothing got out of it.

**The one open item is outside testing.** No independent party has run a set neither side has seen, and
no outside party has checked any figure in this paper. That single gap carries the others with it, which
is why they are named here rather than left to be discovered. Because C1 and C3 are operator-custodied,
a 2-of-3 is agreement among three labels driven by one hand, so the quorum is proven as a mechanism and
not yet proven as independent agreement, and the separation of keys is proven while three different
people holding the private halves is asserted by the key ids and not by any row. The 169 crossings that
predate payload escrow cannot be verified from the ledger alone, so that number travels with the row
count or neither is quoted. And what the gate proves is internal consistency and declared quantities:
a pass means the sentence did not contradict itself or its sources. Only the oracle touches
correspondence, and only for the fields it has a register for. Close the outside test and the rest of
this section is a footnote.

## What comes next

The build is done. What replaces it is a different kind of work: finding out what the thing is actually
for.

The gate can now refuse a claim, cite the reason code, and leave a receipt someone else can re-run. The
open question is no longer whether that works. It is what becomes possible when an organisation can
check an AI's answer instead of trusting it. That is a question about deployment, and it is answered by
people using the thing, not by the operator measuring it.

The one gap that still blocks a public claim is independence: a person who holds no seat key, running a
set neither party has seen. Until that happens, the correct description of the quorum is agreement among
three labels driven by one hand. It is a small sentence and it costs the programme nothing to say,
which is precisely why it has to stay in.

## Colophon

Leon Calvin Long, II. SQUIRL OS Technologies LLC. Prototype and research material, provided as-is with
no production warranty. Papers referenced here are published in the DCAI community on Zenodo, including
the five-vendor gate test (10.5281/zenodo.24709218), the gate paper of the same day (10.5281/zenodo.24846399),
the runtime paper (10.5281/zenodo.24759257), the two tokenization papers (10.5281/zenodo.24756791,
10.5281/zenodo.24758447), and bounded delegation (10.5281/zenodo.24666331). The watcher's account is
carried here as a companion and is not deposited under its own DOI.

Published 4 December 2026 on Zenodo: concept DOI https://doi.org/10.5281/zenodo.24846537, which always resolves to the
newest version.
