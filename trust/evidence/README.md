# Evidence method

Status: tentative draft for discussion by the Trust KR task force, agreed on [w3c-cg/aikr#51](https://github.com/w3c-cg/aikr/issues/51). Not a CG Report, and no consensus is implied.

This method records implementation evidence and independent verification the same way for every initiative. It is separate from the Mappings tab, which maps published specification texts only.

## Three states, recorded separately

1. **Specification coverage**: what a published specification text defines.
2. **Implementation evidence**: what an implementation shows, with its pins and its author.
3. **Independent verification**: a check by someone who wrote neither the inputs nor the implementation.

## One record per claim

Each verification finding is one record per claim, with five fields.

1. **Claim**: the specific claim being evaluated, stated as narrowly as the evidence supports. For a claim about how an AI system behaves, the input shown to the system (prompt, tools offered, settings) is part of the claim itself, not only a limitation.
2. **Artifact and integrity reference**: a resolvable pointer to the supporting artifact, pinned to a commit, tag or archived copy, with the SHA-256 digest of the exact bytes checked and the fetch date. When the artifact is a comment or message, pin that body, not the thread around it. A thread digest moves every time someone replies.
3. **Method, checker and conditions**: who ran the check, whether they are independent of the author, how, and under what conditions. The method names one type of verification, because each gives a different level of assurance:
   - *Record verification*: the record says what is claimed, and its digest matches the pinned bytes.
   - *Artifact verification*: the checker examined the pinned artifact itself against the claim, for example counting the vectors in a pinned file.
   - *Recount*: the checker recomputed the result from the author's saved outputs, with their own script, without running the system again.
   - *Rerun*: the checker ran the author's own tool again. An outside rerun of the author's tool confirms the run; it is not a second implementation.
   - *Independent reproduction*: the checker reached the result with an implementation written separately from the specification and inputs.

   Only a rerun or an independent reproduction runs anything again. Rerun and independent reproduction are the line [trustusecases.md](../trustusecases.md) draws between evidence levels 2 and 3. Where more than one type exists for one claim, record each as a separate finding.
4. **Grade**: one value from the fixed outcome set:
   - *verified*: the check ran and the artifact supports the claim.
   - *verification failed*: the check ran and the artifact does not support the claim.
   - *rejected: unresolvable record*: a pointer is given but cannot be resolved or pinned.
   - *not checked*: a record exists, but no check by someone independent of the author has run over an artifact.
   - *absent*: no claim or record has been made.
5. **Scope and limitations**: what the finding does not cover, in the same record as the grade. A known weakness in how the result was produced belongs here, not in a later footnote. Name the use or decision the finding is meant to support. A technically verified artifact does not by itself show that an organization is ready to rely on it for a consequential delegated action.

A "verified" grade missing its method (field 3) or its scope (field 5) is incomplete.

The grade set stays fixed. What kind of check stands behind a grade is said by the type in field 3 and the limits in field 5, not by a new grade. A recount by an independent checker that matches the saved outputs is *verified* for the claim that those outputs say what the record reports, with "recount, not reproduced" in fields 3 and 5. It is not evidence that the system would answer the same way again.

First-party evidence, where the checker is the author or works for the author, is recorded as implementation evidence. Its independent verification stays at *not checked* until a checker independent of the author checks the pin. An author recounting or rerunning their own results does not change that.

## Citing a finding

When citing a previous verification result, identify the claim that was checked and keep its basis and limitations attached. Don't quote the grade alone. Suggested form: *verified for [claim], on [basis], not covering [limits]*. For example: verified for the counts in the saved replies, on an independent recount, not covering a new run.

If the intended use falls outside the conditions the finding was made under, the original grade doesn't carry over, and a new evaluation may be needed.

## Where records live

Each case's evidence is one file in this folder, named for the case (for example [uc-05.md](uc-05.md)), and linked from that case in [trustusecases.md](../trustusecases.md). Each record in the file can then be cited by its own pointer and digest, with its limits attached. A record that belongs to no case is named for its subject and date, for example `payment-decisions-2026-12-29.md`, and listed under Other entries below.

A later check of the same claim, such as a recount or rerun by another participant, goes in the same file as a separate finding, naming its type of verification. It does not replace or regrade the earlier record. A first-party record keeps independent verification at *not checked* until such a finding exists.

## Worked example: UC-05 claim 2

The UC-05 record, posted on aikr#51 on 8 December 2026 by Brennan Zambo with Tetsuroh Hori's three corrections, is the reference example. Tetsuroh, as author of the reader run, confirmed the same day that it matches his record and that both digests recompute. The full record is in [uc-05.md](uc-05.md). In summary:

- **Claim**: identifier syntax, fingerprints and pairwise derivation under ATP (did:atp), against `test-vectors.json` (git blob `c42a2d50`): 11 vectors, 1 root, 2 path, 3 pairwise and 5 invalid.
- **Artifact and integrity reference**: two pins. The result comment carries both scores and the saltHex reason. The run-record README carries what the author had seen before v2. The README is the author's own record, so its digest shows the text hasn't changed, not that the result is right.
- **Method**: two findings kept separate. Tetsuroh's reader, written from the specification text alone (independent reproduction), and Brennan's check of the record, its digests and the vector count (record and artifact verification, not a re-run).
- **Grade**: verified, for the record and its pins.
- **Scope and limitations**: v1 scored 10/11 and v2 scored 11/11, and v2 was not fully blind. The grade does not cover DID resolution, DID Document verification, signatures or request binding.

## Other entries

- A first-party model-replay record from the Council of AI (aikr#51, 7 December 2026): bounded first-party implementation evidence, independent verification *not checked*. It can be filed in its own file with its two pins as posted.
- [AI models deciding whether to pay requests, 29 December 2026](payment-decisions-2026-12-29.md), a first-party record with an independent recount of its saved replies (public-aikr): the original stays *not checked*; the recount is a separate finding of type *recount*, not a reproduction.
