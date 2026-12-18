---
title: "Workshop 4: TxDOT"
deliverable: "D15"
date: "not stated"
source_file: "D15_Workshop 4_TxDOT.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# Workshop 4: TxDOT

> Source: D15_Workshop 4_TxDOT.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**Memorandum/ Meeting Notes**

**To:** FHWA Core Team, Digital Infrastructure Enablers Data Transformation and Governance Options, Topic HRDI-ADC-11

**RE:** D15_Workshop \#4 – TxDOT, held on July 23, 2026 at TxDOT HQ in Austin, Texas

**From:** 2M Transformation Services

**Date:** July 30, 2026

**Workshop Summary:**

TxDOT’s engagement with the FHWA research has advanced well beyond a single workshop. Since Workshop \#1 (March 6, 2025), where TxDOT staff identified low-latency operations, interoperability, and reduced vendor lock-in as priority outcomes for edge computing, the 2M Team has continued to develop the research toward a working answer to those priorities: an open-source, agency-governed data fabric, based on the Research Data Architecture with a transportation-specific implementation called OpenITS, developed following the FHWA Codefest in April 2026. This memo provides documentation for “Workshop \#4,” which is a series of on-going meetings with TxDOT’s strategy, innovation, and IT teams over the past three months.

An in-person workshop was held on July 23, 2026 at TxDOT with Darran Anderson (Senior Director, Strategy and Innovation) and Erika Kemp (Division Director, Strategic Initiatives and Innovation), followed by a dedicated IT-focused follow-up meeting on July 28, 2026 with Suresh Chandrasekaran (TxDOT Data Management). The 2M Team, together with Billy Stalcup of 360 Network Solutions (360ns), presented the Open Data Fabric concept and fielded a substantial set of governance, business-model, and technical questions from TxDOT, which were answered in two written Q&A memoranda delivered July 24 and July 28, 2026. Findings are summarized herein with the following of note:

- TxDOT leadership engaged substantively rather than politely — Darran Anderson followed the July 23 workshop with ten specific, pointed questions on governance, data ownership, and multi-state adoption, indicating the concept is being evaluated as a real strategic option, not a courtesy briefing.

- TxDOT explicitly does not want to replace its ATMS. The framing that resonated most was that the Research Architecture detailed in OpenITS sits alongside existing systems and exposes edge data across platforms, rather than requiring a rip-and-replace — directly addressing the vendor-lock-in and cost concerns TxDOT raised as far back as Workshop \#1.

- TxDOT is taking a deliberate, bottom-up adoption path: build technical confidence with IT and Traffic Operations (TRF) staff first, then elevate to agency leadership (Marc Williams, TxDOT Executive Director) once there is internal consensus — a more cautious but more durable path toward institutional buy-in than a top-down mandate.

- TxDOT sits at the intersection of two federal initiatives — the Digital Corridors Initiative (AASHTO/ITSA/TRB, "Interstate 2.0") and USDOT’s EDC-8 Connected Corridors program, which includes \$200,000 per state earmarked for data-sharing — giving TxDOT both funding and a policy vehicle to act as a founding, "anchor state" for an open data fabric.

- TxDOT IT raised the durability question directly: will an open-source base layer stay active, or go stale once commercial products are built on top of it? This is the central governance question the 2M Team and 360ns must resolve credibly for TxDOT to move forward.

- The standard is deliberately pre-1.0. TxDOT was told directly that engaging now — rather than after other anchor states adopt a version — is TxDOT’s opportunity to help shape what gets locked in at 1.0 for the whole Connected Corridors community, not just for itself.

**Pre-Workshop Fact Finding:**

As background for Workshop \#4 (which is, for the purposes of this memo, held on July 23 and TxDOT’s Austin, Texas HQ), it is useful to trace how the research arrived at this point. Following Workshop \#1’s edge-computing findings, the 2M Team continued the FHWA research (Topic HRDI-ADC-11, "Livin’ on the Edge") toward a governed data architecture, culminating in the following milestones:

1.  **April 14–15, 2026 — FHWA Interoperability CodeFest (Deliverable D26):** Hosted by 360ns, the CodeFest proved cross-vendor data sharing was achievable using canonical schemas across six working groups (signal operations, VRU/incident detection, freight, connected-vehicle/third-party data, the common data fabric/schema layer itself, and GDOT’s siloed reversible-lane ATMS data). The resulting GitHub reference set became the technical foundation for Vikasa’s OpenITS.

