# Conflux Dual-Space Address Lab

MIT-licensed educational address diagnostics: CIP-37 checksum, explicit public-network prefix and address type checks, and Keccak-256 mapped eSpace derivation. No transactions, private keys or wallet access. Supports public mainnet/testnet only and 160-bit version 0. Unknown optional fields are deliberately rejected by this prototype. Keccak implementation is single-block only, not audited cryptography; use the official SDK/bridge independently before moving assets.

## Run
Node.js 22+: `node test.mjs` (16 deterministic checks, including CIP-37 vectors, standard Keccak digests and official mapped address example, passed before publication). Import `inspect(cip37Address, 'testnet'|'mainnet')` for local education. This is not a recommendation to transfer to any returned address.

## Proposal scope
Build a clear side-by-side educational UI using the official js-conflux-sdk as a cross-check, live read-only Core/eSpace RPC validation on controlled testnet, documented examples and accessible safety warnings. No mainnet spend, transaction execution, users or deployed service claimed. Prior 1,000 CFX testnet funding is available; no Core Space wallet or deployment confirmed.

References: https://doc.confluxnetwork.org/docs/espace/build/accounts/ and https://github.com/Conflux-Chain/CIPs/blob/master/CIPs/cip-37.md.
