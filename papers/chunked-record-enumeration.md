---
title: 'Chunked record enumeration: how an agent checks a record byte for byte'
status: published
doi: 10.5281/zenodo.24888079
summary: 'Published 7 December 2026, DOI 10.5281/zenodo.24888079. The procedure an agent runs to check a chunked record against a digest committed before the transfer, the fail-closed rules around it, the receipt and route log it must write, and the nine controls that found a defect in the checker on its first run. CC BY-NC-ND 4.0.'
---

# Chunked record enumeration: how an agent checks a record byte for byte

Leon Calvin Long, II — Squirrel OS Technologies LLC. 5 December 2026.

## 1. Scope

An agent cannot see a record. What it can do is run an enumeration over bytes it is given and write down what the run returned. This note records that enumeration: the construction it follows, the order of the steps, the rules that make a failure fail, the receipt a run must leave behind, and the limits that remain after a pass.

It is a companion to *The other side of tokenization, part two: what the hash could always do* (DOI 10.5281/zenodo.24758447), which established the transport path. This note adds the procedure an outside party or an agent follows to reproduce the receiving side's verdict, and it records what happened when that procedure was implemented and controlled on the day it was written.

Nothing here claims the construction. Verified chunked transfer is prior art in BitTorrent, rsync, IPFS and HTTP `Content-MD5`, as part two already states.

## 2. The construction, as published

* An artifact is split into **500 KB pieces of raw bytes**.

* Each piece is base64 encoded for transport.

* Pieces are reassembled **by piece index, not by arrival order**, so arrival order cannot affect the result.

* The receiving side computes **SHA-256 over the reassembled bytes** and compares it to the digest the sender committed to **before the transfer began**.

* Three verdicts are possible: `DIGEST VERIFIED`, `DIGEST MISMATCH`, `REFUSED INCOMPLETE`.

* The sender's opinion is never consulted, and no checksum supplied at the end of a transfer is accepted.

## 3. The enumeration, in order

1. Read the **committed digest and the declared piece count** from the record before any bytes move. If either is absent, stop: completeness cannot be claimed later by any amount of work.
2. Enumerate indices `0` to `n-1` from the manifest, never from the order pieces arrive in.
3. Refuse on any index outside the declared range, on any duplicate index whose bytes disagree with the first copy, and on any piece that fails base64 decoding.
4. Reassemble in index order over the raw bytes.
5. Compute SHA-256 over the reassembled bytes.
6. Compare to the committed digest and emit exactly one of the three verdicts.
7. Write the receipt. A conclusion stated before the receipt exists is a claim about a check that has not run.

## 4. Fail-closed rules

* **A missing piece is `REFUSED INCOMPLETE` naming the absent index.** Never a pass over the pieces that did arrive. A verdict computed over a subset is a verdict about a different artifact.

* **An unparseable manifest, index or digest fails.** It does not pass as "nothing to check." A checker that cannot parse and reports success has produced a receipt that is accurate field by field and false as a whole.

* **A piece count that was never committed means completeness cannot be claimed**, and the receipt says so in the same line as the verdict. Per-piece digests prove each byte shown is consistent with itself; they say nothing about bytes never shown.

* **The verdict travels in the name of the record.** A verified transfer is retained as a deliverable, a failed one is retained under a name marking it rejected, a refused one retains nothing.

## 5. The receipt and the route log

A run that writes no receipt did not happen. Each run writes `run_id`, `construction_version`, `artifact_id`, `piece_size`, `piece_count`, `committed_digest`, `recomputed_digest`, `absent_indices`, `verdict`, `detail`, `byte_identical_to_original`, `started_at`, `completed_at`, and, where the record is anchored, `network`, `txid` and `block_height`. The recomputed digest is recorded even when it mismatches, because the value the run produced is evidence in itself.

An optional receipt log appends one JSON line per run. This is the route log: it accumulates without a database, survives the conversation that produced it, and lets a later reader point at a run rather than at a conclusion.

