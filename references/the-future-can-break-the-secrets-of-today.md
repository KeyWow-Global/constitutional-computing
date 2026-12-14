# References — The Future Can Break the Secrets of Today

This page lists the 39 sources cited in KeyWow's field analysis:

**The Future Can Break the Secrets of Today: Quantum Risk, Evolving Trust and the Governance of Autonomous Consequences** (version 4.2, 13 December 2026)

Numbers match the citations in the PDF. Document status is recorded as stated in the paper; it is not a statement of endorsement. Cited institutions and authors do not endorse KeyWow's architectural interpretation. The bibliography is not a systematic literature review. Evidence cutoff: 13 December 2026.

## Event chronology and risk context

| # | Author / institution | Title | Date | Identifier / URL | Status | Role in the paper |
|---|---|---|---|---|---|---|
| 1 | Cryptography Incident Review Group (CIRG) | Initial Assessment of Anthropic's Findings on Lattice Cryptography | 30 Nov 2026 | https://cirg.org/statements/1/ | Institutional statement | Expert assessment of the lattice results: timeline, asymptotic complexity, concrete-cost qualification |
| 2 | UK National Cyber Security Centre | NCSC statement on recent post-quantum cryptography research | 1 Dec 2026 | https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research | Institutional statement | Official assessment of standardized ML-KEM and ML-DSA |
| 3 | Anthropic and OpenAI | Joint statement on recent advances in cryptography | 5 Dec 2026 | https://www.anthropic.com/news/joint-statement-cryptography | Institutional statement | Separates additional findings from the lattice papers |
| 4 | Frank Elderson, European Central Bank | Bank resilience in the age of AI and emerging risks to cryptography | 9 Dec 2026 | https://www.ecb.europa.eu/press/key/date/2026/html/ecb.sp261209~e64049f200.en.html | Supervisory speech | Supervisory perspective on AI and quantum risk |
| 5 | Bank of England | Financial Stability Report — November 2026 | Nov 2026 | https://www.bankofengland.co.uk/financial-stability-report/2026/november-2026 | Institutional report | Financial stability and long-lived data exposure |
| 6 | Bank of England, PRA and FCA | Effective practices: Cyber risk and resilience management relating to quantum computing | 19 Nov 2026 | https://www.bankofengland.co.uk/prudential-regulation/publication/2026/november/effective-practices-cyber-risk-and-resilience-management-relating-to-quantum-computing | Supervisory publication | Operational preparedness |
| 7 | Europol | Harvest now, decrypt later | 2026 | https://www.europol.europa.eu/publications-events/publications/harvest-now-decrypt-later | Institutional publication | Capture and deferred decryption |
| 8 | M. Mosca | Cybersecurity in an Era with Quantum Computers: Will We Be Ready? *IEEE Security & Privacy* 16(5), 38–41 | 2018 | DOI 10.1109/MSP.2018.3761723 · https://doi.org/10.1109/MSP.2018.3761723 | Research article | X + Y > Z migration-priority framework (also described in ETSI TR 104 016 V1.1.1, §8) |
| 9 | G7 Cyber Expert Group | Advancing a Coordinated Roadmap for the Transition to Post-Quantum Cryptography in the Financial Sector | Jan 2026 | https://www.gov.uk/government/publications/advancing-a-coordinated-roadmap-for-the-transition-to-post-quantum-cryptography-in-the-financial-sector | Institutional publication | Coordinated financial-sector migration |

## Standards and technical literature

