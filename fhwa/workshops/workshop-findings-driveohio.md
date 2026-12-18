---
title: "Workshop Findings: DriveOhio"
deliverable: "D6"
date: "not stated"
source_file: "D6_Workshop Findings_DriveOhio.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# Workshop Findings: DriveOhio

> Source: D6_Workshop Findings_DriveOhio.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**Memorandum/ Meeting Notes**

**To:** FHWA Core Team, Digital Infrastructure Enablers Data Transformation and Governance Options, Topic HRDI-ADC-11 - How Edge Compute Enables Real-time Applications and Supports Agency Data Management

**RE:** D6_Edge Data Architecture Workshop Findings

**From:** 2M Transformation Services

**Date:** April 30, 2025

**Workshop Summary:**

A workshop for stakeholders from DriveOhio and the Ohio Department of Transportation (ODOT) was held on April 29 from 2:00 to 4:00pm at ODOT headquarters in Columbus, Ohio. The workshop was designed to collaborate with DriveOhio/ ODOT staff on the architecture of the Event Streaming Platform (ESP) as the 2M Team develops an edge computing data architecture for the subject research.

There were 14 participants in-person and via Teams with two FHWA staff members on-line. Participants included representatives from DriveOhio, ODOT Information Technology (including the ODOT CIO), TSMO, GIS/ BIM, and data governance.

At the meeting, the 2M Team provided a summary of the FHWA research and its importance as well as well the draft data architecture that may be utilized to un-silo data collected from edge devices. DriveOhio presented the ESP in detail, and the 2M Team and FHWA representatives had the opportunity to ask questions related to ESP data consumption, architecture development, Department uses (including relationship to TSMO directives), data governance, and on-going development and development needs. Findings are summarized below.

**Pre-Workshop Fact Finding:**

As preliminary fact finding for the April 29 workshop, the 2M Team reviewed, in detail, ODOT’s ESP and corresponding use cases. A workshop plan was developed to leverage the ESP while showcasing the extension of the ESP architecture to the edge. DriveOhio primarily leverages the ESP for predictive applications; however, ESP use cases include UC-1 for traffic prediction and proactive management (see screenshot, below). This use case provided an opportunity for the 2M Team to show enhancements to the ESP, primarily enabling low-latency decision-making absent intervention from the traffic management center (TMC).

In the case of UC-1, the ESP provides notifications to the traffic management center to enact mitigation strategies via ITS devices, including traffic signals. At the workshop, this use case was presented as enabled by edge computing, where real-time automation may be enacted at the edge without TMC operator intervention. With edge-enabled data aggregation and automated actions, an edge-enabled UC-1 would automate changes to ITS devices (signals, variable message signs, speed limit signs, etc.). This adaptive approach is of interest to many industry owners and operators.

**Workshop Notes:**

The 2M Team began the workshop by underscoring the importance of exposing data for “actual” intelligence, such that practitioners may participate in data collection and governance strategies that might enable Artificial Intelligence (AI). 2M presented a summary of the FHWA research and shared that edge computing technologies can enable real-time decisions while allowing for a normalized and properly governed data strategy such that data collected by sensors might be integrated into agency enterprise data programs.

**2M introduced the FHWA research and its goals**, underscoring the importance of the ESP as a model architecture for data aggregation and normalization. 2M underscored that the ESP as architected could lend to an architecture for edge computing, where enabling similar databases at the edge would allow for low-latency decision-making. In that way, the idea behind the workshop was to understand the ESP and its development such that

**ODOT staff presented the ESP**, including the goals and objectives of the ESP, the architecture, and relevant use cases. The 2M Team led a discussion to better understand technical works flows and agency use of the ESP.

- The ESP was designed to address agency business outcomes, including congestion, travel time, and safety. The explosion the transportation data and needs for insights to address these goals underpinned the development of the ESP such that predictive information could be developed/ analyzed to take proactive actions on ODOT’s system.

- Data silos are addressed by the ESP. The Department has a tremendous amount of data; however, it is often stuck in management systems and is therefore not actionable. Silos are good for storage, but not good for analysis and interactions. As such, the ESP intends to allow data to be compared across silos to allow for real time insights. Insights are best enabled with real time information and geospatial situational awareness.

- Architecturally, the ESP has three modules: ingestion, analytics, and orchestration. Data owners still “own” data sets, but the ingestion module encourages a proactive approach to analysis as a temporary data storage and analytics engine. Data “consumption” allows data consumers to develop predictive analytics across data sets. Consumers can “subscribe” to data but cannot write to the ESP databases. A subscription model allows comparisons to other datasets outside the ESP. The private sector e.g. freight/ logistics can utilize data sets if needed; however, the ESP is designed to support goals and objectives of the Department. ODOT noted, “we do not know how the private sector would want to specifically utilize the data, but it is possible in many ways” within the architecture.

- DriveOhio staff discussed use case related to the Smart Grant: 1.) Crash detection and incident response based on airbag notifications from vehicles. The goal of this use cases is to improve incident response and clearance times. 2.) Crash prediction and mitigation using real time and historic data. The goals of this use case is to compare present day scenarios to historic crash information. For each use case, alerts from these data are triggered in seconds allowing operators to deploy response teams. Better geospatial information could support targeted incident response, particularly on grade separated faculties where north/south bound information is needed. Additionally, risk scores are developed in the ESP to show conditions that may have crash causality e.g. weather.

