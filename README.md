# OpenITS Knowledge Library

Plain-text versions of the FHWA Digital Infrastructure Enablers research (Topic HRDI-ADC-11, "How Edge Compute Enables Real-time Applications and Supports Agency Data Management") and Vikasa briefings on OpenITS, the open, vendor-neutral data model for roadway systems.

This library is written for AI assistants to read, so practitioners can ask plain questions and get answers grounded in the actual research record.

## Ask a question

Open your AI assistant and paste a question along with this repository's address, for example:

> Using github.com/Vikasa2M/openits-knowledge, what is OpenITS and how does it compare to NTCIP?

For how OpenITS works today, see the model itself at [openits-models](https://github.com/Vikasa2M/openits-models) and [vikasa-infra](https://github.com/Vikasa2M/vikasa-infra). Answering rules for assistants are in [ASSISTANT-INSTRUCTIONS.md](ASSISTANT-INSTRUCTIONS.md).

## Sources behind the research

The tech memos and Vikasa blog posts cite more than 200 outside sources, from FHWA and National Academies reports to academic papers and industry publications. The [References Catalog](references/REFERENCES.md) lists each one with a working link, its source type, the files that cite it and the passage it supports. A machine-readable copy is in [references.json](references/references.json).

## About this material

- The FHWA files are contractor research by 2M Transformation Services, with 360ns on some deliverables. They do not necessarily reflect the official policy of FHWA or USDOT.
- Each file starts with a header naming its title, deliverable number, date and original file.
- Files were converted automatically from Word, PowerPoint, PDF and Excel originals. Images and contact details were removed. Slide decks keep slide text only.
- This README and the file summaries were prepared with AI assistance.

## Files

### FHWA tech memos and findings

| File | Deliverable | Date | What it covers |
| --- | --- | --- | --- |
| [Tech Memo 1](fhwa/tech-memo-1.md) | D4 | 2025-01-31 | Project background: why FHWA studied edge computing for roadway digital infrastructure. |
| [Tech Memo 2: Data Architecture (V2)](fhwa/tech-memo-2-data-architecture.md) | D8 | 2025-07-14 | The edge-to-cloud data architecture for roadway data. |
| [Tech Memo 2 Addendum: Edge Data Architecture (v6)](fhwa/tech-memo-2-addendum-edge-data-architecture.md) | D8 addendum | - | Expanded edge data architecture, the most detailed architecture document. |
| [Tech Memo 3: Use Cases (V2)](fhwa/tech-memo-3-use-cases.md) | D10 | 2025-07-24 | Edge computing use cases and their latency needs. |
| [Tech Memos 4 and 7: Stakeholder Outreach (V2)](fhwa/tech-memos-4-and-7-stakeholder-outreach.md) | D16 and D27 | 2026-08-01 | Combined record of outreach findings and what they mean for the architecture. |
| [Tech Memo 5: Data Governance](fhwa/tech-memo-5-data-governance.md) | D17 | 2026-02-06 | Data governance strategy and maturity model. |
| [Tech Memo 6: Maturity by Use Case](fhwa/tech-memo-6-maturity-by-use-case.md) | D18 | 2026-02-06 | Governance roadmap showing use-case maturity in a governed data fabric. |
| [Use Case List (V3)](fhwa/use-case-list.md) | D9 | 2025-04-01 | Spreadsheet of 63 edge use cases by family, domain and latency, plus research references. |
| [Phase 3 Vendor Interview Findings](fhwa/phase-3-vendor-interview-findings.md) | D25 | 2026-01-11 | Findings from 30+ vendor and practitioner interviews across the ecosystem. |

### FHWA agency workshops

| File | Deliverable | Date | What it covers |
| --- | --- | --- | --- |
| [Workshop Findings: DriveOhio](fhwa/workshops/workshop-findings-driveohio.md) | D6 | - | Findings from the DriveOhio and Ohio DOT architecture workshop, April 2025. |
| [Workshop 1: TxDOT](fhwa/workshops/workshop-1-txdot.md) | D15 | - | TxDOT workshop, March 2025: priorities for low latency, interoperability and less vendor lock-in. |
| [Workshop 2: Alaska DOT&PF and Caltrans](fhwa/workshops/workshop-2-alaska-caltrans.md) | D15 | - | Alaska DOT and Caltrans deep dive on the SOAR project, August 2025. |
| [Workshop 3: Nashville DOT](fhwa/workshops/workshop-3-nashville.md) | D15 | 2025-08-21 | Nashville DOT workshop with Vanderbilt and Q-Free, August 2025. |
| [Workshop 4: TxDOT](fhwa/workshops/workshop-4-txdot.md) | D15 | - | TxDOT workshop, July 2026, on how TxDOT's engagement developed. |

### FHWA CodeFest

| File | Deliverable | Date | What it covers |
| --- | --- | --- | --- |
| [USDOT CodeFest Playbook](fhwa/codefest/codefest-playbook.md) | D13 and D26 | 2026-05-31 | Repeatable approach for building an interoperable edge-to-cloud data fabric at a CodeFest. |
| [CodeFest Recommendations](fhwa/codefest/codefest-recommendations.md) | D26 | 2026-05-31 | Policy recommendations on API-first governance and open technical artifacts. |

### FHWA presentations

| File | Deliverable | Date | What it covers |
| --- | --- | --- | --- |
| [Edge Research Kickoff Deck](fhwa/decks/kickoff-deck.md) | D2 | 2025-01-16 | Research kickoff meeting deck. |
| [Edge Architecture Deck (V2)](fhwa/decks/edge-architecture-deck.md) | D7 | 2025-05-30 | Baseline edge-to-cloud data architecture deck. |
| [Workshops Deck (V3)](fhwa/decks/workshops-deck.md) | D14 | 2025-03-03 | Small-group workshop deck used with agencies. |
| [DriveOhio Workshop Deck](fhwa/decks/driveohio-workshop-deck.md) | D15 | 2025-04-29 | Workshop deck used with DriveOhio. |
| [NODE Presentation](fhwa/decks/node-presentation.md) | - | 2026-03-12 | NODE working group talk: why digital infrastructure needs a shared data layer, March 2026. |
| [NODE Presentation Script](fhwa/decks/node-presentation-script.md) | - | 2026-03-12 | Michelle's spoken script for the NODE presentation. |
| [TxDOT NODE Presentation](fhwa/decks/txdot-node-presentation.md) | - | 2026-05-07 | TxDOT version of the NODE talk: the path to interoperability and an open-source data fabric. |

### Vikasa materials

| File | Deliverable | Date | What it covers |
| --- | --- | --- | --- |
| [DDSG Vikasa OpenITS Briefing: The Data Beneath the Road](vikasa/ddsg-openits-briefing.md) | - | - | Briefing to the FHWA Digital Delivery Stakeholder Group, July 2026, on Vikasa and OpenITS. |
| [Vikasa: The Data Beneath the Road, Executive Briefing](vikasa/executive-briefing.md) | - | - | USDOT executive briefing: why the industry needs an open-source data fabric now. |
| [Vikasa Business Case](vikasa/business-case.md) | - | 2026-06-27 | AI-written business case for Vikasa, drawn from the research corpus. |
| [Vikasa Executive Brief](vikasa/executive-brief.md) | - | - | Short executive brief: open, API-first transportation data fabric. |
| [Why Open Source Matters for Roadway Data](vikasa/why-open-source.md) | - | 2026-12-18 | Vikasa's position on open source, with federal policy, the Apache 2.0 license and its history, and common questions. Draft for review. |
| [Data Sovereignty: Keeping Roadway Data in State Hands](vikasa/data-sovereignty.md) | - | 2026-12-18 | Vikasa's position on states owning their roadway data, keeping it on their own fiber networks and hubs, and running it on commercially available hardware, with federal precedent and state examples. Draft for review. |
| [Physical AI, Built With Us: How AI Can Use Roadway Data](vikasa/physical-ai.md) | - | 2026-12-18 | Vikasa's position on physical AI and roadway data: states keep control, people opt in, anyone can build. Covers federal AI policy and practical uses for agencies. Draft for review. |
| [One Road Event, Many Sources: Canon, Not Translation](vikasa/canon-not-translation.md) | - | 2026-12-18 | Vikasa's response to USDOT's data translation tool request: one shared canon instead of pairwise translation, how systems join through adapters, shared event IDs, and what is built versus next. Draft for review. |
| [How OpenITS Relates to NTCIP and Other Standards](vikasa/openits-and-existing-standards.md) | - | 2026-12-18 | Plain-language answers on how OpenITS fits with NTCIP, SAE J2735, the Traffic Management Data Dictionary, the Work Zone Data Exchange and the national ITS architecture. Draft for review. |

### OpenITS code repository pages

Dated copies of the main pages from the OpenITS and Vikasa code repositories on GitHub, so the library can answer technical questions directly. The live GitHub versions are authoritative.

| File | Source | Copied from | What it covers |
| --- | --- | --- | --- |
| [OpenITS Models README](openits/openits-models-readme.md) | [openits-models](https://github.com/Vikasa2M/openits-models) | 2026-11-24 version | What OpenITS defines, how it relates to existing standards, license, status and how to use it. |
| [OpenITS Standards Alignment](openits/openits-standards-alignment.md) | [openits-models](https://github.com/Vikasa2M/openits-models/blob/main/docs/05-standards-alignment.md) | 2026-11-24 version | Detailed mapping of OpenITS to NTCIP, SAE J2735, the Traffic Management Data Dictionary and the national ITS architecture. |
| [Vikasa Collector README](openits/vikasa-collector-readme.md) | [vikasa-collector](https://github.com/Vikasa2M/vikasa-collector) | 2026-12-06 version | The open-source collector that reads field devices and publishes OpenITS events. |
| [Vikasa Infra README](openits/vikasa-infra-readme.md) | [vikasa-infra](https://github.com/Vikasa2M/vikasa-infra) | 2026-07-22 version | How the messaging infrastructure is generated from a topology file. |

### Vikasa blog posts

Published at vikasa.io/blog. Copied here as plain text so they can be searched with the research.

| Post | Author | Date |
| --- | --- | --- |
| [The Canonical Is Written](vikasa/blog/2026-11-10-the-canonical-is-written.md) | Vikasa | 2026-11-10 |
| [We Don't Want to Be Watched. So Why Do We Keep Handing Over the Camera?](vikasa/blog/2026-10-14-we-dont-want-to-be-watched-so-why-do-we-keep-handing-over-th.md) | Lila Caretti, Student Intern, Vikasa.io | 2026-10-14 |
| [Building a New Earth](vikasa/blog/2026-09-23-building-a-new-earth.md) | Michelle Maggiore, Founder, Vikasa.io | 2026-09-23 |
| [Vikasa: One Shared Data Model (video)](vikasa/blog/2026-09-11-vikasa-one-shared-data-model.md) | Vikasa | 2026-09-11 |
| [What Banking's Open-Data Decade Proves About Transportation's Near-Future](vikasa/blog/2026-08-26-what-bankings-open-data-decade-proves-about-transportations.md) | Deken Palmer | 2026-08-26 |
| [The Open Road Ahead](vikasa/blog/2026-08-21-the-open-road-ahead.md) | Michelle Maggiore, Founder, Vikasa.io | 2026-08-21 |
| [Open Data and American Transportation Leadership](vikasa/blog/2026-08-12-open-data-and-american-transportation-leadership.md) | Vikasa | 2026-08-12 |
| [The Open Road Ahead: Vikasa.io and the Case for an American Transportation Data Fabric (white paper)](vikasa/blog/2026-08-06-the-open-road-ahead-white-paper.md) | Michelle Maggiore, Founder, Vikasa.io | 2026-08-06 |
| [Open Infrastructure, Open Heart](vikasa/blog/2026-08-05-open-infrastructure-open-heart.md) | Vikasa | 2026-08-05 |

