<p><a href="https://github.com/RaakhNet"><img src="https://raw.githubusercontent.com/SoheilNikzad/soheil/9f11cb85b7c93302bd8ce64401581b45aba0fe42/assets/raakh.svg" width="64" alt="RAAKH Network"></a></p>

# FFN — Fleet Forwarding Network

**Interoperability and cross-network messaging** · [RAAKH Network](https://github.com/RaakhNet) — Transportation & Logistics

**Status:** Public prototype; blockchain integration under development  
**License:** [MIT](LICENSE) for original FFN material

## Overview

FFN is the interoperability product of RAAKH Network. It is intended to allow independent freight networks to exchange messages and verify operational evidence without surrendering their autonomy or requiring a single blockchain operator. The target messaging layer is designed for EVM-compatible networks, including but not limited to RAAKH.

[Product portal](https://soheil.info/ffn/) · [Interactive workspace](https://soheil.info/ffn/workspace.html) · [GitHub Pages mirror](https://raakhnet.github.io/ffn/)

## Target architecture


```mermaid
flowchart LR
  A[Independent freight network A] --> M[FFN message and evidence interface]
  B[Independent freight network B] --> M
  M -. planned EVM adapter .-> R[RAAKH blockchain]
  M -. planned EVM adapter .-> E[Other EVM networks]
  C[FFN Core testbed] -. integration tests .-> M
```

This diagram describes the intended interoperability design, not a deployed cross-chain bridge. The current browser prototype is a separate local demonstration.

## Existing product documentation

An interoperability platform for independent logistics networks, maintained by RaakhNet.

- Product: https://soheil.info/ffn/
- GitHub Pages mirror: https://raakhnet.github.io/ffn/
- Product workspace: https://soheil.info/ffn/workspace.html
- Legacy browser research demo: demo.html (retained for reproducibility; not the main product entry).

## Four operating modes
Cargo handover, cross-network direct delivery, fleet roaming, and multi-network forwarding. Geography, network membership, and authorization are independent. Customs boundaries are optional, not assumed.

## Architecture
FFN (matching, routing, exchange, documents, trust, settlement attestations) → OmegaShell (node/RPC, wallets/signing, transaction analytics) → RAAKH blockchain network. OmegaShell integration is planned in this prototype, not a verified live connection. Payments can occur outside the chain, with bilateral attestations. Tokenization and credit are optional.

## Demo
Synthetic fleet and coordinates; actual capacity-based matching, Euclidean distance, cost/ETA estimates, ECDSA P-256 document and credential signing, scoped trust-anchor verification, revocation, bilateral payment attestations and local SHA-256 linked evidence export. No real payment, customs clearance, or blockchain transaction. The document is eCMR-inspired, not certified compliant. The browser demo uses a single local execution context, not independently deployed networks.

## Standards
eCMR is the target road consignment document standard; eTIR and WCO Data Model are relevant to customs integration. Official customs authority and legal recognition must be verified separately. W3C Verifiable Credentials and GS1 EPCIS are candidate complementary standards.

## Research
Original Fourier, Riemann and TSP experiments are preserved. Open source under MIT for new FFN material; third-party materials retain their own licenses.

## Development roadmap

1. Specify a versioned message envelope, network identity, sender authorization, evidence references and replay protection.
2. Implement and test write/read adapters against independent EVM test environments.
3. Integrate FFN Core as a reference test network and verify the four operational modes between independent instances.
4. Record delivery acknowledgements, failure handling, audit trails and finality assumptions.
5. Validate eCMR interoperability and legal requirements separately from blockchain execution.

## Getting started

Open the product workspace above, or serve this repository's static HTML locally using `python3 -m http.server 8000` and open `/workspace.html`. Use synthetic data only.

## RAAKH ecosystem

[Organization](https://github.com/RaakhNet) · [Ecosystem portal](https://soheil.info/raakhnet/) · [FFN](https://github.com/RaakhNet/ffn) · [SCF](https://github.com/RaakhNet/scf) · [Blockchain portal](https://github.com/RaakhNet/RAAKH-Network) · [Explorer](https://github.com/RaakhNet/explorer)
