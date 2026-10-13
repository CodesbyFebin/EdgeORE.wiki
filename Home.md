# EdgeORE Wiki

![EdgeORE banner](https://raw.githubusercontent.com/CodesbyFebin/EdgeORE/main/docs/assets/banner.webp)

EdgeORE is a non-custodial Android ORE v3 client for Solana Mobile, built in Kotlin and Jetpack Compose by CodesbyFebin.

## Current build: 0.1.0-clockin

- **Screens:** Home · AI · ZK Proof · Settings. Settings holds Receipts, Storage and Nodes.
- **Networks:** one network selector drives the wallet, balances and ORE card. Devnet is the default.
- **ORE v3 deploy:** pick squares, then review the exact message, sign in your Mobile Wallet Adapter wallet, and submit once, with no resend. Mainnet is opt-in: each deploy is capped at 0.01 SOL and needs the real-SOL risk tick.
- **Receipts:** each action gets a receipt signed with an Android Keystore key. The receipt checker verifies the integrity of signed receipt contents.
- **AI:** no model is bundled. It shows "Model not loaded" until you connect a host you own or download an allowlisted model.
- **ZK Proof:** "Prover not configured".
- **Signing:** release APKs are signed with certificate SHA-256 `c2279fb0357bd3b78e577d57b93d5d9af273fb03191264811b6e3696165e62d2` (see [Release verification](Release-Verification)).

EdgeORE does not promise rewards or income, and deployed SOL may be lost. It's a hackathon build, provided as is, and not affiliated with Regolith Labs or Solana Mobile.

**Links:** [Website](https://codesbyfebin.github.io/EdgeORE/) · [User docs](https://codesbyfebin.github.io/EdgeORE/docs/) · [Releases](https://github.com/CodesbyFebin/EdgeORE/releases) · [Source](https://github.com/CodesbyFebin/EdgeORE) · [Repository docs](https://github.com/CodesbyFebin/EdgeORE/tree/main/docs)

Wiki pages: [FAQ](FAQ) · [Architecture](Architecture) · [Build & test](Build-and-Test) · [Release verification](Release-Verification)

Some handbook chapters below describe earlier review candidates. Each one says which build it covers.

## Complete handbook

1. [The EdgeORE handbook](Welcome)
2. [Read the evidence ledger](Evidence-Ledger)
4. [Clone and pin the Android source](Source-Identity)
5. [Prepare the Android build environment](Android-Setup)
6. [Run and preserve qualification gates](Qualification)
7. [Install and identify the candidate APK](Install-Apk)
8. [Choose a runtime without tool shopping](Runtime-Options)
9. [Authorize through Mobile Wallet Adapter](Wallet-Authorization)
10. [Use the official mock wallet safely](Mock-Wallet)
11. [Test disconnect and reconnect after restart](Disconnect-Reconnect)
12. [Read balance and obtain devnet funding](Devnet-Funding)
13. [Review the exact transaction message](Exact-Message-Review)
14. [Submit once and observe confirmation](Submit-Observe)
15. [Recover after an interrupted submission](Durable-Recovery)
16. [Understand budgets and spend reservations](Budget-Reservations)
17. [Read a receipt without overclaiming it](Receipt-Format)
18. [Verify an export on the JVM](Receipt-Cli)
19. [Change signed lamports and observe rejection](Tamper-Tutorial)
20. [Separate integrity, provenance and completeness](Receipt-Trust)
21. [Use an Ollama-compatible owned host](Ai-Owned-Host)
22. [Understand endpoint and transport policy](Endpoint-Policy)
23. [Evaluate the experimental on-device AI branch](On-Device-Ai)
24. [Evaluate AI quality and privacy claims](Ai-Evaluation)
25. [Use the device-local encrypted vault](Local-Vault)
26. [Design an owned-node IPFS adapter](Ipfs-Design)
27. [Design backup and restore acceptance](Storage-Recovery)
28. [Pair an owned node with a pinned identity](Node-Pairing)
29. [Observe health and revoke node access](Node-Revocation)
30. [Interpret controls and device readings](Device-Controls)
31. [Threat model and production boundaries](Security-Boundaries)
32. [Collect diagnostics without leaking secrets](Diagnostics)
33. [Design customer-funded SOL contribution jobs](Sol-Service-Model)
34. [Specify escrow before writing a program](Escrow-Design)
35. [Use attestation for the claim it can support](Attestation)
36. [Evaluate federated learning and data contribution](Federated-Learning)
37. [Bound mesh networking and agent hosting](Mesh-Agent-Hosting)
38. [Write marketing copy that survives inspection](Marketing-Guide)
39. [Build the website and publish the GitBook handbook](Website-Gitbook)
40. [Contribute without merging every upstream repository](Contributor-Guide)

[Sources and credits](Sources-and-Credits)
