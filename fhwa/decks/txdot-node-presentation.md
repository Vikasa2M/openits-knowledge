---
title: "TxDOT NODE Presentation"
deliverable: "n/a"
date: "2026-05-07"
source_file: "TxDOT NODE Preso_2M_5-7-26.pptx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: pptx
release_status: cleared
---

# TxDOT NODE Presentation

> Source: TxDOT NODE Preso_2M_5-7-26.pptx. Release status: Cleared for public sharing.

<!-- Slide number: 1 -->

THE PATH TO INTEROPERABILITY

★ STARRING ★
DATA
in a digital transformation production

Why Digital Infrastructure Needs an Open-Source Data Fabric

Michelle Maggiore, PE

<!-- Slide number: 2 -->

# “Edge Compute” Project Scope
Engaging the Ecosystem
30+ Vendor Conversations
9-Layer Reference Architecture
Codefest Hackathon
Maturity Model
Getting Technical
63 Edge Use Cases
Traffic Optimization &Roadway Safety
Planning & Construction
Freight
Data Collection & Security
Asset Management
Edge to Cloud Data Architecture

Building the Foundation
4 Practitioner Workshops
1 Large Group Presentation
6 Tech Memos
1 Logical Architecture

<!-- Slide number: 3 -->
# Summary Findings
1.) The State of The Practice is lagging needed pace of change / other industries
2.) Edge & Cloud are converging
3.) Data is the star of the show (not roadway appliances, not even use cases)
4.) Data interoperability is the path forward

### Notes:
Data must be organized prior to or outside of applications, so every app
      consumes the same clean, governed data

<!-- Slide number: 4 -->
# From Fragmentation to Foundation
Today: ITS Connects Infrastructure

Tomorrow: Interoperable Systems Connect Data

Data architecture as the edge to cloud enabler
Proven in banking, logistics, IoT
Shared data schemas + governed data fabric
Foundation for digital twins, AI, innovation
ITS Architecture Connects Devices
Connected but not integrated
"Open" in name, trapped in practice
Device-centric thinking limits scale

<!-- Slide number: 5 -->
# Data Architecture by Domain
Data Layer

Application
Business Logic and Processing (Decision support, ATMS, central logic)
Data Access and Storage (databases, warehouses, lakes)
Analytics, ML, and Digital Twins
Data Fabric Infrastructure and Operations (security and monitoring)

9

8

7
6

5

4

3

2

1

Data Plane
Shared Data Definitions and APIs (canonical schemas, data contracts)
Message and Stream Layer (brokers, topics, real‑time event bus)

Field and Device
Device Perception (signals, detectors, cameras, LiDAR, CV data)
Edge Connectivity Gateways (edge gateways and roadside networking)
Local Edge Processing (local filtering, aggregation, basic edge apps)

Application Domain
Applications fed by live data
Efficient integrations enable new use cases
Silos broken
Data Plane “Fabric”
Shared edge-to-cloud fabric
Organizes / Normalizes / Governs via APIs
Schema = Single Source of Truth
Field & Device Plane
Sensors + Controllers + Network Connectivity = Edge Data

<!-- Slide number: 6 -->
# Why This Matters:Clean, governed, interoperable data is the key to “next”
Real-time safety demands: 40,000 traffic deaths annually
Integration cost / complexity / access to data = massive waist; opportunity to innovate
Economic Best Practice: $50B+ market: Approach provides economic leverage, vendor choice, and strategic flexibility
AI, ML, and Digital / Intelligent Twins require Governed Data
The target is continuous intelligence—not one-time exchanges, but ongoing real-time analysis across safety, mobility, planning, asset management, and BIM-digital twins.

Codefest thesis: prove the path from “low” to “high” maturity with architecture, maturity model, and live proof—testing canonical schemas, adapters, and governed data fabric across multiple vendors so agencies can escape vendor lock-in.

<!-- Slide number: 7 -->
“Hacking Interoperability” -  Codefest as Proof

April Codefest tested whether shared data standards reduce integration costs across vendors.
Agencies gain working examples of cross-vendor data sharing with centralized quality checks and reusable patterns.
Deliverables: Published data formats, sample code, validation tools, FHWA recommendations, and agency guide.
Working groups for signals, VRUs, freight, connected vehicles, shared data services, and legacy ATMS systems “hacked” interoperability in April.

Teams captured their shared event models, topic trees, and adapter patterns in a public GitHub reference set.

