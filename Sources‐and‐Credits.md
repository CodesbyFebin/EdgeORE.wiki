# Official sources and maintenance policy

Reviewed for this edition on 10 October 2026. These links are primary references, not endorsements or evidence that EdgeORE passed every documented capability. Project-specific claims remain tied to the Android repository and session artifacts.

## EdgeORE source and evidence

- [Android repository](https://github.com/CodesbyFebin/EdgeORE)
- [Qualification status](https://github.com/CodesbyFebin/EdgeORE/blob/main/docs/qualification-status.md)
- [Recorded candidate gate directory](https://github.com/CodesbyFebin/EdgeORE/tree/main/evidence/build-d675002bd701)
- [Hosted Android preview](https://appetize.io/app/l63ubf6tbb4fei2fpezkz5fvla)

Repository main is a moving branch. Historical source identity and full artifact hashes must stay pinned in manifests. A maintainer statement or new feature branch is not equivalent to preserved runtime evidence.

## Android and wallet development

- [Official Kotlin MWA installation](https://docs.solanamobile.com/get-started/kotlin/installation)
- [Mobile Wallet Adapter source](https://github.com/solana-mobile/mobile-wallet-adapter)
- [Official mock wallet](https://github.com/solana-mobile/mock-mwa-wallet)
- [Android Keystore](https://developer.android.com/privacy-and-security/keystore)
- [Android emulator documentation](https://developer.android.com/studio/run/emulator)
- [Solana JSON RPC](https://solana.com/docs/rpc)
- [Signature status RPC](https://solana.com/docs/rpc/http/getsignaturestatuses)

Use the dependencies pinned by the candidate. Upstream latest versions do not automatically belong in a frozen checkout. Keystore documentation supports key-protection claims, not arbitrary compute-proof claims.

## Storage and AI research

- [IPFS documentation](https://docs.ipfs.tech/)
- [Kubo source](https://github.com/ipfs/kubo)
- [Ollama API documentation](https://docs.ollama.com/api)
- [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery)
- [Android key attestation guidance](https://developer.android.com/privacy-and-security/security-key-attestation)

These are references for current owned-host behavior or future adapters. The recorded candidate does not contain a distributed backup service, federated training marketplace or qualified on-device model runtime.

## GitBook import

- [GitBook Git sync](https://www.gitbook.com/features/git-sync)
- [GitBook documentation](https://gitbook.com/docs)

Connect an owner-controlled space to the branch containing .gitbook.yaml, then inspect the imported pages before publishing. Markdown is the authored source; generated website data should be rebuilt after chapter edits.

## Maintenance checklist

When changing a candidate, recheck its version, source stamp, signing state, package, checksum and runtime ledger. Update commands only after reading the actual scripts. When a public surface changes, check the homepage, module pages, qualification desk and llms.txt together. Do not promote experimental branches or incomplete sessions to current capability. Preserve upstream notices and inspect licenses before copying third-party code.


## Authorship

EdgeORE is built by CodesbyFebin. This wiki was prepared with AI assistance from the supplied documentation, repository README and maintainer reports. Upstream libraries and tools remain credited to their authors; this documentation makes no claim to authorship of their code.
