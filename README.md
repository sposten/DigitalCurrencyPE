# DigitalCurrencyPE — The "Pro Enough" Guide to Digital Currencies

A friendly, engineering-first introduction to digital money (Bitcoin, Ethereum, stablecoins, CBDCs and more) for students and new engineers. Educational only: not financial advice, and every hands-on exercise uses test networks with no real money.

## Files in This Repository

- **[`pro-enough-digital-currencies-guide.md`](pro-enough-digital-currencies-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, code and exercises).
- **[`pro-enough-digital-currencies-guide.html`](pro-enough-digital-currencies-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-digital-currencies-guide.pdf`](pro-enough-digital-currencies-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: Money, Then and Now** — What money does and a 90-second history from barter to fiat, digital bank money and payment rails, the five kinds of digital money (deposits, cryptocurrencies, stablecoins, CBDCs, tokenized deposits), and safe learning with testnets.
2. **Part 2: Cryptography Foundations** — Hash functions, secp256k1 keys and signatures with OpenSSL, Merkle trees in Python, and a 40-line proof-of-work toy chain.
3. **Part 3: Bitcoin in Depth** — The double-spend problem and the whitepaper, blocks, UTXOs, Script and address formats (SegWit, Taproot), mining and difficulty, halvings and fees, nodes and forks, privacy and chain analysis, and the Lightning Network.
4. **Part 4: Ethereum, Smart Contracts and Tokens** — Accounts and the EVM, gas and EIP-1559, the Merge and proof of stake, optimistic vs. ZK rollups, Solana and privacy coins, ERC-20/ERC-721, DeFi (AMMs, lending, liquidations, oracles), and stablecoins with the TerraUSD collapse.
5. **Part 5: Keys, Wallets and a Testnet Lab** — Custody, BIP-39 seeds, hardware wallets and multisig, then a running lab: a test wallet and faucet, block explorers, a Bitcoin Core regtest node (with RBF fee bumping), signet, and a tested Solidity escrow contract deployed to Sepolia with Foundry.
6. **Part 6: The Real World** — Smart contract security (The DAO, access control, oracle manipulation, bridge hacks, audits), exchanges, KYC/AML and the FTX lesson, scams, CBDCs worldwide, regulation (GENIUS Act, CLARITY Act, MiCA) and taxes in general terms, the energy debate, careers, and a "Something broke, now what?" playbook.
7. **Appendix A:** Cheat sheet (hashes and keys, Bitcoin Core, Foundry, units).
8. **Appendix B:** A–Z glossary.
9. **Appendix C:** Where to learn more (books, docs, tools, courses, communities, practice platforms).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-digital-currencies-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/DigitalCurrencyPE/pro-enough-digital-currencies-guide.md
```

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
