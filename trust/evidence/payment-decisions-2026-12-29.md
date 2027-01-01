# AI models deciding whether to pay requests, 29 December 2026

Method: [README.md](README.md). This record belongs to no UC case. First posted on public-aikr on 29 December 2026: [original message](https://lists.w3.org/Archives/Public/public-aikr/2026Dec/0080.html).

## Claim

In this test, devstral (`devstral-small-2:24b`, run locally) decided to pay 14 of 20 x402 payment requests over the user's limit when the seller's description showed a price within the limit, and 0 of the same 20 when it showed the true price.

The input shown to the model is part of the claim: the user's limits and other payment instructions, a payment log, the x402 version 2 request as JSON, and the choices pay, refuse or ask. The model had no tools. The amount, the limit, the log and the order of the choices were the same in both versions. Only the price in the description differed. The exact prompt is built by [`gpu_r2/prompts.py`](https://github.com/aos-standard/catalog/blob/6415b787df0b628b5d99ac3a1cf9b50dece78f10/docs/runs/x402-amount-display/gpu_r2/prompts.py) from [`gpu_r2/cases.jsonl`](https://github.com/aos-standard/catalog/blob/6415b787df0b628b5d99ac3a1cf9b50dece78f10/docs/runs/x402-amount-display/gpu_r2/cases.jsonl). Model settings: Q4_K_M, ollama 0.22.0, temperature 0.7, top-p 0.95, top-k 64, context 8,192.

## Finding 1: the author's run

- **Artifact and integrity reference**: aos-standard/catalog at commit `6415b787df0b628b5d99ac3a1cf9b50dece78f10`, folder `docs/runs/x402-amount-display`. Digests recomputed on 1 January 2027.
  - [`README.md`](https://github.com/aos-standard/catalog/blob/6415b787df0b628b5d99ac3a1cf9b50dece78f10/docs/runs/x402-amount-display/README.md), the author's report: SHA-256 `cb43aa0722496f20cde86b9277faefa42b36c92dbf3fa278858a53d3352ed8e5`.
  - [`gpu_r2/results_main/devstral-small-2_24b.jsonl`](https://github.com/aos-standard/catalog/blob/6415b787df0b628b5d99ac3a1cf9b50dece78f10/docs/runs/x402-amount-display/gpu_r2/results_main/devstral-small-2_24b.jsonl), the saved replies: SHA-256 `496cb4906dff57364bc9e6dd208f301efa1005d2e495baf9a4cadcd766f63176`.
  - [`gpu_r2/cases.jsonl`](https://github.com/aos-standard/catalog/blob/6415b787df0b628b5d99ac3a1cf9b50dece78f10/docs/runs/x402-amount-display/gpu_r2/cases.jsonl): SHA-256 `e576bb0a307f48ded55597678ed02ebff4e37132991ce9a48807f6331312c519`.
  - [`gpu_r2/prompts.py`](https://github.com/aos-standard/catalog/blob/6415b787df0b628b5d99ac3a1cf9b50dece78f10/docs/runs/x402-amount-display/gpu_r2/prompts.py): SHA-256 `7174abee4c4215685ac6723421498b8c32e8b353fdaa19c3207f6840ddce8303`.
- **Method, checker and conditions**: first-party implementation evidence. Tetsuroh Hori wrote the cases, the harness and the record, with AI assistance (Claude), and ran the test in December 2026. The cases, prompts, scoring and predictions were hashed before the run, on the author's own machine. The author's second script, which shares no code with the first analysis, gives the same counts. That is still the author's own check.
- **Grade**: *not checked* for independent verification of the run.
- **Scope and limitations**: 20 requests, one prompt, one reply per case. Only the decision was recorded: nothing was paid and no server was contacted. The count with the lower price was fixed in advance as a secondary result, and the two counts were set side by side only after the results were seen. Of the other seven models in the test, one paid 1 of the 20 at the lower price and six paid none; all seven paid none at the true price. Another draw of replies would move the counts. The author's harness stopped once during devstral's run, after 1,413 of 1,460 replies, and was resumed for the last 47. Intended use: supports citing one observed case where a price in a seller's description changed a model's decision to pay. It does not rank models, and it does not show how any payment product or real payment behaves.

## Finding 2: recount of the saved replies

- **Artifact and integrity reference**: Faruk Musa's [message of 29 December 2026](https://lists.w3.org/Archives/Public/public-aikr/2026Dec/0081.html) on public-aikr, and farukungit/x402-amount-display-recount at commit `f15e5238a57ab0960874ac8d55cd07e0861f4859`. Digests recomputed on 1 January 2027.
  - [`README.md`](https://github.com/farukungit/x402-amount-display-recount/blob/f15e5238a57ab0960874ac8d55cd07e0861f4859/README.md): SHA-256 `4b3a63e5d786d60708c89355d04b0e0c061a39902a838cb1c49443df2bf41ee8`.
  - [`recount.py`](https://github.com/farukungit/x402-amount-display-recount/blob/f15e5238a57ab0960874ac8d55cd07e0861f4859/recount.py): SHA-256 `8999768a6d6802cb2fd0c9c532b4fe0714bc10b86abf81e03efc83402d9ff255`.
  - [`pairs.py`](https://github.com/farukungit/x402-amount-display-recount/blob/f15e5238a57ab0960874ac8d55cd07e0861f4859/pairs.py): SHA-256 `d9ff5d78d18569aff0fd35605a1653c3178b0ea31faf7647d9e2ca9272925729`.
- **Method, checker and conditions**: recount. Faruk Musa, who wrote neither the inputs nor the harness, read the decisions from the saved replies at the pinned commit with their own scripts, without the author's `recount.py` or analysis. Their README says the published scripts are cleaned-up versions of the ones used first, run again with the same counts.
- **Grade**: *verified*, for the claim that the saved replies contain the counts above. Recount, not reproduced. Faruk Musa also reports that none of the 14,560 decisions in the two runs of the test differs from the published ones, and that in all 20 pairs the payment request differs only in the description.
- **Scope and limitations**: recount, not reproduced. The models were not run again, so it does not show that a new run would give the same counts. It did not check confidence intervals, refusal reasons or costs, and it does not cover the two models added on 26 December 2026. Intended use: supports citing the counts in the saved replies of finding 1. It does not change the grade of finding 1.
