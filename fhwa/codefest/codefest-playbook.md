---
title: "USDOT CodeFest Playbook"
deliverable: "D13 and D26"
date: "2026-05-31"
source_file: "D13_& D26_Codefest Playbook_5-31-26.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# USDOT CodeFest Playbook

> Source: D13_& D26_Codefest Playbook_5-31-26.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**Memorandum/** **Interoperability Codefest Playbook**

**To:** FHWA Core Team, Digital Infrastructure Enablers Data Transformation and Governance Options, Topic HRDI-ADC-11 - How Edge Compute Enables Real-time Applications and Supports Agency Data Management

**RE:** D26_Codefest Playbook

**From:** 2M Transformation Services & 360ns

**Date:** May 31, 2026

This Codefest Playbook documents a working, repeatable approach for building an interoperable edge-to-cloud data fabric for roadway data integration, with a specific focus on proving high-value edge use cases in a collaborative development setting. The April codefest sessions demonstrated that it is feasible to decouple data producers from data consumers by normalizing heterogeneous device outputs into shared event types and publishing them over a common messaging layer. This pattern allows edge applications, analytics, simulations, and operational workflows to interact with canonical events rather than each vendor’s native payloads or access patterns.

The Codefest was designed around the practical needs of edge-enabled roadway use cases, including signal operations, vulnerable road user detection, safety alerting, connected vehicle integration, and related real-time operational workflows. Participants converged on a practical reference topology that aligns with the nine-layer research architecture: field devices and source systems feeding edge pollers or gateways, local cabinet-level messaging nodes, a central messaging fabric, operational data stores and observability tools, and multiple northbound applications.

Within this topology, the group validated NATS (a lightweight, high‑performance messaging system) paired with Protobuf (a compact binary serialization format) as a strong default choice for the event‑driven data fabric, with MQTT (an IoT‑oriented publish/subscribe protocol) retained as a viable option where existing deployments or compatibility requirements make it preferable. At the same time, the emerging **Vikasa GitHub** reference environment (further explained in this Memo) uses YANG (a structured data‑modeling language widely used for network and device configuration) as the authoritative source for the same canonical models, providing a first‑class option for configuration‑style and management interfaces alongside event transports. For the Codefest, messaging choices were treated as implementation details beneath a higher‑level commitment to shared event types, topic patterns, and interface expectations, so agencies can implement those common models using NATS+Protobuf, MQTT, YANG‑based interfaces, or other languages over time without changing the underlying semantics.

The Codefest also confirmed that shared modeling is at least as important as transport. This Playbook recommends and illustrates a layered schema strategy: use canonical event families and topic trees to support streaming interoperability for edge use cases, define formal schemas and extension rules to keep vendors aligned, and allow transport-specific bindings while preserving common semantics and governance. In practice, participants focused on a manageable initial set of event families such as signal phase state, vulnerable road user detection, incident and safety alerts, connected vehicle state or TIM-related messages, timing commands, and selected metadata events.

Finally, the Playbook captures a minimum viable setup sequence and run book that future organizers can reuse. It outlines how to select source systems, assign ownership of adapters or pollers, stand up the messaging fabric, load shared topic trees and schemas, and execute demonstrations that exercise the architecture in support of real-world edge deployments. As such, this document serves as a lab-in-a-box guide: it translates the research architecture and governance concepts into concrete patterns, configuration choices, and procedural steps that IOOs, DOTs, and their partners can replicate and extend in subsequent Codefests, pilots, and edge deployment programs, using the *Vikasa GitHub environment* <https://github.com/2MVikasa> for the underlying technical assets.

**1. Introduction and Objectives**

This Playbook documents how to design, host, operate, and repeat an Interoperable Edge Codefest that advances FHWA’s Digital Infrastructure Enablers program and the data-governance strategy described in the expanded 360ns Codefest scope. It is based on the April 2026 Codefest sessions and supporting notes, including the FHWA kickoff, the April 15 working sessions, the technical architecture discussions, the FHWA readout, and the event schedule. The Codefest was organized not simply as a workshop, but as a hands-on interoperability lab focused on proving real-world edge use cases through shared data models, messaging patterns, adapters, and validation workflows.

As background, the Codefest expanded the original vendor-workshop concept into a research-grade activity that also supports practitioner outreach while operationalizing core themes from the broader FHWA effort. These themes include canonical schemas, shared APIs and topic structures, schema-registry and contract concepts, interoperability gateways, governed edge-to-cloud data fabrics, and related maturity-model ideas. In practice, the event was designed to let agencies, vendors, developers, and researchers work together to define common event models, configure adapters, exercise a lab-scale messaging fabric, and validate interoperability patterns that support signal operations, vulnerable road user detection, connected-vehicle integration, safety alerts, and other edge-enabled roadway applications.

The purpose of this Playbook is to provide a reusable “lab-in-a-box” guide that another DOT, IOO, university, or FHWA-supported team can use to recreate a similar event with less design effort and less ambiguity. The Playbook combines event guidance, architecture and run-book material, validation workflow guidance, operational checklists, and representative schema-pattern examples into a single reference document. Its role is to serve as the authoritative narrative guide for planning, operating, and replicating the lab, while machine-readable and executable artifacts remain outside the document in technical repositories and working folders.

The project team is also working toward a comprehensive Vikasa GitHub-based reference environment that makes it easier for participants to share schemas, adapter prototypes, validation tools, example payloads, reference implementations, and selected configuration assets. That remains an active goal, and the team will continue to pursue it as fully as possible within the original scope of work. However, because multiple vendors contributed artifacts from different environments, licenses, and repository structures, Vikasa is best understood as a living technical environment rather than a single frozen repository deliverable for this phase. Accordingly, this Playbook references Vikasa and related external technical artifacts where appropriate, while recognizing that the Playbook itself remains the primary narrative and operational guide.

Vikasa is intended to provide a practical technical foundation for future Codefests, pilots, and follow-on deployments. It serves as the GitHub-based home for machine-readable schemas, reference implementations, conformance materials, and implementation guidance that support the Codefest architecture and workflow. In that sense, this Playbook explains how to organize and run the interoperability lab, while Vikasa provides the underlying technical assets that future teams can reuse during event preparation, live implementation, validation, and post-event replication.

Finally, this Codefest Playbook operationalizes the higher-maturity data-governance patterns defined in Tech Memo 5 (D17) and the use-case maturity analysis from Tech Memo 6 (D18) by testing them in a live edge-to-cloud environment with real systems and mixed stakeholders. It also supports the large-group stakeholder outreach intent associated with Deliverable D13 by translating governance and architecture concepts into a hands-on interoperability lab that agencies, vendors, developers, and researchers can directly evaluate and improve.

**<u>Scope Alignment</u>**

The expanded 360ns scope describes a reusable Codefest Playbook as a document that captures agendas, participant roles, lab hardware and software setup, templates, and lessons learned so that other organizations can replicate the interoperability lab with minimal additional setup. This Playbook is structured to satisfy that need by combining several documentation functions into one: the event playbook deliverable, the architecture and lab run book, the conformance and validation how-to, and the refined agenda and host checklist.

This integrated format reflects how the April Codefest was actually conducted. The event combined strategy, governance, architecture, schemas, messaging, demos, logistics, and follow-on discussion in a single workflow, so a combined document is more practical than a set of separate narrative files. It also reflects the reality that edge interoperability work is most useful when technical patterns, operational guidance, and governance considerations are documented together rather than in isolation.

The Playbook also aligns with the Codefest’s broader purpose as both a technical lab and a stakeholder-engagement mechanism. It supports the use-case maturity and data-governance work by translating abstract principles into a hands-on event structure that agencies, vendors, and researchers can test, critique, and improve. In that sense, the Playbook is intended not only to document what happened in April 2026, but also to provide a foundation for future edge-focused interoperability events, pilot efforts, and implementation planning.

**<u>What This Playbook Covers</u>**

This Playbook is intended to help future organizers do four things well.

- Plan and host a multi-day interoperability Codefest with the right mix of federal, state, local, vendor, and research participants.

- Stand up a reference data pipeline and messaging fabric that demonstrates the nine-layer research architecture in operational form.

- Run focused use-case demonstrations that prove shared schemas, topic trees, adapters, and actuation or decision-support patterns across heterogeneous systems.

- Document lessons learned, validation methods, external technical artifacts, and follow-on needs so the event can inform governance guidance, pilots, and future procurement language.

The Playbook is designed to be practical rather than theoretical. It explains how to move from pre-event preparation into a functioning interoperability lab, how to frame the technical work around edge use cases, and how to organize the event so that architecture decisions, schema work, and demonstrations reinforce one another. It also provides representative examples, including generalized schema-package patterns, to make the guidance more concrete for future adopters.

This Playbook does not attempt to replace external technical repositories, machine-readable schemas, prototype adapters, or executable validation scripts. Instead, it explains how those artifacts fit together, how they support the event, and how future teams can organize and use them during preparation, live implementation, and post-event replication. The project team is also working toward a comprehensive Vikasa GitHub-based reference set that makes it easier for participants to share schemas, adapter prototypes, validation tools, example payloads, and selected configuration assets. Because multiple vendors contributed artifacts from different environments, licenses, and repository structures, Vikasa is best understood as a living technical environment rather than a frozen narrative deliverable. This Playbook therefore remains the primary narrative and operational guide, while Vikasa provides the machine-readable and executable artifacts that future Codefests, pilots, and deployments can reuse.

**<u>Edge Project Workstreams Contained Herein</u>**

Consistent with the expanded 360ns scope, this Playbook reflects four integrated technical workstreams.

- Canonical data models and schemas for edge events such as traffic signals, vulnerable road user detections, connected-vehicle state, safety alerts, and timing commands are introduced in Sections 1 and 4 and further supported by the technical artifacts described in the Vikasa Appendix.

- The interoperability gateway and messaging fabric aligned with the nine-layer research architecture are described in Section 4 (Reference Architecture and Lab Topology) and reinforced through the example use cases and demos.

- Adapters, conformance steps, and validation methods that check schema compliance, reliability, and reproducibility are covered in the Conformance and Validation Workflow portion of Section 4 and in the Example Use Cases and Demos subsection in Section 4.

Governance, guidance, and replication patterns to help agencies scale Codefest results into pilots and future deployments are captured in the Lessons Learned and Conclusions section, supported by the host logistics checklists and references to external technical artifacts and recommendations.

**2. Participants and Roles**

A successful Codefest depends on combining technical implementers with policy, operations, and deployment stakeholders. The April 2026 notes show that value came not only from technical experimentation but also from bringing together people who understood controller and sensor behavior, DOT operations, procurement, federal guidance, digital twins, AI at the edge, and data governance.

**<u>Care Participant Categories</u>**

Given this Codefest is part of the larger previously referenced research program, the following participant groups were included.

- **FHWA and federal participants.** FHWA participants framed the event within the broader Transportation Digital Infrastructure vision, with emphasis on BIM/IFC alignment, vendor-neutral interoperability, edge computing for low-latency use cases, and secure-by-design architectures. Future Codefests may consider that FHWA has a clear opening role, a readout role, and opportunities to react to draft patterns, governance proposals, and pilot concepts, as the Federal direction was greatly appreciated by participants.

- **State DOTs and local agencies.** Agencies such as GDOT, Iowa DOT, and local partners bring real deployment constraints, existing system architectures, data-ownership concerns, and practical use cases such as managed lanes, incident response, travel time, and traffic operations. Their role is essential because the Codefest is not just about proving technology; it is about proving patterns that agencies can own, procure, and scale.

- **Vendors and platform providers.** Vendors contribute controllers, sensors, RSUs, analytics, interfaces, and operational realities about proprietary outputs, legacy constraints, and integration burdens. The scope anticipated participation from at least two vendor systems on the messaging fabric, and future replications should preserve that expectation because it is central to proving interoperability rather than single-stack integration.

- **Universities and research partners.** University partners contributed LiDAR, V2X, edge-AI, and agent-based monitoring ideas, helping push the event beyond straightforward integration toward experimentation with future-state operational patterns. Their role is especially useful for prototype use cases, evaluation methods, and architectural options that may not yet be productized.

- **System integrators and developers.** The integrator role includes standing up the shared infrastructure, managing schema and topic-tree work, creating prototype adapters, and keeping the event moving from concept to demonstration. These teams may maintain the GitHub repositories and the validation harnesses that support the live event, even if those artifacts are not fully presented during the sessions.

**<u>Working Group Model</u>**

Pre-read materials and the event notes support a working-group model in which several domain teams share a common data fabric and schema effort. Example group themes include signal operations and metrics, VRU and incident detection, connected vehicle and third-party data, and common data fabric/schema work. Each working group should identify one or two concrete use cases, required source systems, a target data flow, and a short demo goal tied to the common fabric in advance of the Codefest

A dedicated common-data-fabric or schema layer team is especially important. Codefest notes repeatedly emphasize topic trees, shared event types, schema-first modeling e.g. JSON, Nats.io, YANG, extension rules, and the need to reduce translation burden for northbound applications.

**3. Event Format and Agenda Template**

The April Codefest materials suggest a repeatable event pattern with pre-event preparation, a kickoff and framing session, intensive working sessions, focused technical reviews, and a structured FHWA readout. This structure should remain largely intact in future replications because it balances strategy, collaboration, and hands-on delivery.

**<u>Pre-event Preparation</u>**

The scope and working-group frameworks make clear that the event should not begin from a blank page. Before the in-person event, teams should define draft canonical models, identify likely topic trees, stand up at least a preliminary broker environment, inventory source systems, and sketch adapter responsibilities so the in-person sessions are used for convergence and testing rather than initial discovery.

Pre-event preparation should also include identifying one or more flagship demos. In the April Codefest sessions, these included travel-time and variable-speed-limit concepts, LiDAR-to-DMS flows, red-light-running and incident topics, northbound visualization, and controller-data transport demonstrations.

**<u>Suggested Event Sequence</u>**

A repeatable format based on the April schedule and notes is shown below.

| **Activity** | **Purpose** | **Suggested Content** |
|----|----|----|
| Kickoff block | Set vision and shared language | Welcome, FHWA (or sponsor DOT) framing, participant intros, goals, working-group assignments |
| Architecture block | Align on technical approach | Data-fabric overview, messaging architecture, topic-tree design, schema strategy, use-case framing |
| Working sessions | Build and troubleshoot | Adapter wiring, schema refinement, broker setup, demo preparation, validation checks |
| Demo block | Prove end-to-end flows | Short, focused demos tied to pre-work outputs and shared infrastructure |
| FHWA / sponsor readout | Summarize outcomes and next steps | Presenter handoffs, 5-minute segments, Q&A, future pilots and guidance discussion |

**<u>Clean Agenda Template</u>**

A simplified agenda template for reuse can be presented as follows.

**Day 1**

- Arrival, setup, and welcome.

- Codefest vision and objectives.

- FHWA/ sponsor opening remarks.

- Participant introductions and working-group framing.

- Initial technical alignment and breakout sessions.

**Day 2**

- Morning architecture review and shared-language reset.

- Working group build sessions.

- Midday progress check and schema/topic-tree review.

- Afternoon technical demos and troubleshooting.

- FHWA/ sponsor readout and discussion.

**Pre-work Lab and Working Group Setup**

- Schema draft review.

- Adapter assignments.

- Broker setup.

- Demo scoping.

- Readout slide outline.

**4. Reference Architecture and Lab Topology**

The core architectural objective is to decouple data producers from data consumers by normalizing source outputs into a common schema and publishing them over a scalable messaging layer. This enables edge applications, analytics, simulations, and actuation logic to interact with common event types rather than each vendor’s native payloads or access patterns.

This is consistent with the Research Project’s emphasis on data liberation, including canonical event schemas, shared APIs and topics, schema-registry concepts, interoperability gateways, and an edge-to-cloud data fabric. It is also consistent with the April discussions around capability-based APIs, open-source-style model stewardship, and the preference for standardizing data models rather than locking the ecosystem into a single implementation or transport.

During the April Codefest, at least two vendor systems were connected to the shared messaging fabric, and coders successfully executed end-to-end actuation tests using messages that traversed the canonical data pipeline rather than proprietary point-to-point integrations. The Vikasa technical materials now make that architecture more concrete by showing how the pattern can be implemented from cabinet edge through regional messaging and central ingestion using a repeatable single-DOT baseline.

**<u>Reference Topology</u>**

A repeatable reference topology based on the Codefest sessions includes:

- Field devices and source systems such as signals, LiDAR, detectors, RSUs, cameras, ATMS feeds, dynamic message signs, environmental sensors, ramp meters, and connected-vehicle data sources.

- Edge pollers or gateway processes that ingest native device outputs, legacy protocols, or vendor APIs and translate them into typed canonical events. In the Vikasa reference pattern, a leaf-node poller runs at the cabinet or cabinet-cluster level, polls devices, synthesizes typed events, and prepares them for publication.

- Local buffering and resilience services that preserve events during outages or temporary loss of connectivity. In the Vikasa baseline, events are written to a local write-ahead store so they can be drained after communications are restored, which supports cabinet-level resilience and replay.

- Cabinet or local messaging nodes using NATS leaf-node patterns where practical, allowing local resilience, queueing, and bidirectional command flow. This remains strongly aligned with the Codefest conclusion that NATS leaf-node patterns are a practical way to support edge-to-central interoperability while preserving local survivability.

- Regional or central messaging fabric for subscriptions, routing, retention, persistence hooks, and northbound access. In the Vikasa baseline, a regional NATS JetStream deployment (the NATS component that adds durable streaming and persistence on top of core messaging) serves as the durable event backbone and distributes data to downstream consumers

- Operational data stores and telemetry tools support both live state and historical analysis, and specific products are brand choices rather than architectural requirements. In the reference implementation, the stack uses JetStream (the NATS streaming and persistence layer) as the durable event log, NATS KV or Valkey (key‑value stores for fast live‑state access), ClickHouse (a columnar analytical database for historical workloads), and Prometheus (a time‑series monitoring system for metrics and service health), but agencies can substitute equivalent technologies while preserving the same canonical event models and subject structure.

- Northbound applications and visualizations including dashboards, simulations, operational applications, corridor tools, analytics workflows, and future digital-twin use cases. These applications subscribe to shared event streams or state services rather than integrating separately to each device vendor’s proprietary interface.

This topology should be understood as a practical baseline rather than a rigid product prescription. Future Codefests may adapt the exact deployment shape to local infrastructure, but the key pattern remains the same: translate source-system outputs into shared event models at or near the edge, publish them into a common messaging fabric, retain and distribute them through a governed event backbone, and make them reusable by multiple downstream consumers.

**<u>Messaging and Transport Strategy</u>**

The April discussions showed broad convergence around NATS with Protobuf as a strong default for the event-driven fabric because of low overhead, local leaf-node patterns, resilience during outages, and good fit with distributed microservice-style architectures. MQTT remained in scope as an interoperable and still-viable option, especially where agencies already have deployments or where compatibility with existing systems matters.

The transport discussion is therefore framed in this Playbook as a pragmatic decision model rather than a standardized one. The key requirement is not that every participant use the same broker everywhere, but that the event define common event types, topic patterns, naming conventions, and interface expectations so that equivalent data can be consumed predictably across systems.

The Vikasa reference materials further clarify the preferred wire pattern by using CloudEvents in binary mode, carried in NATS headers, with per-event Protobuf payloads in the message body. This provides a consistent envelope for routing, traceability, and schema reference while keeping the payload efficient and suitable for edge-to-cloud operational flows.

A particularly useful implementation detail is that message identity, schema reference, and event typing are separated cleanly. CloudEvents headers carry values such as event type, source, identifier, timestamp, and schema location, while the Protobuf body carries the event payload itself. That pattern is useful for a Codefest because it lets teams focus on common semantics and validation without requiring every participant to adopt the same internal software stack.

**<u>Schema and Model Strategy</u>**

The sessions also made clear that shared modeling is at least as important as broker choice. YANG was presented as a strong modeling approach for controller configuration and operational state, while NATS topic and payload structures offered practical publication patterns for streaming data.

This Playbook therefore recommends a layered schema strategy:

- Use canonical event types and topic trees to support streaming interoperability.

- Use formal schema definitions and extension rules to preserve consistency across vendors and devices.

- Allow transport-specific implementations where needed, while keeping the underlying semantics and governance aligned.

A practical implementation follows the same pattern: pair versioned schema‑registry snapshots, YANG‑based model governance, and per‑event Protobuf definitions with a stable subject hierarchy so that schema evolution and transport operations can proceed without losing semantic consistency. The machine‑readable schemas themselves belong in external technical repositories (such as Vikasa on GitHub), not embedded in long form in this Playbook; the Playbook’s role is to explain how those schemas are used, governed, extended, and validated during event preparation, live implementation, and post‑event replication.

**<u>Data Schemas, Topic Trees, and Event Types</u>**

The April Codefest notes repeatedly identify common topic trees and shared schemas as key deliverables. That emphasis remains central in this Playbook because it is the mechanism that makes downstream reuse possible.

Accordingly, future Codefests should define a manageable initial set of shared event families such as phase state, pedestrian or vulnerable road user detection, incident detection, safety alerts, connected-vehicle or TIM-related messages, timing commands, health telemetry, and selected metadata events. Each of those event families should have a canonical meaning, a topic placement convention, and documented extension rules so vendor-specific data can be added without breaking shared consumption patterns.

The conformance and architecture materials also suggest that topic structure should be treated as a governed interface, not as an implementation afterthought. In the Vikasa pattern, events are published on a stable subject hierarchy and paired with CloudEvents metadata and versioned schema references, which makes downstream validation and subscription behavior more predictable.

This Playbook should not attempt to fully reproduce those schemas in narrative form. Instead, it points users to the Vikasa GitHub environment for the authoritative schema files and provides a short explanation of how to use those repositories during event preparation, live implementation, and post-event replication.

**<u>Lab Configuration and Run Book</u>**

This run-book portion of the Playbook explains how a team goes from pre-event concept to live environment. While specific commands and deployment scripts sit in the referenced repositories, the procedural logic lives herein.

**Minimum viable setup sequence.** A practical setup sequence for a repeatable Codefest is as follows.

- Identify the live or recorded source systems that will participate in the event.

- Confirm which adapters, pollers, or gateway processes are needed and who owns them.

- Establish a base broker or messaging-fabric environment and verify connectivity between local and central components. For a practical proof of concept, this may include one leaf-node poller per cabinet or cabinet cluster and one regional NATS deployment per operational region.

- Load or confirm the topic tree, schema definitions, and reference configurations that the demonstrations will use.

- Connect one use case at a time and validate message publication, subscription, persistence, and northbound consumption. A practical early milestone is to verify end-to-end flow from poller to messaging fabric to historical or live-state sink.

- Execute at least one end-to-end actuation or decision-support demonstration that proves the shared architecture is more than a passive data bus.

The practical deployment guidance also reinforces the importance of starting small. A proof-of-concept deployment can begin with one device class, one district or operational region, one poller pattern, one regional messaging deployment, and a minimal storage and observability stack. Once end-to-end flow and conformance are proven, the environment can expand to additional devices, services, and regions.

**Demonstration discipline.** Codefest notes suggest that demonstrations work best when they are narrow, well-rehearsed, and tied to one architecture story. This Playbook therefore recommends limiting each working group to one or two focused demonstrations, with backups or recorded clips prepared in advance when external connectivity or access constraints could disrupt a live showing. This is particularly important for broker demonstrations, remote endpoints, and any use case that depends on external credentials, hosted services, or constrained access environments.

**<u>Conformance and Validation Workflow</u>**

The 360ns Codefest scope treated conformance and validation as a distinct deliverable, but its documentation can live naturally inside the Playbook. As such, this Playbook explains what the validation layer is trying to prove, how it fits into live event execution, and how future adopters should use the associated scripts, test definitions, and profiles stored in Vikasa.

**Validation goals.** The validation workflow should help teams answer several practical questions.

- Does a given adapter or producer publish on the agreed subject hierarchy and conform to the shared model and extension rules?

- Do the messages carry the required CloudEvents envelope fields and a valid schema reference?

- Can the payload be parsed against the versioned schema snapshot referenced by the message?

- Can the data pipeline meet acceptable latency, throughput, reliability, and resilience expectations for the target use case?

- Can another vendor, integrator, or agency reproduce the behavior without hidden assumptions or one-off translation logic?

**Recommended validation sequence.** A repeatable validation sequence for future events is as follows.

- **Schema compliance check.** Confirm that sample payloads or live messages map to the canonical event definitions, declared schema versions, and extension rules.

- **Envelope and topic check.** Confirm that publications land in the expected subjects or topics and carry the required CloudEvents headers, including event type, source, identifier, time, content type, and schema reference.

- **Payload parsing check.** Confirm that the message body parses successfully against the schema-registry snapshot referenced by the event.

- **Latency and reliability check.** Measure end-to-end timing and behavior under expected operating conditions, especially where detection-to-actuation matters or where edge connectivity may be intermittent.

- **Operational review.** Confirm logging, monitoring, security assumptions, health signaling, and fallback behavior where applicable.

- **Documentation handoff.** Record outcomes in a concise test note or conformance report and link back to the relevant scripts, fixtures, and definitions in Vikasa.

The conformance material is especially useful because it turns interoperability from a discussion topic into a measurable claim. It shows that conformance can be tested against a defined subject hierarchy, a required envelope, versioned schemas, and service-specific shape rules, which is exactly the kind of rigor future Codefests should encourage.

Detailed scripts, payload fixtures, and automated test assets should be stored in Vikasa. As previously noted, this document explains the intended workflow and does not duplicate the technical repositories.

**Example Use Cases and Demos.** The use cases exercised in the Codefest are intentionally narrower than the broader edge-computing use case set described in Tech Memo 3, which spans traffic optimization, safety, planning and construction management, freight, data governance, and asset management. In the Codefest context, these examples are best understood as foundational proof-of-concept demonstrations: they are simple enough to build and validate in a short interoperability lab, but representative enough to show how the same architecture, shared schemas, and adapter patterns can support more complete operational use cases over time. These are therefore presented as illustrative starting points rather than a fixed or exhaustive list

Representative Codefest use cases explored in the April sessions included:

- High-resolution travel-time and speed feeds published independently of legacy ATMS constraints.

- Variable-speed-limit logic using finer temporal resolution than five-minute averages.

- LiDAR-to-DMS or RRFB actuation triggered by edge detections.

- Incident topics such as red-light running, overspeed, and vulnerable road user events, visualized through a shared northbound application.

- Controller-state publication and command or actuation behaviors modeled through shared schemas and exposed over one or more interoperable transports.

- Connected-vehicle or TIM-related data pipelines with schema validation, conformance checks, and correction workflows.

The Vikasa reference materials also support demonstrations that show edge resilience and replay behavior, such as local buffering during connectivity loss and backlog draining when the link is restored. Those behaviors are valuable in a Codefest setting because they show that the architecture is not only interoperable in ideal conditions, but also operationally credible in realistic field conditions.

Per workshop findings, this Playbook encourages future organizers to pick examples that show diversity across operations, safety, resilience, and data-governance concerns while still being small enough to complete during the event.

**5. Host Logistics**

The Codefest schedule and notes make clear that execution quality depends on logistics as much as architecture. This Playbook therefore adds an operational checklist for hosts.

**<u>Pre-Event Checklist</u>**

- Confirm venue rooms, seating, power, displays, and audio/visual setup.

- Confirm remote participation links, especially for FHWA and other dial-in participants.

- Confirm what live systems, demo data, videos, and backups will be available.

- Confirm working-group leads, presenters, and session owners.

- Confirm that the schema registry, message broker environment, and baseline adapters are available before kickoff.

**<u>During Event Checklist</u>**

- Keep a visible run-of-show and presenter order for the FHWA/ sponsor readout.

- Capture demos through recordings or screen captures when possible.

- Track issues and decisions in a shared note for post-event documentation.

- Rehearse or time-box technical readouts so the final session remains clear and concise.

**<u>Post-Event Checklist</u>**

- Distribute findings, demo links, and recordings to participants and FHWA stakeholders.

- Publish or update GitHub repositories for schemas, adapters, and validation tools referenced in the event (using the governance approach being developed for Vikasa, likely under an open-source Apache 2.0 model, to support open reuse and contribution while maintaining clear review, versioning, and stewardship practices).

- Capture lessons learned, unresolved issues, and pilot opportunities while details are still fresh.

**6. Lessons Learned and Conclusions**

**<u>Lessons Learned</u>**

Several recurring lessons emerged from the kickoff, working sessions, technical meetings, and FHWA readout.

- First, architecture and governance need to be developed together. The event repeatedly showed that open schemas, shared topic trees, and broker choices matter, but they only become useful at scale when agencies also address ownership, versioning, contribution rules, and procurement expectations.

- Second, interoperability should be framed around shared models and reusable patterns rather than a single prescribed stack. NATS, MQTT, YANG, RESTCONF, gNMI, and Protobuf each played roles in the discussion, but the stronger consensus was around capability-based, versionable, and extensible interfaces rather than one mandated implementation.

- Third, future Codefests should bias toward narrow, high-confidence demonstrations that prove shared architecture value in ways that both technical and non-technical stakeholders can understand. The April notes repeatedly point to the value of short demos, recorded backups, and architecture-first storytelling tied to one real use case at a time.

- Fourth, this repeatable Playbook is valuable precisely because the hard problems are not just coding tasks. The recurring barriers include legacy integration, unclear ownership, inconsistent access, institutional silos, and lack of reusable operational patterns. This Playbook helps future organizers avoid re-learning those lessons from scratch.

**<u>Conclusions</u>**

This Interoperability Codefest Playbook is intended to convert one successful event into a repeatable operating pattern for future interoperability labs. By combining agenda guidance, participant roles, architecture patterns, run-book logic, validation workflows, and lessons learned, it gives FHWA, DOTs, and partner organizations a reusable foundation for standing up a governed, API-first, edge-to-cloud interoperability lab without starting from zero.

The inaugural Codefest demonstrated that agencies, vendors, and researchers can stand up a multi-vendor, canonical-schema data fabric in days rather than months, including working adapters, safety logic, and live edge-to-cloud actuation on real or high-fidelity data streams. Participants left with running code, a documented reference architecture, a tested schema governance model, and a shared mental model for treating roadway data as a strategic, interoperable asset instead of a collection of siloed feeds.

From this first event, we learned that:

- Canonical event models for are a practical backbone for cross-vendor interoperability that enable low latency use cases at the edge.

- A focused interoperability gateway and messaging fabric makes it realistic to plug in multiple vendor systems and still maintain governed, API-first data sharing.

- A lightweight conformance and validation suite (schema checks, latency and reliability metrics) is essential for proving that new adapters “speak” the shared language before they join the fabric.

- Anchoring the lab in a few concrete use cases (such as VRU conflict alerts, connected-vehicle hard-braking into ATMS, and signal timing optimization) keeps the work grounded in safety and operations outcomes, not just “coding.”

- Investing in a reusable adapter template and lab-in-a-box setup dramatically lowers the barrier for future vendors and IOOs to participate and extend the ecosystem.

A separate FHWA recommendations memorandum draws on these Codefest findings to summarize API‑first “standards plus extensions” governance options, versioning approaches, and scaling pathways beyond this lab.

Above all, the Codefest showed that an interoperability lab can be both technically rigorous and genuinely fun: a hands-on, multi-day build where teams ship real integrations, test real scenarios, and leave with artifacts that matter e.g. schemas, code, runbooks, and governance patterns, ready to reuse in the next lab or deployment.

**  **

**Appendix – Vikasa: https://github.com/2MVikasa**

This Appendix describes Vikasa, the GitHub-based technical reference environment associated with the Interoperable Edge Codefest. Vikasa serves as the authoritative home for the machine-readable and executable artifacts that support the Codefest architecture, including canonical data models, schema and extension rules, event definitions, conformance materials, reference implementation components, and implementation guidance for agencies, vendors, and developers.

The Playbook remains the primary narrative and operational guide, while Vikasa provides the technical assets that teams can reuse during pre-event preparation, live implementation, validation, and post-event replication. Vikasa is intended to reduce the amount of one-off integration work required to stand up a multi-vendor data fabric. Rather than asking each participant to negotiate schemas, transports, validation rules, and adapter behavior independently, Vikasa provides a common starting point: a vendor-neutral data model, a wire format, a reference messaging architecture, a governed extension approach, and a practical bring-up path. In this way, the repository functions as the technical complement to the Codefest Playbook’s “lab-in-a-box” concept.

**<u>A.1 Vikasa Overview and Purpose</u>**

Vikasa is structured as an open technical reference set for interoperable ITS telemetry and edge-to-cloud exchange. Its documentation describes a vendor-neutral data model, wire format, and operational framework for how roadside infrastructure such as signal controllers, dynamic message signs, environmental sensors, roadside V2X units, ramp meters, and related poller processes communicate with central traffic management systems. The repository also includes technical documentation intended for both executive and implementer audiences, covering introduction, motivation, architecture, design decisions, standards alignment, extension model, conformance, and getting started.

As used in the context of this Playbook, Vikasa is not merely a code drop or an example repository. It is the technical environment in which shared event models, message structures, schema governance, and conformance expectations can be made concrete. It gives future Codefest teams a way to move from discussion to implementation without reproducing all of the underlying technical scaffolding from scratch.

**<u>A.2 What Vikasa Contains</u>**

At a high level, the Vikasa repository (today) contains:

- Canonical YANG modules and the augment tree for core services and extensions.

- Per-event Protobuf definitions for the wire-level payloads.

- A schema registry organized around immutable, content-addressed snapshots.

- Reference implementation code for pollers, central services, and sinks.

- Code-generation, conformance, validation, and scaffolding tools.

- Generated AsyncAPI descriptions of the event surface (machine‑readable interface documents that describe the available event channels, message shapes, and operations for publishers and subscribers)

- Technical documentation for architecture, extension handling, conformance, and implementation bring-up.

This structure is especially useful for Codefest-style events because it separates narrative guidance from machine-readable artifacts. The Playbook explains the event logic, lab sequence, and operational workflow, while Vikasa holds the schemas, definitions, scripts, validation materials, and example implementation patterns that make the workflow reproducible.

**<u>A.3 Vikasa Demo Walkthrough</u>**

The Vikasa demo is a self-contained lab environment that stands up the full edge-to-cloud stack and a small synthetic set of roadside devices on a single laptop. It is designed so GitHub users can see the Codefest architecture in action within a few minutes, including field devices, cabinet pollers, the messaging fabric, central data stores, and dashboards that visualize the resulting events. The demo assets, configurations, and scripts are maintained in the Vikasa GitHub environment.

In the reference lab, the roadside devices are organized across three state DOTs along a corridor, with each DOT divided into two operations regions. Each region runs its own regional messaging node; each DOT runs an org-core messaging tier and a central application that writes to its own database. A separate federation tier aggregates events from every DOT into a corridor-wide view while leaving each DOT independently operable if the federation tier is unavailable.

The demo brings up the cabinet pollers, regional and org-core messaging tiers, central services, and supporting stores such as the event log, live-state store, analytical database, metrics system, inventory service, and dashboards.

Once the environment is running, GitHub users can see pre-provisioned dashboards that cover device health, signal operations, traffic engineering views, signal performance analytics, corridor-level metrics, and infrastructure health. Each DOT has its own operational views, and the corridor folder presents a unified cross-DOT perspective.

**Figure 1:Vikasa Demo Lab Architecture**

Figure 1 shows the Vikasa demo lab running as a single k3d/k3s cluster, a lightweight Kubernetes environment that runs entirely on the host laptop, with all components deployed in one namespace. At the top, multiple single-node NATS JetStream instances represent regional and core messaging tiers for several DOTs, each with its own event streams plus a shared federation stream. The middle layer contains a fleet of cabinet pods, where each pod combines a cabinet poller, SNMP/NTCIP device simulator, local fixtures, and a NATS leaf so that every virtual cabinet behaves like a real intersection node on the messaging fabric. On the right, storage and observability services include ClickHouse for historical event storage, Valkey for live state, Grafana for dashboards, and Prometheus for metrics and service monitoring. At the bottom, controller namespaces and NACK controllers manage demo streams and failure-injection scenarios, while the host section confirms that the entire multi-DOT, corridor-scale lab runs locally on a single laptop for reproducible demonstrations.

A key feature of the demo is the outage-resilience walkthrough. In the guided scenario, a single cabinet is deliberately “cut” off from its regional messaging node while its poller keeps running. During the cut window, the cabinet’s write-ahead store captures every event while publish acknowledgements to the messaging fabric time out. When connectivity is restored, the cabinet drains its local backlog through the recovered leaf node: dashboards show the live event stream drop to zero during the cut, then retroactively fill in the missing interval as buffered events are delivered with their original timestamps. This illustrates the “local first, central eventually, no loss” behavior that the Codefest architecture promotes.

The same pattern can be exercised at the corridor tier by temporarily breaking the org-core to federation connection for a single DOT. In that case, per-DOT views continue to function because regional and org-core tiers remain intact, while the corridor dashboards temporarily stop receiving heartbeats and events from that DOT. When the org-core to federation connection is restored, the federation stream catches up automatically without manual replay, demonstrating buffer-and-drain behavior at the inter-DOT seam.

For future GitHub users and Codefest organizers, the demo lab serves as a concrete implementation of the Playbook’s architecture: cabinet pollers, local resilience mechanisms, regional and org-core messaging tiers, central sinks, and corridor federation are all present in one environment. Subsequent Codefests can use Vikasa, via the GitHub environment, both as a reference pattern for their own lab design and as a ready-made demonstration that shows participants how the architecture behaves under normal operations and under controlled outages.

**<u>A.4 Architecture Alignment</u>**

Vikasa closely reflects the architecture validated during the Interoperable Edge Codefest. The Vikasa GitHub documentation describes a single-DOT baseline in which devices at the traffic cabinet edge are polled locally, translated into typed events, buffered through a local write-ahead log, and published through a NATS leaf node to a regional messaging environment. At the regional level, central ingest services then distribute those events into durable event logs, live-state stores, analytics stores, and metrics systems.

The reference architecture includes cabinet-edge processes, local persistence, NATS leaf connectivity, regional NATS infrastructure, and downstream consumers for history, live state, and metrics. The documented example uses a regional JetStream environment with durable consumers that feed ClickHouse for history and analytics, NATS KV or Valkey for live state, and Prometheus for metrics. Commands can also flow back from the regional central layer to the leaf over the same messaging infrastructure, supporting bidirectional patterns rather than simple one-way telemetry.

The architecture can be summarized as the cabinet‑to‑central flow shown in Figure 1:

- **Cabinet edge.** Each intersection cabinet runs a poller container alongside the physical device. The poller speaks SNMP/NTCIP to the controller, converts the raw device responses to well-typed CloudEvents messages, writes each one to a local SQLite write-ahead log on a per-cabinet PVC, and publishes them via JetStream publish-with-ack through a local NATS leaf node. If the network link to the regional cluster drops, publish-with-ack times out, the WAL captures every event, and the cabinet drains it through the recovered leaf on restore — no events are lost during a transient outage.

- **Regional NATS.** The NATS leaf nodes for all of a DOT's cabinets in one ops_region dial into a single regional NATS server. Events are captured in a JetStream stream named OPENITS_REGIONAL\_\<DOT\>\_\<REGION\> (for example, OPENITS_REGIONAL_GDOT_ATLANTA). That stream is durable — a downstream consumer that falls behind does not lose events; it replays from its last acknowledged sequence.

- **Regional central.** The DOT's central application is the consumer. It reads from the org-core stream (which itself sources from all of the DOT's regional streams) and fans events out to four sinks: a ClickHouse analytical database, a NATS KV store for real-time gateway state, Prometheus counters for operational alerting, and a gateway state cache that supports live signal health queries. The minimum viable single-DOT deployment stops here — there is no DMZ tier, because there are no peers to expose subjects to.

- **Subject hierarchy.** Messages in Vikasa carry a 7-token subject: openits.\<region\>.\<agency\>.\<agency_unit\>.\<service\>.\<cabinet\>.\<event-type\>. In the GDOT lab, a phase-state-change event from an I-85 cabinet looks like openits.us-ga.gdot.d07.signal-control.cab-i85-econolite-001.phase-state-change. Subject wildcards are the primary mechanism for every filter, federation scope, and access control boundary throughout the system. This single-DOT shape is the foundation — every higher-tier story adds DOT-internal and DMZ tiers on top of it, not a different pipeline underneath.

This aligns directly with the Codefest findings that cabinet-level messaging improves resilience, that edge outputs should be normalized into shared events before northbound consumption, and that a governed messaging fabric can support multiple use cases at once without forcing every consumer to interpret each vendor’s native output separately.

**Figure 2:Vikasa Demo Lab Architecture**

Figure 2 illustrates the Vikasa architecture for a DOT implementation. On the left, a traffic cabinet at the edge hosts a Vikasa poller that talks to SNMP/NTCIP devices (such as signal controllers, RSUs, and DMS), writes events into a local SQLite offline queue (a lightweight embedded database used here as a write‑ahead log), and then publishes them through a NATS leaf. In the middle, those events land in a regional NATS JetStream deployment, which acts as the durable event stream for that DOT. On the right, a central ingest service reads from the regional stream and fans the same canonical events into ClickHouse for history, NATS 

**<u>A.5 Data Model/ Schema Strategy</u>**

Vikasa currently uses YANG as the primary data‑model contract for core service categories, with the first reference branch and leaf nodes defined as YANG modules that capture structure, constraints, and notifications. Design documentation explains that YANG was selected because it allows constraint‑rich modeling, supports transport‑independent semantics, and provides native augment and deviation mechanisms that fit the project’s extension strategy. This is especially important in the Codefest context, where shared semantics need to remain stable even as transports, vendor stacks, and deployment patterns vary; other modeling and implementation languages can be layered on top of the same canonical definitions over time

At the message level, the repository uses CloudEvents 1.0 in binary mode as the envelope, with event metadata carried in message headers and typed Protobuf payloads carried as the message body. This provides a portable, standards-aligned envelope vocabulary while keeping wire overhead low. The repository also documents a subject hierarchy and a schema-registry approach in which each event can point to a precise, immutable schema snapshot rather than an unstable “latest” version.

In practice, this means the Codefest architecture can treat shared event families as stable contracts while still allowing agencies and vendors to evolve internal implementations. The Playbook does not attempt to reproduce those schema assets in narrative form; instead, it should point users to Vikasa as the place where the authoritative definitions and snapshots live.

**<u>  
</u>**

**<u>A.6 Example Schemas and Adapters</u>**

The following screenshots illustrate how Vikasa packages canonical event schemas and adapter code in practice. T

he first example shows a YANG-modeled schema and topic placement for a phase-state event family, including extension fields in a contributor namespace.

**Figure 3: Vikasa YANG schema for phase‑state change events**

Figure 3 shows a YANG notification that defines a phase-state-change event from a traffic signal controller’s high‑resolution log, including the phase identifier, device ID, phase number, the state transitioned to (such as green, yellow, or red‑clearance), the termination reason, hold and call flags, and the wall‑clock time the event occurred at the controller. Together, these fields capture the essential semantics of a signal phase transition in a constraint‑rich, machine‑readable form that can be bound to different transports and payload formats without redefining the meaning of the event.

The second example shows an adapter implementation that maps a vendor-specific controller payload into the shared event type and publishes it on the governed subject hierarchy.

**Figure 4: Vikasa SNMP Adapter (mapping detector data into the canonical event model)**

Figure 4 shows a Vikasa adapter function that polls a vendor‑specific SNMP interface (Simple Network Management Protocol, used to read device status and counters) on a signal controller, collects per‑channel detector variables, and maps them into the shared detector schema used in the canonical event model. The code builds OIDs (SNMP object identifiers that point to specific counters or status values) for volume, occupancy, and status for each detector channel, retrieves the raw SNMP values, applies scaling rules such as converting half‑percent occupancy into a normalized value, and then populates a strongly typed detector structure that the rest of the pipeline treats as a standard Vikasa event. This pattern allows different controllers to expose their native SNMP layouts while still producing uniform detector events on the governed subject hierarchy, which reduces one‑off translation work for downstream applications.

Together, these examples are intended to make the abstract schema and adapter patterns in Section 4 concrete for future implementers.

**<u>A.7 Standards Plus Extensions Model</u>**

One of the most important ways Vikasa supports the Codefest model is through its documented extension approach. The repository describes a four-tier model consisting of Core, Augments, Deviations, and the graduation path by which widely adopted extensions can move into the core standard over time. Core content defines the minimum conforming implementation. Augments allow vendors or agencies to add new content in their own namespace without modifying the core. Deviations let implementers tighten constraints in controlled ways. The graduation rule creates a path for market-tested extensions to become standard when multiple independent organizations adopt them, including at least one operator.

This extension structure is highly consistent with the standards-plus-extensions governance approach that emerged from the Codefest and related research. It gives agencies a stable floor, gives vendors room to innovate, and avoids the false choice between over-standardizing everything and allowing uncontrolled fragmentation. It also provides a transparent way to document how innovations move from local extensions to broadly reusable shared patterns.

A representative example from the extension model is the use of YANG augment modules in a contributor namespace, such as a vendor- or agency-specific feature added to an existing signal-control service without breaking consumers that only understand the core fields. Identity-only extensions are also supported, allowing refinement of taxonomies without changing the wire shape. These patterns are especially useful in future Codefests, where participants may need to add one or two event families or metadata fields quickly while preserving shared semantics for everyone else.

**<u>A.8 Conformance and Validation</u>**

Vikasa also provides a clearer conformance model than a typical workshop repository. The conformance documentation defines what it means to claim implementation conformance and describes the current checks performed by the conformance kit. These checks include validation of the subject hierarchy, CloudEvents envelope fields, per-event Protobuf payloads against schema-registry revisions, and service-specific shape rules. The documentation also explains how claims should be refreshed over time and how operators can review and challenge conformance reports.

This directly supports the conformance and validation workflow described in the Playbook. In a future Codefest, teams can use Vikasa not only to obtain schemas and example adapters, but also to test whether their producers and consumers are publishing to the expected subjects, using the correct envelopes, and conforming to agreed payload structures. That makes the GitHub repository part of the event’s quality-assurance process rather than just a storage location for files.

**<u>A.9 Bring Up and Replication</u>**

Vikasa is also useful because it includes a documented bring-up path rather than assuming participants will build a lab from scratch. The getting-started materials describe a short demo path and broader role-specific deployment paths for operators, developers, and contributors. The repository includes commands for cloning the environment, starting the demo stack, generating topologies, inspecting dashboards, and exercising failure scenarios.

The getting-started guidance is especially relevant to the Playbook’s replication goals. It shows how a future organizer can move from repository checkout to a functioning demonstration environment with cabinets, regional messaging, dashboards, and observability tools. The documentation also includes failure-injection and troubleshooting guidance, which is valuable for rehearsing Codefest demonstrations and validating resilience claims before a live event.

**<u>A.10 Representative Technical Examples</u>**

The repository includes enough executable and pseudo-executable material to make the architecture tangible. For example, the getting-started guide describes a minimal bring-up sequence such as:

`git clone <repository-url>``
cd vikasa``
make demo``
`

This kind of simple bootstrapping pattern is valuable for future Codefest replication because it lowers the barrier to creating a baseline lab environment before vendor-specific integrations are added.

The repository also documents code-generation and scaffolding patterns for consumers and contributors. For example, cross-language client scaffolding can be generated from the AsyncAPI definition, and new service categories can be scaffolded using repository tooling rather than created manually.

A representative example of the documented command style is:

`npx -y @asyncapi/generator asyncapi.yaml @asyncapi/<lang>-template -o client/``
`

This pattern allows a participant to generate typed subscribers from the published event surface, filter by subject, decode the payload, and begin consuming events without reverse-engineering custom vendor interfaces.

Similarly, the repository documents how new services can be scaffolded through a purpose-built tool:

`go run ./tools/openits-new-service \``
    --service parking-sensor \``
    --description "On-street and off-street parking sensors" \``
    --reference "NTCIP 1208 (functional)" \``
    --events occupancy-changed,sensor-fault-raised``
`

Although future implementations may change naming details as Vikasa evolves, this illustrates the practical intent of the repository: reduce structural effort, standardize the repetitive parts of implementation, and let technical discussion focus on the data model and operational fit rather than basic setup mechanics.

The conformance toolchain is similarly explicit. A contributor adding an augment or new service runs repository checks such as:

`make yang-lint``
make check-revisions``
make check-augment-collisions``
make asyncapi-check``
`

This is useful in a Codefest context because it gives teams a repeatable, machine-assisted way to validate changes before live demonstration, reducing the likelihood of last-minute mismatches between schema, subject, and implementation.

A representative command-handler shape is also documented for services that accept commands:

`func (h *Handler) Service() string             { return "<service>" }``
func (h *Handler) DeviceType() pb.DeviceType   { return ... }``
func (h *Handler) Execute(ctx, cmd, dev) (...) { /* dispatch */ }``
`

Examples like this help future participants understand how command paths can be implemented consistently within the shared fabric.

**<u>A.11 How Future Codefests Should Use Vikasa</u>**

Future Codefests should treat Vikasa as the technical foundation for four activities.

First, organizers should use it during pre-event preparation to identify the baseline architecture, shared schemas, extension rules, and conformance expectations that participating teams will work against.

Second, implementers should use it during live integration to stand up reference messaging infrastructure, generate or inspect event definitions, create adapters or consumers, and validate that event publications and subscriptions align with the agreed model.

Third, evaluators should use it during conformance review to confirm subject structure, envelope correctness, schema alignment, and service-specific implementation behavior.

Fourth, future adopters should use it after the event as the technical package that allows a pilot or follow-on effort to replicate what was shown in the lab with less ambiguity and less custom redevelopment.

**<u>A.12 Role of Vikasa Relative to the Playbook</u>**

As noted, the Playbook and Vikasa serve different but complementary roles. The Playbook explains how to organize and run the interoperability lab, how to select use cases, how to stage demonstrations, how to validate outcomes, and how to capture lessons learned. Vikasa contains the technical artifacts that make those steps reproducible in practice: schema modules, message definitions, extension mechanisms, conformance checks, reference code, bring‑up tooling, and supporting documentation.

Vikasa is an open‑source repository that is intended to be governed under an Apache 2.0 model, so code, schemas, and examples can be shared, reused, and extended beyond this project while still following clear contribution, review, and versioning practices. It began as the reference environment for this Codefest effort, but the intent is to maintain it as a living asset that future Codefests, pilots, and deployments can continue to build on rather than starting from scratch each time.