| # | Author / institution | Title | Date | Identifier / URL | Status | Role in the paper |
|---|---|---|---|---|---|---|
| 10 | NIST | FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard | 2024 | https://csrc.nist.gov/pubs/fips/203/final | Final standard | ML-KEM |
| 11 | NIST | FIPS 204: Module-Lattice-Based Digital Signature Standard | 2024 | https://csrc.nist.gov/pubs/fips/204/final | Final standard | ML-DSA |
| 12 | NIST | CSWP 39-upd1: Considerations for Achieving Crypto Agility | — | DOI 10.6028/NIST.CSWP.39-upd1 · https://doi.org/10.6028/NIST.CSWP.39-upd1 | Technical white paper | Crypto-agility reference |
| 13 | NIST | SP 800-207: Zero Trust Architecture | 2020 | DOI 10.6028/NIST.SP.800-207 · https://doi.org/10.6028/NIST.SP.800-207 | Final standard | Dynamic, resource-centric access |
| 14 | IETF | RFC 7009: OAuth 2.0 Token Revocation (2013); RFC 7662: OAuth 2.0 Token Introspection (2015) | 2013 / 2015 | https://www.rfc-editor.org/info/rfc7009/ · https://www.rfc-editor.org/info/rfc7662/ | Published RFCs | Token revocation and active-status checks |
| 15 | R. Pang et al. | Zanzibar: Google's Consistent, Global Authorization System. USENIX ATC | 2019 | https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/ | Research article | Consistency in distributed authorization |
| 16 | S. Das | When Valid Authorization Becomes Stale: State and Policy Continuity at the Execution-Finality Boundary (draft-das-state-policy-continuity-finality-00) | Rev. 15 Sep 2026; Datatracker updated 29 Sep 2026 | https://datatracker.ietf.org/doc/draft-das-state-policy-continuity-finality/ | Individual Internet-Draft; work in progress, not an adopted standard | Closely overlapping prior work on continuity at protected commitment |
| 17 | J. de Kleer | An Assumption-Based TMS. *Artificial Intelligence* 28(2), 127–162 | 1986 | DOI 10.1016/0004-3702(86)90080-9 · https://doi.org/10.1016/0004-3702(86)90080-9 | Research article | Truth maintenance and alternative supports |
| 18 | H. T. Kung and J. T. Robinson | On optimistic methods for concurrency control. *ACM TODS* 6(2), 213–226 | 1981 | DOI 10.1145/319566.319567 · https://doi.org/10.1145/319566.319567 | Research article | Optimistic concurrency control |
| 19 | KeyWow Global LLC | What the Hugging Face Incident Teaches Us About Autonomous Execution | 2026 | DOI 10.5281/zenodo.22698601 · https://doi.org/10.5281/zenodo.22698601 | KeyWow field analysis | Prior KeyWow research; see [`primary-sources.md`](primary-sources.md) and the [repository](https://github.com/KeyWow-Global/constitutional-computing) |

## Cross-sector and agentic risk sources

| # | Author / institution | Title | Date | Identifier / URL | Status | Role in the paper |
|---|---|---|---|---|---|---|
| 20 | CISA, NSA, NIST | Quantum-Readiness: Migration to Post-Quantum Cryptography | Aug 2023 | https://www.cisa.gov/resources-tools/resources/quantum-readiness-migration-post-quantum-cryptography | Institutional guidance | Cross-sector transition and inventory |
| 21 | CISA | Post-Quantum Considerations for Operational Technology | Oct 2024 | https://www.cisa.gov/sites/default/files/2024-10/Post-Quantum%20Considerations%20for%20Operational%20Technology%20%28508%29.pdf | Institutional guidance | Operational-technology context |
| 22 | ENISA | Cybersecurity of Critical Sectors | — | https://www.enisa.europa.eu/topics/cybersecurity-of-critical-sectors | Institutional web page | Sector context; not evidence of a quantum incident |
| 23 | NIST | Super Intelligence Risk Management Framework (SI RMF 2.0), SP 2400-101.IPD | 9 Dec 2026 | DOI 10.6028/NIST.SP.2400-101.ipd · https://doi.org/10.6028/NIST.SP.2400-101.ipd | Initial public draft; voluntary; comments due 8 Feb 2027 | Risk-management context for agentic systems |
| 24 | NIST | NIST Drafts Updated Super Intelligence Risk Management Framework, Seeks Public Comment | 9 Dec 2026 | https://www.nist.gov/news-events/news/2026/12/nist-drafts-updated-super-intelligence-risk-management-framework-seeks | Institutional announcement | Publication date, structure and consultation deadline |
| 25 | NIST | NIST Statement on Implications of Recent Research on Cryptographic Security | 3 Dec 2026 | https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security | Institutional statement | Accelerated PQC transition for high-risk and critical applications |
| 26 | NIST | Transition to Post-Quantum Cryptography Standards, IR 8547 | 2026 | https://csrc.nist.gov/pubs/ir/8547/final | Final report | Migration roadmap; not a universal statutory deadline |