2.  **May 7, 2026 — TxDOT NODE Presentation, "Starring Data":** The 2M Team presented "Why Digital Infrastructure Needs an Open-Source Data Fabric" to TxDOT, formally introducing Vikasa.io OpenITS and the concept of a governed data fabric sitting between field devices and applications. The presentation introduced a four-level maturity model — with most agencies, including TxDOT, sitting at Level 1–2 (proprietary silos) and Level 3–4 (governed fabric and platform) framed as the target — and closed with the "Transportation’s Platform Moment" thesis: agencies can keep bolting services onto vendor-locked silos, or build the governed data core that makes interoperability possible.

3.  **June 9–12, 2026 — ITS America Conference & Expo, Detroit:** Continued conversations with Darran Anderson at the ITS America Annual Meeting kept the Vikasa/OpenITS concept active with TxDOT leadership between the May NODE presentation and a formal follow-up workshop, and helped set up the in-person session that followed in July.

4.  **July 23, 2026 — In-person TxDOT Workshop:** The concept was presented formally to TxDOT strategy and innovation leadership, described in detail below.

5.  **July 28, 2026 — TxDOT IT Follow-Up Meeting:** A dedicated technical session with TxDOT’s Data Management team, also described below.

**Workshop Notes:**

**July 23, 2026 — TxDOT Strategy and Innovation Workshop**

The July 23 workshop brought together Michelle Maggiore (2M, lead presenter), Billy Stalcup (360ns, President, technical presenter), Darran Anderson (TxDOT, Senior Director of Strategy and Innovation), Erika Kemp (TxDOT, Division Director, Strategic Initiatives and Innovation), and Suresh Chandrasekaran (TxDOT Data Management). The 2M Team presented the Open Data Fabric proposal - the Research Architecture - emphasizing that legacy standards (NTCIP, SNMP v2) are slow, ambiguous, and inefficient at scale, and that a modern, versioned, self-documenting data model (built on YANG) can decouple data producers from consumers at the edge. Production examples were used to ground the concept: GDOT’s statewide video-sharing layer unifying camera management across 24 districts, and a fabric-based fix to managed-lanes issues (PLCs, gate systems, DMS signs) that were failing inside GDOT’s legacy ATMS. The team proposed a proof-of-concept for TxDOT, noting that Cisco hardware already deployed in TxDOT traffic cabinets can support the architecture without new field investment.

TxDOT’s reaction was substantive engagement rather than a courtesy hearing. Darran Anderson followed the workshop with a list specific questions and observations, sent July 23–24, 2026, including:

1.  What does the future look like — many states agreeing to the framework and contributing integrations into a collective shared system?

2.  Texas could lead in recommending this approach — that is your ask, correct?

3.  Confirming that TxDOT would not need to replace its ATMS — the power is in exposing edge data across platforms.

4.  Who is the consortium or maintaining body — is it an ongoing entity, or is governance still to be worked out?

5.  Is it like a ledger system? How does new work get published to all, and who ensures "open" does not mean junkyard?

6.  What have you heard from Iowa, Utah, or Trihydro — are they aware, and might they be reconsidering their own efforts?

7.  Is GDOT going to champion this approach as an anchor state for its assigned corridor?

8.  Beyond GDOT, SC, and NC DOTs, who else has tried it or discussed it that TxDOT would need to engage?

9.  Who was the champion at FHWA - you mentioned Turner-Fairbanks - and is there a government point of contact too?

The 2M Team and 360ns responded in a written memorandum on July 24, 2026. Key points established for TxDOT include:

- **Vision and ask:** the long-term vision is a network of states running the same open schema, where one state’s integration becomes available to all instead of every DOT re-buying the same work from a vendor. The ask of TxDOT goes beyond an endorsement, it is to become a founding anchor state that helps set governance and contributes integrations.

- **Business model:** the standard itself is free and open (Apache 2.0) permanently.

- **Governance today:** a Technical Steering Committee (TSC) with an operator-weighted majority has been proposed to manage the open source repo: DOTs, not vendors, would hold the deciding vote on schema changes. Change control runs through a git-based versioned schema registry (not blockchain) with a four-tier model (Core, Augments, Deviations, Proprietary) and requires independent, wire-compatible implementations before anything reaches Core.