GitHub is the foundation for Vikasa: an open, agency‑governed data fabric that standardizes schemas, APIs, and messaging so any compliant system can plug into the same trusted roadway data.

Vikasa lets new pilots and vendors start from those proven Codefest patterns instead of rebuilding interoperability from scratch.

https://defensescoop.com/2026/05/06/army-right-to-integrate-defense-industry-hackathon/

### Notes:
Codefest working groups for signals, VRUs, freight, connected vehicles, shared data services, and legacy ATMS systems are meeting weekly to line up devices, agree on simple shared data formats, and publish APIs so developers can quickly “hack” interoperability in the lab

<!-- Slide number: 8 -->

Data Fabric – An intelligent edge-to-cloud fabric that unifies fragmented infrastructure data—BIM models, IoT sensors, connected vehicles, ATMS, cloud stores—into a single, searchable network without physically centralizing every source, using active metadata, canonical schemas, and APIs.

Canonical Schema – A shared blueprint for key transportation events that defines required fields, data types, and relationships so every system interprets messages the same way.

Data Governance – The way agencies specify decision rights, roles, processes, and standards to ensure edge and IoT data are accurate, secure, and reusable across the full architecture.
A shared data fabric: a common set of schemas, topics, and messaging patterns that turns vendor-specific roadway data into canonical events every authorized system can understand and reuse.
It matters because interoperability does not come from moving data alone; it comes from agreeing on the meaning, structure, and governance of that data so new devices, vendors, and applications do not require custom rewrites every time.
In practice, that gives agencies a trusted, reusable backbone for safety, operations, connected vehicles, and digital twins while reducing vendor lock-in and making pilots easier to scale.

<!-- Slide number: 9 -->

EDGE COMPUTING CONCEPTS FOR ROADWAY DIGITAL INFRASTRUCTURE

HOW EDGE COMPUTE ENABLES REAL-TIME APPLICATIONS AND SUPPORTS AGENCY DATA MANAGEMENT

Research Findings and Path Forward

Michelle Maggiore, PE
March 5, 2026

<!-- Slide number: 10 -->
# “Edge Compute” Project Scope
Enable RDI: Integrate edge computing to process and normalize real-time data at the source
Develop IoT data architecture: Support unified national data strategy with modern technologies
 Phase 1-2: Concepts, architecture, use cases, IOO outreach, governance framework, maturity models
Phase 3: Vendor outreach, multi-vendor codefest, test architecture and final governance model

63 Edge Use Cases for:

Traffic Optimization
Roadway Safety
Planning and Construction
Freight
Data Collection & Security
Asset Management

4 Practitioner Workshops
1 Large Group Presentation
30+ Vendor and Technology Interviews
6 Tech Memos (edge concepts, architecture, use cases, governance, maturity)
2 Data Architectures (Traffic Signal Baseline + 9-Layer Edge-to-Cloud Framework)

<!-- Slide number: 11 -->
# Summary Findings

What is edge computing? A way of processing and analyzing data near sensors, devices, and vehicles instead of only in a distant traffic management center or cloud.
Where is edge computing? Anywhere along an edge‑to‑cloud continuum (cabinets, regional hubs, data centers, or cloud) acting as the first‑hop integration and filtering layer.
Why edge for safety and operations? It supports low‑latency decisions by detecting, filtering, and acting on events (like VRU conflicts or work‑zone incursions) in milliseconds.
Why edge for interoperability? It ingests many device protocols, normalizes them into shared schemas, and improves data quality and governance before data hit downstream systems.
Why an edge‑to‑cloud data fabric? Stakeholders showed the real problem was fragmented, vendor‑locked data (edge and cloud are converging anyway!), so we shifted to a governed data fabric spanning edge, fog, data center, and cloud.
Why is data interoperability so important? Interoperability and scale depend on normalized, governed data and reusable APIs, not on where compute runs; data is now treated as the primary enterprise asset.
How are we testing this? A multi‑vendor “codefest” will use shared canonical schemas to prove that an edge‑to‑cloud data fabric can cut integration time from months to weeks and materially reduce costs.

<!-- Slide number: 12 -->
# Why Data Became the Focus

Through extensive stakeholder outreach, including IOO interviews, four stakeholder outreach workshops, and 20+ vendor and technology provider interviews, we learned the real problem isn't edge vs. cloud. It's fragmented, vendor-locked data.
Edge for Interoperability:
The “edge” can ingest many device protocols, normalize them into shared schemas, and improve data quality and governance before downstream consumption.
Stakeholders continually identified that barrier to low-latency decision-making is data trapped in proprietary silos. A governed “data fabric” spanning edge, fog, data center, and cloud enables reuse.
Why is data the star? Interoperability and scale depend on normalized, governed data and reusable APIs, not on where compute runs. Data must be treated as the primary strategic digital infrastructure  asset.

