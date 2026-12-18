---
title: "Tech Memo 5: Data Governance"
deliverable: "D17"
date: "2026-02-06"
source_file: "D17_Tech Memo 5_Data Governance 2-6-26.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# Tech Memo 5: Data Governance

> Source: D17_Tech Memo 5_Data Governance 2-6-26.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**<span class="smallcaps">EDGE COMPUTING CONCEPTS FOR ROADWAY DIGITAL INFRASTRUCTURE</span>**

How Edge Compute Enables Real-time Applications and Supports Agency Data Management

*Digital Infrastructure Enablers – Data Transformation and Governance Options*

**Tech Memo 5 Data Governance Strategy and Maturity Model**

Prepared for:

Research, Development, and Technology

Turner-Fairbank Highway Research Center

6300 Georgetown Pike

McLean, VA 22101-2296

Prepared by:

2M Transformation Services LLC

20 North Street NW

Leesburg, VA 20176

February 6, 2026

**Contents**

[Forward [1](#forward)](#forward)

[1 Introduction [2](#introduction)](#introduction)

[2 Foundational Governance Framework [3](#foundational-governance-framework)](#foundational-governance-framework)

[2.1 Research Data Architecture [3](#research-data-architecture)](#research-data-architecture)

[2.2 Data Governance Principles [4](#data-governance-principles)](#data-governance-principles)

[2.3 Maturity Model Design [6](#maturity-model-design)](#maturity-model-design)

[2.4 From Framework to Capability Matrices [7](#from-framework-to-capability-matrices)](#from-framework-to-capability-matrices)

[3 Domain Capability Matrices [7](#domain-capability-matrices)](#domain-capability-matrices)

[3.1 Field and Device domain [7](#field-and-device-domain)](#field-and-device-domain)

[3.2 Data Fabric and Semantics domain [9](#data-plane)](#data-plane)

[3.3 Application, Information, and Platform domain [11](#application-domain)](#application-domain)

[4 Practical Implications for IOOs [12](#practical-implications-for-ioos)](#practical-implications-for-ioos)

[5 Works Cited [14](#works-cited)](#works-cited)

**List of Tables**

[Table 1: Field & Device Domain Capability Matrix [6](#_Toc219449856)](#_Toc219449856)

[Table 2: Data Domain Capability Matrix [8](#_Toc219449857)](#_Toc219449857)

[Table 3: Application Domain Capability Matrix [10](#_Toc219449858)](#_Toc219449858)

# Forward

In order to more effectively communicate the strategy presented in this document and deliverables going forward, the Research Team would like to present a set of useful definitions for technical terms that have emerged as core to the effort’s finding to date and next steps. While these terms are often contextualized for use with particular industries, here we offer a set of simple explanations as to how they will be used in this work going forward.

1.  **Data Governance** is the set of rules and standards that ensures enterprise data is accurate, secure, and useful – the *rules of the road* so to speak (forgive me). The practice and processes of governing data is not a point-in-time event or static policy statement stored in a PDF, but an iterative and ongoing process that ensures quality and compliance through the thoughtful application of tools and best practices.

2.  **Governance (in some form) happens in all nine layers** (and three domains) of the Research Architecture. However, for means of stakeholder understanding, primary focus will remain on the *data plane* (e.g. the domain between the device domain and the northbound application domain) as this is where device metadata is normalized for means of interoperability and consistency, leading to a single source of truth.

3.  **Metadata** is *data about data*; essentially, the digital DNA of a given data point. For our means, metadata is not necessarily device data, but the data that inherently structures and identifies that device data, point by point.

4.  **Schema** is a blueprint or map that defines how data is organized. It determines what pieces of information are required, what format they must be in (e.g., a number vs. a date), and how they relate to one another.

5.  **Data Fabric** is an intelligent layer that connects disparate data sources into one unified system. It uses metadata "labels" to automatically find, clean, and share information with the right source. For means of stakeholder understanding, it can be seen as the connective tissue that allows an edge node and northbound application to simultaneously act on data by treating them as part of the same seamless network.

In summary, to achieve true interoperability, like that required to support a high-fidelity or intelligent

digital twin, a data fabric is positioned as an intelligent architectural layer that unifies fragmented

sources (IFC models, edge sensors, compute resources, and cloud databases) into a single, searchable

network. This fabric is powered by metadata, the digital DNA that labels and defines every asset, and is

organized by a common schema, the structural blueprint that ensures data from disparate sources

remains compatible and logically mapped.

Together, these allow systems to automatically understand the relationship between a physical sensor at the edge and its digital counterpart in the application plane, whether a BIM model, operational database, or connected vehicle (CV). To ensure this entire ecosystem remains trustworthy; the process of data governance provides essential "rules of the road," is enforcing the security, quality, and classification standards required to turn raw infrastructure data into actionable business intelligence.

# Introduction

This Tech Memo 5 (Deliverable 17) defines a data governance strategy and maturity model for edge and internet of things (IoT) data by organizing the Research into a single, coherent governance framework for agencies. It achieves several important objectives in advancing this effort’s end goals, including:

- 1\) Leverages the Research Data Architecture to depict how edge data should flow in a modern edge-to-cloud environment

- 2\) Introduces a focused set of data governance principles and policy expectations that apply across the edge‑to‑cloud RDI environment; and

- 3\) Applies a BIM‑aligned maturity model to the Research Architecture.

This emerging governance structure is consistent with broader data governance literature that treats the practice of applying governance to field and device data as a structured framework of principles, processes, roles, and tools, rather than a single or standalone policy statement and will refer to data fabric as a core enabling concept. As such, we must first present a working definition of the term data fabric that is both rooted in established cross-industry best practice, then also contextualized for use in the RDI context.

In a cross-industry context, a data fabric is an architectural layer that sits above disparate data sources to provide a unified, automated, and intelligent way to access, manage, and share data across an enterprise. This broad definition is a synthesis of established industry standards offered by technology research and consulting leaders, most notably Gartner, IBM, and Forrester.

While traditional data management relies on manual integration (extracting data from point A to point B), a data fabric metadata to learn where data is, what it means, and how to deliver it to the user or application that needs it regardless of where that data lives (on-prem, cloud, or the edge). In this sense metadata can be understood as data about data that defines the identity, structure, and relationship of a given data point.

To contextualize this cross-industry definition for means applicable to this research, [^1] we can reference data fabric as an intelligent orchestration layer that leverages active metadata and architectural governance decisions to unify fragmented infrastructure data such as IFC 4.3 models, IoT sensor feeds, and other RDI inputs. It enables seamless, low-latency interoperability between the edge/MEC and northbound applications, automating data classification and ensuring a single source of truth for dynamic system data without requiring the physical/ manual consolidation of those data. While a data fabric may exist across the complete edge‑to‑cloud environment, the key control points for means of this discussion are generally located in Layers 4-5 of the Research Architecture, where schemas, interfaces, quality, and lineage are defined and enforced.

The data governance strategy is made concrete through the capability matrices in Section 4, which define what must be governed in the Research Architecture. The maturity model in Section 2.3 provides the lens for assessing how well these capabilities are supported in practice, distinguishing lower maturity (Levels 1-2) from higher maturity (Levels 3-4) and describing the shift across Policies & Processes, People & Skills, Data & Standards, and Technology & Tools[^2] from ad hoc, project‑specific behavior toward governed, reusable, and often automated patterns embedded in the edge‑to‑cloud data fabric. Together, the capability matrices answer what needs to be governed and where such governance actions are applied to the data in the Research Architecture, while the maturity dimensions answer how well those governance expectations are being met.

In this Tech Memo, data governance therefore means the way agencies specify decision rights, roles, processes, and technical patterns for valuing, creating, managing, and using edge and IoT data across the nine‑layer Research Data Architecture, so that device data can move through a governed data fabric and reliably support operations, safety, planning, BIM, and digital‑twin use cases without recreating silos each time.​

# Foundational Governance Framework

The foundational governance model in this Tech Memo is defined by three elements working together: the Research Data Architecture (summarized in Section 2.1), a set of cross‑cutting data governance principles (defined in Section 2.2), and a BIM‑aligned maturity model (summarized in Section 2.3). The Research Architecture and principles describe where governance applies and what rules should hold across the edge‑to‑cloud fabric, while the maturity model describes how well the capabilities shown in the later matrices (Section 4) are implemented in practice using four BIM‑derived dimensions (Policies & Processes, People & Skills, Data & Standards, and Technology & Tools).

## Research Data Architecture 

The Addendum to Tech Memo 2 positions the 9‑layer Edge Data Research Architecture as a governed data fabric rather than a loose collection of various technical components, providing a natural foundation for the data governance strategy in this Memo. The Research Architecture explicitly separates concerns across layers – from device and edge processing through to shared data definitions and APIs, messaging, business logic, storage, analytics/ digital twins, and infrastructure/ operations – so that each step where data is acquired, transformed, exposed, or stored can carry clear rules for ownership, quality, security, and reuse. Well defined data ingestion, normalization, storage, and access layers are widely treated in IoT and enterprise IT practice as the foundation for data governance, because those are the layers where organizations actually implement policies for schema management, retention, access control, and lineage in day‑to‑day operations.[^3] Here, schema refers to the agreed, structured definition of a data message or record that systems use to create, validate, and interpret data consistently across devices, platforms, and applications*.* Leading IoT and data platforms such as Databricks, AWS IoT, and Azure IoT reference architectures provide these schema‑aware data flows with centralized access management and follow this pattern of embedding governance into the data platform layers rather than handling it only in standalone policy documents.[^4]

To simplify the governance framework for agencies, this Memo – as consistent with the Research Architecture – groups the nine logical layers into three domains[^5] used throughout the maturity model and data governance strategy for means of simplification: a Field & Device domain covering Layers 1-3, a Data domain covering Layers 4-5, and an Application domain covering Layers 6-9. This grouping preserves the architectural rigor of the Addendum while still giving IOOs a straightforward way to assign responsibilities, define capabilities, and assess maturity with a focus on layers 4-5, where the data fabric resides.

- The **Field & Device domain** (Layers 1–3) enables device onboarding and identity management, edge security practices, local filtering and aggregation of data, and configuration and operations for IoT and legacy ITS devices.[^6]

- The **Data domain** (Layers 4–5) is the “data plane” that governs canonical data models and APIs, data feed and stream structures, and the quality and lineage of event flows, reflecting best practices for canonical modeling, streaming data management, and architectural control points where policies can be enforced once and reused widely.[^7]

- The **Application domain** (Layers 6–9) governs data products and business logic, integration of BIM and digital twins, analytics and ML lifecycles, and the shared infrastructure and operations that host the platform, aligning edge data governance with BIM’s focus on lifecycle asset information and CDE‑based integration.[^8]

It is important to note that by defining canonical schemas and APIs at Layer 4 and a governed messaging and streaming fabric at Layer 5 in the Data Fabric and Semantics domain, the Addendum bakes core governance mechanisms directly into the Research Architecture. Canonical data models are widely recognized as a foundation for consistency, interoperability, and trust, especially when they are paired with metadata and lineage tracking that make it possible to see how data flows across systems.[^9] In this framework, data governance policies such as who is permitted to publish or subscribe to particular topics (where “topic” is a named data feed) how long different classes of events are retained, and what validation or quality checks must run before data is accepted onto the shared “data plane” in layers 4-5, rather than being re‑created differently inside every individual application.

## Data Governance Principles

The governance framework in this Tech Memo defines what needs to be governed in the edge‑to‑cloud data fabric by linking the nine‑layer Research Architecture from the Tech Memo 2 Addendum to three governance domains introduced in Section 2.1. It specifies the key domain capabilities within each of these three groupings that agencies must control, standardize, and safeguard, drawing on IoT data management practices, enterprise data governance, and FHWA’s BIM for Infrastructure roadmap so that device data, asset information, and BIM/ digital twin models are treated as part of a single governed information ecosystem rather than separate technical projects. In this structure, the capability rows in the Field & Device (Section 4.1), Data (Section 4.2), and Application (Section 4.3) matrices are the concrete expression of “what is governed” in the edge data fabric.

To define data governance principles, the Research Team drew on industry guidance such as Gartner’s definition of data governance as “the specification of decision rights and an accountability framework to ensure appropriate behavior in the valuation, creation, consumption and control of data and analytics,” along with common principle sets that emphasize accountability, transparency, quality, and security.[^10]

For this Tech Memo, those general principles are tailored to the edge‑to‑cloud context as:​

- **Domain ownership and stewardship**, so that clear decision rights and accountability exist for subject areas such as traffic operations, safety, asset management, and planning.

- **Canonical schemas, rich metadata, and API‑first integration**, so that high‑volume IoT streams are normalized, classified, and exposed consistently as reusable data products instead of bespoke feeds.

- **Lifecycle‑aware retention and curation**, so that only data with enduring value are preserved in governed data products, while transient streams are managed for performance and risk.

- **Security and privacy by design**, so that identity, access control, encryption, auditing, and compliance are embedded across the edge‑to‑cloud fabric rather than bolted on per system.

Effective governance begins with clear domain ownership and stewardship for subject areas such as traffic operations, safety, asset management, and planning, so that accountability for data quality, access, and reuse is unambiguous from the roadside device through to analytics and digital twins. This emphasis on domain ownership is reflected in the way capabilities are grouped by domain and described in Section 4. The domains directly addresses a common gap in current practice, where IOO teams that procure and operate technology platforms are not always the same teams that depend on the data for daily decision‑making: IT or enterprise groups often select and manage edge devices, security controls, and cloud environments, while operations, safety, planning, and asset‑management staff are responsible for interpreting data, acting on insights, and meeting performance targets using Department-specific applications. Without explicitly assigning stewardship across this practical and functional split commonly seen in DOT operating models according to the condensed three-domain view and related capabilities outlined in Section 4, edge and IoT data collection investments can result in technically functional systems whose data are incomplete, inconsistent, or inaccessible to the people who need them most, undermining agency goals.

Consistent with the Research Architecture, this Tech Memo treats canonical schemas and rich metadata, API‑first integration patterns, and lifecycle‑aware retention rules as core governance mechanisms. These mechanisms show up explicitly in the Data domain and Application domain capabilities in Section 4, so that high‑volume IoT streams are normalized and classified consistently and only data with enduring value is preserved as curated data products. Security and privacy by design are treated as cross‑cutting governance requirements that span all three domains and shape both the capabilities and maturity levels, including clear identification of devices and systems, protection of data as it moves and is stored, limiting access to only what users and systems need, and keeping a record of any commands or configuration changes sent from central systems back to the field.

Governance policies therefore specify not only who owns and stewards each subject‑matter data domain, but also how security, privacy, and compliance controls are embedded at onboarding (Field & Device domain), within the data fabric (Data domain), and in applications and platforms (Application domain), consistent with broader BIM‑aligned data governance frameworks that link architecture, controls, and accountability. Similar roadmaps from industry and international organizations likewise emphasize governance policies that assign clear ownership and stewardship, and embed security, privacy, and compliance controls across the full data lifecycle and architecture layers, rather than treating them as stand‑alone checklists.[^11]

## Maturity Model Design

The maturity model in this Tech Memo is designed to measure how well agencies implement the governance framework across the Research Architecture and to provide a practical guide for improving edge data governance over time. It applies a BIM‑based data governance perspective to device‑centric data collection initiatives, giving FHWA and IOOs a structured way to describe “where we are now,” “where we want to go,” and “what changes are needed to get there” in the edge‑to‑cloud data fabric. Rather than treating maturity as a single overall score, the model focuses on specific capabilities within each governance domain so agencies can see nuanced strengths and gaps and tailor their roadmaps accordingly.​​

To reflect edge sensor and related application deployments in practice, the model uses a capability‑by‑domain approach. For each capability in the Field & Device, Data, and Application domains, the capability matrices in this Tech Memo describe how that capability typically looks in practice at lower maturity (Levels 1-2) and higher maturity (Levels 3-4), from siloed, vendor‑specific practices to governed, reusable, and often automated patterns embedded in the edge‑to‑cloud stack. In this Tech Memo, the maturity model is therefore defined at the domain capability level, with lower and higher maturity bands for each capability, and uses the four BIM‑aligned maturity dimensions of Policies & Processes, People & Skills, Data & Standards, and Technology & Tools to characterize the institutional conditions that must be in place for a capability to move from the lower (Levels 1-2) to the higher (Levels 3-4) band.

- In the **lower‑maturity band (Levels 1–2)**, capabilities are usually ad hoc, localized, and project‑specific. Policies & Processes tend to be informal or inconsistent, often confined to individual projects; People & Skills are unclear or under‑resourced, with ownership and stewardship either missing or implicit; Data & Standards are fragmented, vendor‑defined, or duplicated across systems; and Technology & Tools are implemented as one‑off integrations tied to specific devices, platforms, or corridors.

- In the **higher‑maturity band (Levels 3–4)**, the same capabilities are standardized, governed, and often automated: Policies & Processes are documented, enforced, and aligned with broader RDI, BIM, and enterprise data strategies; People & Skills are organized around defined stewardship and ownership roles with clear decision rights and accountability; Data & Standards are based on canonical models, shared definitions, and agreed quality rules applied consistently; and Technology & Tools are implemented as reusable platforms and services backed by the shared edge‑to‑cloud fabric, with automation and monitoring built in.​

Collapsing four levels into these two bands builds directly on TSMO[^12] and BIM maturity concepts but simplifies them to emphasize the main governance objective: helping agencies mature competencies and advance from lower- to higher-maturity by making explicit that moving a capability into the higher band requires coordinated changes in all four dimensions—formalizing policies, assigning and resourcing ownership, standardizing data, and deploying shared platforms and automation—rather than isolated technical fixes.

## From Framework to Capability Matrices

The maturity model defined in Section 2.3 is instantiated in the domain capability matrices in Section 3. For each of the three governance domains (Field & Device, Data, and Application) the matrices in this Tech Memo define a set of capabilities and provide lower‑ and higher‑maturity descriptions for each capability row, expressing how that capability functionally looks in practice at Levels 1-2 (lower) and Levels 3-4 (higher). These descriptions intentionally blend technical patterns with supporting policies, roles, standards, and tools so that each row can be read as an integrated snapshot of how the capability currently operates in an agency.

Taken together, this means the capability matrices describe *what* is being governed in each domain and *how* it appears at lower- versus higher-maturity. As well, the four BIM‑aligned maturity dimensions from Section 2.3 provide a baseline for understanding why a capability sits in the lower or higher band and what must change for an agency to move that capability from a 1-2/ lower mindset to a 3-4/ higher mindset.

# Domain Capability Matrices

This section defines the domain‑specific capabilities that the maturity model evaluates and provides lower‑ and higher‑maturity descriptions for each. For each of the three governance domains, the capability matrices list concrete capability areas and describe how they typically look in practice at lower maturity (Levels 1-2) and higher maturity (Levels 3-4). Each row combines technical patterns with associated policies, roles, standards, and tools into a single observable picture of how that capability operates in an agency, using the four BIM‑aligned dimensions from Section 2.3 (Policies & Processes, People & Skills, Data & Standards, and Technology & Tools) as a diagnostic lens to show not just whether a capability sits in the lower or higher band, but what would need to change to move it forward.

## Field and Device domain

The Field & Device domain covers how agencies manage and secure field assets such as traffic signals, detectors, CCTV cameras, dynamic message signs, environmental stations, and roadside units as part of the device‑edge environment. At lower maturity, these devices are onboarded, configured, and monitored in silos, with inconsistent identifiers, fragmented inventories, ad hoc security settings, and limited visibility beyond individual projects or corridors. At higher maturity, agencies treat field devices as managed ITS assets and edge nodes, using standardized onboarding tied to a central inventory, applying consistent security baselines and firmware management, implementing simple screening of obviously corrupted or redundant data at the source, and managing configurations and status centrally—steps that are essential both for reliable operations and for reducing the cyber‑attack surface created by a widely distributed device population.

For the Field & Device domain, the capability areas focus on the basic lifecycle and operational controls that determine whether field assets behave as unmanaged endpoints or as secure, governable edge nodes. Device deployment and onboarding captures how signals, detectors, cameras, DMS, and RSUs enter the environment and whether they are consistently identified and inventoried. Edge security posture reflects the reality that a large, distributed population of connected devices expands the potential cyber‑attack surface and must be governed through common baselines, credential management, and patching. Local filtering and aggregation are included to recognize that some simple, standardized data‑screening and consolidation at the collection source can improve reliability. Device configuration and operations complete the set by addressing how agencies track versions, manage changes, and monitor the health of field devices, which are essential both for dependable operations and for sustaining more mature levels or data governance.

The Field & Device Domain Capability Matrix (Table 1) describes what must be governed for roadside assets as well as how device onboarding, edge security, local filtering, and configuration/ operations look at lower maturity (Levels 1-2) versus higher maturity (Levels 3-4). At lower maturity, device deployment, security, local data filtering, and configuration are handled project by project or site by site, with inconsistent procedures, unclear responsibilities, fragmented inventories, often relying on manual cabinet‑level fixes. At higher maturity, these same functions are managed as coordinated programs, where onboarding follows a standard process, ownership and stewardship roles are defined, identifiers and inventories are consistent, and security and configuration are governed through shared baselines, central tools, and repeatable workflows.

​

| **Capability Area** | **Lower Maturity** | **Higher Maturity** |
|----|----|----|
| Device Deployment and Onboarding | Field devices are added to agency networks in an ad hoc fashion, with inconsistent identifiers and separate inventories for each project, corridor, or vendor system. | Field devices are onboarded through a standardized process, with unique, persistent identifiers and a centralized inventory that links each device to an asset/ asset location and configuration records. |
| Edge Security Posture | Security settings for field devices and cabinets are configured site by site; passwords and certificates are managed locally and sometimes at factory settings; patching and firmware updates for devices such as controllers, cameras, and roadside units are irregular. | Agencies apply a defined edge security baseline for field devices, with centralized management of credentials and certificates, routine patching and firmware updates for sensors, and centralized monitoring for unauthorized changes or access. |
| Local Filtering and Aggregation | Most raw sensor data is passed upstream without local filtering or quality checks; aggregation logic is custom for each project or vendor. | Agencies apply simple, standardized rules at the field edge or cabinet to screen out obviously invalid or redundant readings (for example, out‑of‑range environmental values). |
| Device Configuration and Operations | Configuration is handled device by device; configuration files and versions are scattered; operators discover problems reactively when devices fail or data disappears. | Agencies manage field‑device configurations and firmware centrally, track versions and change history for key assets (for example, signal timing, detector layouts, DMS messages, RSU applications), and usage monitoring dashboards and work orders to manage operations proactively. |

<span id="_Toc219449856" class="anchor"></span>Table 1: Field & Device Domain Capability Matrix

## Data Plane

The Data domain (again, referred to simply as the “data plane”) addresses how agencies define, govern, and operate the shared event and data layer that sits between devices and applications, including canonical data models, APIs, streaming topics[^13] (such as Kafka and MQTT), metadata, and quality and lineage for key event streams. At higher maturity, agencies and vendors agree on canonical event schemas and APIs, use shared topics and a schema/ contract layer to connect systems, and manage quality, metadata, and lineage at this data plane so that signals, sensors, connected vehicles, ATMS, and digital twins can all have data accepted into the data plane, while safety and operations logic runs unchanged across vendors and deployments.

The capability areas resident in the data plane have been identified to reflect the core functions of the interoperability gateway and are built around canonical data definitions and shared APIs. Canonical event schema and models are centrally defined and enforced because they describe the shape and meaning of key operational events and commands in a way that different systems can consistently interpret, whether those schemas are curated by agencies or generated and exposed through self‑documenting APIs and related tooling. APIs and topics enabling interoperability represent a shift from bespoke, system‑specific integrations to a common set of interfaces and event channels that multitudes of applications and platforms can publish to and consume from over time. Schema registry, contracts, and metadata are included because a governed contract layer (for example, OpenAPI, JSON Schema, or a registry service) allows data payloads and interfaces to evolve without breaking downstream systems. Quality, lineage, and observability complete the set by ensuring that once data are on the data plane, agencies and their partners can trust them, trace them, and operate the plane as a critical piece of infrastructure rather than as a black box.

The Data Domain Capability Matrix (Table 2) shows how the shared data layer evolves from bespoke, point-to-point connections to a coordinated and interconnected fabric of stage gates enabling passage of governed data through the architecture. At lower maturity (Levels 1-2), schemas, APIs, topics, and quality practices are defined separately by vendors and projects, with point‑to‑point integrations, limited stewardship, and little reuse across applications. At higher maturity (Levels 3-4), canonical event models, shared APIs and topics, contract/ registry services, and quality and lineage controls are coordinated as part of a common data plane, with agreed standards, assigned owners, and platform services that many systems can use in a consistent way.

| **Capability Area** | **Lower Maturity** | **Higher Maturity** |
|----|----|----|
| Canonical Event Models and Schemas | Each system or vendor defines its own message formats for events such as signal states, VRU detections, probe data, and alerts; in many cases, corresponding documentation is in PDFs and rarely reused. | A shared set of canonical event schemas is defined and governed, with clear rules for vendor extensions and versioning; schemas are exposed through machine‑readable API or middleware documentation so they can be discovered and validated automatically rather than buried in PDFs. |
| APIs and Topics for Interoperability | Integrations rely on bespoke APIs and topics for each system; ATMS, safety applications, and digital twins each subscribe to different feeds, and logic must be rewritten for each combination. | A common set of APIs and topics is used as an interoperability gateway layer; systems publish and subscribe to these shared topics so that once data share a common shape and logic, applications can be reused across vendors and deployments. |
| Schema Registry, Contracts, and Metadata | There is no single place to find authoritative schemas or metadata; changes to payloads are introduced without process or notice, and systems consuming such data must be patched one by one. | A schema registry and API contract layer (for example, OpenAPI and JSON Schema) is used to advertise canonical models, validate payloads, and manage evolution, so that adapters and applications may be updated via predictable, commonly accepted processes. This layer represents the *single source of truth* for agency data and is referred to as the “data plane.” |
| Quality, Lineage, and Observability | Data quality checks and lineage are handled inside individual applications (if at all); it is difficult to trace where an event came from, how it was transformed, or why it may be missing, inaccurate or corrupt. | The data fabric enforces basic quality rules by capturing lineage at key hops up and down the architecture; it allows agencies to know data source and destination, how it may have been normalized (or corrupted), monitors latency, throughput, and error rates for critical feeds; makes it possible to treat selected data flows as authoritative sources for reporting, analysis, and decisions. |

<span id="_Toc219449857" class="anchor"></span>Table 2: Data Domain Capability Matrix

## Application Domain

The Application domain covers how agencies turn the shared data fabric into reusable cross-agency use cases. At lower maturity, applications, dashboards, and models are developed one use case or program at a time, each with its own data feeds, environments, and support arrangements. Such an approach limits reuse and complicates consistent application of sound governance principles. At higher maturity, agencies treat upper‑layer applications and information services as shared capabilities built on top of the common data fabric, so that data products, analytics, and digital twins can be reused across multiple programs and domains.

For the Application domain, the capability areas are chosen to reflect how this value is delivered and governed. Data products and shared services are included because they represent the point where canonical events are packaged into reusable, documented feeds and APIs that multiple applications can consume. BIM, digital twins, and asset information form a capability area to capture how IFC‑aligned asset models coming from the Data domain are integrated into common data environments with live operational events, bridging project delivery and operations. Analytics and machine‑learning lifecycle is included because many edge computing use cases, such as conflict detection and traffic optimization, depend on models that must be developed, deployed, monitored, and refreshed on top of the shared fabric. Application and platform operations completes the domain by focusing on how applications that use the fabric are deployed, secured, and managed across edge, near‑edge, and cloud in a way that reduces duplication, enforces governance, and supports long‑term interoperability.

The Application Domain Capability Matrix (Table 3) details how the data fabric enables increased efficiency and sophistication in northbound uses of system data, enabling an evolution from isolated solutions to coordinated/ shared services. At lower maturity (Levels 1-2), data products, BIM/digital‑twin integration, analytics, and application/ platform operations are typically built one use case or program at a time, with project‑specific dashboards, models, environments, and support arrangements. At higher maturity (Levels 3-4), agencies manage these capabilities as coordinated services, enabling definition of reusable data products and feeds. At higher maturity, BIM models and increasingly intelligent twins are integrated via shared models and environments, analytics and ML lifecycles follow common patterns, and applications run on shared, governed platforms that support multiple domains and use cases.

| **Capability Area** | **Lower Maturity** | **Higher Maturity** |
|----|----|----|
| Data Products and Shared Services | Dashboards, reports, and APIs are developed per project or program, each with its own data feeds and assumptions; minimal reuse is possible across operations, planning, and safety teams. | Agencies define reusable data products and services backed by the shared fabric (e.g., a standard intersection safety feed, standard signal performance feed, standard work‑zone event feed) enabling broad consumption and reuse across applications functional priorities. |
| BIM, Digital Twins, and Asset Information | BIM models and digital‑twin views are used primarily within design and construction projects and are only loosely connected to live operational data streams. | Asset‑related canonical models are aligned with BIM and IFC categories, and digital twins are connected to live events (e.g., VRU conflicts, hard‑braking alerts, and signal timing changes) through shared identifiers and common data environments. |
| Analytics and Machine‑Learning Lifecycle | Analytics and ML models are prototyped in isolated environments; deployments are manual; data lineage and configuration informing a given application/ business output is difficult to trace. | Analytics and ML workloads consume canonical events from the fabric, are deployed on shared platforms, and evolve through managed lifecycles (including versioning, monitoring, and retraining), so that models can be reused across corridors and applications. |
| Application and Platform Operations | Each major application (ATMS, safety analytics, dashboards, BIM, digital‑twin viewers) stands up its own data architecture, leading to duplicated security, logging, and operational requirements. | Applications are hosted on shared platforms that span edge, near‑edge, and cloud and enforce common security, access control, logging, and cost‑management patterns for all workloads resident in the data fabric, reducing duplication and vendor lock‑in. |

<span id="_Toc219449858" class="anchor"></span>Table 3: Application Domain Capability Matrix

# Practical Implications for IOOs

The governance framework and maturity model in this Tech Memo are intended not only as an internal self‑assessment tool, but also as a contracting and oversight aid for IOOs that procure edge, data, and platform services from vendors and integrators. Phase 3 vendor interviews underscored that the decisive barrier to scaling digital infrastructure is rarely raw compute or connectivity; it is whether agencies can define interoperable data expectations in a way that survives changes in vendors, platforms, and deployment locations. Even when IOOs do not operate the full stack themselves, they remain accountable for the data plane. As such, these IOOs require a level of architectural and governance clarity in order to demand and procure solutions that promote reuse and data governance best practice as standards that cannot be compromised.

The domain capability matrices and maturity model provide a practical checklist for that job. For each of the three governance domains, the matrices describe what “lower‑maturity” (Levels 1-2), and “higher‑maturity” (Levels 3-4) behavior looks like in terms of device onboarding, edge security, canonical models and APIs, schema contracts, data products, BIM/digital‑twin integration, analytics, and platform operations, explicitly linking technical deployment practices with mandatory expectations for policies, roles, standards, and tools. IOOs can use these capability rows and maturity bands to translate architectural goals into procurement-ready language in directing vendor-partners, for example by asking that any new systems:

- Support reusable, cross‑domain integration by exposing clear, well‑documented APIs based on shared data definitions, rather than relying on one‑off, custom connections between individual devices and applications.

- Anticipate future changes to data formats and interfaces by using explicit contracts and versioning, so that new fields and message types can be introduced without repeatedly breaking downstream tools and integrations.

- Expose built‑in and configurable governance controls – such as user and device identity, permissions, activity logging, and data‑retention settings – in ways that agencies can efficiently manage and audit, instead of hiding these functions inside proprietary platforms.

- Treat shared data‑definition and messaging capabilities as a common data plane for the agency, with application‑specific databases acting as consumers of that plane – rather than the primary integration point – so multiple applications can draw from the same governed streams instead of creating new silos.

- Build an application agnostic shared data fabric to be implemented on widely available API‑gateway, schema‑management, and streaming platforms, so that agencies can apply common governance patterns and reduce vendor lock in.

Phase 3 interviewees also emphasized that procurement and governance must move in tandem if agencies are to cross the critical hurdle between lower and higher levels of maturity. Vendors commonly reported that they do/ can support open APIs, shared data planes, and common security patterns when IOOs specify these expectations clearly and consistently, but also that solicitations often reward short‑term functionality over long‑term interoperability and reuse. By aligning procurement mandates, RFP requirement, and vendor evaluation criteria with the capabilities and higher‑maturity behaviors defined in this Tech Memo (e.g. canonical contracts and robust API documentation over device‑specific integration abilities) agencies can leverage the maturity model as a practical lever to shift the market toward governed, reusable edge‑to‑cloud data fabrics rather than technically successful one‑off pilots that do little to alleviate data silos, resulting in unforeseen expense and prolonged vendor lock in.

# Works Cited

[^1]: Sources include:

    Maurya, A., Mobin, J., & Rafique, M. M. (2022). Towards data gravity and compliance aware distributed deep learning on hybrid clouds. *2022 IEEE 29th International Conference on High Performance Computing, Data and Analytics Workshop (HiPCW)*, 53–58. [https://doi.org/10.1109/hipcw57629.2022.00012](https://www.google.com/search?q=https://doi.org/10.1109/hipcw57629.2022.00012)

    2\. Ataei, P. (2024). Cybermycelium: A reference architecture for domain-driven distributed big data systems. *Frontiers in Big Data*, *7*. <https://doi.org/10.3389/fdata.2024.1448481>

    Gieß, A., & Hutterer, A. (2025). The future of data management: A delimitation of data platforms, data spaces, data meshes, and data fabrics. *Information Systems and e-Business Management*. <https://www.econstor.eu/bitstream/10419/335114/1/10257_2025_Article_707.pdf>

[^2]: From FHWA’s BIM for Infrastructure.

[^3]: Microsoft, *Requirements for governing data – Cloud Adoption Framework:*  
    <https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/cloud-scale-analytics/govern-requirements>

[^4]: Examples from Enterprise IT Vendors include:

    Databricks – Data governance with Databricks  
    <https://docs.databricks.com/aws/en/data-governance/>​

    AWS – Data management, IoT Lens (governance through IoT data management patterns)  
    <https://docs.aws.amazon.com/wellarchitected/latest/iot-lens/data-management.html>​

    Microsoft – Azure IoT services Reference Architecture (security, schemas, access control across layers)  
    <https://www.qualiero.com/en/download-handler.html?dl=18220>

[^5]: In this Memo,* domain* means a group of adjacent layers in the 9‑layer research data architecture that are governed together because they share similar responsibilities, skills, and tools. This usage is consistent with common IT practice where domains denote coherent areas of responsibility (such as security, data, or application domains) rather than individual components.

[^6]: Device Authority. (2024, October 3). *The Best Practices for Effective IoT Device Management.* Retrieved from [https://deviceauthority.com/the-best-practices-for-effective-iot-device-management/deviceauthority](https://deviceauthority.com/the-best-practices-for-effective-iot-device-management/)​

[^7]: Alation. (2025, June 1). *Canonical Data Models: A Comprehensive Guide.* Retrieved from <https://www.alation.com/blog/canonical-data-models-explained-benefits-tools-getting-started/>.

[^8]: Federal Highway Administration. (2021, June). *Advancing BIM for Infrastructure: National Strategic Roadmap*(FHWA‑HRT‑21‑064). Washington, DC: U.S. Department of Transportation.

[^9]: Alation. (2025, June 1). *Canonical Data Models: A Comprehensive Guide.* Retrieved from <https://www.alation.com/blog/canonical-data-models-explained-benefits-tools-getting-started/>.

[^10]: Gartner. (2021). *Data and analytics governance: From principles to practice* (Gartner Research ID G00747712). Gartner, Inc.

[^11]: Examples of policy components of data governance strategies from Enterprise IT Vendors and supporting literature include:

    Databricks, “Data governance with Databricks,” 2025. <https://docs.databricks.com/aws/en/data-governance/>

    Acceldata, “Data Governance Best Practices for Security and Control,” 2025. <https://www.acceldata.io/blog/implementing-data-governance-best-practices-for-security>

    UNCTAD, “Overview of data principles,” 2025. <https://unctad.org/system/files/information-document/cstd-wgdg-overview_data_principles_en.pdf>

    IBM Research, “Data Governance and Compliance,” 2021. <https://research.ibm.com/projects/data-governance-and-compliance>

    Actian, “What is a Data Governance Policy?” 2025. <https://www.actian.com/data-governance-policies/>

[^12]: Federal Highway Administration. (2017). *Capability Maturity Concepts for TSMO*, FHWA-HOP-19-011. U.S. Department of Transportation.  <https://ops.fhwa.dot.gov/publications/fhwahop19011/ch1.htm>

[^13]: In this Tech Memo, “Kafka” and “MQTT” are used as familiar examples of event‑streaming and messaging technologies that organize data into named data feeds or “topics” for publish/ subscribe integration. Kafka represents a class of high‑throughput, persistent streaming platforms, while MQTT represents lightweight messaging protocols optimized for IoT devices; both are widely referenced in IoT architectures that bridge device data into an enterprise data fabric.
