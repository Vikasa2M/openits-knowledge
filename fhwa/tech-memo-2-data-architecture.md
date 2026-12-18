---
title: "Tech Memo 2: Data Architecture (V2)"
deliverable: "D8"
date: "2025-07-14"
source_file: "D8_V2 Tech Memo 2_Data Architecture_7-14-25_compare_FHWA[.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# Tech Memo 2: Data Architecture (V2)

> Source: D8_V2 Tech Memo 2_Data Architecture_7-14-25_compare_FHWA[.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**<span class="smallcaps">EDGE COMPUTING CONCEPTS FOR ROADWAY DIGITAL INFRASTRUCTURE</span>**

How Edge Compute Enables Real-time Applications and Supports Agency Data Management

*Digital Infrastructure Enablers – Data Transformation and Governance Options*

**Tech Memo 2: Edge Computing Data Architecture**

Prepared for:

Research, Development, and Technology

Turner-Fairbank Highway Research Center

6300 Georgetown Pike

McLean, VA 22101-2296

Prepared by:

2M Transformation Services LLC

20 North Street NW

Leesburg, VA 20176

July 14, 2025

**Contents**

[1 Architecture Overview [1](#architecture-overview)](#architecture-overview)

[1.1 Purpose and Need [1](#purpose-and-need)](#purpose-and-need)

[1.2 Development Considerations [2](#development-considerations)](#development-considerations)

[1.3 Deployment Scenario – Traffic Signals [4](#deployment-scenario-traffic-signals)](#deployment-scenario-traffic-signals)

[2 Traffic Signals – Current State [5](#traffic-signals-current-state)](#traffic-signals-current-state)

[3 Edge Computing Architecture - Future State [7](#edge-computing-architecture---future-state)](#edge-computing-architecture---future-state)

[3.1 Use Cases [7](#use-cases)](#use-cases)

[3.2 Future State – Data Workflow [7](#future-state-data-workflow)](#future-state-data-workflow)

[3.3 Architecture [9](#architecture)](#architecture)

3.4 BIM and Digital Twin Integrations 10

[4 Implementation Considerations [12](#implementation-considerations)](#implementation-considerations)

[5 Works Cited [14](#works-cited)](#works-cited)

# Architecture Overview

## Purpose and Need

Edge computing offers great promise in making transportation data actionable. Edge computing supports broad transportation goals of safety and efficiency and enables more than 60 use cases as identified in this FHWA research project entitled: “Digital Infrastructure Enablers – Data Transformation and Governance Options*,* How Edge Compute Enables Real-time Applications and Supports Agency Data Management.” This Deliverable 8 - Tech Memo 2: Edge Data Architecture, explains the approach to the design of a data collection and management system for the edge computing use cases identified in Deliverable 9: Edge Computing Use Case List. The *edge architecture* *future state* summarized herein provides a framework that governs how transportation device data are collected, managed, and used. The purpose of this edge architecture is to describe how sensor data can enable the low latency use cases previously referenced.

Consistent with the objectives of this research, these data shall also be *liberated* via the architecture, meaning the data will be made available for additional value-added processing and analytics by any agency application regardless of native protocol or underlying data structure. Beyond agency applications, this liberation also opens data up to various data exchange opportunities.

Advancements in edge computing hardware technology, the growth of databases to integrate and manage device data, and the availability of open-source software development have all contributed to enabling the edge computing architecture defined in this research. More specifically, and as detailed in Deliverable 2 – Tech Memo 1: Project Background:

- **The cost of computing hardware has decreased dramatically over time, making it now possible to perform increasingly complex computations at the network edge.** The cost of computing power per dollar (commonly measured in “FLOPS”, or floating-point operations per second) has decreased by a factor of 10 roughly every 7.7 years between the 1940s and the early 2000s. This trend is projected to continue, if not advance and accelerate.[^1]

- In recent years, newly **specialized databases designed for transportation IoT**[^2] **sensor data have become commercially available and are essential for managing the massive volumes of time-stamped information these systems generate**. These purpose-built databases are optimized for the unique characteristics of IoT data, featuring storage and indexing structures that prioritize time-series performance. By storing data in compressed formats, they enable faster query execution, more efficient data retrieval, and enhanced analytics capabilities—all of which support real-time decision-making and system responsiveness.[^3]

- **Open-source development on IoT databases is fostering rapid innovation by enabling developers to build upon existing codebases, rather than starting each new development effort from scratch.** Consistent with U.S. DOT policies,[^4] this collaborative environment encourages experimentation and idea sharing resulting in swift development of new features and technologies for IoT data.

While these advances are relatively new developments in the IoT ecosystem, they are by no means experimental, having already become accepted as best practice tools and approaches in many segments of the internet of things. As such, they inform key components of the architecture detailed in Section 3: Edge Computing Architecture – Future State. In combination, these considerations also do much to reduce some of the friction traditionally seen in managing and leveraging transportation data to greater effect, while promoting the main objectives of this edge computing architecture:

- Enabling use cases for low latency decision-making at the network edge, and

- Providing data aggregation and normalization for all device data, leading to interoperability, data liberation, and a single source of truth.

## Development Considerations

The future state edge architecture defined for this research provides a foundation for achieving the objectives noted above. However, the specific technologies chosen in practice will depend on the bespoke business requirements of individual agencies, agency budgets, and the commercially available data platform preferences selected in deployment. Selection of favored technology vendors is not an objective of this effort.

Globally, the number of IoT devices is expected to reach 29 billion by 2030, up from 9.7 billion in 2020. The transportation sector is ripe for disruption via this trend, as most IoT deployments today are found in industries including electricity, gas, steam, water supply, and waste management, as well as the wholesale and retail industry.[^5] This is noted to underscore the point that technologies will likely continue to change in the marketplace as more industries - such as transportation – more fully adopt edge architectures for both low latency and data aggregation use cases.

Edge computing also supports key global economic themes including automation and the application of Artificial Intelligence (AI). When fully integrated with edge computing and IoT devices, AI has demonstrated huge societal and economic value. This integration has given rise to the Artificial Intelligence of Things (AIoT)[^6], a rapidly growing market projected to expand from \$18 billion in 2024 to \$80 billion by 2030 with a focus on industrial automation, which includes transportation systems.[^7] This massive economic expansion reflects the reality that, by embedding AI into connected devices and enabling low-latency computation, the transportation system will achieve unprecedented levels of functionality, intelligence, and economic value.

Without a crystal ball, work conducted for this research cannot predict future advancements in edge computing and its supporting technologies. However, as previously proposed, edge devices will continue to evolve to offer both faster compute and increased openness, owed to the expansion of open source software development methodologies. Given the pace of change of technology development, adoption, and disruption in this space, the edge architecture defined in this deliverable is rooted in the most readily available supporting technologies commercially available today.

To enable the edge computing use cases addressed in this research, the following considerations were identified for development of the future state edge architecture:

- **Latency:** For sub-second edge computing use cases, low latency decisions must be enacted at the edge. This is particularly important for use cases that address traveler and worker safety, as well as those that may be deployed at traffic signals. Milliseconds certainly matter in such use cases. [^8]

- **Scalability:** The future state edge architecture should be able to handle data from many traffic signals and legacy Intelligent Transportation Systems (ITS) devices while also accommodating newer IoT devices, sensors, and vehicles that communicate outside of traditional transportation protocols. Transportation agencies and other stakeholders would benefit from the ability to utilize historic investments in capital equipment such as cameras and traffic sensors while adopting a framework for integrating disparate device data over time. As previously noted, technologies are rapidly changing as are the communications protocols that allow them to *talk*. A scalable edge architecture should integrate the old with the new, where interoperability and optimizing past investments remain primary objectives.

- **Interoperability:** Standards and protocols should be interoperable among different devices, vendors, and systems. Interoperability promotes both new technology development as well as the reduction in total cost of system ownership over time. These acknowledgements are consistent with on-going work related to FHWA’s digital infrastructure, operational data exchanges, and BIM for Infrastructure initiatives.

- **Security, Reliability, and Fault Tolerance:** End-to-end security is critical and encompasses functionality including secure device provisioning, data encryption in transit and at rest, and access control. Many of the ITS devices deployed today lack a sufficient level of security to accommodate the needs of connected transportation assets such as smart traffic signals or connected and autonomous vehicles. While emerging IoT devices require additional cyber security - particularly in use cases that enable automation - edge computing should also be used to deploy cyber security polices at scale due to efficiency and monitoring advantages. The digital footprint of sensor data should be subject to on-going statistical analysis to identify calibration needs and anomalies.

- **Environmental Considerations:** Edge hardware must be able to withstand harsh environmental conditions. A large part of the need for ruggedization is related to ensuring adequate power sources in all environmental conditions. Most industrial IoT sensors and related hardware are engineered, manufactured, and tested for extreme weather conditions. Many technologies already exist for remote locations with limited connectivity and power, including low-power, wide area networking (LoRaWAN)[^9]. Therefore, while environmental considerations have emerged as an important element of deployment considerations, these concerns are already being addressed commercially for industrial IoT devices.

- **Cost:** Costs associated with edge hardware, edge software, edge application development, cloud services (where warranted), and data transmission have been considered via the future state architecture defined herein. Given the societal benefits of achieving added transportation safety and economic efficiency as detailed in Tech Memo 3: Edge Computing Use Cases, costs to implement edge computing through this architecture should not be thought of as *extra* costs. However, transportation agencies are often tasked with doing more with less. As such, the future state edge architecture defined herein seeks to advance the state of the practice while minimizing costs. In some cases, agencies may see cost savings from additional signal controller upgrades and digital infrastructure maintenance, among other benefits detailed in Tech Memo 3.

## Deployment Scenario – Traffic Signals

As previously noted, this research features common and emerging edge computing use cases from across the transportation ecosystem. These cases were sourced and organized into six categories:

- Traffic Optimization.

- Safety.

- Planning and Construction Management.

- Freight Optimization and Management.

- Data Collection, Security, and Privacy.

- Asset Management.

The edge provides specific value for use cases where low-latency decisions can be automated. Automation presents opportunities for edge computing to have a significant impact on traffic efficiency and safety at signalized intersections, traffic signals were chosen as the deployment scenario for the future state edge data architecture:

- There are roughly 320,000 traffic signals in the U.S. and the annual congestion costs—both direct and indirect—associated with those intersections has been recently estimated at \$22.9 billion. Those costs include time spent waiting at lights, as well as unnecessary energy consumption caused by signal times. Efficiency can be increased through edge computing and related automation.[^10]

- More than 40,000 people die on our nation’s roadways annually.[^11] One-half of these fatalities occurs at or near traffic signals. Edge computing use cases can directly impact safety by reducing crashes and fatalities.

- Over the last few years, the U.S. transportation sector has been grappling with a rising tide of cybersecurity threats. As critical infrastructure threats continue to rise in all segments of our economy, traffic signals are particularly vulnerable today and can benefit from increased cyber security efficiency enhanced by edge computing.[^12]

- Additionally, edge computing can provide automation as well as data collection at traffic signals in remote areas where network connectivity may be unavailable or inconsistent. This supports connected and automated vehicle deployments, among other IoT deployments, without relying on fiber backhaul. Here, both operational and cost efficiencies can be achieved simultaneously via an appropriate edge computing architecture.

The following sections summarize the current state and recommended future state changes to hardware, software, connectivity, and cybersecurity technologies deployed at traffic signals.

# Traffic Signals – Current State

Figure 1 shows the current state of today’s device deployments at traffic signals. Common devices including signage, weather, traffic signals, and cameras are shown as exemplary. These represent legacy transportation devices as well as newer IoT sensors that are deployed for traffic systems management and operations.

***Figure 1. Current State Device Deployment at Traffic Signals***

In the current state, the roles of devices, traffic signals, network communications, and advanced applications can be described as follows:

- **Devices** at the network edge - including signage, sensors, cameras, and vehicles - collect data and/or display/analyze data; however, most of today’s deployed devices lack the processing power (hardware) or advanced microservices (software) necessary to enable interoperable, low latency use cases. Individual analytics software deployed on devices may enable a specific use case. As example, traffic counts and classifications may be analyzed by a camera. Absent integrations at the data center and/or within advanced traffic management system (ATMS)[^13] software, data from individual sensors are rarely accessible by applications not linked to the specific device via one of many common protocols. This creates new data silos for individual sensors.

- **The traffic signal cabinet** encloses signal operations, data transmission hardware and software, and is largely focused on housing the traffic signal controller required connectivity. Most traffic signal controllers are limited to *talking* legacy protocols (NTCIP)[^14], which is not a native language for newer IoT sensors. Therefore, the ability of sensors to interact with the traffic signal is limited or in many cases non-existent unless costly traffic signal upgrades are implemented.

- Network data traffic are typically backhauled by a **state-owned** intelligent transportation system (**ITS) network.** Such networks are generally vulnerable to cyber-attacks due to reliance on older or antiquated hardware. Although cybersecurity measures vary across transportation agencies, there is often only limited physical security in place at signalized intersections, with cybersecurity often overlooked. Most traffic cabinets can be physically accessed with a common \#2 key. Additionally, many industrial switches that terminate fiber and provide power/ high speed data transmission networks still operate with factory-set passwords that have never been changed upon installation and are therefore vulnerable to attacks.[^15]

- **ATMS** software applications ingest data and communicate with devices from a traffic management center (TMC), generally via the NTCIP protocol. Legacy ITS applications may be enabled in the current state, such as the ability to zoom in with a camera using the ATMS application. Traffic management centers that utilize ATMS systems also likely utilize countless other dashboards, management systems, and camera feeds requiring operators to monitor <u>all</u> screens at <u>all</u> times to gain a complete picture of the transportation system. TMC applications often utilize a unique database, and data are generally not integrated such that they are useful to other applications/ database platforms. A data silo results. Evidence of the proliferation of such data silos can be physically seen in the number of operational screens and dashboards within most TMCs.

In the current state, devices typically do not communicate with one another, and edge use cases that rely on integrating multiple sensor types remain unsupported. While some data interactions may occur at the traffic management center or within the Advanced Traffic Management System (ATMS), most ATMS platforms are primarily designed for controlling NTCIP-compliant devices—such as cameras and dynamic message signs—rather than for comprehensive data collection or analysis. Meanwhile, data from newer IoT sensors is often isolated within standalone, siloed applications. Security measures are generally limited to physical protections at the traffic cabinet, with cybersecurity for ITS network communications frequently neglected.

The future state edge architecture described in the next section is designed to address these challenges directly. It enables low-latency use cases while also eliminating data silos, allowing device-generated data to be leveraged more broadly for planning, operations, and data exchange across systems and stakeholders.

# Edge Computing Architecture - Future State

## Use Cases

As previously noted, and when deployed with an appropriate data architecture, edge computing can enable use cases related to traffic optimization and safety at traffic signals. When traffic signals are optimized, driver expectations and travel time reliability can be maintained. This improves traffic flows with the added benefit of traveler safety.

Further, the edge architecture detailed in this section supports the following use cases at traffic signals:

- Advanced/automated traffic signal control.

- Connected transit/ emergency response vehicle priority/pre-emption.

- Freight signal priority.

- Connected and automated vehicle notifications and warnings.

- Intersection safety for VRUs (from multiple sensor types).

- Cyber security deployments for devices and network data traffic.

- Digital twin crash/ safety analysis using real-time data.

- Road weather analysis and warnings.

- Modern traffic management systems with data brokering capabilities that support data exchanges.

It is important to note that many other use cases—such as those involving traffic optimization, safety, planning and construction, data collection, and asset management—will follow similar edge architecture models, but may not involve a traffic signal controller. Deployments that do include signal controllers are often the most complex, making them a rigorous proving ground for the future state edge architecture.

## Future State – Data Workflow

Data workflow refers to the sequence of processes involved in managing and processing data, from initial collection through analysis. Figure 2 provides an exemplary data workflow enabling low latency use cases at traffic signals while supporting data liberation, starting at the edge.

***Figure 2. Data Workflow for Edge Applications at Traffic Signals***

This data workflow depends on an edge computing appliance referred to as a *node*[^16] that is placed in the traffic signal cabinet. The node is represented as the green diamond in Figure 2.

In the workflow example described above, sensors are deployed at or near the traffic signal, enabling real-time data to be aggregated and normalized on an edge compute node located within or near the signal cabinet. This node processes all incoming data locally and facilitates direct communication between devices and the traffic signal controller. At the same time, the node uses an IoT-optimized database designed for high-frequency data streams to sample and temporarily store data.

This architecture supports the creation of microservices for targeted use cases and enforces local data policies—such as sampling thresholds and statistical analysis—prior to any data transfer. From the edge, data are securely transmitted to the TMC, but the flow is not limited to the ATMS; it can also be directed to other applications for broader analytics.

Once transferred, additional traffic optimization or management functions can be applied. Notably, the architecture supports two-way communication, allowing insights generated in the cloud or TMC—such as AI-derived recommendations—to be pushed back to the edge for real-time execution. The IoT database deployed at the edge persists virtually from edge to cloud, providing a unified, scalable architecture often referred to as a *data fabric*. This ensures a single source of truth for all traffic signal data, supporting consistency and system-wide coordination.

## Architecture

In contrast to the *current state* example detailed in the previous section, the future state edge computing architecture shown in Figure 3 provides a modernized and actionable data collection paradigm consistent with the data workflow introduced in Figure 2.

***Figure 3. Future State Edge Computing Architecture***

In the recommended future state, the roles of devices, traffic signals, network communications, and advanced applications can be described as follows:

- **Devices** at the network edge—including signs, sensors, traffic signals, cameras, and vehicles—collect and transmit data using a mix of protocols. While some use traditional standards like NTCIP, others rely on modern IoT protocols such as MQTT.[^17] These data streams connect directly to the edge compute node, typically located in the traffic signal cabinet, via Ethernet.

- The **traffic signal cabinet** includes the edge compute node, which provides the low-latency actions for the intersection. Using an IoT database for timeseries data streams, the same node analyzes, aggregates, and parses all data, normalizing it along common parameters to create a single source of truth prior to transfer.

- The **edge compute node** consists of edge computing hardware and software that is deployed at each intersection. For the purposes of this research, AI-ready hardware for this node can be procured for less than \$2,000 in the market today. Such a device can enable all 60 use cases identified in this research.

- **For security of both devices and** **network**, a firewall is deployed locally at each intersection to inspect and restrict unexpected network traffic at the edge. This helps contain potential cyber intrusions, limiting any breach to a single intersection and preventing unauthorized access to the broader ITS network. The recommended firewall solution should also support device inventory, enabling monitoring of device health and detection of anomalies. In the future state, the ITS network is upgraded to a software-defined wide area network (SD-WAN)[^18], creating a secure pathway for data transmission between each traffic signal and the TMC or cloud. Because SD-WAN components can be managed virtually, edge processing supports zero-touch provisioning, allowing cybersecurity policies, software updates, and configuration changes to be deployed centrally from the TMC or cloud.

- Data are transferred to northbound applications[^19] via secure communication protocols using MQTT, HTTP/ REST APIs, WebSockets or RSTP (for video streams).

- **Applications** leveraging device data, along with associated management and analytics functions, are no longer confined to the ATMS. While a data stream from the edge compute node can still be directed to the ATMS, any authorized application—whether housed in the traffic management center, a centralized data center, or the cloud—can also access the data, potentially including those operated by external system partners. Here, the database managing all data types is no longer embedded within the ATMS. Instead, it resides in the TMC or cloud, allowing for a synchronized instance to reside and run on each edge node. This distributed architecture forms a unified data fabric, enabling a persistent, single source of truth from edge to cloud across all deployment sites.

## BIM and Digital Twin Integrations

The research architecture presented in the previous section focuses heavily on data acquisition, normalization, and brokering across diverse mixed sensors (legacy and IoT) for low-latency decision support. Using traffic signals as a test case, the idea is that today’s needs for traffic operations can be achieved with an eye toward future automation and additional requirements for operational data exchanges. Likewise, BIM continues to evolve from a design/construction documentation platform into a framework for managing and federating infrastructure lifecycle data, including sensor and telemetry inputs. While edge computing technologies can support specific BIM use cases particularly in the areas of data compression from sizeable data sets used to digitize assets (e.g. lidar point cloud data, exchange files, time series data) the convergence of edge and BIM can more readily be seen in the development and use of digital twins.

BIM can act as the structural backbone of digital twins, providing spatial and asset context.[^20] [^21] If BIM provides the static backbone and asset metadata, edge computing using sensor data can populate that structure with real-time or near-real-time dynamic data, resulting in operational twins. In this way, edge compute nodes serve as data normalizers and brokers not only for data exchanges, but also to prepare real-time sensor streams in a BIM-compatible schema. This creates immediate interoperability between field data and BIM repositories. As an outcome, BIM, when fed by edge-generated data, allows for continuous lifecycle monitoring and performance modeling.

To align with FHWA’s strategic focus on interoperable, lifecycle-oriented digital infrastructure, this research extents the scope of edge computing to include BIM as the foundational governance and data modeling layer for sensor data. Edge computing enables real-time acquisition and processing of asset telemetry, but without integration into structured digital representations (such as those defined by BIM), the potential for digital as-builts and automated asset management remains unrealized. Integrating edge data with BIM models will further align FHWA’s objectives around data normalization, lifecycle asset management, predictive performance models, and operations with the Roadway Digital Infrastructure ecosystem.

As the integration of real-time sensor data into digital twin models is a foundational capability that enables dynamic analysis, predictive insights, and responsive control, the research architecture is extended to consider both edge computing and BIM technologies. The USDOT-funded C2SMART Phase 2 report can be used as a baseline for this architecture.[^22] As such, the integration of real-time data into digital twin models, framed in the context of transportation and infrastructure systems, can be architected as follows:

- Devices acquire data at the physical layer: Sensors and IoT devices at the edge of the network provide data such as traffic counts, speed, and congestion metrics; structural strain, vibration, and temperature; pedestrian and vehicle movements; and weather and air quality data (as exemplary). In the case of traffic signals, data are often collected with an operations focus. For digital twin use cases, sensor data are expanded to asset condition and performance for use cases outside of traffic operations to include asset management and design for construction/ reconstruction.

- Edge nodes provide pre-processing and filtering: Edge nodes consisting of hardware and software perform analytics including data filtering and threshold-based anomaly detection, normalization across sensor types, time stamping, and compression to support reduced bandwidth load.

- Data are transferred to northbound applications via secure communication protocols using MQTT, HTTP/ REST APIs, WebSockets or RSTP (for video streams).

- Data are ingested into digital twin platforms: These platforms include both cloud and/or on premises applications with databases for real-time data streaming and efficient temporal queries using APIs or data connectors that continuously feed live data into simulation engines or visualization layers.

- Models are updated based on scenarios and predictive analytics using real-time data feeds: Digital twin software (whether custom, BIM-based, or GIS-enabled) integrates the incoming data to provide actional design and operational enhancements. Examples include updating object states in the 3D model (e.g., vehicle count on a segment, stress/strain on a bridge structural element, or pavement distresses); triggering alerts or scenario simulations (e.g., lane closure impacts); and or visualizing live conditions through dashboards or virtual reality environments.

# Implementation Considerations

As is the case with any emerging technology solution, implementation of a future state edge architecture does have the potential to pose, at times, significant challenges to industry operators and stakeholders. The following considerations are noted as potential barriers to development and deployment of a future state edge computing architecture:

- **Practitioner Education:** Many transportation practitioners currently lack a clear understanding of how future-state edge architectures can be deployed to support modern, efficient data workflows that support both transportation operations and design to construction to asset management using BIM. This includes limited awareness of the potential cost savings from an edge-to-cloud data strategy and the critical role such workflows play in enabling operational data exchanges and new use cases associated with BIM-supported digital twins. Importantly, this education gap tends to exist in both technical and functional practitioner roles.

- **Vendor-Led Solutions:** Agencies have grown accustomed to repeated investments in siloed, vendor-controlled systems, often resulting in fragmented data and limited flexibility. Despite being expected to do more with fewer resources, many transportation IT procurement patterns remain misaligned with a broader, cost-effective vision for achieving agency goals through a more scalable and interoperable framework.

<!-- -->

- **Vendor Lock-In:** Reliance on proprietary systems contributes to vendor lock-in, a common condition in which transportation agencies become deeply dependent on a single vendor's software, data formats, and integration frameworks. Vendor lock-in arises from a combination of factors, including closed APIs, non-standard data structures, bundled services, and a lack of internal capacity on the part of agencies to manage or migrate systems. Over time, agencies often customize vendor-specific tech tools to meet their specific operational needs. However, this customization in attempt to solve problems ultimately gives rise to others, making it difficult and expensive to switch providers later. As a result, agencies may find themselves agreeing to long-term contracts and paying for unneeded feature functionality just to maintain access to their own data, which are constrained by platforms difficult to upgrade, integrate, or retire. This entrenched dynamic not only limits innovation and increases total cost of ownership but also conflicts with the strategic goals of a future-state architecture—one that emphasizes modularity, open data exchange, and edge-to-cloud scalability. Commercial product providers may never fully support this vision unless broader business incentives and procurement strategies evolve.

- **Intellectual Property Constraints:** While open-source software offers a path toward interoperability and innovation, it still requires investment to develop the microservices and protocol connectors envisioned in the future-state architecture. The lack of clear monetization pathways for open-source models often leads technology vendors to favor proprietary approaches to product development, both in the name of intellectual property controls and in attempt to ensure a more predictable revenue model.

- **Workforce Development:** The prospect of *automation through digital transformation* is often met with skepticism in the transportation sector, particularly among practitioners from traditional civil engineering backgrounds: a lack of technical skills and familiarity with emerging technologies contributes to hesitation. While this resistance may be more a function of a desire to eliminate institutional risk than pure workforce capability, it reflects reluctance to champion *new* solutions given the public setting and the need to ensure political accountability. Many system administrators and owner-operators do want to advance but find organizational inertia hard to overcome.

Additionally, when looking at a broader schema for data liberation and BIM integration, digital twins are viable tools for integrating real-time sensing, simulation, and operational management across multiple types of infrastructure. Edge computing is critical for enabling responsive digital twin applications, especially in traffic and asset health use cases. Digital twin systems are useful not only for planning and simulation but also for ongoing operations, performance monitoring, and emergency response. The use of open-source tools and low-cost edge hardware supports scalable and replicable deployments; and integrating transportation digital twins with civil infrastructure enhances situational awareness and cross-domain coordination. However, these technologies are often seen as emerging and not readily available to practitioners given the barriers identified.

So here is born a significant opportunity for the transportation sector. The technologies architected in this deliverable are focused on both transportation systems operations and performance as well as planning and design. Deployment aligns with federal digital infrastructure and data governance priorities and will enable a more transparent, collaborative, and sustainable model for public-sector technology adoption. While questions related to deployment considerations and barriers will continue to evolve, this research (Phase 3), will explore shared intellectual property frameworks that allow public investments to produce scalable, monetizable edge computing solutions to realize modern data workflows for twenty first century transportation systems.

Edge computing architecture and use cases presented strongly support the cited national objectives:

**Enhancing transportation safety**, including bridges, safety for transportation workers and pedestrians, truck parking, and autonomous vehicles.

- Edge computing enables real-time processing of data from diverse sensors monitoring traffic signals, bridges, work zones, pedestrians, and autonomous vehicles. This low-latency local decision-making reduces crashes and improves worker and VRU safety through automated incident detection, work zone encroachment warning, and connected vehicle alerts.

  - Edge enabled intersection and vulnerable road user (VRU) safety systems use multi-sensor data at the edge to detect pedestrians and cyclists in real time, enabling millisecond-level intervention to reduce crashes.

  - Edge enabled automated incident detection and work zone safety monitoring applications feed BIM based digital twins to simulate work zone conditions and hazards; and provide rapid local analysis of video and sensor data to warn drivers and protect workers.

  - Edge computing supports connected and autonomous vehicle environments by enabling low-latency V2X communications and safety-critical processing locally.

- Remote asset condition monitoring and integrated digital twin analytics continuously assesses bridge health and infrastructure integrity, enabling earlier proactive maintenance to prevent failures.

  - Edge enabled sensors input live data into BIM based digital twins enabling immediate safety assessments and alerts for critical changes.

- Real-time freight and truck parking monitoring enhance commercial vehicle safety and reduce risks related to overcrowding or unsafe roadside parking.

  - Edge computing supports truck parking availability systems to aggregate real-time parking spot data.

> **Accelerating project delivery** for transportation projects, including reforming the National Environmental Policy Act (NEPA) and permitting, enhancing One Federal Decision, and increasing the use of technology.

- Edge enabled real time materials tracking and e-ticketing integrated with BIM based digital twins can continuously monitor material deliveries and usage; and streamline inspection, quality compliance, and acceptance.

- By integrating edge computing with BIM and digital twins, the architecture supports dynamic, near-real-time updates to digital infrastructure models, improving the accuracy and timeliness of construction progress monitoring, quality control, and permitting documentation.

- Edge enabled automated site surveys, change detection, and support VR/AR visualization of real time site conditions against BIM models to rapidly identify and resolve discrepancies, reduce manual documentation, accelerating project decision cycles, and ensure compliance with permitting requirements.

- Data liberation and interoperable open standards enable cross-agency data sharing and collaboration, facilitating unified decision processes and technology-enabled project coordination.

> **Increasing opportunities** through investment in transportation infrastructure that promotes economic growth, including through expanded capacity and mobility, congestion relief, and more private sector investment.

- Edge enabled BIM based digital twins incorporate operational sensor data to predict asset performance and maintenance needs, informing more cost-effective infrastructure investments, improve asset lifecycle performance, and decrease lifecycle costs.

- Edge-enabled traffic optimization use cases, such as adaptive signals and dynamic lane management, improve vehicle throughput and reduce congestion costs, directly enhancing mobility and freight efficiency critical to economic vitality.

- Real-time, localized data analytics support smarter freight routing, predictive maintenance, and asset management, lowering operational costs and increasing reliability in supply chains and transportation networks.

- The scalable and modular nature of the edge architecture encourages private sector innovation and investment by providing open platforms and reducing vendor lock-in, fostering a competitive technology ecosystem.

> **Strengthening partnerships** with States and other key stakeholders to improve transportation outcomes, including prioritizing the federal interest, greater efficiencies, and research.

- Deployment of interoperable edge data platforms that feed BIM models and digital twins that are accessible to federal, state, local, and private stakeholders enhances transparency and joint decision-making.

  - Real-time data from edge devices enables multi-agency digital twin simulations of traffic, weather, and construction impacts, improving coordinated response and planning.

  - Centralized yet distributed data hubs empower multi-jurisdictional coordination and shared situational awareness, enhancing operational efficiency and research collaboration.

- The architecture and data governance principles promote interoperability and data sharing among federal, state, local, and private stakeholders, aligning with federal interests.

- The emphasis on open-source development models and modular edge solutions supports collaborative development and knowledge sharing, accelerating technology advancement and adoption across agencies.

# Works Cited

[^1]: AI Impacts 2023. "Trends in the Cost of Computing." <https://aiimpacts.org/trends-in-the-cost-of-computing/>.

[^2]: The Internet of Things (IoT) refers to a network of physical objects—devices, vehicles, sensors, appliances, and other items—embedded with electronics, software, sensors, and connectivity that enable them to collect, exchange, and act on data over the internet without direct human intervention. These connected “things” can monitor conditions, execute commands, and communicate with other devices or systems to enable smarter and more automated processes.

    In transportation infrastructure, IoT devices can include traffic sensors, cameras, weather stations, connected vehicles, and smart traffic signals, among others. Through IoT, transportation systems gain real-time awareness and responsiveness, enabling applications such as adaptive traffic control, asset monitoring, safety alerts, and improved mobility management. Edge computing enhances IoT by processing data locally near these devices to reduce latency, improve reliability, and support critical low latency use cases.

[^3]: Tdengine. (2022). How Cloud Time Series Databases Benefit IoT. Retrieved January 26, 2025, from <https://tdengine.com/how-cloud-time-series-databases-benefit-iot/>**.**

[^4]: U.S. Department of Transportation 2014. "Office of the Secretary of Transportation Adjudicated Privacy Impact Assessment".

    <https://www.transportation.gov/sites/dot.gov/files/docs/OSADP__FHWA_PIA_Adjudicated_082514.pdf>.

[^5]: Georgiou, M. (2025, January 11). [The Future of IoT Development: Trends and Predictions for 2025](https://imaginovation.net/blog/iot-development-trends-predictions/). Imaginovation.

[^6]: AIoT stands for “Artificial Intelligence of Things.” It refers to the integration of artificial intelligence (AI) technologies with the Internet of Things (IoT). The goal is to make connected devices and sensors not just data gatherers, but systems that can analyze data, learn from it, and act autonomously or semi-autonomously.

[^7]: Markets and Markets. (2024). AIoT Market Growth Drivers & Opportunities. Available at: <https://www.marketsandmarkets.com/mega_trends/artificial_intelligence>.

[^8]: AT&S. (2020, June 25). *When milliseconds decide over life or death*. <https://ats.net/en/when-milliseconds-decide-over-life-or-death/>.

[^9]: LoRaWAN (Long Range Wide Area Network) is a low-power, wide-area networking protocol designed primarily for connecting battery-operated “Internet of Things” (IoT) devices over long distances. It is a cost-effective, energy-efficient way to connect widely dispersed IoT sensors, particularly where small amounts of data are sent infrequently over long distances.

[^10]: Lynch, J. (2024, February 23). *Improving traffic signal timing with a handful of connected vehicles*. Mcity, University of Michigan. <https://mcity.umich.edu/improving-traffic-signal-timing-with-a-handful-of-connected-vehicles/>.

[^11]: U.S. Department of Transportation. (2024, November 1). *The roadway safety problem*. <https://www.transportation.gov/NRSS/SafetyProblem>.

[^12]: Bowcut, S. (2025, April 3). Digital safeguards: Navigating cybersecurity in transportation. Cybersecurity Guide. <https://cybersecurityguide.org/industries/transportation/>.

[^13]: ATMS is an integrated set of hardware, software and communications technologies that transportation agencies use to monitor, control and optimize traffic flow on road networks. It gives transportation agencies the tools to see what’s happening on their roadways in real time and to take coordinated, automated or operator-driven actions that improve traffic flow, safety and traveler information.

[^14]: National Transportation Communications for Intelligent Transportation System (ITS) Protocol (NTCIP) is a family of standards developed to ensure that different manufacturers’ traffic control, surveillance, and dynamic messaging equipment can interoperate and be managed in a consistent way. When an agency specifies “NTCIP-compliant” devices, it means that equipment will speak the same “language,” use the same message formats and behave predictably under a common set of management commands and data queries.

[^15]: Cybersecurity & Infrastructure Security Agency. (2023, December 15). Secure by Design Alert: How Manufacturers Can Protect Customers by Eliminating Default Passwords. <https://www.cisa.gov/sites/default/files/2023-12/SbD-Alert-How-Software-Manufacturers-Can-Protect-Customers-by-Eliminating-Default-Passwords-508c_0.pdf>.

[^16]: An edge computing appliance node is a localized computing device or system positioned near the source of data generation (the “edge” of the network) that performs data processing, storage, and analysis locally, rather than relying solely on centralized cloud servers. It acts as a decentralized mini data center where the data is created, enabling faster, more efficient, and secure processing and decision-making.

[^17]: Message Queuing Telemetry Transport (MQTT) is a lightweight, publish-subscribe network protocol that transports messages between devices, commonly used in Internet of Things (IoT) applications.

[^18]: SD-WAN is a technology that simplifies the management and operation of a wide area network (WAN) by decoupling the networking hardware from its control mechanism using software-defined networking principles. It modernizes traditional WAN architecture by using software-driven control to manage network traffic intelligently across diverse transport connections, making networks more efficient, flexible, and secure.

[^19]: Imagine our traffic‐control system like a restaurant kitchen. At the bottom are all the cooking tools and ingredients (traffic signals, cameras, sensors). In the middle is the chef (the controller) who gathers ingredients, follows recipes, and makes dishes ready to serve. At the top are the waitstaff and the menu (northbound applications).

    The “northbound applications” are like the menu and the waitstaff. They don’t chop vegetables or stir the pot themselves. Instead, they look at what the chef has prepared (i.e. traffic data and controls), decide which dishes (i.e. services) to offer and how to present them (e.g. “Here’s the shortest route home,” or “We’ve got a traffic jam on Main Street.”), take orders from customers (i.e. operators or drivers) and pass requests down to the chef (i.e. “Please change the traffic‐light timing at Elm and 5th.”)

    When we say “northbound applications,” think of the menu and waitstaff: they sit at the top, turn the raw cooking into a finished meal you can order and enjoy. In traffic systems, they turn raw signal and camera data into clear maps, alerts, timing plans, or mobile‐app updates that people can use.

[^20]: ITS America Digital Twinning Working Group. Digital Twinning Decoded: White Paper. ITS America, 2025.

[^21]: Mendes, Natállia Silva. *BIM and Digital Twins in Infrastructure Projects: An Overview from the Transportation Professional's Perspective*. Louisiana State University and Agricultural and Mechanical College, 2023.

[^22]: Ke, Ruimin, et al. "Digital Twin Technologies Towards Understanding the Interactions between Transportation and Other Civil Infrastructure Systems: Phase 2." C2SMART Center, June 2023.