<!-- Slide number: 13 -->

# Research Data Architecture
Data Fabric – An intelligent edge-to-cloud fabric that unifies fragmented infrastructure data—BIM models, IoT sensors, connected vehicles, ATMS, cloud stores—into a single, searchable network without physically centralizing every source, using active metadata, canonical schemas, and APIs.

Canonical Schema – A shared blueprint for key transportation events that defines required fields, data types, and relationships so every system interprets messages the same way.

Data Governance – The way agencies specify decision rights, roles, processes, and standards to ensure edge and IoT data are accurate, secure, and reusable across the full architecture.
■ Addresses vendor-locked silos across sensors, signals, CV, video, and analytics
■ Canonical schemas normalize data once; applications reuse trusted streams across 9 layers
■ Governance embedded at data plane (Layers 4–5)—applications inherit governed data
■ IOOs own the fabric and reduce integration costs across safety, mobility, planning, and assets

<!-- Slide number: 14 -->
# Data Architecture by Domain
Data Layer

Application
Business Logic and Processing (Decision support, ATMS, central logic)
Data Access and Storage (databases, warehouses, lakes)
Analytics, ML, and Digital Twins
Data Fabric Infrastructure and Operations (security and monitoring)

9

8

7
6

5

4

3

2

1

Data Plane
Shared Data Definitions and APIs (canonical schemas, data contracts)
Message and Stream Layer (brokers, topics, real‑time event bus)

Field and Device
Device Perception (signals, detectors, cameras, LiDAR, CV data)
Edge Connectivity Gateways (edge gateways and roadside networking)
Local Edge Processing (local filtering, aggregation, basic edge apps)

Application Domain: Cloud and agency applications run on this trusted data fabric, brokering data for operations, safety, planning, and analytics without rebuilding integrations for each new use case

Data Plane: A shared edge‑to‑cloud fabric ingests heterogeneous device streams, normalizes them into canonical schemas, and persists governed, reusable event data for multiple applications

Field and Device Domain: Sensors and controllers generate real‑time data at the edge, where it is captured, validated, and prepared for integration into the broader roadway data environment

<!-- Slide number: 15 -->
Data Plane

The Data Plane implements the "data fabric"—unifying fragmented infrastructure (sensors, CV, monitoring) into a searchable network without physical consolidation
Powered by metadata and canonical schemas ensuring cross-system compatibility
Integrate once, reuse everywhere—new use cases subscribe to existing streams rather than rebuilding integrations

### Notes:
Using metadata, the fabric can automatically find, clean, classify, and deliver information to the right application, eliminating the need for brittle, manual point‑to‑point integrations.

In the research architecture, the data fabric is implemented primarily in the Data Plan (Layers 4 and 5), where  shared data definitions and APIs, and the messaging and stream layer that carries those canonical events.

<!-- Slide number: 16 -->
Sample Products
| Sample Commercially Available Products |  |
| --- | --- |
| Traffic management systems (ATMS integration) Real-time dashboards (Grafana, Tableau) Digital twin platforms (Bentley iTwin, Esri ArcGIS) Advanced analytics (Databricks, cloud ML services) | Application |
| Nats.io Apache Kafka / Confluent Platform MQTT brokers (IoT protocol support) API Gateway (RESTful access layer) InfluxDB / TimescaleDB (time-series data store) Schema Registry (canonical schema management) | Data Plane |
| Traffic signal controllers (Swarco, Q-Free) RSUs for CV/V2X (Cohda Wireless, Danlaw) VRU detection sensors (TrafficVision, LiDAR, radar) Video analytics platforms (DataFromSky, Axis cameras) Truck parking sensors & corridor devices (Omnisight radar) 360ns Interoperability Gateway (edge compute node at cabinet/site) | Field and Device |

Application

Data Plane

Field and Device

### Notes:
Using metadata, the fabric can automatically find, clean, classify, and deliver information to the right application, eliminating the need for brittle, manual point‑to‑point integrations.

In the research architecture, the data fabric is implemented primarily in the Data Plan (Layers 4 and 5), where  shared data definitions and APIs, and the messaging and stream layer that carries those canonical events.

