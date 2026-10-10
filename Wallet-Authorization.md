# Authorize through Mobile Wallet Adapter

Wallet authorization is the point where an Android dApp requests permission from a separately installed wallet. EdgeORE does not derive a key from a pasted address and does not request a seed phrase. A public address identifies an account; it does not grant authority to sign for that account. The wallet owns the signing key and presents the approval experience.

## Understand the session boundary
The recorded source uses Mobile Wallet Adapter 2.0.3. The app associates with a compatible wallet and receives a typed authorization result. Success should provide the selected account and authorization context. No-wallet, refusal, cancellation and connection failure are different outcomes that deserve visible UI. A dialog opening is evidence that association progressed, not that authorization completed. Returning to Not connected after approval means the success condition was not established.

The previously observed silent failure exposed a presentation problem: the overview card hid its stored error when no address existed, and generic wording obscured the wallet result. The diagnostic branch makes a code, stage and UTC time visible, and keeps a balance-read failure separate from connection state. This fixes observability. It does not prove the wallet's original refusal was caused by fingerprint authentication. That explanation remains a hypothesis until a retry produces supporting results.

## Prepare a controlled authorization test
Identify the EdgeORE APK and wallet build. Confirm the wallet is configured for development use and the target runtime supports its association flow. Start from a known disconnected app state. Open Connect, record which wallet appears and approve only the connection you intend. Capture the result in EdgeORE, including account identity or the complete redacted error. Do not record private keys, seed phrases or authorization tokens in screenshots or logs.

A completed authorization gate requires the app to show the account returned by the wallet and maintain the expected connected state. A funded address displayed inside a wallet sheet is not enough. A successful RPC balance read is also not enough, because public RPC reads need no wallet authority. Keep connection, funding and transaction approval as separate checks.

## Exercise error handling
Refuse a connection deliberately and confirm that the card explains the refusal. Cancel the wallet flow and confirm that the UI does not show success. Temporarily make the balance RPC unavailable after connecting and ensure the app shows Balance unavailable without pretending the wallet disconnected. These negative cases are useful because the first hosted attempt did not provide an error message. Good errors reduce the temptation to invent a root cause.

Do not replace the integration with an unrelated web SDK to bypass a runtime problem. Phantom Connect, wallet-standard web adapters and the Kotlin MWA client serve different surfaces. A browser-extension transaction would establish a browser transaction, not prove that EdgeORE's Android authorization path worked. The existing code's exact-message and durable-operation properties must remain intact during any wallet fix.

## Preserve the acceptance result
Save the before and after screens, environment, wallet identity, time and relevant redacted diagnostics. If connection completes, proceed to disconnect and reconnect tests before transfer preparation. If it fails, mark ATTEMPTED with the actual result, not NOT_RUN and not PASS. A reproducible error is progress because it identifies a testable next change without turning a hypothesis into a public claim.


---
[Wiki home](Home) · [Qualification updates](Qualification-Updates) · [Sources and credits](Sources-and-Credits)
