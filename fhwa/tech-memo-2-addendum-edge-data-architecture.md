---
title: "Tech Memo 2 Addendum: Edge Data Architecture (v6)"
deliverable: "D8 addendum"
date: "not stated"
source_file: "Tech Memo 2 Addendum Edge Data Architecture v6.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# Tech Memo 2 Addendum: Edge Data Architecture (v6)

> Source: Tech Memo 2 Addendum Edge Data Architecture v6.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**<span class="smallcaps">EDGE COMPUTING CONCEPTS FOR ROADWAY DIGITAL INFRASTRUCTURE</span>**

How Edge Compute Enables Real-time Applications and Supports Agency Data Management

*Digital Infrastructure Enablers – Data Transformation and Governance Options*

**Tech Memo 2 Addendum: Edge Data Architecture**

Prepared for:

Research, Development, and Technology

Turner-Fairbank Highway Research Center

6300 Georgetown Pike

McLean, VA 22101-2296

Prepared by:

2M Transformation Services LLC

20 North Street NW

Leesburg, VA 20176

December 17, 2025

**Contents**

[1 Executive Summary [1](#executive-summary)](#executive-summary)

[2 Document Purpose and Need [3](#document-purpose-and-need)](#document-purpose-and-need)

[3 “Why” the Edge? [3](#why-the-edge)](#why-the-edge)

[4 Technology Overview [4](#technology-overview)](#technology-overview)

[4.1 Digital Systems and Application Programming Interfaces (APIs) [4](#digital-systems-and-application-programming-interfaces-apis)](#digital-systems-and-application-programming-interfaces-apis)

[4.2 9-Layer Summary [4](#layer-summary)](#layer-summary)

[4.3 Opportunities for AI [6](#opportunities-for-ai)](#opportunities-for-ai)

[5 Architecture Details [7](#architecture-details)](#architecture-details)

[5.1 Layer 1 – Device / Perception Layer [7](#layer-1-device-perception-layer)](#layer-1-device-perception-layer)

[5.2 Layer 2 – Edge Connectivity/ Gateways [8](#layer-2-edge-connectivity-gateways)](#layer-2-edge-connectivity-gateways)

[5.3 Layer 3 – Edge Processing Layer [9](#layer-3-edge-processing-layer)](#layer-3-edge-processing-layer)

[5.4 Layer 4 - Shared Data Definitions & APIs [11](#layer-4---shared-data-definitions-apis)](#layer-4---shared-data-definitions-apis)

[5.5 Layer 5 – Message and Stream Layer [12](#layer-5-message-and-stream-layer)](#layer-5-message-and-stream-layer)

[5.6 Layer 6 - Business Logic and Processing Layer [14](#layer-6---business-logic-and-processing-layer)](#layer-6---business-logic-and-processing-layer)

[5.7 Layer 7 - Data Access & Storage Layer [15](#layer-7---data-access-storage-layer)](#layer-7---data-access-storage-layer)

[5.8 Layer 8 – Analytics, ML, and Digital Twins [17](#layer-8-analytics-ml-and-digital-twins)](#layer-8-analytics-ml-and-digital-twins)

[5.9 Layer 9 – Infrastructure & Operations Layer [18](#layer-9-infrastructure-operations-layer)](#layer-9-infrastructure-operations-layer)

[5.10 Consolidating the Architecture [19](#consolidating-the-architecture)](#consolidating-the-architecture)

[6 Agency Deployment Considerations [20](#agency-deployment-considerations)](#agency-deployment-considerations)

[7 Conclusions [21](#conclusions)](#conclusions)

[8 Works Cited [23](#works-cited)](#works-cited)

# Executive Summary

This Addendum to the Research Baseline Edge Architecture introduces a 9‑layer Research Data Architecture that extends and clarifies the original Deliverable 8, Tech Memo 2 submitted to FHWA last summer. It keeps the future‑state traffic cabinet design intact as an edge node aggregating multi‑vendor sensor data, supporting low‑latency safety and traffic optimization functions, and “liberating” data for analytics and BIM/digital twins. However, this Addendum reframes Tech Memo 2 providing a complete, end‑to‑end data interoperability blueprint instead of a single logical box inside the traffic signal cabinet. This data interoperability blueprint enables the edge use cases defined in Deliverable 4: Use Case List, while giving transportation IOOs a scalable deployment model that carries data from edge through fog, data center, and cloud—and then drives a feedback loop, where cloud‑ and center‑based applications can send automated decisions and commands back to the edge. This directly supports a modern transportation system where devices, vehicles, and systems are increasingly interconnected, more efficient, and more cost‑effective to deploy and operate, consistent with national strategies that call for a data‑driven, integrated, and cost‑efficient transportation ecosystem.

Research documented in Tech Memo 2 shows that, even as agencies deploy more IoT sensors, connected vehicles, and advanced ATMS or cloud‑hosted platforms, the current state of roadway digital infrastructure is still characterized by siloed device integrations, ATMS‑embedded databases, and vendor‑locked systems whose proprietary data structures and closed device communication systems/ Application Programming Interfaces (APIs) limit interoperability, increase total cost of ownership, and impede reuse of data and applications across intersections, corridors, and programs. Many agencies understandably treat “moving to the cloud”[^1] as a default modernization path, yet in practice this often re‑hosts proprietary schemas and vendor‑locked APIs inside cloud environments rather than fixing data silos, driving up cost and time for roadside transportation technology projects while limiting reuse across corridors and programs.

To solve these problems, this Addendum introduces a future‑state, 9‑layer Data Architecture as a complete, data‑centric interoperable blueprint for roadway digital infrastructure and asset digitization/ BIM. The model treats edge, fog, on‑prem, data center, and cloud as one deployment continuum and makes canonical data[^2] and APIs—not hardware location—the primary design concern. The Data Architecture traces the full life cycle of roadway data: devices and vehicles digitize the physical world; connectivity and edge processing move and clean the signals; a shared layer of canonical schemas and APIs plus messaging fabric exposes reusable events; business logic consumes these streams for safety and operations; storage and access layers create an agency‑controlled record; and analytics, machine learning, and digital twins build higher‑value insights on top, all running on a common infrastructure and operations platform.

IOOs should consider this architecture because it aligns directly with their mission outcomes and with national digital‑infrastructure and BIM strategies. By standardizing how data are modeled and shared, rather than how hardware is deployed, the 9‑layer stack makes it possible to support safety, mobility, equity, climate, and asset‑management goals with the same canonical streams feeding multiple applications and jurisdictions. It also responds to lived experience from Smart Grants and multi‑vendor pilots collected in stakeholder outreach: when interoperability is solved once in schemas and APIs instead of solved differently in every project, integration timelines and costs drop dramatically, matching patterns seen in broader IoT and API‑first[^3] case studies.[^4] Just as importantly, it gives agencies a way to retain control of their own data fabric, reducing long‑term vendor lock‑in by requiring vendors to conform to agency‑governed contracts rather than allowing each platform to define and own the data model.

At the same time, the architecture is designed to be manageable. The nine logical layers are not nine separate products; they consolidate in practice into three main building blocks: a “field platform” that covers devices, connectivity, and edge processing (Layers 1–3); a shared “data integration fabric” that provides canonical schemas/APIs and messaging/streams (Layers 4–5); and one or more application and analytics platforms running on a common infrastructure and operations layer (Layers 6–9). These blocks can be deployed in cabinets, regional hubs, or cloud points of presence and can be delivered by integrators or internal teams using mainstream IT tools—as long as IOOs define and govern the canonical entities, APIs, and data‑sharing policies that sit at the center.

In this sense, the 9‑layer model is not “extra complexity”; it is a structured way to see and organize work that transportation agencies and vendors already have to do, grounded in best practices for data interoperability and cross industry API‑first design.[^5] It provides a concrete roadmap for IOOs to move from paying monolithic SaaS providers to repackage their own data, toward operating a modern roadway digital infrastructure where they own the data fabric, shape their destiny, and invite a broader ecosystem of applications and digital twins to compete and innovate on top of shared, trusted information.

In line with modern IT practice, this Research Architecture treats the edge as a logical, governed API and data gateway rather than a single piece of hardware in a cabinet, consistent with edge‑to‑cloud continuum models and distributed API‑gateway patterns used in other sectors.[^6] Agencies can start with these edge workloads running in regional data centers or commercial cloud platforms and later move identical services closer to the field—into traffic cabinets, MEC sites, or other edge locations—as hardware, policy, and budgets allow, without changing canonical schemas, topics, or APIs. What must remain stable is the logical edge fabric that terminates diverse device protocols, enforces security and governance, and exposes standardized event and command interfaces as the single, well‑managed entry point through which authorized applications interact with roadway data and control.

# Document Purpose and Need

This Addendum was developed to address a clear gap between how many agencies talk about “modernizing” their data systems and what is actually required to make transportation data usable across systems, vendors, and jurisdictions. As previously noted, many public‑sector strategies now frame cloud migration as the primary path to modernization, with the implicit hope that simply moving to the cloud will improve interoperability and data sharing. In practice, however, agencies and vendors often just re‑host proprietary schemas and vendor‑locked APIs inside cloud platforms, so the core integration problems remain—only now at a distance—unless there is an intentional, governed data design that standardizes how information is modeled, exposed, and reused.

Stakeholder feedback from the Research reinforces this point. IOOs emphasized that interoperability and data integration are a far bigger challenge than buying more hardware, and that the real friction in edge deployments comes from protocol diversity and “NTCIP variants,” not from a lack of boxes in cabinets.[^7]

Private‑sector vendors, especially from large technology firms, underscore that edge, fog, data center, and cloud are largely deployment and business‑model choices,[^8] and that the real differentiation for transportation customers comes from how well their data design works end‑to‑end—from roadside IoT devices through cloud analytics and digital‑twin platforms.

Taken together, these findings point to a clear need for a governed, API‑first data fabric that spans edge, data center, and cloud, giving IOOs a way to aggregate and normalize device data once and then reuse it across many safety, operations, planning, and asset‑management applications without rebuilding integrations each time. The 9‑layer architecture defined in this Addendum responds to that need by specifying canonical schemas, event streams, and interfaces that decouple devices and field systems from higher‑level applications, so that agencies can change vendors, move workloads between cabinet, fog, and cloud, or add new analytics and digital twins while preserving a single, interoperable edge‑to‑cloud data foundation.

# “Why” the Edge?

In supporting literature, the first‑hop “edge” integration layer is always needed: something must sit between messy, vendor‑specific payloads and the applications, data stores, and digital twins that expect clean, structured data, regardless of where that “something” runs. Edge–cloud continuum literature consistently describes the edge as this immediate first hop from distributed IoT devices, responsible for preprocessing, filtering, and aggregating data before sending it on for heavier analysis and storage, whether that hop is implemented in cabinet gateways, on‑prem nodes, carrier‑neutral facilities, or cloud points of presence.

For transportation agencies, this means the debate is not “do we need the edge?” so much as “where do we want the first‑hop integration layer to live, and who operates it?” The 9‑layer architecture makes that role explicit: it is the layer where heterogeneous NTCIP frames, J2735 messages, LiDAR streams, and proprietary JSON – among other data formats defined in Deliverable 4 - are turned into canonical events and published on shared topics, close enough (logically and often physically) to satisfy safety and latency needs while still feeding cloud analytics and digital twins over the same fabric.[^9] Whether agencies deploy that layer in cabinets, regional data centers, managed edge platforms, or cloud on‑ramps, best‑practice guidance is clear that a first‑hop integration tier is fundamental to scalable, low‑latency IoT systems—not an optional step that can be eliminated by “just using the cloud.”

# Technology Overview

## Digital Systems and Application Programming Interfaces (APIs)

Digital systems communicate by exchanging structured data, in real time, over well‑defined interfaces. In this Research Architecture, digitization means that roadway devices, platforms, and applications interact through machine‑readable messages (events and commands), not just through occasional reports, screens, or data exports prepared for human users. A loop detector, LiDAR unit, or connected vehicle is “digital” to the extent that it emits structured data that other systems can subscribe to and act on and can receive structured commands in return.

These exchanges happen through APIs, [^10] which act as the common language for digital systems. In mainstream IT practice, APIs are not limited to fetching historical data; they are the primary way systems express what is happening now and what actions are possible, exposing both real‑time events and control operations in a repeatable, documented manner. When APIs are treated as primary operational interfaces, systems and applications can consume live event streams and issue control commands through the same documented contracts, rather than relying on ad hoc device‑specific integrations.

In many current transportation deployments, however, APIs are used mainly as a reporting surface for post‑processed data—summaries, metrics, or dashboards—while real‑time streams and control logic remain locked inside proprietary field devices or vendor platforms. Each new use case, sensor, or analytics tool then requires a bespoke integration to those internal data models, driving up cost and reinforcing silos. This pattern runs counter to API‑first practices documented in other sectors, where common, reusable API contracts are defined for core entities and events so that many applications can attach to the same operational fabric without custom wiring each time.​​

The future‑state Research Data Architecture therefore treats APIs as the operational backbone of roadway digitization: device‑specific protocols are translated once into shared, self‑documenting schemas for key transportation events and commands, and all higher‑level services work from those canonical streams rather than from each vendor’s raw format. The next section, 4.2, takes this API‑first view and describes how those canonical events and commands are routed, secured, and governed across the edge–to–cloud continuum so that IOOs can deploy the same integration fabric in cabinets, regional nodes, or cloud platforms without changing how applications see or use the data.

## 9-Layer Summary

The 9-layer Research Architecture details a future-state, canonical data architecture for transportation devices (the “Research Data Architecture”) consistent with this Research but is not the way most transportation data collection and dissemination systems work today. Today, devices and platforms are typically tied together with bespoke, vendor-specific integrations: each new camera, LiDAR, or analytics tool forces integrators to engineer custom schemas and adapters, driving up time and cost and exacerbating vendor lock. The future-state layered model instead assumes that raw heterogeneity remains at the bottom, but from Layers 2–5 upward everything moves over a shared, canonical data fabric, so new devices and applications can plug in by conforming to contracts[^11] rather than rewiring core logic.​​

The architecture uses nine layers to strike a balance between conceptual clarity and practical interoperability across the device–edge–fog–cloud continuum. Standard IoT and networking references typically organize systems into four to seven layers, separating physical devices, networking, data management, analytics, and cross-cutting security or management concerns.[^12] The nine-layer Research Architecture refines these patterns for transportation by explicitly distinguishing edge connectivity, edge processing, canonical integration (schemas/APIs), messaging/streaming, business logic, data storage, analytics/digital twins, and infrastructure/operations, so that each recurring integration problem has a clearly owned “home” in the stack.​​

As such, the nine-layer architecture describes how roadway data move from the field to the decision points that matter for safety, mobility, asset management, and BIM:

- Layer 1 – Devices & Perception: Signals, sensors, cameras, LiDAR, and connected vehicles observe what is happening on the road and turn it into digital data (who is where, doing what, under what conditions).

- Layer 2 – Edge Connectivity: Cabinets and roadside gateways collect these feeds over many different protocols (see Deliverable 4 Use Case List) and bring them onto modern networks so the data can be used beyond a single device or vendor system.

- Layer 3 – Edge Processing: Small computers at or near the intersection start to clean, filter, and organize the data so that it can support low‑latency safety and traffic operations use cases.

- Layer 4 – Shared Data Definitions & APIs: A common “vocabulary” is applied so that all systems describe key things—signal states, vehicles, pedestrians, safety alerts, timing commands—in a consistent way, making it easier to add new devices and applications over time. These contracts can be implemented through agency-governed, self‑describing APIs (for example, OpenAPI/JSON Schema definitions that tools and developers can read automatically), so existing devices only need minimal adaptation to map their current data formats into these shared shapes rather than being redesigned from scratch.

- Layer 5 – Messaging & Streams: A data “circulatory system” carries these standardized events between intersections, TMCs, and cloud platforms, so that the same information can feed operations, planning, and partner systems simultaneously.

- Layer 6 – Business Logic & Applications: Safety algorithms, signal optimization, transit and freight priority, traveler information, and similar services use the shared data streams to make decisions and send actions back toward the field.

- Layer 7 – Data Access & Storage: Agency-controlled databases collect the history of these events across many intersections and corridors so staff can evaluate performance, support planning and design, and comply with reporting needs including agency data exchanges.

- Layer 8 – Analytics, ML & Digital Twins: Advanced analytics, AI models, and digital twins use both live feeds and historical data to predict problems, test “what‑if” scenarios, and support lifecycle asset management—not just day‑to‑day operations.

- Layer 9 – Infrastructure & Operations: Underneath it all, shared IT infrastructure, security, and operational practices keep this ecosystem running reliably, whether pieces are deployed in the cabinet, in an agency data center, or in the cloud.

This granularity reflects the Research Team’s experience with complex IoT deployments as well as stakeholder feedback collected in all Project Phases. Simply grouping functions into “device, network, cloud” leaves gaps that integrators fill with bespoke glue code, limiting reuse and interoperability. By defining a dedicated integration layer for canonical schemas and APIs and a separate messaging/streaming layer for event transport, the model borrows from layered reference architectures in networking and data modeling to decouple concerns, enable independent scaling, and promote reuse of data contracts across vendors and workloads. As a result, the same nine-layer data architecture can be implemented with workloads initially running in the cloud and later moved toward the edge or fog without changing schemas or interfaces, supporting the edge–fog–cloud continuum described in recent edge-computing literature.

Said differently, although this is often described as an edge data architecture, it is intentionally location-agnostic across the edge–fog–cloud continuum. An agency can start with “edge” workloads hosted in “the cloud” or a regional data center and later move pieces into cabinets or MEC sites as hardware and policy allow, without changing schemas, topics, or APIs. The key design choice is that canonical entities, topics, and commands stay the same regardless of where the compute runs.

## Opportunities for AI

Artificial Intelligence (AI) is often associated with cloud‑hosted, post‑processed analytics, but in a digitized roadway system it can appear anywhere the 9‑layer architecture moves or stores structured data. In this Research Architecture, AI is understood as a family of techniques—including pattern recognition, prediction, optimization, and automated decision support—that can be applied at multiple points in the edge‑to‑cloud continuum: at devices, in edge nodes and gateways, inside the canonical API and messaging fabric, within decision services, and in analytics and digital twin platforms. This is why each layer description in Section 5 includes an “Opportunities for AI” call‑out: rather than treating AI as a separate, downstream activity, the architecture is designed so that models and intelligent logic can be deployed close to where data are generated, as data are normalized and routed, and where decisions are executed, all behind stable, canonical APIs.

# Architecture Details

This section walks through the 9‑layer Research Data Architecture using a consistent set of subsections for each layer so readers can see both the technical building blocks and their operational relevance. For every layer, the text explains what lives there (technologies and components), the shape of the data it handles, its future‑state role for IOOs, and specific opportunities for AI. Taken together, these parallel subsections show how heterogeneous devices, canonical APIs, messaging, decision services, storage, and infrastructure all work in concert to support interoperable, low‑latency roadway operations and asset digitization rather than isolated point solutions.

In addition to describing each architectural layer, this section also contrasts the current state with the recommended future state wherever possible, so practitioners can see how today’s deployments map onto the 9‑layer model and where specific changes would improve outcomes. For each layer, the narrative highlights typical pain points—such as siloed device integrations, vendor‑locked platforms, or cloud‑only data flows—and then outlines a more interoperable, API‑first pattern that agencies can adopt over time, providing a concrete pathway from existing systems toward the future‑state edge‑to‑cloud fabric defined in this Research.

## Layer 1 – Device / Perception Layer 

In the current state, transportation and other IoT devices generate data but rarely interoperate without custom engineering. The future‑state architecture keeps this layer heterogeneous on purpose and pushes interoperability concerns upward, treating devices as source of digitization of the physical world.

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 41%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr>
<th><strong>Layer 1</strong></th>
<th><strong>What Happens Here</strong></th>
<th><strong>Why this is Important</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Device/ Perception Layer</strong>: Sensors, devices, and vehicles generate raw data.</td>
<td><ul>
<li><p>Sensors and devices convert the physical world into raw digital signals (voltages, pulses, frames, radio messages).</p></li>
<li><p>Outputs include binary sensor streams, proprietary device frames, NTCIP packets, LiDAR point clouds, camera frames, radar sweeps, GPS/NMEA messages, and CV2X/DSRC messages encoded per SAE J2735 (e.g., BSM, MAP, SPaT) as ASN.1 UPER binary frames.​</p></li>
<li><p>Data are typically compact binary or hex payloads, sometimes very low-level CSV/JSON on newer “API-friendly” devices, with each vendor using its own protocol, fields, units, and timing.</p></li>
</ul></td>
<td><ul>
<li><p>This layer is the edge infrastructure that digitizes the physical world: every loop pulse, LiDAR return, camera frame, CV2X safety message, and controller packet is a raw measurement that turns roads, vehicles, and people into data.​</p></li>
<li><p>Without these edge devices and vehicle sensors, there is nothing to operate in real time and nothing to build BIM models, HD maps, or digital twins from; higher layers, the cloud, and analytics only add value because this raw, device‑native data exists and can later be normalized and reused for both operations and lifecycle modeling.</p></li>
</ul></td>
</tr>
</tbody>
</table>

- What lives here: Field devices and on-vehicle systems (e.g., NTCIP signal controllers, video detection systems, LiDAR sensors, connected vehicle OBUs/ RSUs), some with limited on-device AI.​

- Data shape: Native formats and protocols such as NTCIP variants, proprietary REST/JSON, binary LiDAR streams, serial protocols, and CAN frames as well as all protocols defined in Deliverable 4: Use Case List.

- Future-state role: Physical devices—signals, cameras, LiDAR units, roadside sensors, connected vehicles, and legacy ITS hardware—continue to emit raw, vendor-specific telemetry and control interfaces. No attempt is made to standardize protocols here.

- AI opportunities: Smart devices with embedded processing (e.g., cameras with onboard vision models, LiDAR units with basic classification, connected vehicles with local perception) can run lightweight AI to pre-filter, label, or compress data before it leaves the field, reducing bandwidth and improving signal quality.​ As the 9‑layer architecture matures, these devices can increasingly act as policy and model endpoints—receiving rules and ML models trained in the cloud or data center and enforcing them at the edge (for example, updating detection thresholds, pushing new conflict‑detection rules, or adjusting what gets reported upstream) while still publishing standardized events into the canonical fabric

Layer 1 is critical because this is how we digitize our transportation world. Regardless of whether agencies buy post‑processed data from third parties or collect it themselves, all of that “value” is ultimately created from edge data streams—signals, sensors, vehicles, and roadside devices continuously digitizing the roadway. Industry forecasts for high‑definition mapping and location intelligence alone project a multibillion‑dollar market by the 2030s, underscoring that whoever controls and curates this operational data at this Layer controls a growing share of the economic and strategic value in transportation. For IOOs, this means their roadway systems are not just infrastructure but high‑value data platforms; agencies that treat themselves as stewards of an IT and data business—owning the edge data fabric and its APIs—retain leverage over safety, operations, and innovation, while those that rely solely on purchased, post‑processed data risk ceding long‑term control of their own information and the public benefits it can unlock.​​

## Layer 2 – Edge Connectivity/ Gateways

Today, field connectivity is largely a patchwork of serial runs, unmanaged switches, and one‑off VPNs that shuttle vendor‑specific data traffic in ways that are hard to see, hard to secure, and hard to reuse across projects. In the future‑state Research Architecture, Layer 2 becomes an explicit edge connectivity fabric: heterogeneous device links are brought onto a small number of secure, managed IP paths—without altering their native payloads—so that the real interoperability work can be handled once in the upper layers instead of being rebuilt for every custom, point‑to‑point integration.

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 41%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr>
<th><strong>Layer 2</strong></th>
<th><strong>What Happens Here</strong></th>
<th><strong>Why this is Important</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Edge Connectivity Layer:</strong> Gateways and links carry raw device data.</td>
<td><ul>
<li><p>Field devices and OBUs/RSUs connect to edge gateways, switches, and routers over serial, Ethernet, Wi‑Fi, cellular, or C‑V2X/DSRC links; raw device payloads (NTCIP frames, J2735 packets, LiDAR streams, video, sensor bytes) are encapsulated in IP, TCP/UDP, VPN tunnels, or MQTT/HTTP sessions without yet changing their native encoding.​</p></li>
<li><p>Gateways terminate many low-level links (serial, CAN, fieldbus, RSU radio) and forward the same vendor-specific payloads upstream, sometimes adding basic metadata (timestamps, device IDs, signal strength) but not yet harmonizing schemas or semantics.​</p></li>
</ul></td>
<td><ul>
<li><p>This layer establishes the reliable, secure plumbing that moves raw edge data off devices and into the aggregation/middleware layer where interoperability can actually be solved; without it, each device remains on an island only reachable by bespoke connections, which is today’s state-of-practice.​</p></li>
<li><p>Layer 2is the first place where a common gateway platform can be deployed at the edge to handle diverse links and enforce basic security, but real-time, low-latency interoperability still requires the next layer (the middleware/API layer) to normalize these payloads</p></li>
</ul></td>
</tr>
</tbody>
</table>

- What lives here: Edge gateways, cabinet switches and routers, RSUs acting as IP gateways, cellular and fiber uplinks, VPN endpoints, and other networking components that bridge Layer 1 devices onto agency, regional, or cloud networks while leaving device protocols untouched.​

- Data shape: Raw vendor payloads such as NTCIP frames, J2735 messages, LiDAR binaries, compressed video, radar sweeps, and sensor bytes encapsulated in IP/TCP/UDP, VPN tunnels, or lightweight application protocols like HTTP and MQTT, sometimes with added metadata like timestamps, device IDs, or link health indicators, but with no semantic normalization yet.​

- Serve as a standardized, secure “on‑ramp” where agencies can deploy common gateway platforms, terminate untrusted field links, and enforce baseline cybersecurity and quality‑of‑service policies—such as encryption, authentication, network segmentation, and traffic inspection—while routing all device traffic toward shared processing and canonical integration layers, replacing today’s one‑off device‑to‑application circuits with a reusable, security‑hardened edge connectivity pattern

- AI opportunities: Use gateway‑level intelligence to monitor link status and performance, automatically detect misconfigured or failing devices, prioritize or throttle flows based on safety and latency needs, and adapt routing or bandwidth policies in real time.

By securing and standardizing this connectivity layer, agencies turn sometime unmanaged field links into a predictable utility: every cabinet and roadside cluster exposes a small number of well‑understood, secure network paths instead of dozens of opaque connections. That shift is what enables Layers 3–5 to focus on parsing, normalization, and canonical APIs, rather than constantly rediscovering how to reach each device—preventing a world where “moving to the cloud” simply relocates protocol silos instead of unlocking true interoperability.

## Layer 3 – Edge Processing Layer 

This is where the architecture begins to turn today’s heterogeneous, often intentionally poorly documented device interfaces into a trajectory toward self‑documenting, interoperable APIs that can serve both real-time operations and higher-layer analytics and digital twins.

In the current state, each device and vendor tends to define its own way of reporting status and events, so every downstream system has to “speak” multiple dialects just to understand what is happening at a single intersection (for example). In the future‑state architecture, Layer 3 concentrates that complexity into a common edge processing tier: gateways and small form‑factor computers sit close to the field, parse raw payloads into structured values, and emit consistent edge‑level events that higher layers can treat as building blocks for both safety operations and analytics.

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 41%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr>
<th><strong>Layer 3</strong></th>
<th><strong>What Happens Here</strong></th>
<th><strong>Why this is Important</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Edge Processing Layer:</strong> First parsing, filtering, and enrichment</td>
<td><ul>
<li><p>Edge gateways and embedded computers <em>can</em> parse raw device payloads here (NTCIP frames, J2735 messages, LiDAR point clouds, camera detections, sensor bytes) into structured values and lightweight events such as “phase 2 = GREEN,” “object at (x,y) with speed v,” or “vehicle braking hard at location L.”​</p></li>
<li><p>Where devices are proprietary or ambiguous (for example, differing NTCIP interpretations across vendors), the gateway can host vendor-specific adapters that encapsulate those quirks—speaking the device’s native protocol on one side and emitting consistent edge‑level events on the other.​</p></li>
<li><p>In a future‑ready model, devices increasingly expose self‑documenting or “agentic” APIs(e.g., OpenAPI/JSON Schema on the device), but today this layer often has to compensate for non‑discoverable or inconsistently implemented interfaces. This is a challenge to overcome and is directly ties to interoperability.</p></li>
</ul></td>
<td><ul>
<li><p>This is the first place where raw machine signals become edge-level events that applications can act on in tens of milliseconds—enabling low-latency safety use cases, basic anomaly detection, and pre-processing of heavy data like LiDAR and video before it ever leaves the cabinet.​</p></li>
<li><p>By localizing proprietary complexity and NTCIP ambiguities into edge adapters, this layer <em>can</em> prevent every northbound application (cloud service, TMC tool, digital twin) from having to “learn” each vendor’s dialect and can prepare data for the canonical middleware/API layer that follows.</p></li>
</ul></td>
</tr>
</tbody>
</table>

- What lives here: Edge gateways, industrial PCs, smart RSUs, and on‑prem edge nodes that have enough compute to run protocol adapters, parsers, and lightweight business rules close to the field rather than in a distant data center.

- Data shape: Parsed key–value pairs and small edge‑level events (for example, signal state changes, object detections, basic counters and flags) derived from raw device payloads, often represented as structured JSON, protobuf, or similar formats that are easier for higher layers to consume.

- Future-state role: Act as the translation and clean‑up tier that hides vendor quirks, stabilizes schemas at the edge, and hands off a consistent set of events into the canonical integration layer; over time, as more devices become self‑documenting, this layer can focus less on protocol triage and more on policy enforcement and quality checks.

- AI opportunities: Run lightweight ML models for local perception, anomaly detection, and signal quality scoring (for example, classifying vulnerable road users in video, spotting failing sensors, or flagging unusual traffic patterns) and then publish those inferences as additional edge‑level events, while heavier training and twin‑scale analytics remain in Layers 7–8.

By treating edge processing as its own layer, agencies get a clear place to “tame” protocol heterogeneity before it spills into every application and cloud service. Done well, Layer 3 lets IOOs keep buying diverse devices while still converging on a small, reusable set of edge‑level events that power both real‑time safety logic and the canonical APIs that follow, instead of hard‑coding vendor details into every downstream system.

Layer 3, in that sense, is where raw device payloads are first turned into structured, edge‑level events that make sense within a cabinet, corridor, or deployment, but are still scoped to that local context. The next section (Layer 4) builds directly on this work by taking those structured events and promoting them into canonical, shareable APIs and schemas that apply across vendors, corridors, and agencies, so any authorized application can use the same message shapes regardless of where the data originated

## Layer 4 - Shared Data Definitions & APIs

Layer 4 is where the architecture stops talking in vendor dialects and starts speaking a shared language.

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 41%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr>
<th><strong>Layer 4</strong></th>
<th><strong>What Happens Here</strong></th>
<th><strong>Why this is Important</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Shared Data Definitions &amp; APIs:</strong> Canonical event contracts and self‑documenting interfaces</td>
<td><ul>
<li><p>Edge and/or cloud middleware (API gateways, brokers, schema registries) enforce canonical data contracts for a small set of standard event types (for example, signal state events, vulnerable road user detections, connected vehicle state updates, safety alerts, and traffic optimization commands), regardless of which device or vendor produced them.</p></li>
<li><p>All upstream adapters (signals, LiDAR, cameras, CV2X, analytics platforms) publish standardized messages to well-defined topics or REST endpoints, validated against shared schemas and versioned in a registry; APIs here are for raw and near‑raw operational events, not just post‑processed dashboards.</p></li>
</ul></td>
<td><ul>
<li><p>This is where true interoperability begins: heterogeneous edge signals become a common event language that can be consumed by any application without bespoke parsing, making it possible to add new devices, vendors, or cities by updating adapters—without rewriting every app.​</p></li>
<li><p>A well-placed canonical API/middleware layer prevents both edge silos and cloud silos: if data are sent upstream without passing through this aggregation point, the cloud simply inherits all the vendor fragmentation; with this, real-time edge apps, TMC tools, cloud analytics, BIM, HD mapping, and digital twins all see the same interoperable streams, regardless of where their compute runs.</p></li>
</ul></td>
</tr>
</tbody>
</table>

Layer 4 the first place in the stack where “APIs as the common language” becomes real: heterogeneous edge events are expressed as a small set of canonical shapes that any application, in any environment, can understand and build on. (This Layer will be the focus of the Phase 3 Codefest Vendor Workshop, which is currently being scoped by the Research Team.)

In the current state, every application that needs real-time roadway data has to understand each device’s protocol, field naming, and quirks, so adding a new sensor or vendor can ripple changes through many systems. In the future-state Research Data Architecture, Layer 4 serves as the canonical integration tier: edge and/or cloud middleware enforce shared schemas and API definitions for core event types, so devices and adapters do the translation once and all downstream applications simply “speak canonical.”

- What lives here: API gateways, service meshes, schema registries, catalog services, and integration/middleware platforms that host canonical REST/streaming APIs and enforce shared contracts for key transportation entities and events.

- Data shape: Canonical event messages and commands (for example, those being researched for the Codefest may look like TrafficSignalEvent, VulnerableRoadUserDetection, VehicleStateUpdate, SafetyAlert, TrafficOptimizationCommand) represented in self‑describing formats like JSON, Avro, or Protobuf,[^13] with explicit schemas, versioning, and documentation.

- Future-state role: Act as the non‑negotiable “meeting point” where all systems—edge safety apps, TMC tools, cloud analytics, third‑party services, and digital twins—connect to a common event fabric, so agencies can mix legacy and next‑generation devices while still maintaining one coherent integration story.

- AI opportunities: Provide stable, well‑labeled, self‑documenting feature streams that make it easier to train and deploy ML models across vendors and corridors, and to expose model inputs and outputs through the same canonical APIs so AI services can be swapped, upgraded, composed, or even orchestrated as agentic workflows without breaking downstream consumers or rewriting device‑specific integrations.

Layer 4 is the point where “edge versus cloud” becomes less important than having a clear, API‑first integration layer among devices and applications. Instead of assuming that backhauling data to a central location will magically harmonize datasets, this layer makes the translation explicit: adapters speak device‑native dialects on one side and expose a small set of self‑documenting, canonical APIs and schemas on the other (for example, traffic signal state, vulnerable road user detections, connected vehicle state, safety alerts, and timing/optimization commands). Whether the Layer 4 service runs in a cabinet gateway, a regional node, or a cloud point of presence, its role is the same: it is the first place where heterogeneous payloads are turned into shared contracts so that messaging, business logic, storage, analytics, and digital twins all work with a good‑enough common representation instead of each vendor’s raw format, following API‑first digitization patterns seen in other domains.​​

## Layer 5 – Message and Stream Layer

Layer 5 is where the canonical events defined in Layer 4 actually move. This layer turns the shared data model into a living “circulatory system” that can feed many applications at once—safety logic, TMC tools, cloud analytics, and digital twins—without wiring each one directly to every device.

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 41%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr>
<th><strong>Layer 5</strong></th>
<th><strong>What Happens Here</strong></th>
<th><strong>Why this is Important</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td>Message and Stream Layer: Real-time event transport and buffering</td>
<td><ul>
<li><p>Message brokers and stream platforms (e.g., MQTT brokers, Kafka) carry the canonical event types as high-frequency topics/streams such as “signal state events,” “VRU detections,” “vehicle state updates,” “safety alerts,” and “optimization commands,” each message already conforming to the shared schemas from Layer 4.​</p></li>
<li><p>The platform adds routing and delivery guarantees (topics, partitions, QoS, replay, retention), and may perform lightweight stream transforms (filtering, partitioning, windowing) while preserving the canonical structure of the events.​</p></li>
</ul></td>
<td><ul>
<li><p>This layer is the real-time circulatory system of the architecture: it moves interoperable events from edge aggregation to any consumer—safety apps, TMC tools, cloud analytics, BIM/HD map builders, and digital twins—without those consumers needing direct connections to individual devices or vendors.​</p></li>
<li><p>By carrying only normalized, schema-validated events, the messaging layer prevents new edge or cloud applications from reintroducing silos; everything that plugs into these streams sees the same event vocabulary, so adding a new use case becomes a matter of subscribing to topics, not redoing integrations.</p></li>
</ul></td>
</tr>
</tbody>
</table>

- What lives here: Message brokers (for example, MQTT, Kafka-like platforms), streaming gateways, and routing/bridge services that expose canonical topics/streams to edge, data center, and cloud consumers over well-managed channels.​

- Data shape: Time‑ordered streams of canonical messages and commands grouped into topics (for example, per‑intersection, per‑corridor, or per‑event‑type), enriched with headers/metadata for routing, QoS, and replay while preserving the schemas defined in Layer 4.​

- Future-state role: Provide a shared, multi-tenant event backbone where any authorized application—internal or external—can consume or publish transportation events without coupling to specific devices, locations, or vendors, enabling horizontal scaling and cross‑jurisdiction coordination.​

- AI opportunities: Support online feature feeds and feedback loops for ML—models can subscribe to live streams for inference, publish detection or prediction results back onto the bus, and use reply-able histories for continuous improvement, all without changing device integrations.

This messaging layer is intentionally location‑agnostic: the same canonical topics and delivery guarantees can run in cabinets, at regional “fog” sites, in agency data centers, or in the cloud. In practice, high‑value safety and operations use cases as defined in Deliverable 4; Use Case List benefit when at least a thin messaging tier runs close to the field—within the cabinet, a nearby aggregation node, or a low‑latency regional hub—while heavier retention and fan‑out often live in agency or cloud infrastructure. The key design point is that the logical role of Layer 5 does not change with placement; agencies can shift workloads along the edge–fog–cloud continuum over time as connectivity, cost, and policy evolve, while preserving the same canonical streams and topics end‑to‑end.

Cloud-only rhetoric assumes that pushing everything to a data center magically harmonizes data, but without an explicit integration and messaging layer (Layers 4 and 5), the cloud just receives vendor‑specific NTCIP frames, J2735 packets, LiDAR blobs, and proprietary JSON and has to solve the same interoperability problems at a distance. In practice, what is called “edge” is increasingly a deployment and business model choice—on‑premise, managed gateway, MEC, or cloud-hosted—but the architectural roles do not go away: there still must be a first-hop aggregation point with canonical APIs and streams close enough (logically and often physically) to devices to handle latency, bandwidth, and connectivity constraints for safety and operations, while also feeding higher-latency cloud and digital twin workloads over the same interoperable data fabric.

##  Layer 6 - Business Logic and Processing Layer

Layer 6 is where the architecture stops just moving data and starts making decisions with it. Up to this point the stack has focused on digitizing, transporting, and normalizing events; Layer 6 sits on top of that canonical fabric and encodes the actual safety, optimization, and twin‑aware logic that IOOs care about—turning streams of detections, signal states, and vehicle updates into concrete actions and policies that can run at the edge, in regional hubs, or in the cloud.

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 41%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr>
<th><strong>Layer 6</strong></th>
<th><strong>What Happens Here</strong></th>
<th><strong>Why this is Important</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Business Logic and Processing Layer:</strong> Safety, optimization, and digital twin aware decisions</td>
<td><ul>
<li><p>Rules engines, workflows, optimization services, safety logic (for example, VRU conflict detection, preemption and priority decisions), and similar domain services run on powerful edge nodes or in the cloud, consuming canonical event streams from Layer 5. These services correlate events across topics—signals, detections, vehicles, and infrastructure status—and emit higher‑level situations and commands such as “queue spillback detected,” “VRU in conflict zone,” or “extend green for approaching transit vehicle.”</p></li>
<li><p>Digital twin simulation engines also attach here, combining live canonical events with model state to generate richer situations and recommended actions, such as “pedestrian–vehicle conflict at intersection I with time‑to‑collision 2.5 seconds,” which can then drive both real‑time interventions and offline strategy evaluation.</p></li>
</ul></td>
<td><ul>
<li><p>Logic is written once against canonical events and APIs rather than per‑vendor formats, and decisions are expressed as canonical commands (for example, TrafficOptimizationCommand) so any compliant controller or gateway can act on them.</p></li>
<li><p>This breaks the pattern where every new safety or optimization concept requires new, vendor‑specific integrations.</p></li>
<li><p>Because digital twins and analytics services subscribe to the same streams, they can replay, simulate, and validate safety logic and timing strategies, making it possible to test and refine operational behavior without rewiring integrations or re‑implementing device adapters.</p></li>
</ul></td>
</tr>
</tbody>
</table>

- What lives here: Safety algorithms, signal optimization engines, transit and freight priority services, rules/workflow engines, incident detection services, and digital twin‑powered scenario evaluators running in containers or serverless runtimes at edge, regional, or cloud locations. These applications read topics such as detections, vehicles, signals, infrastructure status, and alerts, and publish back safety alerts, timing and phase updates, traveler information messages, work orders, or twin‑annotation events.

- Data shape: Canonical events combined into higher‑level situations and decisions, typically as enriched JSON/Avro/Protobuf messages that reference underlying entities (for example, signalId, intersectionId, detectionId, vehicleId) and include computed metrics like time‑to‑collision, queue length, confidence scores, or recommended actions and their justifications.

- Future-state role: Serve as the reusable decision tier where agencies encode policy, safety rules, and optimization strategies once and then apply them across corridors, vendors, and jurisdictions using the same event fabric. Over time, this layer becomes the main locus for continuous improvement—where new algorithms, playbooks, and twin‑driven insights can be deployed without touching device integrations or re‑plumbing data flows.

- AI opportunities: Host real‑time ML inference for things like conflict prediction, dynamic phase selection, anomaly detection, and demand‑responsive control, using canonical streams as both inputs and outputs. Models can be swapped or upgraded behind stable APIs, and twin‑based replays of historical events can be used to train and evaluate new logic before promoting it into live operations.

Just as Layers 4 and 5 make it possible for any application to see the same interoperable streams, Layer 6 ensures that the decisions riding on those streams are portable across hardware generations, vendors, and deployment locations. Whether a safety algorithm runs in an edge node in the cabinet, at a regional fog site, or in the cloud, it consumes the same canonical events and emits the same canonical commands, giving IOOs a clean separation between “what decisions are made” and “where they physically execute.”

When data are exposed through canonical, well‑documented APIs and streams, IOOs can build or configure applications on top of that fabric using widely adopted tools such as Esri’s ArcGIS platform, which already ingests and analyzes real‑time sensor and vehicle data via feeds, stream layers, and developer APIs. The same approach lets DOTs plug in commercial ATMS/TMC platforms such as Siemens Yutraffic Concert, Econolite Centracs, and Cubic/Trafficware ATMS, asset management systems like Bentley AssetWise, AgileAssets, and Cityworks, and data/analytics stacks including Microsoft Azure, Amazon Web Services, and Snowflake, all of which can consume compatible APIs and messaging interfaces rather than being limited to a single vendor’s proprietary environment. These are noted to showcase that this architecture does, in fact, interoperate with current industry solutions pervasive in the ecosystem.

## Layer 7 - Data Access & Storage Layer 

Layer 7 is where the live event fabric is turned into a long‑lived, query-able record of what the digitized roadway system has observed and done over time. Up to this point, the stack has focused on real‑time sensing, normalization, and decision‑making; this layer takes those canonical events and decisions from earlier digitization steps and stores them as durable datasets that planners, analysts, modelers, and auditors can work with months or years later without ever touching raw device feeds

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 41%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr>
<th><strong>Layer 7</strong></th>
<th><strong>What Happens Here</strong></th>
<th><strong>Why this is Important</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Business Logic and Processing Layer:</strong> Safety, optimization, and digital twin aware decisions</td>
<td><ul>
<li><p>Time‑series databases, warehouses, and data lakes (for example, PostgreSQL/Timescale, InfluxDB, cloud object stores) persist canonical events and derived metrics from the messaging and business‑logic layers.</p></li>
<li><p>They organize data with consistent schemas and keys so users and tools can run historical queries, build reports, train models, and calibrate digital twins directly against the same canonical entities that power real‑time operations.</p></li>
</ul></td>
<td><ul>
<li><p>A unified data model across sites and vendors—using the same table structures and shared identifiers such as signalId, intersectionId, and vehicleId—turns fragmented telemetry into a coherent, network‑wide system of record.</p></li>
<li><p>This enables long‑term safety and performance analytics, cross‑corridor studies, compliance reporting, and ML training and validation using clean, comparable datasets that line up with the live data fabric instead of ad hoc exports or vendor‑specific reports.​</p></li>
</ul></td>
</tr>
</tbody>
</table>

- What lives here: Managed databases, warehouses, and lakes dedicated to canonical entities that have been defined (e.g. those to be considered in the Phase 2 Codefest: TrafficSignalEvent, VulnerableRoadUserDetection, ConnectedVehicleState, SafetyAlert, and TrafficOptimizationCommand) plus any derived aggregates and KPI tables. Indexing, partitioning, and retention policies are tuned for transportation use cases (for example, by intersection, corridor, or time horizon) and exposed through governed query interfaces and curated data products.​ (Again, these are all referenced as exemplary to inform upcoming Research activities.)

- Data shape: Long‑lived, query-able historical records with consistent schemas and metadata, often time‑series oriented and keyed by standardized IDs, plus rollups such as hourly volumes, conflict counts, travel‑time distributions, and lifecycle KPIs used by planners, safety teams, and twin developers.​

- Future-state role: Serve as the authoritative system of record for roadway operations data—independent of any single vendor platform—so IOOs can answer “what happened, where, and why” across years of deployments, support cross‑jurisdiction sharing, and feed external partners or research efforts without re‑engineering integrations each time. Over time, this layer becomes the foundation for data governance, cataloging, and publishable “data products” aligned with agency missions and statutory reporting.​

- AI opportunities: Provide the clean, labeled training and evaluation datasets that ML and analytics teams need to improve safety algorithms, prediction models, and digital twins, while also supporting offline experimentation with alternative control strategies using historical event streams and outcomes. Because these datasets are derived from canonical events, models developed here can be deployed back into Layer 6 with minimal translation.

Layer 7 is a natural place for cloud services to shine. Cloud platforms are particularly well-suited to storing large volumes of canonical, historical transportation data, because they offer elastic storage, managed databases and data lakes, and scalable analytics services that can be brought to bear as needs grow or new use cases emerge. By locating much of the Data Access & Storage Layer in the cloud, IOOs can keep the edge focused on real‑time safety and operations while using cloud-native tools for long-term retention, heavy queries, cross‑corridor studies, and collaboration with partners, all without giving up control of their schemas, identifiers, and governance model.

By clearly separating long‑lived, canonical history from both raw device logs and vendor‑specific reports, Layer 7 gives IOOs durable ownership of their operational data and a stable foundation for analytics, research, and digital twins. It ensures that every investment in sensing and real‑time logic pays dividends downstream, turning today’s roadway events into tomorrow’s evidence base for safer designs, smarter operations, and more strategic, data‑driven policy decisions.

## Layer 8 – Analytics, ML, and Digital Twins 

Layer 8 is where the architecture turns canonical data into insight, prediction, and testable scenarios. Up to this point, the stack has focused on exposing and storing clean, interoperable events; this layer uses those same events to understand how the system behaves today and how it might behave under different conditions tomorrow.

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 41%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr>
<th><strong>Layer 8</strong></th>
<th><strong>What Happens Here</strong></th>
<th><strong>Why this is Important</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Analytics, ML &amp; Digital Twins Layer:</strong> Insight, prediction, and scenario replay</td>
<td><ul>
<li><p>BI tools, dashboards, notebooks, ML platforms, and digital twin engines continuously ingest canonical streams from Layer 5 and historical data from Layer 7 to compute KPIs, train and evaluate models, and run what‑if simulations.</p></li>
<li><p>Digital twins consume event streams, LiDAR‑derived object trajectories, and video analytics to maintain synchronized virtual representations of intersections, corridors, and fleets, and to replay scenarios for validation.</p></li>
</ul></td>
<td><ul>
<li><p>Models and twins built on versioned, canonical schemas are portable: a model trained in one corridor or city can be transferred to another with minimal rework because “vehicle,” “pedestrian,” and “conflict” mean the same thing everywhere.</p></li>
<li><p>The same inputs that power live operations also drive offline analysis and scenario testing, so agencies can validate safety logic, timing plans, and policy changes in the twin before field deployment and monitor for model drift over time.</p></li>
</ul></td>
</tr>
</tbody>
</table>

- What lives here: Analytics stacks (for example, Spark, BigQuery, Snowflake), ML services (such as SageMaker, Azure ML, Vertex AI), and digital twin platforms wired directly to canonical event streams and storage. These environments host feature pipelines, training jobs, evaluation suites, dashboards, and twin simulations that use both real‑time and replayed data to explore performance, risk, and policy options.

- Data shape: Feature tables, model inputs and outputs, scenario datasets, and simulation traces derived from canonical events, along with geometric and behavioral models built from LiDAR point clouds and video‑based detections. Twins may maintain their own internal state formats, but ingestion and emission still occur through the canonical events and APIs defined in the lower layers.

- Future-state role: Act as the experimentation and continuous‑improvement engine for the transportation system—where new safety algorithms, optimization strategies, and maintenance policies are explored, validated, and stress‑tested before being pushed back into live business logic in Layer 6. Over time, this layer allows IOOs to treat operations as an iteratively optimized “product,” not a static configuration.

- AI opportunities: Support end‑to‑end ML lifecycles, from feature engineering on canonical histories to training and evaluating models, then deploying those models as real‑time services that plug into the same event fabric. Digital twins enriched with ML can forecast conflicts, bottlenecks, and asset failures, and can generate synthetic scenarios to train and harden future models.

Where layer 7 is about storing and organizing canonical data so it can be queried and trusted as a long‑term system of record, Layer 8 is about actively using that stored history and live streams to generate insight, predictions, and scenarios. Where Layer 7 focuses on durable tables, retention policies, and consistent schemas for “what happened,” Layer 8 layers analytics, ML, and digital twins on top to answer, “why it happened, what might happen next, and what to do about it,” feeding improved logic back into earlier layers.

Taken together, Layer 8 ensures that the same canonical data fabric used for real‑time operations also underpins analytics, AI, and digital twins, so insights flow naturally back into better safety logic and timing plans. Instead of one‑off pilots and isolated dashboards, IOOs gain a durable, reusable environment where every new model or twin builds on shared definitions and shared history—making advanced analytics a standard part of day‑to‑day transportation management, not a side project.

Insights and models developed in Layer 8 can flow back down the stack as updated rules, configurations, and ML models that run closer to the field. Analytics and twins may reveal better safety thresholds, new conflict patterns, or improved timing strategies, which are then codified as policy updates and algorithms deployed into Layer 6 services and, where appropriate, as lightweight models or parameter changes pushed into Layer 3 edge processing and even smart devices in Layer 1. This creates a feedback loop: the edge continuously generates canonical data for learning, and higher layers continuously refine the logic that runs at the edge, so devices and gateways become smarter over time without changing the underlying interoperability fabric.[^14]

## Layer 9 – Infrastructure & Operations Layer

Layer 9 is the foundation that lets the other eight layers run as one coherent platform instead of a collection of one‑off projects. It bundles the compute, storage, networking, and security services—spanning cabinets, regional sites, data centers, and cloud providers—that host gateways, messaging, APIs, databases, analytics, and twins in a consistent way, with shared operations practices rather than bespoke setups for each vendor or corridor. It also includes the day‑to‑day “care and feeding” of the platform: identity and access control, monitoring and observability, backup and recovery, software updates, incident response, and automation pipelines that keep the canonical data fabric reliable, secure, and repeatable wherever it is deployed.

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 41%" />
<col style="width: 36%" />
</colgroup>
<thead>
<tr>
<th><strong>Layer 9</strong></th>
<th><strong>What Happens Here</strong></th>
<th><strong>Why this is Important</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Infrastructure and Operations Layer:</strong> Compute, security, and platform runtime</td>
<td><ul>
<li><p>Shared infrastructure services provide compute (servers, containers, serverless runtimes), storage, networking, and security controls that support all other layers—from cabinet devices up through cloud analytics.</p></li>
<li><p>This includes identity and access management, observability (logging, metrics, traces), CI/CD pipelines, configuration management, backup/restore, and disaster recovery capabilities used to deploy and operate the canonical data fabric as a product.</p></li>
</ul></td>
<td><ul>
<li><p>Without a coherent infrastructure and operations layer, each project or vendor stack tends to stand up its own bespoke environment, fragmenting security, monitoring, and deployment practices and driving up lifecycle cost.</p></li>
<li><p>A shared platform lets IOOs run the 9‑layer architecture consistently in multiple locations, enforce uniform security and compliance policies, and evolve hardware and cloud providers over time without rewriting applications or changing canonical schemas and APIs</p></li>
</ul></td>
</tr>
</tbody>
</table>

- What lives here: Virtualization and container platforms, orchestration tools (for example, Kubernetes‑class systems), operating systems and hypervisors on edge and data center nodes, cloud infrastructure services, VPNs and SD‑WAN, PKI/identity, secrets management, monitoring and alerting stacks, logging pipelines, CI/CD tools, and configuration/infrastructure‑as‑code repositories.​

- Data shape: Operational telemetry about the platform itself (host and container metrics, logs, traces, configuration states, security events), plus policy artifacts such as deployment manifests, access control rules, certificates, and network configurations that define how the higher layers are instantiated and governed.​

- Future-state role: Provide a converged “Roadway Digital Infrastructure Platform” that IOOs can use to host transportation workloads alongside other agency systems, with consistent patterns for deploying edge nodes, regional hubs, and cloud components. Over time, this layer becomes the main lever for portability and resilience: agencies can shift workloads along the edge–fog–cloud continuum, change vendors, or add new sites while keeping the same canonical data structure and operational playbooks.​

- AI opportunities: Use platform telemetry to automate scaling, placement, and health management—for example, autoscaling analytics jobs, detecting failing edge nodes, or routing around degraded links—while also supporting policy‑driven deployment of ML models to the locations that best balance latency, cost, and reliability.​

By making infrastructure and operations explicit in Layer 9, the architecture recognizes that interoperability is not only a data and API problem but also a platform and governance problem. A well‑run Layer 9 gives IOOs a stable, secure, and evolvable foundation for all eight data layers above it, so that new use cases, vendors, and deployment patterns can be adopted without sacrificing control over data, safety, or long‑term maintainability.​

## Consolidating the Architecture 

The detailed 9‑layer model is meant to expose where interoperability work actually happens, not to suggest nine separate products or teams. In practice, IOOs can consolidate these logical roles into a few manageable building blocks. The device, connectivity, and edge processing functions (Layers 1–3) typically appear as a unified “field platform” built around managed gateways, secure networking, and a small set of reusable edge adapters. The shared schemas/APIs and messaging/streaming functions (Layers 4–5) form a single “data integration fabric,” usually implemented with an API gateway, schema registry, and message bus or streaming platform—standard IT components already used in other sectors to support API‑first and event‑driven systems. Business logic, storage, analytics, and digital twins (Layers 6–8) can sit together on top of this fabric as one or more application and analytics platforms, while existing IT or a managed provider operates the underlying compute, security, and monitoring layer (Layer 9). For implementation and governance purposes, this feels like three major blocks—field platform, data fabric, and application/analytics platform(s)—while the 9‑layer view remains a design and governance checklist rather than an operational burden.[^15]

From a delivery standpoint, the question for IOOs is less about “can we staff nine layers?” and more about “how do we specify and govern these activities, so integrators and vendors implement them correctly?” Many system integrators and platform providers already deliver similar stacks in other industries—e.g. gateways plus message bus plus API layer plus storage—so these capabilities can be outsourced, provided contracts explicitly require canonical schemas, open standards, and API‑first integration instead of proprietary silos. Internal teams can then focus on governance and ownership: defining the canonical entities and schemas, setting security and data‑sharing policies, and certifying that vendor solutions conform to these contracts, while reusing mainstream tools such as API gateways, message brokers, schema registries, and cloud data services. This makes the architecture a best‑practice blueprint for digitization—directly aligned with national digital‑infrastructure and mobility‑data guidance—rather than an exotic or “too complicated” design, and it can be executed effectively by integrators who understand established IT and data‑engineering principles when guided by clear requirements from IOOs.​​

# Agency Deployment Considerations

As previously detailed in this Research, agencies already face significant complexity in their roadway digital infrastructure and BIM data collection projects: incompatible devices, vendor portals that do not talk to each other, and one‑off integrations that must be rebuilt for every project. The 9‑layer Research Architecture matters because it takes specific interoperability barriers and organizes it into a modern, industry‑tested way of working, where each recurring task—getting data off devices, normalizing it, moving it reliably, storing it, and using it for analytics and digital twins—has a clear home instead of being reinvented in every contract. In that sense, it does not create new complexity; it acknowledges the complexity that already exists in the field and channels it into a structure similar to those other IoT‑ and cloud‑enabled sectors have found necessary to scale safely and affordably.

For leaders and staff who say, “this is too complicated” or “we don’t have the people,” the underlying issue is often that the current, ad‑hoc approach silently hides complexity inside vendors, not that the work disappears. When a vendor’s platform is the only place data are integrated, it may feel simpler at first, but it also means every new use case, corridor, or grant project triggers another round of custom work, often at higher cost and with longer timelines.

A layered, canonical architecture changes that trajectory: IOOs define a small set of shared data contracts and APIs once, and then reuse them repeatedly across devices, projects, and partners, just as other industries do when they standardize interfaces and integration patterns. Staff effort shifts from chasing device quirks to governing a stable fabric—approving schemas, setting security and sharing rules, and focusing scarce expertise on safety, mobility, and asset‑management outcomes instead of point‑to‑point wiring.

This is also about control and long‑term leverage. Without a canonical, edge‑to‑cloud data fabric, the practical “owners” of roadway data become the vendors who operate the silos, which will create lock‑in, limit competition, and reduce public bargaining power over time. By treating canonical schemas, topics, and APIs as agency assets, the architecture makes vendors and cloud platforms replaceable components that must conform to IOO‑defined contracts rather than the other way around.

That allows agencies to change providers, add new analytics, or bring in new partners without surrendering their data or re‑plumbing the entire system, and aligns with emerging mobility and BIM guidance that stresses open standards and structured data governance as the keys to sustainable digital delivery.

Finally, this is the “why” behind Roadway Digital Infrastructure. National strategies increasingly describe roadways not just as physical assets but as data‑rich platforms that must support real‑time operations, cross‑mode coordination, lifecycle asset management, and immersive digital twins built on consistent information models.[^16] The 9‑layer architecture is the missing connective tissue that makes that vision real: it shows how raw edge data from signals, sensors, and vehicles become standardized, shareable streams and histories that any authorized application—safety logic at the cabinet, regional traffic management, BIM authoring tools, or long‑term digital twins—can tap into without bespoke integration each time. For IOOs, adopting this architecture is not just an IT modernization exercise; it is the strategic move that turns today’s fragmented technology projects into a coherent, governed roadway data platform that can support the next decade of safety, mobility, and infrastructure investment.

# Conclusions

Transportation agencies can use the 9-layer Research Architecture as a practical, evolutionary roadmap from today’s siloed deployments toward an API‑first roadway data fabric that they own and govern, rather than a disruptive replacement of existing field investments. In this model, self‑documenting, canonical APIs are treated as non‑negotiable operational contracts for live event streams and commands, spanning edge cabinets, regional hubs, and cloud platforms so that heterogeneous devices and applications can interoperate over a shared data fabric instead of bespoke, vendor‑locked integrations.

- **Canonical APIs for data integrations:** A central hypothesis crystallized in this Addendum is that self‑documenting, canonical APIs must apply to live event streams and operational commands, not just to post‑processed data in databases. Today, most transportation APIs still expose aggregate reports or vendor‑specific views, forcing integrators to hand‑craft mappings per device and application, whereas the 9‑layer architecture pushes interoperability into a shared schema and API layer so that all higher‑level services consume the same canonical entities. In this future state, device adapters, edge services, cloud applications, and digital twins publish and consume standardized events and commands, enabling new vendors and use cases to plug in by conforming to agency‑governed contracts rather than renegotiating integration one project at a time, including through upcoming Phase 3 Codefest activities that will prototype these canonical entities with stakeholders.

- **Edge–cloud continuum, not edge vs. cloud:** The Research Data Architecture reframes the “edge” as the first hop where heterogeneous device protocols are normalized into canonical events and APIs, whether that hop physically resides in a cabinet, a regional data center, or a private cloud. Agencies can therefore start with many “edge” functions—gateways, parsing, canonical APIs, and messaging—running in the cloud or regional hubs and later move identical services closer to the field wherever latency, resilience, or policy requires, without changing schemas, topics, or integrations. By treating edge, fog, on‑prem, and cloud as a single deployment continuum anchored by a stable integration fabric, the architecture counters “just move everything to the cloud” advice, which often re‑hosts proprietary silos in someone else’s data center instead of solving interoperability.

- **Data as a strategic roadway asset:** Findings from this Research and stakeholder outreach show that IOOs already sit on uniquely rich edge data streams, yet much of the value leaks out through proprietary portals and vendor‑locked APIs that make it costly to add new use cases or switch providers. The 9‑layer architecture argues that the real strategic decision is whether agencies will continue paying third parties to repackage their own data back to them, or instead will invest in Roadway Digital Infrastructure that captures roadway data once, normalizes it into a small set of canonical entities, and publishes it over a shared integration fabric that any qualified application can consume under agency‑defined governance. In this framing, roadways become high‑value data platforms that support safety, mobility, equity, climate, HD mapping, connected vehicles, BIM, and digital twins on top of the same trusted streams, with economic and strategic leverage remaining in the public sector rather than drifting to external platforms.

- **The 9-layer stack as manageable building blocks:** While the 9‑layer model provides fine‑grained visibility into where interoperability work actually occurs—from device digitization through connectivity, edge processing, canonical schemas/APIs, messaging, business logic, storage, analytics/twins, and infrastructure operations—it consolidates operationally into three manageable building blocks. Layers 1–3 form a field platform for devices, connectivity, and edge processing; Layers 4–5 form a data integration fabric that enforces canonical schemas/APIs and messaging; and Layers 6–9 form an application/analytics platform running on a shared infrastructure and operations layer, all of which can be delivered with standard IT components and API‑first practices under agency governance. Making infrastructure and operations explicit in Layer 9 further emphasizes that sustained interoperability is as much a platform and governance challenge as a data modeling problem, giving IOOs a repeatable way to deploy, secure, and evolve this fabric across multiple vendors, locations, and clouds without surrendering control of schemas or operational data.

The Research Data Architecture positions transportation at an inflection point analogous to the early web: Netscape’s browser helped open a proprietary internet by providing a common way to access content, and a modern, API‑first roadway data design can similarly break open today’s monolithic transportation software market. By defining canonical entities, topics, and commands as agency assets and insisting that vendors and cloud platforms conform to those contracts, IOOs can reduce long‑term lock‑in, lower integration costs, and invite a broader ecosystem of commercial, open‑source, and in‑house solutions to innovate on top of shared, interoperable data. In doing so, IOOs will transform fragmented, project‑by‑project technology purchases into a coherent, governed roadway data platform that can sustain the next decade of safety, mobility, and infrastructure investment, while building internal skills around interoperable data rather than proprietary dashboards.

# Works Cited

[^1]: Cloud-first Strategies:

    U.S. Department of Transportation. *DOT IT Strategic Plan 2025–2029.* Washington, DC: Office of the Chief Information Officer, 2025. <https://www.transportation.gov/sites/dot.gov/files/2025-09/IT_Strategy_Plan_V24_250911.pdf>​

    U.S. Department of Transportation, Office of Inspector General. *DOT’s Cloud-Based Systems’ Security Weaknesses Hinder Its Transition to a Modern IT Environment.* Report No. IT2023030, August 29, 2023. <https://www.oig.dot.gov/sites/default/files/DOT%20Cloud%20Services_Final%20Report_redacted.pdf>​

    AWS Public Sector. “Modernizing Mission Critical Transportation Technologies in the Cloud.” Amazon Web Services, May 11, 2021. Accessed December 15, 2025. <https://aws.amazon.com/blogs/publicsector/modernizing-mission-critical-transportation-technologies-cloud/>​

    National Association of State Chief Information Officers (NASCIO). *Transforming Transportation: Excellence in Data Center Modernization.* Award case study, 2024. <https://www.nascio.org/awards-library/awards/transforming-transportation-excellence-in-data-center-modernization/>​

    CTAC. *AWS Migration Competency Case Study: U.S. Department of Transportation (Public Edition).* January 31, 2023. Accessed December 15, 2025. <https://www.ctacorp.com/wp-content/uploads/2023/02/1_DOTpublic_V3_AWS-Migration-Competency-Case-Study_DOT-Public.pdf>

[^2]: Canonical is a widely used IT term for a common, agreed‑upon representation of data that different systems translate into, rather than a single universal standard that every system natively adopts. In this Research Data Architecture, canonical refers to a common translation layer on the data fabric—not a single global standard—that expresses diverse device and vendor formats in a small set of well‑documented event and command schemas.

[^3]: API‑first is a systems‑design approach in which Application Programming Interfaces are treated as a product and the primary interface between systems, so that business capabilities, data access, and integrations are exposed through consistent, well‑documented contracts rather than ad hoc, point‑to‑point connections

[^4]: As documented in Phase 2 stakeholder outreach with the City of Nashville, Vanderbilt University, and Georgia DOT.

[^5]: API first design references include those from financial services:

    Microsoft. (2025). *Web API design: Best practices for building RESTful services on Azure*. Microsoft Azure Architecture Center. <https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design>​

    SmartBear Software. (n.d.). *Understanding the API-first approach to building products*. Swagger.io. <https://swagger.io/resources/articles/adopting-an-api-first-approach/>​

    ReadMe. (2024, October 22). *Why leading tech teams are adopting the API‑first approach*. ReadMe Resources. <https://readme.com/resources/api-first-approach>​

    Convotis. (2025, August 10). *API‑first integration: Strategies for scalable IT architectures*. Convotis. <https://www.convotis.com/en/news/api-first-integration-strategies-for-scalable-it-architectures/>​

    WSO2. (2015, August 31). *Connected finance reference architecture: A modern integration blueprint for financial services*. WSO2. <https://wso2.com/whitepapers/connected-finance-reference-architecture/>​

[^6]: Edge API Gateways:

    API7.ai article: *Edge Computing Meets API Gateways: Unlocking Low‑Latency Applications* — <https://api7.ai/blog/edge-computing-meets-api-gateway>​

    Zuplo article: *How API Developers Can Use Edge Computing to Optimize API Performance* — <https://zuplo.com/learning-center/edge-computing-to-optimize-api-performance>​

    F5 report: *Distributed Gateway Actors: Evolving API Management* — <https://www.f5.com/resources/reports/distributed-gateway-actors-evolving-api-management>​

    GraphApp glossary entry: *Edge‑to‑Cloud Continuum: Definition, Examples, and Applications*— <https://www.graphapp.ai/engineering-glossary/cloud-computing/edge-to-cloud-continuum>

[^7]: As documented in Phase 2 stakeholder outreach with the City of Nashville, Vanderbilt University, and Georgia DOT.

[^8]: Cisco Systems, TomTom, Qfree, Blueband, FlowLabs, TrafficVision, and DataFromSky Interviews conducted by the Research Team, October 2025.

[^9]: First hop edge as integration layer:

    Cito, E., Leitner, P., & Gall, H. (2025). *Navigating the edge–cloud continuum: A state‑of‑practice survey*. arXiv preprint arXiv:2506.02003. Retrieved from <https://arxiv.org/html/2506.02003v1>​

    Scale Computing. (2024, February 28). *What is edge to cloud?* Retrieved from <https://www.scalecomputing.com/resources/edge-to-cloud-computing-integration>​

    EdgeSignal. (2023, September 26). *Pre‑processing data at the edge*. Retrieved from <https://www.edgesignal.ai/blog/pre-processing-data-at-the-edge>​

    Qodequay Technologies. (2025, September 23). *Edge‑to‑cloud continuum: Redefining data processing models*. Retrieved from <https://www.qodequay.com/edge-cloud-continuum-data-processing-models>​

    Dias, J. P., et al. (2024). *A review on edge analytics: Issues, challenges, opportunities, and future directions*. *Future Generation Computer Systems*. Retrieved from <https://www.sciencedirect.com/science/article/pii/S2352864822002255>

[^10]: MachineMetrics. “Edge Analytics and the IoT Edge Architecture.” MachineMetrics Blog, 3 Sept. 2023. Accessed 14 Dec. 2025.

[^11]: In this Research Architecture, a “contract” does not mean a single, fixed data standard that every device must implement, but a shared, machine‑readable description of messages and behaviors (for example, schemas, topics, endpoints, and error semantics) that multiple systems agree to use when they interact. These contracts can be self‑documenting and discoverable through tools such as API catalogs, schema registries, and OpenAPI descriptions, and they may evolve over time via versioning and governance rather than being frozen as a monolithic specification.

[^12]: IoT Solution Stack:

    AIMultiple, “Layers & Components of IoT Architecture,” AIMultiple, June 23, 2025, <https://research.aimultiple.com/iot-architecture-layers/>.

    TechTarget, “6 IoT Architecture Layers and Components Explained,” IoT Agenda, July 1, 2025, <https://www.techtarget.com/iotagenda/feature/6-IoT-architecture-layers-and-components-explained>.

    BMC Software, “What Is the OSI Model? The 7 Layers Explained,” BMC Blogs, July 30, 2024, <https://www.bmc.com/blogs/osi-model-7-layers>.

[^13]: These are common, language‑neutral serialization formats widely used to define stable data contracts in API‑first and event‑driven systems; JSON is human‑readable and ubiquitous, while Avro and Protobuf add more compact, strongly typed schemas suited to high‑volume streaming.

[^14]: MachineMetrics. “Edge Analytics and the IoT Edge Architecture.” *MachineMetrics Blog*, 3 Sept. 2023. Accessed 14 Dec. 2025. <https://www.machinemetrics.com/blog/edge-analytics-and-the-iot-edge-architecture>

[^15]: García, Javier et al. “A case study research on interoperability improvement in Smart Grids.” *Open Research Europe* 1 (2021): 33. Shows how consolidating edge, integration, and application roles into a small number of interoperable platforms improves reuse and reduces integration complexity in another critical infrastructure domain

[^16]: National Strategies:

    Intelligent Transportation Society of America & Cambridge Consultants. *Digital Infrastructure Strategy Report: Shaping the Future of Transportation in the United States.* Washington, DC: ITS America, 2023. <https://itsa.org/wp-content/uploads/2023/09/ITS-America-Digital-Infrastructure-Strategy-Report.pdf>​

    Federal Transit Administration. *Mobility Data – Standards and Specifications for Interoperability (FTA Report No. 0267).* Washington, DC: U.S. Department of Transportation, 2024. <https://www.transit.dot.gov/sites/fta.dot.gov/files/2024-08/FTA-Report-No-267.pdf>​

    Federal Highway Administration. *Advancing BIM for Infrastructure: National Strategic Roadmap (FHWA-HIF-21-064).* Washington, DC: U.S. Department of Transportation, 2025. <https://www.fhwa.dot.gov/publications/research/infrastructure/pavements/21064/21064.pdf>​

    Transportation Research Board. *National Digital Infrastructure Strategy & Roadway Operations Data – TRB Webinar Materials (231201).* Washington, DC: National Academies of Sciences, Engineering, and Medicine, 2024. <https://onlinepubs.trb.org/onlinepubs/webinars/231201.pdf>​

    Li, Y., Zhang, H., Wang, J., et al. “Architecture, application, and prospect of digital twin for highway infrastructure.” *International Journal of Transportation Science and Technology*(2024). <https://www.sciencedirect.com/science/article/pii/S2095756424000928>