<!-- Slide number: 17 -->
# Maturity Model
| Maturity Level | Data Architecture | Integration Pattern | Agency Control | Reusability |
| --- | --- | --- | --- | --- |
| Level 1-2: Silos & Aggregation | Proprietary vendor formats; data centralized in ATMS/data lake but still vendor-specific | Point-to-point custom integrations; some ETL/transformation for central queries | Vendors control data structure and access; agencies can store it but must use vendor formats, with little ability to standardize or enforce quality across systems. | Low—single-use or requires transformation for each reus |
| Level 3-4: Governed Fabric & Platform | Canonical schemas, shared messaging layer, metadata/lineage enforced; event-driven with edge compute and AI/ML | Common APIs and event streams; adapters translate vendor data once; pub/sub model for real-time and historical data | Agency defines schemas, quality rules, access policies; full data sovereignty | High to extreme—any authorized app can consume without custom integration |

Most agencies today are at Level 1-2: Data trapped in vendor silos or centralized systems that still require custom work for every new use case—high integration costs, low reusability, vendor lock-in.
Level 3-4 is the target: Governed data fabric with canonical schemas and shared APIs—agencies own the data contracts, vendors plug into common standards, and new applications subscribe to existing streams instead of rebuilding integrations.
“Crossing the Chasm” with shared schemas, adapters, and governance policies: Codefest to prove agencies can move from proprietary silos to interoperable, reusable infrastructure.

<!-- Slide number: 18 -->
# Why This Matters

Level 1-2 agencies face unsustainable integration costs: every new deployment requires custom work with no reusability, locking them into vendor-specific silos.
Real-time safety demands Level 3-4 interoperability: 40,000 annual traffic deaths require VRU detection, signals, and CV data to flow freely with governed quality and low latency.
Agencies that own the data fabric own strategic value: in a $50B+ CV and edge IoT market, data sovereignty means negotiating power, vendor choice, and long-term control.
AI, ML, and digital twins only work with governed data: canonical schemas and metadata enforced once at the data plane enable prediction, optimization, and simulation at scale.
The target is continuous intelligence—not one-time exchanges, but ongoing real-time analysis across safety, mobility, planning, asset management, and BIM-digital twins.
Codefest thesis: prove the path from Level 1-2 to Level 3-4 with architecture, maturity model, and live proof—testing canonical schemas, adapters, and governed data fabric across multiple vendors so agencies can escape vendor lock-in.

<!-- Slide number: 19 -->
| WG1: Signal Operations & Metrics | Focuses on signal operations and performance, using detector and signal data to design automated responses to unexpected detector inputs, define JSON schemas for signal events and timing plans, and prove that multiple vendors can plug into the same signal‑centric data fabric. |
| --- | --- |
| WG2: VRU & Incident Detection | Centers on vulnerable road user and incident safety, using video, LiDAR, and CV‑supported detections to trigger real‑time responses; this group defines canonical VRU and Safety Alert schemas and, wherever LiDAR is used, links detections to IFC/BIM crosswalks and approaches so safety events are anchored to specific assets. |
| WG3: Freight Movement & Truck Parking | Targets freight operations and truck parking, exploring how to predict parking demand from freight flows, roadway conditions, and CV data; it defines schemas for freight vehicles, parking assets, and alerts and, when LiDAR is used at facilities, ties detections to IFC‑defined bays, ramps, and site features for BIM‑ready truck parking intelligence. |
| WG4: Connected Vehicle Systems & 3rd‑Party Data | Brings together connected vehicle feeds and third‑party data (e.g., analytics platforms, maps, telematics) to fuse existing sources into a high‑resolution, real‑time view of critical roadway events; this group shows how the common data fabric lets CV, signal, VRU, and external data be combined into actionable intelligence, not just integrated for its own sake. |
| WG5: Common Data Fabric and Schema Layer | Owns the shared data contracts and schema services for the lab, iteratively defining JSON schema models for signals, VRUs, CV states, safety alerts, and timing commands, managing extension rules, and ensuring that adapters across all WGs land on a consistent, governed data fabric that agencies can reuse beyond the Codefest. |
| WG6: Siloed ATMS Data & Device Controls (GDOT Reversible Lanes) | Focuses on unlocking vendor‑siloed ATMS data and device controls, with an emphasis on GDOT’s reversible lanes, by exposing lane status, signs, gates, and control logic through canonical events and APIs and integrating them with safety and connected‑vehicle streams so reversible‑lane decisions can be audited, simulated, and reused across platforms instead of remaining trapped in a single ATMS. |
Gathering Credible Evidence - Codefest as Proof

