# Release verification

Release APKs are signed by the project's release key. Check the signing certificate before installing:

```
apksigner verify --print-certs EdgeORE-*-release.apk
```

Expected: `Signer #1 certificate SHA-256 digest: c2279fb0357bd3b78e577d57b93d5d9af273fb03191264811b6e3696165e62d2`

If the digest differs, do not install it. Debug builds are signed with a different (debug) certificate, and Android will not upgrade between them (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`). Compare the file's SHA-256 with the checksum published next to the release asset.
