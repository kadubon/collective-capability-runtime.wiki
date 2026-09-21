# Native companion interchange — 1.9.0

Phase 2 is released in [CCR 1.9.0](https://github.com/kadubon/collective-capability-runtime/releases/tag/v1.9.0), following [PR #7](https://github.com/kadubon/collective-capability-runtime/pull/7).
The existing 1.8.0 contracts and signing bytes remain compatible.

The runtime path is:

```text
inspect -> project -> independently check -> stage -> explicitly admit
-> CCR plan/reservation -> lease -> signed result -> reconciliation -> replay/replan
```

| Companion | Exercised synthetic behavior |
| --- | --- |
| ALT 0.5.0 | Receiver-bound formation, signed transfer qualification and four distinct services retaining one asset |
| VEK 1.3.0 | Checked serial verification work; signed positive/negative activation and completion prerequisites govern later eligibility without capability service credit |
| CAIT 0.2.0 | Original signed CCR source accounting reconciles without adding repeated reward or stock; qualified loss enables funded review |
| CPCF 1.0.1 | Maintained public-facade checking, observable root proposal and subsequent replanning from registered signed observations |

The integrated example runs all four through one CCR history. Eight attempts
consume sixteen declared synthetic cost units. Four service events retain one
historical asset; after a signed withdrawal, reconciliation changes the next
eligible action to review without changing the past totals. Actual SQLite and
PostgreSQL contention tests admit and create the task at most once.

The released merge commit is `dd6bf2defbbec9ce192b05da7ae2ccbd3b261b4d`.
Qualification passed 85 native tests with real PostgreSQL and no skips.
Every native module passed 95% statement / 90% branch gates (aggregate 98.48% / 96.61%).
The [publication workflow](https://github.com/kadubon/collective-capability-runtime/actions/runs/35618957612)
passed all build, protected Trusted Publishing and release-asset jobs.
Public PyPI wheel and sdist hashes match both qualified Actions outputs and GitHub Release assets.
Fresh no-cache public-PyPI installation passed legacy and native offline runtime checks,
including independent projection, replay, reconciliation and rejected-input nonmutation.

Host expiry is checked through reservation, lease, signed-result receipt and
historical replay. Late results keep costs without gaining qualification.
Each actionable ALT/VEK/CPCF contract requires an exact registered UTC clock.
Execution, cleanup, evidence availability and historical receipt are checked
separately. CPCF binds the frozen task, native action/capability and host verifier;
its effects remain model-only. Unmapped lifecycle, inherited-history, verifier
separation and host-effect requirements fail closed within the documented subset.
The integrated example explicitly advances simulated time over real transactions
and freshly checks changed serial native problems with cleanup gaps.

See the [canonical guide](https://github.com/kadubon/collective-capability-runtime/blob/v1.9.0/docs/native-interchange.md)
for implemented commands, pinned optional dependencies, supported subsets and
authority boundaries, and the [qualification record](https://github.com/kadubon/collective-capability-runtime/blob/v1.9.0/docs/native-interchange-validation.md)
for build-time checks. The release contains the post-publication verification receipts.

Native checker acceptance, hashes, accounting totals and forecasts do not grant
receiver eligibility, observed capacity, settlement or execution authority.
Native CAIT authentication remains unestablished; CCR verifies its own original
signatures separately. CPCF continuation guarantees are not transferred.
The examples are software conformance evidence, not empirical acceleration,
causal identification or production observations. OAWM completion is not assumed.

[Public installation](https://pypi.org/project/collective-capability-runtime/1.9.0/) and exact artifact verification are complete.
Both available PyPI Publish attestations passed Sigstore verification against the repository identity;
workflow, tag, commit and subject digests were checked. Publisher metadata leaves its environment
constraint unspecified; the verified signing certificates record `pypi`. This is publish attestation
evidence, not an additional SLSA build-provenance claim. No prior CPCF waiver was used.