The April 14-15 Codefest hosted by 360ns demonstrates these principles in practice: canonical schemas for 6 core entities including a data fabric, multi-vendor interoperability lab, and proof that governed data fabric reduces integration for mulit-device/ data collection deployments.
Codefest is simply the first “stage test” of this data fabric: voluntary working groups using shared schemas and a GitHub repo to prove the concept and produce reusable patterns, code, and governance guidance documented in the Codefest scope.
Deliverables include canonical schemas (v0.x in GitHub), adapter prototypes for 3-4 device types, a conformance/validation suite, an FHWA governance recommendations memo, and a reusable Codefest playbook so other agencies can replicate the lab.

<!-- Slide number: 20 -->
# Codefest: Testing Data Governance & Building the Roadmap

What Codefest will test: Three-domain maturity model (Field/Device, Data Fabric, Application) in practice—shared schemas, common messaging layer, reusable adapters instead of one-off integrations.
What agencies gain: Tangible examples of higher-maturity governance—canonical event models working across vendors, a shared data plane with quality/lineage enforced once, repeatable patterns for scaling.
Codefest deliverables: Machine-readable schemas (GitHub), adapter prototypes (signals/VRU/CV), conformance test suite, FHWA recommendations memo, and reusable Codefest playbook.
Agency roadmaps: Use the maturity lens to self-assess (Where are we? What shifts in policies, people, standards, tools move us from Level 1-2 to 3-4?), then benchmark and plan using lessons from Codefest.
FHWA's role: Reflect patterns in guidance/grants, encourage maturity benchmarking, seed future labs building on Codefest artifacts instead of starting from scratch.

<!-- Slide number: 21 -->
# Advancing Research FindingsIdeas for USDOT

Support/ fund/ steward the open schemas, APIs, and governance that make a shared data fabric possible, and to keep inviting more vendors and agencies into that fabric through guidance, grants, and multi-vendor labs.
Set expectations, not pick products: Define policies and minimum requirements for data management, interoperability, and open standards in guidance and grant language—remain technology- and vendor-neutral.
Invest in schemas and governance: Fund and steward open, community-governed data specifications, reference information exchange packages, and implementation guides that vendors and agencies reuse instead of inventing their own.
Convene the ecosystem: Through labs, codefests, and working groups, keep bringing more vendors and agencies into the same schemas and APIs, testing conformance and surfacing gaps for standards bodies.
Align incentives: Use grants and reporting requirements (DMPs, interoperability expectations, open-data provisions) so investments flow toward compatible, standards-based solutions rather than proprietary silos.

### Notes:
■ Fund the fabric, not apps: Support open data standards, shared APIs, and governance frameworks through guidance, grants, and multi-vendor labs—remain technology-neutral.
■ Set expectations, not products: Define data management and interoperability requirements in grant language without picking specific vendors or technologies.
■ Invest in reusable foundations: Fund community-governed data specifications and implementation guides that vendors and agencies can adopt instead of building their own.
■ Convene the ecosystem: Use labs, codefests, and working groups to test conformance, surface standards gaps, and bring more participants into shared platforms.
■ Align incentives: Structure grants and reporting to favor compatible, standards-based solutions over proprietary silos.

<!-- Slide number: 22 -->
Banks didn’t modernize by installing more ATMs; they modernized by blowing up their 1990s batch cores and rebuilding around shared, secure data platforms .
Transportation has a choice: keep bolting services onto vendor-locked silos or finally build the governed data core that makes interoperability possible.
# Transportation’s  Platform Moment
States win: More vendor choice, lower switching costs, and the ability to compare on performance instead of being locked into proprietary ecosystems.
Vendors win: Faster time-to-market by plugging into common schemas—compete on features and service, not on who controls the data.
The field wins: Clean, trustworthy data crews and engineers can act on, instead of chasing inconsistencies across incompatible systems.
Innovation accelerates: New use cases—AI conflict detection, freight priority, digital twins—launch in weeks instead of years of integration work.
Public dollars go further: Devices, edge, and cloud become reusable assets across safety, mobility, and planning instead of single-use silos.
From pilots to platforms: Transportation catches up to banking, logistics, and energy—by treating roadway data infrastructure as seriously as bridges and signals.

### Notes:
Transportation's 1995 Moment

<!-- Slide number: 23 -->

# Thank you