## Direct research and sector evidence

| # | Author / institution | Title | Date | Identifier / URL | Status | Role in the paper |
|---|---|---|---|---|---|---|
| 27 | Anthropic | Four papers on lattices: a Lean 4 formalization | 2026 | https://github.com/anthropics/formal-math/blob/main/lattices/README.md | Technical repository | Author-provided scope and formalization limits |
| 28 | Anthropic | PaperDefs/P01/Cases.lean (search Module-LWE statement) | 2026 | https://github.com/anthropics/formal-math/blob/main/lattices/PaperDefs/P01/Cases.lean | Technical repository | Quantifiers and stated time bound; proof not independently replayed |
| 29 | NSA | NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems | 2 Dec 2026 | https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/ | Institutional announcement | National-security context |
| 30 | NIST | SP 800-82 Rev. 3: Guide to Operational Technology (OT) Security | 2023 | DOI 10.6028/NIST.SP.800-82r3 · https://doi.org/10.6028/NIST.SP.800-82r3 | Final standard (Rev. 4 in draft) | OT security and safety context |
| 31 | FDA | Cybersecurity in Medical Devices: Quality Management System Considerations and Content of Premarket Submissions | 3 Feb 2026 | https://www.fda.gov/regulatory-information/search-fda-guidance-documents/cybersecurity-medical-devices-quality-management-system-considerations-and-content-premarket-submissions | Final guidance | Medical-device cybersecurity lifecycle |
| 32 | National Association of Insurance Commissioners | Insurance Topics: Cybersecurity | — | https://content.naic.org/insurance-topics/cybersecurity | Institutional web page | Model Law #668; local adoption varies |

## Sector and architectural precedents

| # | Author / institution | Title | Date | Identifier / URL | Status | Role in the paper |
|---|---|---|---|---|---|---|
| 33 | ICAO | Aviation Cybersecurity Strategy | — | https://www.icao.int/aviation-cybersecurity/strategy | Institutional strategy | Aviation context; no claim about quantum incidents |
| 34 | NIST | SP 800-63-4: Digital Identity Guidelines | Jul 2025 | DOI 10.6028/NIST.SP.800-63-4 · https://doi.org/10.6028/NIST.SP.800-63-4 | Final standard | Identity assurance |
| 35 | IETF | RFC 4998: Evidence Record Syntax (ERS) | Aug 2007 | https://www.rfc-editor.org/info/rfc4998/ | Published RFC | Long-term evidence preservation |
| 36 | NIST | IR 8183 Rev. 1: Cybersecurity Framework Version 1.1 Manufacturing Profile | 2020 | DOI 10.6028/NIST.IR.8183r1 · https://doi.org/10.6028/NIST.IR.8183r1 | Final report (CSF 2.0 profile in draft) | Manufacturing context |
| 37 | NASA Technical Reports Server | A Formal Verification Framework for Runtime Assurance | — | https://ntrs.nasa.gov/citations/20230017350 | Technical report | Runtime assurance and Simplex precedent |

## Frontier AI and human control

| # | Author / institution | Title | Date | Identifier / URL | Status | Role in the paper |
|---|---|---|---|---|---|---|
| 38 | D. Amodei | We Must Pace the Frontier, Part 2 | Nov 2026 | https://darioamodei.com/post/we-must-pace-the-frontier-part-2 | Opinion essay; policy proposals, not a binding standard | Capability-governance proposals |
| 39 | S. Altman, G. Brockman and OpenAI | People must remain in control of the future | 30 Nov 2026 | https://openai.com/index/people-must-remain-in-control-of-the-future/ | Opinion essay; proposals, not a binding standard | Capability thresholds, safeguards and monitorability |
