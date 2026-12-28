# Context Optimization and Benchmark Guide

Canonical specification sections 10 and 13 define policies, formulas and evidence requirements. Do not invent results.

## Paired benchmark contract

- E0 full, E1 balanced, E2 compact, E3 minimal; test commit and PR tasks separately.
- Capture one immutable Git Snapshot per paired comparison. Reuse the same source for every policy. Keep system/task rules, provider/model, parameters, template, convention, reason, output cap and measurement method constant.
- Apply identical basic security masking to all arms. Disable enhanced safe-mode file/line restrictions uniformly for the controlled optimization comparison so the baseline is not pre-truncated. Keep hard safety/model bounds. Compare enhanced safety on/off separately with synthetic/public inputs.
- Disable cache and automatic re-generation/retry; record actual request attempts and failures. Full must fit the comparison budget; if it does not, mark that case invalid or report as a separate stress experiment. Never relabel a clipped baseline as full.
- Separate measured API usage from local TokenEstimator estimates. Preserve missing values; report paired input and total reduction only where both actual values exist.
- Count output tokens, API/full latency, format compliance, context coverage (human reference facts), factual accuracy, unsupported claims, exclusions, and safety behavior.
- Record snapshot hash, run configuration, model/adapter version, prompt version, policy, repeat index, and call counts. Separate quality ratings from token counts. If repeated trials are approved, control ordering and record seed/repetition.
- Benchmark offline mocks before any live run. Require an explicit maximum request count and authorized safe fixture. Normal API 1-call rule still applies to normal CLI, not the separately invoked benchmark runner.
- Save safe aggregate metrics and reviewed output examples, not raw private diff or secrets. Clearly label any example tables as synthetic.

## Quality evaluation

Before generating results, establish a checklist of observable change facts and important changes. Review each redacted draft without assuming generated claims are correct; mark unsupported test-pass claims as failures. Predefine quality thresholds and report if token reduction sacrifices coverage. Never conclude minimal is superior on token count alone.
