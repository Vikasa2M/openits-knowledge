---
title: "Tech Memo 6: Maturity by Use Case"
deliverable: "D18"
date: "2026-02-06"
source_file: "D18_Tech Memo 6_Maturity by Use Case_2-6-26.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# Tech Memo 6: Maturity by Use Case

> Source: D18_Tech Memo 6_Maturity by Use Case_2-6-26.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**<span class="smallcaps">EDGE COMPUTING CONCEPTS FOR ROADWAY DIGITAL INFRASTRUCTURE</span>**

How Edge Compute Enables Real-time Applications and Supports Agency Data Management

*Digital Infrastructure Enablers – Data Transformation and Governance Options*

**Tech Memo 6 Edge Computing Data Governance Roadmap: Use Case Maturity in a Governed Edge-to-Cloud Data Fabric**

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

[1](#introduction) Introduction 1

[2](#use-case-1-data-collection-security-privacy) “Use Case \#1:” Data Collection, Security, Privacy 2

> [2.1](#importance) Importance 2
>
> [2.2](#data-collection-security-privacy-where-agencies-are-today) Data Collection, Security, Privacy – Where Agencies are Today 3
>
> [2.3](#data-collection-security-privacy-advancing-maturity) Data Collection, Security, Privacy – Advancing Maturity 4

[3](#maturity-by-use-case-category) Maturity by Use Case Category 5

> [3.1](#traffic-optimization) Traffic Optimization 5
>
> [3.2](#roadway-safety) Roadway Safety 6
>
> [3.3](#planning-and-construction-management) Planning and Construction Management 8
>
> [3.4](#freight-optimization-and-management) Freight Optimization and Management 9
>
> [3.5](#asset-management) Asset Management 11

[4](#practical-implications-for-ioos) Practical Implications for IOOs 12

[5](#works-cited) Works Cited 14

# Introduction

This Tech Memo 6: Maturity by Use Case (Deliverable 18) applies a use case-specific lens to the data governance framework defined in Tech Memo 5. Its effect has grounded the maturity model in practical lessons learned derived from real deployment pressures IOOs face across safety, mobility, planning, asset management, and digital infrastructure. In this deliverable, the Research Team has groups the edge use cases identified in earlier deliverables into six categories, then evaluates each category against three data-governance domains (Field & Device, Data Plane, and Application) to highlight where agencies may focus to advance competencies most crucial to achieving a modern data governance strategy, data interoperability, and a single source of truth for RDI data.

In early stages of this research, work was organized around familiar operational use case themes: traffic optimization, roadway safety, planning and construction management, freight optimization, and asset management. However, as stakeholder interviews progressed a consistent pattern emerged: the primary frustrations and stumbling blocks were rarely found in individual devices or matters of location and latency; rather, they consistently converged on a lack of data interoperability as the root problem. Agencies reported attempts to reverse-engineer data out of existing applications to make new use cases work, rather than starting from a data architecture that was designed to support many uses from the outset. Rather than representing it as one category among many, Data Collection, Security, and Privacy serve as the crucial and foundational elements enabling mature enterprise-level data governance, aligning with the mandate for a secure and resilient edge-to-cloud RDI continuum. Instead of continuing to rebuild point solutions on a per-project basis, this finding advances the state of the practice by aligning our internal standards with the proven data governance and interoperability frameworks deployed across more digitally mature industries. This core finding now informs this Memo’s intent to elevate Data Collection, Security, and Privacy as the primary, most important, and broadest use case to be addressed in the search for interoperability, as it touches all other use cases across the RDI ecosystem.

This perspective was directly informed by Phase 2 and Phase 3 outreach with DOTs, cities, and vendors, as well as lessons from other industries. Stakeholders stressed that interoperability, business models, and workforce capacity (not simply the availability of sensors or compute) are the main barriers to scaling edge-based solutions. These are supported by related research that examined how banking successfully moved from a siloed, branch-centric, batch-driven model to one that is today interoperable, vendor-agnostic, API-first and data-driven. Banks did not achieve modernization by requesting incremental improvements from key vendor product roadmaps; they demanded interoperable technology cores built around shared data platforms and secure APIs, allowing new products and services to sit on top of a modern and resilient data fabric. The most basic takeaway for our transportation ecosystem is straightforward: until roadway data and APIs across systems are treated as core enterprise infrastructure and managed as critical assets, edge pilot projects will continue to live and die as well-intended but insufficient efforts to prove capabilities incapable of scale. As such, the goal of this Memo should be recognized as strengthening IOOs net capacity to operate, plan, and invest in technologies capable of achieving and scaling common transportation goals, while also setting the stage for broad increases in efficiency and total cost of ownership of these crucial systems.

This Tech Memo 6 analyzes maturity in a common way for each use case category, highlighting which Field & Device, Data Plane, and Application capabilities from Tech Memo 5 are most important to advance for material gains in each domain. It summarizes each category’s operational and data governance drivers and pinpoints which layers are most stressed – for example, device onboarding and edge security in safety deployments versus canonical schemas, IFC-aligned models, and data products in planning and BIM-integrated work. The overarching goal is to help agencies move beyond project-by-project, vendor-specific implementations toward a governed, secure, scalable edge-to-cloud data fabric that treats roadway data as a strategic and economically valuable public asset.

# “Use Case \#1:” Data Collection, Security, Privacy

## Importance

The identification of Data Collection, Security, and Privacy use cases were initially treated as just one use case category among many, focused on extending enterprise-wide governance to the network edge rather than simply capturing more roadside data. As the Research Team cataloged edge use cases for traffic optimization, safety, planning and construction, freight, and asset management, stakeholder outreach made it clear that the real maturity constraint was not the individual use cases themselves, but the underlying data architecture; how well agencies govern, standardize, and reuse the data those use cases generate. Accordingly, RDI data (and the need to govern it effectively) emerged on the main stage as the most crucial focus area. In that light, the value of edge computing lies in its ability to turn raw device streams into governed, sharable inputs for IOOs’ core safety, mobility, planning, freight, and asset-management objectives, instead of leaving each pilot to manage its own data in isolation.

Across published research from FHWA, TRB, AASHTO, and ITS America, a common and concerning reframe is that transportation agencies cannot meet their safety, mobility, and asset-management goals unless they treat data as a strategic asset governed at the enterprise level, rather than as a byproduct of individual systems.[^1] State DOT leaders now describe data (alongside the quality of the workforce) as one of their most essential assets,[^2] and federal data-governance and BIM roadmaps frame governance, standardization, and lifecycle data management as prerequisites for performance-based decision-making. Data management is no longer a nice-to-have but now a strategic imperative. In practice, this means enterprise capabilities now must extend fully to the edge, encompassing IoT sensors, connected vehicles, and field systems, as opposed to remining relatively limited to databases and tools used by design engineers and business units in the back office.

One-off pilots, point-to-point integrations, and application-layer fixes are increasingly recognized as a dead end. These may solve a local problem but leave IOOs with no reliable way to scale or reuse what worked. FHWA’s data governance and data planning guidance warns that without common definitions, ownership, and quality controls, agencies risk inconsistent measures, duplicate collection, and decisions built on the wrong data.[^3] ITS America’s digital infrastructure strategy likewise argues that digital infrastructure only delivers on safety and equity goals when data exchange, security, and governance are treated as first-class design concerns, supported by standards and shared platforms rather than bespoke project level components.[^4] To make edge data a trusted, reusable asset, IOOs therefore require a structured approach that applies the same governance pattern everywhere – at the traffic cabinet, in regional hubs and agency data centers, in the cloud, and across inter-agency data exchanges.

This overview informs the need to position Data Collection, Security, and Privacy as the “Use Case \#1.” In this section, we define the governance pattern that the remainder of this memo applies to other use case categories. Put simply, each category has <span class="mark">a similar from-to story: from ad hoc device onboarding, opaque data flows, and application-specific integrations to governed</span> edge nodes, shared schemas, and reusable data products that many applications can draw from.

These specific from-to problems in traffic optimization, safety, planning and construction, freight, and asset management differ in emphasis, but all point toward the same maturity shift: devices need to be treated as governed edge nodes, data needs to flow through canonical, metadata-rich schemas and brokers, and applications need to consume governed data products instead of wiring directly into raw feeds. When those rules are embedded as data makes its first hop and enters the system, downstream applications and exchanges inherit cleaner data sets that lessen risk by default. As well, agencies can explore and address new use cases without rebuilding foundation data needs each time.

## Data Collection, Security, Privacy – Where Agencies are Today

The Data Collection, Security, and Privacy use case family directly addresses how agencies govern data from the moment it is created at the edge through to how it is used and shared across programs. In practice, this requires viewing the three linked domains from a governance perspective, including how field devices are onboarded and managed, how data flows are structured and controlled across the edge-to-cloud continuum, and how applications implement (or bypass) enterprise policies. Viewed through this lens, most IOOs today face similar patterns of fragmentation and ad hoc controls across the Field & Device, Data Plane, and Application domains.

In summarizing general findings:

- In the **Field & Device** domain, IoT devices are often inventoried for operational purposes but rarely tagged with security or data-sensitivity metadata, and many roadside systems transmit data with weak or inconsistent edge-level security controls (e.g., ad hoc VPNs, unmanaged switches, vendor-specific gateways, and factory-set passwords). Edge nodes are not systematically treated as part of an enterprise data program, so device and corresponding data ownership, patching, and configuration baselines vary by project, corridor, or vendor.

- In the **Data Plane** domain, data collection is typically siloed within program- or department-specific systems offering limited visibility into what is being collected, how it is structured, how long it is kept (and why), or whether sensitive information is systematically degraded or unintentionally modified. Traffic, safety, planning, and asset data often live in separate platforms and spreadsheets; normalization and quality checks happen inside those tools, and there is no shared catalog or real single source of truth for key entities and events. Federal reporting programs such as the Highway Performance Monitoring System (HPMS) illustrate both the strengths and limits of this model. While HPMS supports national-level analysis and some state applications, FHWA documentation calls out persistent variability in data sources and quality across owners, recognizing that states often focus data collection on what is needed for required submittals rather than on an integrated view of what may be necessary to serve multiple decision processes.[^5] As a result, large volumes of roadway data are collected for compliance and high-level performance reporting, but much of that information is not organized to support reuse across safety, operations, planning, and economic-development decisions.

- In the **Application** domain, security and privacy controls are often implemented manually leading to inconsistencies. Knock-on effects include the difficulty then introduced into the audit process in attempting prove policies were followed, or in attempts to reuse data sets safely across new use cases or with new/ external partners. Each new pilot or vendor platform tends to define its own roles, filters, and retention rules, and to build its own point-to-point integrations to upstream and downstream systems. Over time, this creates a “spaghetti diagram” of overlapping feeds, conflicting business rules, and multitudes of unsynchronized “sources of truth” for the same measures. Plainly the result is exactly the kind of fragmented landscape FHWA and NCHRP data governance guidance intends to warn against. These sources call for consolidating data sources, eliminating redundant collection, and integrating data across disparate efforts as part of an enterprise program rather than leaving governance to individual applications.[^6]

## Data Collection, Security, Privacy – Advancing Maturity

In this use case category, advancing maturity means treating data collection, security, and privacy as part of the same governed, edge-to-cloud data fabric described in both Tech Memo 5 and the 9-layer Research Architecture. The common mistake is to address these core needs as project-specific add-ons, which should now be identified as a significant gap to achieving maturity. The objective is for field systems, data flows, and applications to behave as coordinated components of a shared Field Device / Data Plane / Application backbone, so that security, quality, and privacy policies are enforced consistently from the cabinet through agency and cloud platforms.

In envisioning a higher-maturity future state, agencies must aspire to the following:

- In the **Field & Device** domain, every edge node is registered in a shared inventory with security-relevant attributes such as owner, role, patch level, connectivity profile, and data sensitivity tags. Devices enforce baseline encryption, authentication, and access control before data leave the cabinet. IoT sensors, RSUs, cameras, signal controllers, and mobile edge devices are brought under common onboarding, configuration, and monitoring processes, so they behave as governable edge nodes in the enterprise data fabric rather than as opaque field equipment.

- In the **Data Plane** domain, canonical schemas carry classification, retention, lineage, and access-control metadata alongside the payload, and governed edge brokers apply quality checks, stripping of personally identifiable information, and policy-driven filters to streaming data to reduce backhaul volume and security risk. Instead of each system defining its own formats, agencies maintain shared definitions for core events (e.g., safety alerts, signal states, asset condition changes) and use common integration patterns to normalize and distribute them, so edge, data-center, and cloud platforms all work from the same governed event streams.

- In the **Application** domain, agencies rely on a managed set of shared services to address common needs, such as who is permitted to access what data, how data is described, and how its use is monitored. Such platform services push common expectations out to the systems that collect and move data at the edge, so the business applications themselves can focus on analyzing and visualizing information that has already been governed upstream. Traffic optimization tools, safety services, BIM/ twin platforms, freight apps, and asset-management analytics are then able to attach to well-defined data products and APIs whose quality and constraints are understood, rather than each requiring its own custom pipeline straight to raw device feeds

# Maturity by Use Case Category

## Traffic Optimization

Traffic optimization encompasses technologies and processes that improve travel experiences, reduce congestion, and enhance incident response through real-time data analytics and automated signal control. The category includes advanced traffic signal control, connected transit priority, dynamic pricing management, emergency pre-emption, ramp metering, traveler information, smart parking, and variable speed limits.

To achieve the full system-level benefits of traffic optimization noted in Tech Memo 3: Edge Computing Use Cases – such as reduced traveler delay, more reliable travel times, and better user throughput – IOOs require more than a few smart signals positioned within select corridors. Traffic optimization use cases will prove most effective when they scale. Scalability requires applications that leverage consistent means to enable onboarding devices, shaping data into common events, and running optimization logic across many locations.

The following describes how capabilities in each governance domain (Field & Device, Data Plane, and Application) can evolve from today’s fragmented state into a reusable set of data assets enabling technology tools to achieve traffic optimization goals. Here, a stated goal will be to deploy once and reuse across corridors, vendors, and platforms, instead of being rebuilt per project.

Today, agency maturity can generally be summarized as follows:

- In the **Field & Device** domain, many agencies maintain traffic signal inventories tied to specific controllers or vendors but lack a unified cross-vendor device registry or standardized edge security baselines. Device onboarding is often handled project-by-project with inconsistent identifiers, cabinet-level configuration, and limited visibility outside individual corridors.

- In the **Data Plane** domain, traffic data flows are commonly embedded inside ATMS or vendor-specific platforms. Normalization and quality checks occur inside those closed systems, rendering it difficult to share data such as detector counts, signal phase data, or travel-time measures across platforms, corridors, or regional partners absent custom/ manual data pushes. This architecture also results in many IOOs being locked into vendor systems in order to have access to their own data.

- In the **Application** domain, traffic optimization logic is typically siloed within a single ATMS instance or project environment. New use cases (like transit priority, dynamic pricing, or freight signal priority) often require separate integrations or establishment of parallel data pipelines, instead of utilizing shared, canonical event streams drawn from a single source of truth.

In envisioning a higher-maturity future state, agencies must aspire to the following:

- In the **Field & Device** domain, signals, sensors and other edge nodes are onboarded through a standard and rigorously enforced process into a single inventory registry, with consistent identifiers, security baselines, and centrally managed configurations. Devices behave as secure, governable edge nodes that can be monitored, patched, and tuned as part of a coordinated program rather than as one-off assets.

- In the **Data Plane** domain, traffic data from field sensors flows through a shared fabric based on canonical events for signal states, queues, travel times, and congestion indicators. Detector and phase changes are validated, normalized, and time-aligned in this layer, with data quality rules and lineage visible to both traffic and data teams so that many applications can reuse the same event streams instead of each system defining its own formats.

- In the **Application** domain, agencies expose shared optimization services and signal performance products on a common platform. Timing logic, transit and freight priority, dashboards, and analytics tap into the same curated traffic streams and can be rolled out across corridors, vendors, and regions without custom/ manual integrations, allowing agencies to iterate on strategies quickly and measure impacts consistently.

Seen in these terms, advancing traffic optimization maturity use cases is wholly different than simply deploying additional adaptive signals or isolated corridor projects. National policy and industry groups already emphasize congestion reduction, reliability, safety, and freight movement as core goals, however achieving such outcomes hinge on the recognition that a more robust data foundation is necessary than most deployments use today. Without a governed edge-to-cloud architecture, agencies cannot reliably feed advanced analytics, automation, or emerging AI tools with consistent, low-latency data required, and promising pilots will remain hard to sustain, let alone scale. Advancing maturity in the Field & Device, Data Plane, and Application domains is therefore less about chasing the next technology innovation in isolation and more about positioning IOOs to harness AI, automation, and future digital infrastructure investments as productive assets for the economy. Clean, interoperable data is the only fuel that will power this transformation.

## Roadway Safety

Roadway safety use cases focus on preventing fatalities and serious injuries through low‑latency detection, real‑time alerts, and automated controls, including VRU detection, smart work zones, wrong‑way driving detection, in‑vehicle alerts, and safety‑focused digital twins. The impact generated by these applications hinges on consistent data quality, edge security, and the ability to audit every alert back to its source data and logic.

In moving from promising pilots to measurable reductions in serious crashes and fatalities, safety applications must run on a resilient, well‑governed edge‑to‑cloud environment where devices are managed consistently, safety event data are modeled consistently, and applications are trusted to perform in real time. The following domain‑specific capabilities highlight practices agencies will need to strengthen so safety analytics and alerts remain reliable, repeatable, and defensible across locations, devices, and vendors.

Today, agency maturity can generally be summarized as follows:

- In the **Field & Device** domain and according to stakeholders participating in this research from TxDOT, GDOT, the City of Nashville, and others cited in literature, agencies are experimenting with cameras, radar, LiDAR, and RSUs for work zones and VRU detection. However onboarding, configuration, and security baselines are addressed project-by-project leading to overreliance on vendor, inaccurate inventory registries and insufficient monitoring of safety‑critical devices.

- In the **Data Plane**, safety data typically flow point‑to‑point, from devices into single applications or ATMS instances, skipping the data plane altogether. As example, in Ohio the ATMS does not access their Event Streaming Platform, instead leveraging vendor‑specific schemas, which obfuscate quality checks on lineage inside the tool. This effectively renders it impossible to treat any stream as a governed, authoritative record of safety events.

- In the **Application** domain, safety deployments leveraging edge data are touted as high‑value pilots. However, these are commonly focused on single‑corridor VRU systems or overly narrow sets of work‑zone encroachment alerts or wrong‑way detection needs, rather than starting from sound data-focused baselines and scaled to ensure repeatable implementation patters that can be rolled out consistently across districts and vendors.

In envisioning a higher-maturity future state, agencies must aspire to the following:

- In the **Field & Device** domain, signals, cameras, radar, and RSUs are onboarded through a standard process into a single inventory with safety‑critical tagging, security baselines, and configuration records, so safety devices behave as governed edge nodes that can be monitored, patched, and tested as a system.

- In the **Data Plane** domain, VRU detections, conflicts, work‑zone incursions, and wrong‑way events are expressed as canonical safety events, validated and time‑aligned in a shared data fabric with lineage and audit metadata, so multiple applications and digital twins can trust and reuse the same safety streams.

- In the **Application** domain, agencies expose reusable safety services that include detection logic, alerting workflows, safety dashboards, and safety‑oriented digital twins on a common platform enabling new locations, vendors, or device types to be added by tapping into the existing data fabric instead of rebuilding bespoke integrations.

Given that road crashes end nearly 40,000 lives in the United States every year (with vulnerable road users bearing a growing share of that burden), it is hard to argue that safety is anything but a first-order national priority. This is before considering the related economic and other knock-on impacts of these deaths, which stand to raise alarms still further. And this is, again, prior to then considering the cost of serious injury not resulting in a roadway death.

Governing, regulatory and policy bodies including the USDOT, NHTSA, FHWA, ITS America, as well as automakers, continue to bet heavily on connected-vehicle safety applications as a source of significant expected relief, and it is commonly articulated that these benefits sit just over the horizon. However, such hopes rest largely on vehicles possessing the uniform ability to *talk* to each other. Absent the data governance standards and practices discussed throughout this research, such goals are little more than science fiction. Scalable intersection movement assist, left-turn assist, wrong-way and work-zone warnings, and VRU protection are all premised upon reliable, interoperable, low-latency data flowing through the transportation ecosystem[^7]. Promoting safety ambitions as first-order requirements, then choosing to allow safety-relevant data to remain trapped in device silos and proprietary ATMS integrations, needs to be acknowledged as the serious governance gap that it clearly is, as opposed to the neutral technical preference its generally reported as today. If low-latency-derived safety outcomes are indeed the future, both carrots and sticks must be leveraged to raise agency awareness and maturity across the domains identified in these deliverables.

Advancing maturity in the Field & Device, Data Plane, and Application domains is not about perfectionism, but about building the edge-to-cloud architecture that makes connected-vehicle investments, AI-driven risk prediction, and automated safety interventions deployable at scale. In a world where AI-enabled IoT is projected to grow into a tens-of-billions-dollar market[^8] that shapes how transportation systems are operated and funded, agencies that modernize their safety-related data fabric will be positioned to harness and lead this shift for public benefit. Those inclined or compelled to delay the data and governance maturity shifts detailed in this work should expect to be confronted in the near future by serious questions about their competency – or worse, their intent – in opting for more comfortable, more traditional architectural decisions.

## Planning and Construction Management

Planning and construction management use cases include ADCMS, BIM, digital twin creation, automated site surveys, machine guidance, and crew monitoring, all of which depend on high-fidelity asset data, robust and active metadata, and the ability to carry project information into long-lived enterprise models. To unlock the full value of BIM, digital twins, and ADCMS, agencies need more than isolated project models or one-off scans; they require a governed data backbone that carries field data into shared, durable information products in support of design, construction, operations, and asset management. When planning and construction use cases are tied into a common data and governance foundation, every survey, sensor, and as-built update can improve the enterprise picture of the network. The following domain-specific capabilities outline practices agencies must advance so that design, construction, and field data can flow into shared models for reuse across projects, programs, and asset lifecycle phases.

Today, agency maturity can generally be summarized as follows:

- In the **Field & Device** domain, most agencies collect LiDAR, UAS imagery, video, and construction QA data on a per-project basis. This approach limits workflow standardization, impacts device configuration, and degrades field metadata due to suboptimal tagging practices. Results also include an inability to anticipate/ act on downstream BIM or IFC object requirement changes.

- In the **Data Plane** domain, BIM models, survey files, and construction records are often managed in separate project tools or vendor repositories. Data is rarely normalized into canonical schemas or mapped to open standards like IFC[^9], and are not versioned as part of an enterprise data fabric accurately detailing asset condition.

- In the **Application** domain, digital twins and ADCMS deployments often appear as isolated pilots, with one-off data pipelines and limited integration to operations or asset management systems. As such, derived insights are not easily carried forward beyond the project and cannot reliably reference a common set of IFC-aligned asset IDs or attributes.

In envisioning a higher-maturity future state, agencies may aspire to the following:

- In the **Field & Device** domain, survey equipment, UAS, mobile LiDAR, and construction wearables are deployed under standardized capture procedures detailing consistent requirements for metadata (geo-referencing, project IDs, asset IDs). The resulting field collection becomes the backbone of BIM and asset models that are specifically designed to populate IFC objects.

- In the **Data Plane** domain, LiDAR, imagery, and construction records are mapped into BIM-aligned canonical schemas and stored in an integration layer explicitly leveraging IFC and related open standards as the organizing vocabulary. The result allows assets, components, and as-built changes to be accurately tagged to IFC object types, properties, and relationships, as well as versioned over time as part of an authoritative, time-aware, intelligent model.

- In the **Application** domain, digital twins, ADCMS, and planning analytics run on top of shared IFC-aligned models and event streams. This allows corridor twins, construction dashboards, and asset planning tools to all draw from the same curated BIM/ IFC data products, instead of duplicating ingestion and integration work. Changes made in one project can be propagated safely into enterprise asset management tools in support of cross-department priorities.

FHWA’s BIM for Infrastructure roadmap and recent industry work on digital twins point to the same underlying requirement: if we actually want BIM models and/ or corridor digital twins to support design, construction, operations, and asset management, they must be freed from legacy project files and siloed applications. BIM for Infrastructure is explicitly framed as an open-standards lifecycle data environment where information created in planning, design, and construction resides according to common data definitions and is managed as an enterprise asset, as opposed to a series of standalone project deliverables. Similarly, both transportation and cross-industry digital twin guidance[^10] emphasizes that twins only deliver value when they are fed by continuous, often real-time, operational data streams. This benefit is negated if digital twins are wired point-to-point into bespoke systems of record.

Advancing the planning and construction use cases from this Research therefore requires agencies to move BIM and twin data out of monolithic ADCMS, survey, and modeling tools commonly leveraged today and into shared, governed data stores and canonical schemas. This enables edge-captured LiDAR, UAS imagery, wearable data, and construction records to flow into reusable BIM/ IFC-aligned models and time-aware event streams where any other digital twin, safety service, or asset management system may subscribe to. In practice, this means recognizing the Data Plane (as defined in the simplified Research Architecture) as a first-order architectural concern. Defining BIM-aligned canonical schemas, standing up shared databases and message streams, and requiring vendors to read/ write through aligned interfaces are required steps in advancing the matter. One vendor, office, or data file owning the only copy of the data inside a singular platform or file is an obvious and debilitating gap. Agencies that make this shift will be positioned to allow planning, construction, and operations applications to innovate on top of a common BIM/ intelligent twin data fabric, rather than rebuilding integrations and recreating as-built models for each project and program.

## Freight Optimization and Management

Freight optimization and management use cases span truck parking availability, freight signal priority, low‑clearance warnings, hazardous materials monitoring, and truck platooning, all of which require cross‑stakeholder data sharing and careful handling of proprietary and safety‑critical data.

To capture the operational and economic benefits of freight use cases—smoother flows at bottlenecks, safer corridors, and optimal curb and parking space usage—agencies must manage freight data with the same discipline they apply to core traffic operations. Signal priority, truck parking, and corridor management only scale when road and vehicle data are governed, sharable, and integrated with partner systems.

The following domain-specific capabilities describe practices agencies must emphasize so freight-focused analytics, priority strategies, and information services can operate consistently across corridors, jurisdictions, and private-sector partners.

Today, agency maturity can generally be summarized as follows:

- In the **Field & Device** domain, trucks sensors, weigh stations, parking facilities, and ports are deployed and managed by various public and private organizations. Field practices rarely treat these assets as part of a shared freight device inventory with common onboarding, security, and metadata standards. As example, weigh-station bypass and in-cab safety services such as Drivewyze may integrate with electronic logging devices[^11] and roadside systems but are operated as separate commercial platforms. A best practice would acknowledge these assets as logical extensions of and contributors to an agency-governed device layer.

- In the **Data Plane** domain, there is not a common data fabric connecting public and private freight data. Data detailing truck location, parking availability, clearances, and bypass status is fragmented across proprietary cloud services, vendor-specific APIs, and manually updated records instead of flowing through a governed, continuous event stream that agencies can reuse for operations, planning, and safety analytics. While relevant data both exists and can be exchanged at scale, today it typically lives in siloed data models exposed on vendors’ terms (often, requiring additional fees) rather than through open, canonical schemas.

- In the **Application** domain, freight information systems remain largely point-to-point (e.g. carrier to logistics provider, carrier to port operator, or single-purpose tools) such as truck parking apps and weigh-station bypass services. Here, agencies have limited ability to optimize signals, ramps, and corridors based on real-time freight demand or to combine freight movements with congestion, safety, and asset-management applications running on a common platform.

In envisioning a higher-maturity future state, agencies may aspire to the following:

- In the **Field & Device** domain, freight-relevant roadside and facility devices are onboarded into a shared inventory with common identifiers, security baselines, and data sharing profiles, so sensors at truck parking availability system (TPAS) sites, ports, and logistics hubs are treated as part of the same governed freight edge rather than one-off projects.

- In the **Data Plane** domain, agencies and freight stakeholders co-define canonical freight events, such as truck position, parking availability, parking request, clearance violation, and priority request. These data are then able to be published through a governed integration layer that normalizes, filters, and protects the information while still exposing an infrastructure-relevant subset of necessary data as continuous event streams, instead of solely through app-specific APIs.

- In the **Application** domain, freight signal priority engines, TPAS and truck-parking services, corridor performance dashboards, and safety and asset-management analytics may consume curated freight streams, enabling strategies to be deployed once and reused across corridors, partners, and applications without reverse-engineering data out of individual products each time.

Because many states are investing in truck parking availability systems (TPAS) (including GDOT, FDOT, Iowa DOT, I-80 Corridor Coalition, many MAASTO states) and corridor-scale truck-parking programs, freight parking may present a natural place to begin implementing the sort of modern, resilient data governance approach detailed throughout this research. If agencies focus on defining parking and truck-movement data models events in standardized and commonly accepted canonical schema, while also requiring TPAS vendors to publish to that shared data fabric via discoverable APIs, they avoid a future where every new app creates another silo. A freight-aligned Data Plane for truck parking, as opposed to app-only integrations, allow states the opportunity to develop an authoritative, reusable picture of parking supply, demand, and safety conditions. Such data can feed traveler information, enforcement, planning, and digital twins, instead of forcing them to treat each application as a de facto “source of truth” that is neither de facto nor a source of truth in the data.

## Asset Management

Asset management use cases encompass remote condition monitoring, predictive maintenance, asset digitization, and lifecycle planning through continuous data collection from highways, bridges, and other infrastructure.

To realize the promise of continuous condition monitoring, predictive maintenance, and true lifecycle management, asset use cases must plug into the same robust, governed data fabric that supports operations, planning, and BIM. When asset data and models are managed as shared, strategic resources, every inspection, sensor reading, and digital twin update can inform both day-to-day decisions and long-range investment choices. The following domain-specific capabilities summarize practices agencies must evolve to sustain asset-related data and models, seamlessly link to other enterprise systems, and reuse over the full infrastructure lifecycle.

Today, agency maturity can generally be summarized as follows:

- In the **Field & Device** domain, some critical assets are instrumented with sensors, but deployments are often vendor‑specific or limited to particular bridges, tunnels, or corridors, with inconsistent identifiers and maintenance tracking across asset classes.

- In the **Data Plane** domain, inspection records, sensor readings, and work histories are scattered across inventories, inspection tools, and maintenance systems, with no unified schema or long‑term, canonical timeline tying condition data back to assets and interventions.

- In the **Application** domain, asset analytics are typically shown as reactive dashboards or one‑off studies. Predictive models rarely feed directly into capital planning or systems ensuring day‑to‑day maintenance prioritization.

In envisioning a higher-maturity future state, agencies may aspire to the following:

- In the **Field & Device** domain, IoT sensors and monitoring systems are deployed and managed under a common program that standardizes installation, identifiers, and maintenance practices across asset types, treating remote sensing as a core element of best practice asset stewardship.

- In the **Data Plane** domain, asset condition data, inspections, and work histories are modeled in canonical asset schemas and stored in long‑term, immutable archives with versioned definitions, so agencies can reconstruct and analyze condition trajectories across appropriate timelines (such as decades).

- In the **Application** domain, predictive analytics platforms and asset‑focused digital twins pull from the same canonical history to support deterioration modeling, risk‑based maintenance, and integration with capital programming tools, making data‑driven asset strategies part of standard practice.

# Practical Implications for IOOs

Transportation agencies have numerous pressing reasons to encourage (or force) an intentionally deliberate shift in how system data is viewed, valued, and managed. Regarding operations and asset data as the byproduct of individual devices and systems has created the maturity gaps seen today relative to both what is possible and what is reality in in other industries. Raising that level of maturity relative to what is possible and real calls for treating transportation system data as infrastructure in its own right.

As seen across our economy, enterprises who build shared data and integration backbones are now able to effectively evaluate the best path forward in embracing emerging digital tools, compute resources, and AI in the name of risk management, elevated service quality, and boosted productivity. Those who continue to allow transportation data to atrophy in traditionally siloed systems will likely waist time and resources as they struggle to modernize and move beyond pilots.[^12] Worse, agencies who do not modernize data foundations risk losing grasp on emerging safety advances, economic competitiveness and – potentially – public trust. Frustration may yet compound further as private and commercial users alike grow increasingly expectant of seamless, data-driven services, such as those deployed by large corporate players now driving increasingly visible innovations across the transportation ecosystem.[^13]

Global consultancy, McKinsey, points out that in sectors such as pharmaceuticals, logistics, and financial asset management, scale has come only when companies committed to standing up shared data platforms, defining “golden sources” of record, and exposing standardized APIs so that new use cases can plug into a common foundation without triggering the need for costly, bespoke integrations at every turn. Similarly, the consultant, Gartner, argues that enterprises who simplify identifying as “data-driven” absent meaningful reflection and action linked to best practice will come up short of stated/ anticipated goals. Here, it should be noted that digital transformation requires data and analytics to be elevated to a core enterprise leadership priority, then backed by coordinated focus and investment in a tangible and clearly articulated strategies mandating ownership and value metrics linked to the most crucial systemic outcomes.

Public-sector analyses reach similar conclusions, adding acknowledgement of a sovereignty dimension. The World Economic Forum warns that government data is often “spread across silos and trapped in legacy systems” noting that if public bodies cede control of their operational data to vendors they risk both knocks to effectiveness and public trust. As remedy, WEF calls for data-focused modernization strategies proven to scale because public-sector data is increasingly distributed. Here, modern edge-relevant platforms can help derive value from public sector data without centralizing it, while still allowing for control over how the data is used.

For IOOs looking to advance digital maturity, the cross-industry literature points toward enterprise data architectures as delineating factors effectively separating organizations who scale from those who stay stuck in pilot-mode. Hiding behind common *risk* and *funding* themes is now see-through and no longer acceptable. An effective enterprise data and analytics strategy must treat modernization as a core business function directly connected to safety, mobility, freight, and asset management outcomes, with clear ownership, priorities, and means of proving value both defined and commonly agreed to. Breaking down data silos via a shared data fabric provides a multitude of benefits, as detailed via the use case families discussed throughout this document and the research to date.

The research insights cited above (this section) highlight the benefits of treating operational data as a strategic, sovereign asset: when public organizations maintain control over how critical data is accessed, managed, and leveraged in the name of priority outcomes, they are better positioned to protect and promote public interest, while also positioning to benefit from the deluge of private-sector innovation seen across our economy today. Finally, successful transformations typically share common areas of emphasis through investment in skills, competencies and capabilities, as well as keen focus on how new technology adoption necessitates rigorous evaluation of established operating models. Here, new technology requires a corresponding look at how it will impact those responsible for both using and supporting the system. Accordingly, IOOs may find it valuable to organize cross-functional teams around key data domains, embed data expertise alongside operations, planning, and design staff, and shape procurement practices to mandate reuse and interoperability as ever central to achieving agency goals and objectives relative to evolving edge data strategies.

# Works Cited

[^1]: Specific references for enterprise data architecture as a critical enterprise asset include:

    Federal Highway Administration. *Data Governance Plan, Volume 1.* Washington, DC: FHWA, 2017. [<u>https://www.fhwa.dot.gov/datagov/dgpvolume%201.pdf</u>](https://www.fhwa.dot.gov/datagov/dgpvolume%201.pdf)​

    Federal Highway Administration. “Chapter 4. Data Governance Framework.” In *Data Business Plan for Transportation Operations* (FHWA-HOP-17-018). Washington, DC: FHWA, 2017. [<u>https://ops.fhwa.dot.gov/publications/fhwahop17018/ch4.htm</u>](https://ops.fhwa.dot.gov/publications/fhwahop17018/ch4.htm)​

    Transportation Research Board. *NCHRP 20-44(12): Implementing the AASHTO Data Management and Governance Guide – Final Report.* Washington, DC: National Academies of Sciences, Engineering, and Medicine, 2024. [<u>https://onlinepubs.trb.org/onlinepubs/nchrp/docs/NCHRP20-44-12FinalReport.pdf</u>](https://onlinepubs.trb.org/onlinepubs/nchrp/docs/NCHRP20-44-12FinalReport.pdf)​

    American Association of State Highway and Transportation Officials. “7.4.1.1 Enterprise Information Management (FDOT ROADS).” In *AASHTO Transportation Asset Management Guide: A Focus on Implementation.* Washington, DC: AASHTO, 2019. Practice example available at: [<u>https://www.tamguide.com/practice-example/7-4-1-1-1-enterprise-information-management/</u>](https://www.tamguide.com/practice-example/7-4-1-1-1-enterprise-information-management/)​

    National Academies of Sciences, Engineering, and Medicine. “Appendix A: Data Governance and Management Maturity Model.” In *Guidebook for Data and Information Systems for Transportation Asset Management (NCHRP Project 08-115).* Washington, DC: The National Academies Press, 2024. [<u>https://onlinepubs.trb.org/onlinepubs/nchrp/docs/NCHRP08-115FinalReport.pdf</u>](https://onlinepubs.trb.org/onlinepubs/nchrp/docs/NCHRP08-115FinalReport.pdf)

    Intelligent Transportation Society of America and Cambridge Consultants. *Digital Infrastructure Strategy Report.* Washington, DC: ITS America, 2023.: [<u>https://itsa.org/wp-content/uploads/2023/09/ITS-America-Digital-Infrastructure-Strategy-Report.pdf</u>](https://itsa.org/wp-content/uploads/2023/09/ITS-America-Digital-Infrastructure-Strategy-Report.pdf)

[^2]: American Association of State Highway and Transportation Officials. “State DOTs Leveraging Data to Manage Information.” *AASHTO Journal,* May 12, 2022. Available at: [<u>https://aashtojournal.transportation.org/state-dots-leveraging-data-to-manage-information/</u>](https://aashtojournal.transportation.org/state-dots-leveraging-data-to-manage-information/)

[^3]: FHWA. *Data Governance Plan, Volume 1.* Washington, DC: Federal Highway Administration, 2017. [<u>https://www.fhwa.dot.gov/datagov/dgpvolume%201.pdf</u>](https://www.fhwa.dot.gov/datagov/dgpvolume%201.pdf)​

[^4]: Intelligent Transportation Society of America and Cambridge Consultants. *Digital Infrastructure Strategy Report: Shaping the Future of Transportation in the United States.* Washington, DC: ITS America, 2023. [<u>https://itsa.org/wp-content/uploads/2023/09/ITS-America-Digital-Infrastructure-Strategy-Report.pdf</u>](https://itsa.org/wp-content/uploads/2023/09/ITS-America-Digital-Infrastructure-Strategy-Report.pdf)

[^5]: Federal Highway Administration. “Highway Performance Monitoring System (HPMS).” U.S. DOT, Office of Policy. [<u>https://www.fhwa.dot.gov/policyinformation/hpms/nahpms.cfm</u>](https://www.fhwa.dot.gov/policyinformation/hpms/nahpms.cfm)​

[^6]: FHWA and NCHRP guidance includes:

    Federal Highway Administration. *Data Governance Plan, Volume 1.* Washington, DC: FHWA, 2017. [<u>https://www.fhwa.dot.gov/datagov/dgpvolume%201.pdf</u>](https://www.fhwa.dot.gov/datagov/dgpvolume%201.pdf)​

    National Academies of Sciences, Engineering, and Medicine. *Guidebook for Data and Information Systems for Transportation Asset Management (NCHRP Project 08-115), Appendix A: Data Governance and Management Maturity Model.* Washington, DC: The National Academies Press, 2024. [<u>https://www.nationalacademies.org/read/28837/chapter/17</u>](https://www.nationalacademies.org/read/28837/chapter/17)​

[^7]: Examples of agencies advocating for safety goals include:

    U.S. Department of Transportation. “The Roadway Safety Problem.” *National Roadway Safety Strategy*, U.S. DOT, 2024. [<u>https://www.transportation.gov/NRSS</u>](https://www.transportation.gov/NRSS)​

    U.S. Department of Transportation. “National Deployment Plan for Vehicle-to-Everything (V2X) Technologies to Reduce Death and Serious Injury on Our Nation’s Roadways.” U.S. DOT, 2024. [<u>https://www.transportation.gov/briefing-room/usdot-releases-national-deployment-plan-vehicle-everything-v2x-technologies-reduce</u>](https://www.transportation.gov/briefing-room/usdot-releases-national-deployment-plan-vehicle-everything-v2x-technologies-reduce)​

    National Highway Traffic Safety Administration. “FMVSS No. 150: Vehicle-to-Vehicle Communication Technology for Light Vehicles; Notice of Proposed Rulemaking.” NHTSA, U.S. DOT. [<u>https://www.nhtsa.gov/sites/nhtsa.gov/files/documents/v2v_pria_12-12-16_clean.pdf</u>](https://www.nhtsa.gov/sites/nhtsa.gov/files/documents/v2v_pria_12-12-16_clean.pdf)​

    National Highway Traffic Safety Administration. “NHTSA Estimates 39,345 Traffic Fatalities in 2024.” Press Release, U.S. DOT, April 2025. [<u>https://www.nhtsa.gov/press-releases/nhtsa-estimates-39345-traffic-fatalities-2024</u>](https://www.nhtsa.gov/press-releases/nhtsa-estimates-39345-traffic-fatalities-2024)​

    ITS America. “Connected Vehicle Privacy Brief.” ITS America, 2025. [<u>https://itsa.org/advocacy-material/its-america-connected-vehicle-privacy-brief/</u>](https://itsa.org/advocacy-material/its-america-connected-vehicle-privacy-brief/)

    ITS America. “Optimizing Traffic Flow on Congested Highways – I-80 SMART Corridor Project.” In: *ITS America Use Case Library.*[<u>https://itsa.org/wp-content/uploads/2024/05/Use-Case-Library-Final_DI-Week.pdf</u>](https://itsa.org/wp-content/uploads/2024/05/Use-Case-Library-Final_DI-Week.pdf)

[^8]: MarketsandMarkets. “AI in IoT (AIoT) Market worth \$81.04 Billion by 2030.” MarketsandMarkets Research, 2025.

[^9]: Industry Foundation Classes (IFC) is an open, vendor-neutral, ISO 16739-1 standard that provides a standardized, digital data model for describing and exchanging information about civil infrastructure across BIM tools and workflows

[^10]: ITS America Digital Twin Working Group. *Digital Twinning Decoded.* Intelligent Transportation Society of America, Washington, DC, January 2025. [<u>https://itsa.org/wp-content/uploads/2025/01/Digital-Twinning-Decoded.pdf</u>](https://itsa.org/wp-content/uploads/2025/01/Digital-Twinning-Decoded.pdf)

[^11]: An electronic logging device is the in-cab hardware/software used in trucks to automatically record hours-of-service and related driver/vehicle data, as required by FMCSA.

[^12]: Cross industry research on digital transformation includes:

    McKinsey & Company. (2020, February 26). *Enhancing the tech backbone*. Retrieved from [<u>https://www.mckinsey.com/industries/industrials/our-insights/enhancing-the-tech-backbone</u>](https://www.mckinsey.com/industries/industrials/our-insights/enhancing-the-tech-backbone)

    McKinsey & Company. (2024, January 28). *Tech-enabled transformations: Three supply chain success stories*. Retrieved from [<u>https://www.mckinsey.com/capabilities/operations/our-insights/tech-enabled-transformations-three-supply-chain-success-stories</u>](https://www.mckinsey.com/capabilities/operations/our-insights/tech-enabled-transformations-three-supply-chain-success-stories)

    Gartner. (2025, November 18). *Unlock business value: Build a data & analytics strategy that delivers*. KDnuggets. Retrieved from [<u>https://www.kdnuggets.com/2025/11/gartner/unlock-business-value-build-a-data-analytics-strategy-that-delivers</u>](https://www.kdnuggets.com/2025/11/gartner/unlock-business-value-build-a-data-analytics-strategy-that-delivers)

    World Economic Forum. (2022, May \[updated 2025, June 2\]). *Public sector risks losing trust as digital transformation lags*. Retrieved from [<u>https://www.weforum.org/stories/2022/05/the-public-sector-must-accelerate-digital-transformation-or-risk-losing-sovereignty-and-trust/</u>](https://www.weforum.org/stories/2022/05/the-public-sector-must-accelerate-digital-transformation-or-risk-losing-sovereignty-and-trust/)

    Hexagon. (2025, September 11). *How data holds the key to public sector resilience*. Retrieved from [<u>https://aliresources.hexagon.com/operations-maintenance/how-data-holds-the-key-to-public-sector-resilience</u>](https://aliresources.hexagon.com/operations-maintenance/how-data-holds-the-key-to-public-sector-resilience)

    McKinsey & Company. (2022, December 14). *Tech:Forward approach to a tech transformation*. Retrieved from [<u>https://www.mckinsey.com.br/capabilities/tech-and-ai/our-insights/the-tech-forward-recipe-for-a-successful-technology-transformation</u>](https://www.mckinsey.com.br/capabilities/tech-and-ai/our-insights/the-tech-forward-recipe-for-a-successful-technology-transformation)

[^13]: World Economic Forum. (2022, May \[updated 2025, June 2\]). *Public sector risks losing trust as digital transformation lags*. Retrieved from [<u>https://www.weforum.org/stories/2022/05/the-public-sector-must-accelerate-digital-transformation-or-risk-losing-sovereignty-and-trust/</u>](https://www.weforum.org/stories/2022/05/the-public-sector-must-accelerate-digital-transformation-or-risk-losing-sovereignty-and-trust/)
