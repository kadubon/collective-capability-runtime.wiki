# Native companion interchange — 1.9.0 review candidate

Phase 2 is ready for review in [CCR pull request #7](https://github.com/kadubon/collective-capability-runtime/pull/7).
It has not been released as CCR 1.9.0. The existing published 1.8.0 contracts and
installation instructions remain unchanged.

The development path is:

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

The candidate at [a0f8ae0](https://github.com/kadubon/collective-capability-runtime/commit/a0f8ae0b50208437ccfcc7e742bf172a58bf00f6)
adds mandatory source clocks and scoped CPCF checks. Its implementation passed
85 native tests with real PostgreSQL and no skips. Every native module passed
95% statement / 90% branch coverage gates (aggregate 98.48% / 96.59%). A locally
built 1.9.0 candidate passed legacy and native checks outside the checkout with
network connections forbidden; this is not public-PyPI installation verification.

Host expiry is checked through reservation, lease, signed-result receipt and
historical replay. Late results keep costs without gaining qualification.
Each actionable ALT/VEK/CPCF contract requires an exact registered UTC clock.
Execution, cleanup, evidence availability and historical receipt are checked
separately. CPCF binds the frozen task, native action/capability and host verifier;
its effects remain model-only. Unmapped lifecycle, inherited-history, verifier
separation and host-effect requirements fail closed within the documented subset.
The integrated example explicitly advances simulated time over real transactions
and freshly checks changed serial native problems with cleanup gaps.

See the [canonical development guide](https://github.com/kadubon/collective-capability-runtime/blob/codex/ccr-native-interchange-phase2/docs/native-interchange.md)
for implemented commands, pinned optional dependencies, supported subsets and
authority boundaries, and the [qualification record](https://github.com/kadubon/collective-capability-runtime/blob/codex/ccr-native-interchange-phase2/docs/native-interchange-validation.md)
for current checks and remaining work. These links intentionally point to the
development branch until normal review and merge are complete.

Native checker acceptance, hashes, accounting totals and forecasts do not grant
receiver eligibility, observed capacity, settlement or execution authority.
Native CAIT authentication remains unestablished; CCR verifies its own original
signatures separately. CPCF continuation guarantees are not transferred.
The examples are software conformance evidence, not empirical acceleration,
causal identification or production observations. OAWM completion is not assumed.

No Phase 2 GitHub Release, protected PyPI publication or fresh public-PyPI install
verification has been completed. Review, compatibility and release qualification
remain required; no prior CPCF waiver applies.
