---
title: "Workshop 3: Nashville DOT"
deliverable: "D15"
date: "2025-08-21"
source_file: "D15_Workshop 3_Nashville DOT.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# Workshop 3: Nashville DOT

> Source: D15_Workshop 3_Nashville DOT.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**Memorandum/ Meeting Notes**

**To:** FHWA Core Team, Digital Infrastructure Enablers Data Transformation and Governance Options, Topic HRDI-ADC-11 - How Edge Compute Enables Real-time Applications and Supports Agency Data Management

**RE:** D15_Workshop \#3 – Nashville DOT

**From:** 2M Transformation Services

**Date:** August 21, 2025

**Workshop Summary:**

Nashville DOT hosted a workshop with 2M and 360ns along with Vanderbilt University and traffic signal vendor Q Free on August 15, 2025, in Nashville, TN. There were two participants from the Nashville office of traffic operations, two professors from Vanderbilt University, two vendors, and the 2M/360ns consultant team.

The Nashville Region has deployed various edge technology solutions for low-latency applications, including cameras and detection systems for the I-24 Smart Corridor Project “Smart 24,” a downtown pedestrian protection system based on LiDAR, multiple projects for emergency vehicle/ transit signal priority at traffic signals, and a proof of concept for curb space parking availability. The City is looking to replace all traffic signals with modern “smart” traffic signals that support the research architecture and address acute problems associated with interoperability. Additionally, the current advanced traffic management system (ATMS) will be replaced to facilitate data liberation that mirrors the un-silo’d approach of the FHWA research.

The Nashville workshop was designed to advance use cases and the research architecture given the region’s work as noted above. Participants were fully supportive of the research architecture presented and are looking to implement a similar open standards approach in the region. Participants noted that a **1.) lack of industry standardization was the primary hinderance to this approach.** Other barriers discussed included**: 2.) vendor lock-in, 3.) fragmentation of “smart” infrastructure projects that lack vision for scale, and 4.) operational sustainability of systems.**

**1. ) Data Communications – Standards and API Discussion**

Participants discussed work with standards bodies on legacy programming languages and protocols, including NTCIP. Frustration was expressed predominantly with the unwillingness of organizations representing a legacy approach to ITS to change to modern languages, architectures, and respective documentation for communications protocols.

- Standards like NTCIP (1202 was specifically mentioned) only cover about 40% of device functionality; the rest consists of proprietary objects, so even if standardizing on NTCIP, there remains too much ambiguity for interoperability.

- Vendors may claim compliance, but actual implementation varies, leading to interoperability issues.

- API documentation inconsistencies create integration challenges and require ongoing clarification with vendors. Because vendors keep these “standards” as “proprietary,” obtaining and interpreting vendor-specific information is labor-intensive and often incomplete.

- Compliance testing methods are often emphasized over standardized data models, with verification needed at each system layer creating complexity for validation and acceptance testing. Multiple layers of code and system lockdowns can obscure root causes of data issues. Physical testing and burn-in procedures are common but do not guarantee protocol adherence.

- Precedents exist for compliance checks, but these do not always ensure protocol conformity.

- **Transitioning to API-based solutions was noted as the fastest way to improve interoperability. Standardizing discoverability is critical for device-agnostic integration.**

- AI can accelerate code development for integrations among APIs when documentation is standardized.

While ongoing debate exists about whether standards should be federally mandated or developed collaboratively by states and stakeholders, Nashville stakeholders encouraged a collaborative grass roots effort to work together to determine their own solutions. They noted that open data formats are required to reduce integration efforts and support sustainability. They were adamant that self-documenting APIs should and can provide clear discoverable data structures that can streamline development and troubleshooting. This is an area that participants noted FHWA could support, not by standardizing “what” is in the discoverable data structure, but by supporting the idea that proper API documentation should be required for all technology projects.

**2. ) Vendor Lock-in**

While the discussion around standards and APIs was largely directed to address problems with vendor lock-in, the following specific concerns were voiced:

- Agencies face challenges with proprietary systems and vendor lock-in, restricting access to sensor data and complicating integrations. ATMS systems often limit data extraction via proprietary vendor APIs and protocols.

- Today, each edge sensor requires a unique solution, increasing operational complexity.

- There is a need to document and establish a reference data architecture to guide future implementations and procurement. The goal is to enable more control over data, support edge-to-cloud architectures, and facilitate pre-processing before cloud storage. This should be accomplished by “standards” that remain agnostic to protocols and formats but also require technology solution providers to share API documentation.

**3. ) Fragmentation of Smart Infrastructure Projects**

Participants noted that small-scale deployments lead to fragmentation and integration challenges, and the need to “fix” immediate problems for compliance testing overtakes the need to solve the larger problem related to data standards and APIs as previously noted. Large-scale smart city or corridor projects are preferred for meaningful impact, both for outcomes as well as to better develop an architecture that is scalable for additional sensor types and applications over time.

**4. ) Operational Sustainability of Systems**

Ongoing operations and maintenance are underfunded, leading to staffing shortages and operational gaps. The lack of dedicated ITS staff results in IT managers performing field troubleshooting. Routine maintenance tasks are neglected due to insufficient personnel and resources. Recurring costs, such as software licenses and cloud computing credits, add to operational burdens. Agencies are looking at backing down from cloud first strategies because of on-going costs and concerns about long-term data ownership.

**When asked how the practitioner community can change the approach to transition to systems that are interoperable, scalable, and maintainable:**

Nashville participants shared that in some cases, the standards and languages that are being reaffirmed by standards bodies are actually not needed to facilitate an architecture that supports both low-latency actions and data brokering approaches.

- Stakeholders in Nashville were adamant that if a sensor or consumer of information can publish an API and share the documentation accordingly, then devices become interoperable because the API actually becomes the documentation and therefore the standard. In this modern approach to standardization, any vendor that provides its API codebase is self-documenting, since documentation is autogenerated from the codebase that enables accessibility to the API. (This is why, in the interview questions for Phase 3, vendors will be asked to provide API documentation.) The documentation should include how the device communicates, what it communicates, that its discoverable, and how the discovery happens.

- With API documentation provided, the only software needed is that to connect to each API to realize the specific use case. Nashville participants strongly underscored that this connective software is easy to write and can sometimes be machine/ AI generated, but only if API documentation is provided.

To summarize, even though a lack of standards exacerbates the problem of interoperability, the software surrounding the connective tissues of various edge applications in the transportation ecosystem should be built using an API approach, with the API itself becoming the standard for that particular sensor or devices.

**Here the idea of a development workshop in Phase 3 of the research project was born, since the 2M Team helped to uncover that the lack of standards may be problematic to date, but a new paradigm for open applications must be articulated outside of those defining standards.** The proposed development workshop will be structured as a collaborative event where individuals or teams work on rapid software development. Open API documentation will be a requirement for the workshop, with the end goal of showing what it means to self-publish an API.

If the specific need or challenge is to implement the goals of the research architecture at scale using any sensor type for any use case, the development workshop would center on one or two use cases, include vendors providing sensors and technology solutions contributing to the use case, confirm API documentation among the vendors, and seek to develop code to connect these APIs as the connective tissue of the research architecture. More information will be provided in the 2M Team’s approach to Phase 3 stakeholder involvement tech memo.
