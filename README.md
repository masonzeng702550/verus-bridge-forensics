# Verus and Ethereum Bridge Attack Forensics

On-chain plus source-code dual-track forensic investigation of the **2026-05-18 Verus and Ethereum cross-chain bridge attack** (loss approximately USD 11.58M).

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Final-blue)](01_final_report/)

---

## TL;DR (A-grade first-hand findings)

- **Root cause**　The Ethereum-side contract `contracts/MMR/VerusProof.sol` function `checkCCEValues` only verifies three identity and structural conditions when accepting a cross-chain import (hash match, source equals VERUS, destination equals VETH). It does **not** verify that the source locked value equals the destination paid value. This is a textbook source to destination economic value binding gap, the same class of bug that broke Wormhole and Nomad in 2022.
- **Latent since**　2024-03 (commit `c60d685`). Public `main` had no post-attack patch at the time of investigation.
- **Repeated pattern**　Verus had a prior bridge incident in 2026-02 (self-disclosed in release `v1.2.14-2`); despite intensive audit cycles this gap survived.
- **Outcome**　Approximately USD 11.58M drained. On 5/21 to 5/22 the attacker returned 75 percent and kept 25 percent as a whitehat bounty per a public settlement.

---

## Repository layout

```
verus-bridge-forensics/
├── README.md
├── LICENSE
├── 01_final_report/
│   ├── Verus_Bridge_Forensics_Report.docx              ← Final deliverable (Word, ~13 pages, with tables)
│   ├── Verus_Bridge_Forensics_Report.pdf               ← PDF rendering for quick viewing
│   ├── Verus_Bridge_Forensics_Report_full.md           ← Markdown source for re-editing
│   ├── Verus_Bridge_Forensics_Report_with_screenshots.docx  ← Same report with embedded screenshots
│   └── Verus_Bridge_Forensics_Report_with_screenshots.pdf   ← PDF version of the above
└── 02_earlier_drafts/
    ├── Verus_Bridge_initial_draft.md                   ← Shorter early draft of the Verus case
    └── Euler_Finance_reference_case.md                 ← Earlier Euler Finance (2023) reference write-up
```

---

## Report contents

The final report contains the following ten sections plus three appendices.

1. Investigation log
2. Executive summary
3. Incident background
4. Methodology and sources
5. Attack timeline
6. Vulnerability analysis (first-hand source-code forensics)
7. Attack flow reconstruction
8. Transaction-by-transaction analysis
9. On-chain fund flow analysis
10. Impact assessment plus remediation and recommendations

Appendix A indicators of compromise. Appendix B open leads and follow-up suggestions. Appendix C data sources with grading.

---

## Evidence grading (please respect when citing)

- **A-grade (first-hand verified)**　Open-source contract code, git version history, GitHub release pages. Personally downloaded and reviewed.
- **B-grade (multi-source third-party)**　PeckShield, Blockaid, ExVul, and media reports for on-chain figures, addresses, and transactions. **Not independently re-verified on chain** (Etherscan was rate-limited or blocked in the investigation environment).
- **C-grade (single source or inference)**　Motive, targeting, and attribution speculation.

Each paragraph in the report is tagged with its grade. Treat on-chain amounts and transactions as B-grade unless otherwise noted.

---

## How to read

- For a quick overview, open `01_final_report/Verus_Bridge_Forensics_Report.pdf`.
- For a version with embedded screenshots (GitHub source code, CLI captures, release pages), open the `_with_screenshots` variants.
- If you want to remix, fork, or extend the analysis, start from the Markdown source `Verus_Bridge_Forensics_Report_full.md`.

---

## Disclaimer

This project is a real-time forensic investigation of an in-progress incident. All technical details are intended for defensive security research only and must not be used for any malicious purpose. Conclusions may be revised as new evidence emerges. The investigator's identity attribution and motive claims are explicitly graded C and should not be cited as established fact.

---

## License

[MIT](LICENSE)
