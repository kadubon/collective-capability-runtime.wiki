# Verified Growth (1.8.0)

The opt-in `verified_growth_v1` profile adds bounded preparation, verification and receiver-reuse planning to CCR's existing optimizer. Existing v1 configurations and signed results retain their original behavior.

```sh
python -m pip install 'collective-capability-runtime[optimizer]==1.8.0'
ccr optimizer growth-example --json
```

The offline command uses a temporary synthetic store and ephemeral signing keys. It executes formation through the workcell protocol, independent arithmetic checks, receiver transfer, two distinct service uses of one asset, training updates and a frozen comparison. It also executes legacy, immediate-output, verifier-investment and adverse-cost references. No provider is contacted.

## Evidence and planning boundaries

- Forecasts, authenticated observations, eligible service outcomes and improvement claims are separate.
- Distinct registered service delivery can earn credit; copying an artifact or multiplying its parents cannot.
- Transfer permission does not qualify a receiver. Source validity and independent transfer evidence are required.
- Pending reuse becomes censored at its fixed deadline, not successful or demonstrated failure.
- Withdrawal, quarantine, expiry and correction preserve history and block dependent future use. New revalidation requires evidence.
- The finite planner reserves complete bundles and cleanup, independently checks them, and creates only the immediate task. Unknown dispatch retains reservations and cannot be resent automatically.
- The initial checkpoint is empty. Joint capacity and causal/statistical improvement remain unresolved. Multiple signing keys do not establish independent errors.

The bounded domain is 64 actions, 128 registered bundles, 16 joint scenarios and eight sequential steps within at most 86,400 seconds. Truncated enumeration cannot prove global optimality or impossibility. The reoptimized permitted reuse alternative matches the candidate in the packaged null comparison.

## Canonical documentation

- [Growth accounting, allocation, receiver lifecycle and migration](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/verified-growth.md)
- [Pinned CAIT/VEK/ALT evidence interchange](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/verified-growth-interchange.md)
- [Validation and publication receipts](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/verified-growth-validation.md)
- [Legacy phase optimizer](Phase-Optimizer)

## Verified publication

[CCR 1.8.0](https://github.com/kadubon/collective-capability-runtime/releases/tag/v1.8.0) is published on [public PyPI](https://pypi.org/project/collective-capability-runtime/1.8.0/). PR #5 merged normally at `1591e88e3b05f9b5fb06b2d0c749aad8bc0909be`. CI passed across Python 3.10–3.14 and Linux/macOS/Windows, including disposable PostgreSQL. The release suite passed 270 tests with one non-applicable DSN skip, and its safety statement gate reached 91.01%.

[Publish run 34724978585, attempt 1](https://github.com/kadubon/collective-capability-runtime/actions/runs/34724978585) successfully built once, attached the same distributions and SHA256SUMS, and published through the existing Trusted Publisher. A fresh Windows/Python 3.13.5 environment outside checkout installed exact 1.8.0 from the public index with cache disabled. Base, optimizer and distributed stages passed imports, origins, dependency checks and legacy/new offline scenarios. Both public distribution hashes match GitHub assets and the build manifest; both Sigstore attestations verify repository, tag, source commit, workflow run/attempt and the pypi environment.

The [validation record](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/verified-growth-validation.md) and [machine-readable hashes and receipts](https://github.com/kadubon/collective-capability-runtime/blob/main/docs/verified-growth-release-1.8.0.json) are post-publication documentation; they do not alter the tagged source or distributions. Installed SQLite tests do not replace the separate PostgreSQL CI evidence.
No external empirical collective-intelligence acceleration experiment was performed for this release. The implementation supports evidence-bound coordination, bounded planning, qualified reuse, and reproducible software-level testing. It does not establish causal endogenous capability reproduction, AGI/ASI, indefinite growth, or correctness outside the declared evidence and model boundaries.