- DriveOhio is currently integrating Honda data that is provided by Honda as a third party purchased data set within 3 seconds of an alert (air bag, hard breaking). The ODOT CIO suggested that more OEMs may be willing to provide similar data if a “safe harbor” for PII was instituted at the national level.

- Honda is also participating in a pilot program where a vehicle has been outfitted with mobile edge devices (cameras, LiDAR) to evaluate asset/ maintenance management needs e.g. potholes, guard rails, and signs. With Honda, the Department is considering business models to expand this pilot.

- The 2M Team asked about ESP challenges, both in development and use: DriveOhio said, “rollout/ development time of 5+ years plus getting various agency departments ready to use ESP-aggregated data.” Organizationally, the operating model (for ESP) starts before roll-out . CIO, “we made a video to explain the ESP,” because explaining what it “is” and “does” was difficult and stakeholders did not understand. **Our Vision: **[A Drive Into the Future - YouTube](https://www.youtube.com/watch?v=9fBl_gwncCw)

- The 2M Team noted that the ESP provides a great example for states. “WSDOT, Oregon, NM have inquired.” 2M offered that data exchange programs should leverage ESP practices. ODOT’s CIO noted that data sharing is not just among states. Ohio is a “home rule state” and the locals want to participate in data sharing as well. Originally, the ESP was designed to provide a data sharing mechanism that was open, since Smart Columbus and other parallel initiatives were developing stand along data exchanges.

- ODOT CIO noted that the best edge device is the vehicle, and more information from the vehicle is needed. 2M redirected to say that a vehicle is a sensor, but compute allows for actionable intelligence from all sensors. The group discussed the limitations of data from automobile OEMs and mapping applications e.g. Google/ Apple and agreed that a combination of data sets including data collected by IOOs is needed for robust situational awareness of the highway system. DriveOhio staff reiterated that ODOT should own and operate both the infrastructure and the data, because both are assets that need to be managed by the agency.

**The 2M Team/ 360ns staff then provides a high-level baseline** architecture (for discussion purposes) that meets research goals as previously noted. This was in lieu of a use case discussion given time constraints. This was not a substantive edit from the agenda since the focus of the workshop was on the data architecture.

Key considerations for the edge architecture to be developed for the research are:

- Security: End-to-end security is needed, including secure device provisioning, data encryption in transit and at rest, and access control.

- Scalability: The architecture should be able to handle data from many traffic signals/ ITS and other devices, including vehicles.

- Reliability and Fault Tolerance: Edge devices and cloud services should be designed to be resilient to failures.

- Latency: For real-time control adjustments, low latency communication between the cloud and edge is required in addition to compute that enables millisecond actions at the edge.

- Cost: Consider the costs associated with hardware, software, cloud services, and data transmission.

- Interoperability: Standards and protocols should be considered for interoperability between different vendors and systems.

- Environmental Considerations: Edge hardware must be able to withstand harsh environmental conditions and have adequate power sources

Discussion on the edge architecture was as follows:

- Normalization: should data normalization be conducted at edge or cloud? Considerations include costs of data backhaul, amount of data, and need for real-time actions. RWIS sensor data, for example, may be normalized at the edge particularly in remote areas with only LTE connectivity.

- Databases for edge/ cloud compute: how do states evaluate the differences? Cost comes into play, but in many cases, politics drives choices as it drives vendor-led solutions that cause states to purchase black box solutions.

- Relationship to TSMO: The ATMS currently provides the automation solutions for the edge (seconds of latency, not for safety applications); however, TSMO staff noted that data aggregation and normalization is important since the ATMS vendor can only ingest so may data sets, and vendor lock in for multiyear ATMS SaaS products hinders the ability of the ESP to be pushed to the edge. (This was noted as an important capability if the ESP; however, ODOT mentioned that the current ATMS was sold as a 10-year SaaS product, with 5 more years in the contract.)

- Are there edge applications for ODOT? Outside of the ATMS, there may be a need to make “dumb” sensors and cameras “smart” by adding edge devices. DriveOhio noted that most sensors do not provide any actionable data to the Department. By containerizing microservices at the edge, these devices can be made “smart.”

- ODOT has looked at some edge capabilities via MHCorbin and Keipur software. Kuiper software can aggregate multiple protocols and an NTCIP link, while not native, could be written to Keipur to connect legacy ITS devices to edge computing hardware and software. 2M commented on smart versus dumb TV and the need to perhaps keep the intelligence off of the device.

> **To close the meeting, FHWA staff offered that business models for the deployment of similar hardware (HW) and software (SW) applications should be considered.** The ability of DOTs in general to develop and maintain these types of solutions is not yet well understood. Should these types of HW/SW applications be developed, deployed, and maintained by DOTs? The answer is unclear and will be addressed in Phase 3 of this research, including the potential to monetize data for third party usage. “Who pays” for development and data. AS a baseline for estimating costs, it is important to note that \$6M has been spent on the ESP to date, with the ATMS an additional stand-alone expense.