## 6. The controls, and the defect they found

The checker was implemented and controlled on 5 December 2026. Both directions were run: an honest record must pass, and every designed fault must fail with the verdict the construction requires rather than a generic error.

| Control                                        | Verdict                                  | Exit |
| ---------------------------------------------- | ---------------------------------------- | ---- |
| honest record, pieces written in arrival order | `DIGEST VERIFIED`                        | 0    |
| honest record, pieces written in reverse order | `DIGEST VERIFIED`                        | 0    |
| one bit flipped in piece 3                     | `DIGEST MISMATCH`                        | 1    |
| one piece withheld                             | `REFUSED INCOMPLETE`, absent index named | 2    |
| manifest is not JSON                           | `REFUSED INPUT`                          | 3    |
| manifest carries no piece count                | `REFUSED INPUT`                          | 3    |
| piece index outside the declared range         | `REFUSED INPUT`                          | 3    |
| piece is not valid base64                      | `REFUSED INPUT`                          | 3    |

The ninth control is not a record but the log: after every run the receipt log must hold exactly one line, and the last line must carry the verdict of the run that just finished. A log that silently drops a run is a log that can be made to look clean.

The first run failed one control, and the failure is the part worth publishing. The withheld-piece case exited with the correct code but stamped the receipt `REFUSED INPUT` instead of `REFUSED INCOMPLETE`. The exit code said one thing and the record said another: precisely the class of failure this procedure exists to prevent. It was caught by the control rather than by a reader. The verdict stamp was corrected and all controls re-run, after which the packaged form of the checker passed nine of nine, the ninth being a check that the route log holds exactly one line per run.

A record of that defect is not a record of failure. It is the evidence that the check can fail, which is the only thing that makes a pass mean anything.

## 7. Limits

* **Presence is shape; the digest comparison is the comparison.** A transaction identifier proves some bytes were committed to a chain. It does not prove the file on disk is those bytes. The digest has to travel with the record for the two to be joined.

* **Completeness depends on what was committed first.** If the piece count or a root over the pieces was not committed before the transfer, a clean enumeration still cannot rule out a piece that was never shown.

* **A wholesale rewrite passes its own check.** A writer who recomputes every hash produces a record that enumerates clean, so anyone who checks it needs one link the operator does not control before the enumeration means anything to them. This is the limit stated in *The gate that refuses* (DOI 10.5281/zenodo.24846399).

* **A lossy canonicalization layer makes the enumeration exact about a lossy artifact.** If the construction drops or reorders anything between the original expression and the bytes, byte accuracy is being checked one layer below the error.

## 8. Where the checker lives

The enumeration is code, not prose: a prompt can describe a check, only code can run one. This note is therefore written to be **built from rather than distributed**. An implementer needs nothing beyond this page. The construction, the order of steps, the fail-closed rules, the receipt fields and every pass criterion are here, and an implementation that does not reproduce the table above in both directions, honest records passing and designed faults failing with their own verdicts, is not an implementation of this note.

No copy of any particular checker is part of this record. A distributed binary moves trust to whoever supplied it, and asks a reader to run code they did not write against bytes they cannot inspect. A specification a reader implements, and then proves with its own controls before trusting a pass, keeps the trust where it belongs: with the computation over the bytes the reader actually holds. The reference implementation used to produce the table above was built this way and runs with no network, no credentials and no model call.

## Related records

* *The other side of tokenization, part two: what the hash could always do* — DOI 10.5281/zenodo.24758447. The transport construction, the ten transport cases and the defect its own harness found.

* *The gate that refuses: what is live, what it has survived, and what it still cannot say* — DOI 10.5281/zenodo.24846399. The chain-consistency limit.

* *The other side of tokenization* — DOI 10.5281/zenodo.24756791. The series this note belongs to.

Published 7 December 2026 on Zenodo: DOI https://doi.org/10.5281/zenodo.24888079, open access. A copy is also kept in this repository at papers/chunked-record-enumeration.md.
