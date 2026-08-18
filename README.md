# OPRTN — Zapstore publishing metadata

This repository exists so that [Zapstore](https://zapstore.dev) can verify who
publishes OPRTN. It holds the publishing metadata and the app icon. **It does
not contain the app's source code.**

- App: **OPRTN** — a Bitcoin-only, self-custodial Android wallet
- Package: `com.oprtn.wallet`
- Publisher: `npub1nnzc0xwek8zjv2mf7nk0h6dsr37g054m62rmlr9xus6yf52x0krsn8rctu`

Releases are signed with an Android key that is cryptographically linked to
that Nostr identity (NIP-C1), so an update can be verified as coming from the
same publisher.
