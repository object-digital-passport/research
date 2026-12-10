# Chain abstraction and canonical ODP identity

- Date: 2026-12-10
- Status: hypothesis / research queued; no experimental measurements yet.
- Scope: global protocol architecture, wallet UX, fee economics, independent verification and Telegram policy. Country-specific availability, sanctions and payment-provider compliance need separate review.
- Baseline: [v0.7.1 documentation/tooling release](https://github.com/object-digital-passport/specifications/releases/tag/v0.7.1), deployed protocol v0.7, SPEC §§3, 8, 13, 15, 19, 22.20. [Tracking #230](https://github.com/object-digital-passport/specifications/issues/230).
- Experiment: [Playground plan](https://github.com/object-digital-passport/playground/blob/main/scenarios/chain-abstraction/README.md).
- Proposal: [development/0.8](https://github.com/object-digital-passport/specifications/blob/development/0.8/docs/proposals/v0.8-chain-abstraction.md).

## Evidence and primary sources

Current ODP assigns a permanent generation-scoped profile to the calling EVM address; the immutable core and nine satellites live on Polygon. The existing [Sponsor Kit](https://github.com/object-digital-passport/odp-sponsor-kit) funds POL, not arbitrary sponsored execution. A new smart account has a new address; it cannot inherit existing EOA permissions automatically.

- [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337): programmable account validation, bundlers and optional paymasters; not native GRAM gas on Polygon.
- [ERC-1271](https://eips.ethereum.org/EIPS/eip-1271): contract signature validation; does not by itself add compatibility to every satellite.
- [CAIP-10](https://standards.chainagnostic.org/CAIPs/caip-10): chain-qualified account identifiers, not proof of control.
- [Telegram Money](https://docs.ton.org/onboarding/wallet-apps/telegram): native Gram wallet on TON mainnet; verify activation and actual wallet features per account and region.
- [TON Connect](https://docs.ton.org/applications/ton-connect/overview), [ton_proof](https://docs.ton.org/applications/ton-connect/how-to/ton-proof), [WalletTg integration](https://docs.ton.org/contracts/standard/wallets/telegram/integrate): wallet proof and current signing key; WalletTg can rotate keys without changing its address. Login proof is not authorization for an ODP action. Check signData exact bytes and capability; do not assume support in every wallet.
- [TON in Telegram](https://docs.ton.org/applications/telegram/overview): Mini App blockchain guidelines and ordinary-bot distinction. Check current policy before shipping any Polygon-related Telegram UI; use permitted external web/native test surfaces first.
- [TON execution phases](https://docs.ton.org/foundations/phases), [configuration](https://docs.ton.org/foundations/config): storage fees and freeze/deletion thresholds. A long-lived registry needs a credible state-retention and funding design.
- [EIP-712](https://eips.ethereum.org/EIPS/eip-712): typed EVM authorization; external wallet formats need separate exact-byte/domain validation.

## Alternatives and trade-offs

| Alternative | Canonical state | Trade-off |
|---|---|---|
| A: direct EVM + optional sponsor top-up | Polygon | Current baseline, simple trust model; user needs an EVM wallet. |
| B: programmable EVM account + optional sponsor | Polygon | Multiple credentials under one account; new validation, recovery, gas and client risks. Preferred experimental direction. |
| C: external payment only | Polygon | GRAM/SOL/USDT/ETH settlement can reimburse independent POL payer, but does not confer issuance rights. |
| D: full TON port | TON | Native TON wallet UX; rewrite Solidity/TVM contracts, asynchronous messages, state rent, indexing and receipts; preserve legacy Polygon data. |
| E: synchronized multi-chain registries | Multiple | Conflict, bridge, replay and finality risks; not proposed as default. |

Proposed B: external wallet signs an explicit ODP intent; untrusted sender/bundler submits it; user-controlled Polygon smart account verifies and calls the ODP contracts; optional paymaster funds native POL. One authoritative registry per generation. No chain bridge required merely to submit an external signature. Cross-chain payment or a claim about live external wallet state may require additional proofs. Off-chain files remain off-chain.

## Limitations and conflicting evidence

Ed25519 verification in EVM is not automatically supported by ERC-4337; benchmark audited Solidity implementations or sound proof verification and exact TON/Solana message formats. An ODP-enrolled raw public key proves only control of that credential; it is not necessarily the current wallet key. If claiming live TON address control, authenticate current chain state, finality, freshness and wallet code/key semantics; compare light-client/proof approaches with explicitly weaker attestations (never silently trust a single RPC). Explicit ODP-side revocation/rotation and independent recovery may be preferable. No mandatory operator or universal admin key. Test unknown signature algorithms, downgrade, replay, key compromise, recovery, malicious account modules and provider outages. Privacy: public credential links reveal correlations; minimize links and never put Telegram IDs, personal data or secrets on-chain.

Native gas remains POL; a payment provider can decline service, charge spreads/minimums, or fail. Do not equate free-to-user with free-to-network. Preserve permissionless direct access and independently verifiable records; no protocol fee, obligatory token or obligatory provider. Telegram availability and policies are moving targets; no support or access guarantee.

## Pilot and economic benchmark

Compare identical payloads and security guarantees on local EVM / Amoy and an isolated TON test environment: account creation + profile registration, passport mint, statement/relations, credential add/revoke/rotate, batch issuance and independent verification. Record gas used, effective gas price, native fee, actual exchange-rate timestamp, USD equivalent, storage state growth, proof/calldata size, sponsor/relayer overhead, payment minimum/spread, latency/finality, onboarding steps and failure rates. Separate first-use deployment from marginal writes, reads, and off-chain hosting. For Polygon fee = gasUsed × effectiveGasPrice (in native units). For TON include compute, storage, forwarding/action and all related messages; model 1/10/50/100-year storage at stated network parameters and changes, account funding and freeze/deletion risks. Compare total costs at 1, 1,000, 10,000 and 1,000,000 operations; report sensitivities rather than unsupported live quotes. No benchmark or port has been run.

## Success criteria and next step

One stable profile issued once and controlled by two independently authorized wallets; a signed passport registration and later action reach the same Polygon registry; verifiers need no ODP/Telegram service or payment provider; relayer cannot forge or escalate permissions; account/key rotation/recovery and legacy continuity are explicit; direct fallback works. Publish pinned revisions, test vectors, receipts, cost tables, threat model and independent review. Research v0.8, reassess v1 chain choice and stable ABI against #202. No deployment, purchase or migration approved.
