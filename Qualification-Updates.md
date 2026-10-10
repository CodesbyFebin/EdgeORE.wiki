# Qualification updates

Updated 10 October 2026. This page separates repository observations from additional session reports supplied by the maintainer. It does not promote a runtime report to preserved evidence.

## Repository documentation inspected

The main-branch README records hosted launch and five-tab navigation for historical APK `d675002bd701` on Appetize Pixel 7, Android 13 / API 33. It links `evidence/appetize-d675002bd701/SESSION.md`. It lists Android 164 tests (163 passed, 1 skipped) and the standalone checker 7/7 separately. Its current-main hash text is historical and must not be used to identify today's branch tip.

## Later session report

The supplied session transcript reports successful wallet authorization on diagnostic build `3676094ad487`, using the original Mock MWA Wallet authenticated before Connect. The app reportedly displayed an authorized devnet account and 5 SOL. The screenshots and note were reported saved locally but not committed. Treat this as **reported runtime success — preservation pending**, rather than a qualified pass for the old public candidate. No wallet logs establish the earlier refusal's root cause.

| Check | State |
|---|---|
| Historical hosted launch/navigation | Recorded in main README with evidence links |
| New-build authorization | Reported success; committed session evidence pending |
| Disconnect / reconnect after restart | NOT_RUN |
| Small reviewed devnet transfer | NOT_RUN |
| Interrupted-submit recovery | NOT_RUN |
| Real-transfer receipt export and tamper rejection | NOT_RUN |
| Installed-app demo video | NOT_RUN |

## Experimental settlement branch

The supplied transcript reports branch `feature/anchor-receipt-settlement` at `72647c4`, tested source `9110905`, and 17 passing LiteSVM tests. These were not independently inspected for this wiki preparation. The program is reported undeployed, unaudited and disconnected from Android. Known gaps include no claim timeout, a fixed verifier, no rent reclamation and older program format. No SOL payment or production settlement is demonstrated.

## Reading older chapter status

Chapters describe the historical candidate and conservative operating boundaries. Where an older chapter says authorization remains attempted, this update records the later report without rewriting its evidence provenance. Branch experiments are not main features. Record full APK hash, source stamp, runtime, actor, timestamp and raw evidence together before upgrading a gate.