- **Ecosystem status:** Georgia DOT is the only active state DOT deployment partner and is exploring rebuilding its ATMS on this architecture; Iowa DOT participated directly in the CodeFest; Utah outreach has been initiated but not connected; Trihydro has had no engagement to date; South Carolina and North Carolina DOTs appear as design partners in a modeled I-85 three-state corridor lab. FHWA’s government champions are Katherine Petros and Matthew Corrigan at the Turner-Fairbanks Highway Research Center, with the work tied to BIM for Infrastructure and digital twins.

**July 28, 2026 — TxDOT IT Follow-Up Meeting**

Consistent with TxDOT’s bottom-up adoption approach, a dedicated follow-up meeting was held with Suresh Chandrasekaran of TxDOT IT to pressure-test the concept from an implementation and systems-integration perspective. Suresh noted that prior efforts at a common data model, including the Work Zone Data Exchange, have stalled for years at the conceptual stage, and that many federal data standards are four to five years old, ambiguous, and produce interstate inconsistencies (e.g., lane closure data). Key technical concerns raised included hosting, in-transit transformation, and handling latency at high data volumes without reprocessing for each request.

The 2M Team positioned the Research Architecture as an enabler, not a standards body: it organizes data while agencies define attributes, and it deliberately decouples the data model from the transport layer (NATS, MQTT, or others) so no agency is locked into a specific messaging technology. Standardization happens at the edge (device, switch, or collector) to produce a canonical stream before centralization, which enables phased migration rather than a forklift upgrade. TxDOT IT’s central concern, flagged directly, was whether the open-source foundation will stay active and trustworthy once commercial products are built on top of it, or whether it risks going stale, reinforcing that a credible, DOT-led technical consortium is essential to long-term success. TxDOT reiterated its preference to build technical confidence bottom-up before elevating the conversation to agency leadership.

The 2M Team and 360ns responded to TxDOT’s deeper technical and governance questions in a second memorandum on July 28, 2026. Key points established for TxDOT IT include:

- **Data ownership:** the OpenITS format is published under Apache 2.0 as public property, not a product - if the project stopped tomorrow, TxDOT keeps the files and keeps going. Data never has to leave TxDOT’s network, and switching integrators or vendors becomes an integration project, not a data-conversion project. Multi-state sharing (e.g., through the federal Connected Corridors effort) is opt-in by design, corridor by corridor.

- **Guardrails against a new lock-in:** the schema, toolchain, and reference implementation are public today with no fees, membership, or approval gate. TxDOT (or any vendor) can add fields in its own namespace immediately, and the transport layer is never part of the conformance deal, conforming to the schema commits TxDOT to no specific messaging system, database, or file format underneath it.

- **Versioning discipline:** the large majority of schema change is additive; automated tooling in the build pipeline rejects changes that rename fields, reuse identifiers, or alter existing meanings before they can merge; and every dated edition remains permanently retrievable. The standard is deliberately pre-1.0, which the 2M Team framed as TxDOT’s open window to help decide what gets locked in at 1.0 for the whole Connected Corridors community.

- **Technical adapter layer:** a detailed walkthrough was provided of how existing signal-controller vendors (Econolite, McCain, Trafficware, Yunex) and other roadside devices are ingested at the cabinet with no firmware change, normalized into labeled YANG events with vendor detail preserved in extension fields, and — critically — unrecognized data is published with a lossless fallback rather than dropped. Cisco’s role as edge-compute provider was tied directly to this translation workload running at the cabinet.

**Meeting Closeout:**

TxDOT has not made a commitment to implement he Research Architecture, but the trajectory of this engagement over the past several months, from the March 2025 baseline workshop, through the May 2026 introduction of Vikasa.io and OpenITS, to two substantive rounds of written technical Q&A in the same week, shows an agency moving from awareness to genuine evaluation of an open data fabric as its path out of vendor lock-in. Darran Anderson's own words frame the near-term plan: "get the IT people's thoughts," bring in TRF (Traffic Operations), and build internal consensus before elevating the conversation to TxDOT leadership (Marc/Brandye). The 2M Team will continue to collect feedback and advance the relationship as follows:

- The 2M Team will continue working directly with TxDOT to support this internal consensus-building process and to advance TxDOT toward engaging Vikasa.io and the OpenITS reference architecture as a founding anchor state.

- FHWA engagement would be valuable at this stage: a direct signal from FHWA to TxDOT leadership that this direction is well-regarded and consistent with federal research priorities (BIM for Infrastructure, digital twins, Connected Corridors) could meaningfully accelerate TxDOT's internal consensus-building and elevation to agency leadership.
