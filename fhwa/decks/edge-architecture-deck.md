---
title: "Edge Architecture Deck (V2)"
deliverable: "D7"
date: "2025-05-30"
source_file: "D7_V2 Edge Architecture_5-30-25.pptx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: pptx
release_status: cleared
---

# Edge Architecture Deck (V2)

> Source: D7_V2 Edge Architecture_5-30-25.pptx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

<!-- Slide number: 1 -->

Source: www.shutterstock.com

# Baseline Edge to Cloud Data Architecture
Opportunities to address automation, data collection, and data sharing

<!-- Slide number: 2 -->
# Architecture Purpose and Need
Assess the applicability of edge computing to better enable Roadway Digital Infrastructure:
Use cases for low latency decision-making.
Technologies for data aggregation and normalization.
Define the data architecture and associated data governance strategy for edge to cloud technologies.
A modern data architecture refers to the design of data collection and management systems that support the the needs of contemporary businesses and organizations. It describes how data is utilized and managed through collection, transformation, and consumption.
2

<!-- Slide number: 3 -->
# Purpose and Need (cont.)
This architecture provides a foundation. The specific services and technologies chosen will depend on the specific requirements, budget and data platform preferences.
The U.S. Government does not endorse products or manufacturers. Trademarks or manufacturers’ names appear in this presentation only because they are considered essential to the objective of the presentation. They are included for informational purposes only and are not intended to reflect a preference, approval, or endorsement of any one product or entity.

3

<!-- Slide number: 4 -->
# Key Considerations
Latency: For sub second edge computing use cases, low latency decisions must be enacted at the edge.
Scalability: The edge to cloud data architecture should be able to handle data from many traffic signals and legacy ITS devices while also accommodating newer IoT devices, sensors, and vehicles that communicate outside of traditional transportation protocols.
Security: End-to-end security is critical and should be addressed, including secure device provisioning, data encryption in transit and at rest, and access control.
Reliability and Fault Tolerance: Edge devices and software applications should be designed to be resilient to failures, including localized breaches.
Interoperability: Standards and protocols should be considered for interoperability between different vendors and systems. This may be accomplished by middleware IoT databases designed to ingest all senor data regardless of protocol.
Environmental Considerations: Edge hardware must be able to withstand harsh environmental conditions and have adequate power sources.
Cost: Considerations include costs associated with hardware, software, cloud services, and data transmission.

4

<!-- Slide number: 5 -->
# A. Current State: Data are collected from devices. Devices may have some analytical capabilities on each individual device. Devices minimally interact, with most data interactions across devices occurring in a traffic management application at a data center, for example an advanced traffic management system (ATMS).
1. Devices
Advanced traffic management system (ATMS) software applications communicate with devices.
ATMS and other management applications housed in traffic management/ data center or cloud.
ATMS applications utilize unique database internal to ATMS.
This creates a data silo for operations data with NTCIP protocols. Newer sensor data may not even be ingested in the ATMS without upgrades for streaming data feeds.
Devices at the network edge including signage, sensors, traffic signals, cameras, and vehicles collect data and/or display/analyze data.
Devices may have “intelligence” built on localized edge computing hardware and software exclusive to the individual device.

4. ATMS

3. Network
2. Traffic Signal Cabinet
Network data traffic are transmitted from the intersection via fiber or cellular using a router or switch that is local to the cabinet.
Network traffic are vulnerable to attacks with limited physical/ cyber security in place at the network edge only.

Traffic signal cabinet provides enclosure for signal operations and data transmission hardware and software.
Devices transmit data using a state-managed and/or the  ITS network. Raw data are sent to the ATMS or sensor-based application for processing.
All compute power in the traffic signal cabinet lies in the traffic signal controller.
Specific hardware for stand-alone edge applications are sometimes added, for example, a signal pre-emption, device, since traffic signal controller compute is limited.
Physical and cyber security is of great concern for traffic signal cabinets today.
Most traffic signal controllers are limited to legacy protocols (NTCIP); however, newer sensors do not communicate using NTCIP.
5

<!-- Slide number: 6 -->
# Future State - Traffic Signal Workflow
With an edge computing “node” consisting of hardware and software deployed at each intersection:
Sensor data are aggregated and normalized on the node local to the traffic signal.
Traffic signal phase/ timing adjustments can be made in sub seconds based on device data and/or TMC/ cloud policies.
Edge software database parses, filters, aggregates, and normalizes data prior to transfer.
Data are securely transferred to cloud/ TMC/ on premise data center.
Software database persists from edge to cloud for single source of truth.

Why Traffic Signals?

When traffic signals are optimized, driver expectations and travel time reliability can be maintained, which improves traffic flows with the added benefit of traveler safety.
VRU safety applications can also be deployed at traffic signals, with traffic signal use cases including:
Advanced/ automated traffic signal control
Connected transit/ emergency response vehicle priority/ pre-emption
Freight signal priority
Connected and automated vehicle notifications and warnings
Intersection safety for VRUs (from multiple sensor types)
Cyber security of devices and network traffic
Digital twin crash/ safety analysis
Road weather analysis and warnings
Modern traffic management systems with data brokering capabilities
Traffic signals are ripe for AI use cases including automated signal control.
Other use cases related to work zones, asset management, and asset digitization will have similar architectures but do not include a traffic signal controller.

6

<!-- Slide number: 7 -->
# B. Future State: Data are collected from devices. All data are transformed on a common localized edge compute “node”. Devices can interact since data interactions/ aggregation and normalization across devices occurs using containerized databases/applications that run on this node. Data are automatically unsilo’d as the edge computing node aggregates and normalizes all data prior to network transmission.
1. Devices
Devices at the network edge including signage, sensors, traffic signals, cameras, and vehicles collect data and/or display/analyze data.
Devices stream data using NTCIP, but also IoT protocols including MQTT and SCIP (for Lidar).
Many devices will have localized edge computing applications; however, all devices must stream at the protocol level in order to provide low-latency sub second actions at the network edge.

4. Applications
ATMS can communicate with devices as well as any application that can ingest sensor data.
Any application housed in traffic management/ data center or cloud can access data.
The database housing all data types is now located outside of a silo’d ATMS application and resides directly in the data/ traffic management center or cloud, with an instance running at the edge.
Ethernet Connection
3. Network
2. Traffic Signal Cabinet

Traffic signal cabinet provides enclosure for signal operations and data transmission hardware and software.
Edge computing functions in the traffic signal cabinet now rest on unique edge hardware and software designed to ingest data from all IoT protocols.
Limited or no additional hardware is needed as the edge computing hardware and software will scale for additional sensor types.
Most traffic signal controllers are limited to legacy protocols (NTCIP); however, newer sensors do not communicate using NTCIP.
Cyber security is addressed (see next slide)..

Network traffic is transmitted from the intersection via fiber or cellular using a router or switch that is local to the cabinet.
Network traffic are are secure (see next slide)..

NTCIP
MQTT
J2735
SCIP
Edge Compute
Node
7

### Notes:
AVL, CAD API, DALI, GIS, GPS, GTFS, J2735, JSON, LoRaWan, MEC

MJPEG

Modbus

MQTT

NBIoT

NTCIP

NTCIP/ ESS

OSDP

RFID

RSTP

SCIP

SDLC

SigFox

TLS

Vendor-specific API

XML

<!-- Slide number: 8 -->
# C. Future State – Cyber Security

A next generation firewall is deployed local to each intersection.  This allows for inspection and restriction of any network traffic deemed unexpected at the edge.  This also allows for limiting the blast radius to an intersection versus. a threat actor having the ability to gain access at the edge and traverse at DOT's field network.
IoT security would be deployed as part of the next gen firewall solution which would allow for inventory of all connected devices as well as data collection from the devices such as known vulnerabilities, firmware/software versions, etc.
The next gen firewall deployed at the edge would also have SDWAN capabilities allowing for a secure tunnel from the intersection to anywhere else on the network where SDWAN appliances reside.  These appliances can be either virtual or physical making a path to deployment far easier depending on equipment available for each DOT.
Edge computing enables “zero touch provisioning” such that cyber polices and software can be enforced/ updated from a central location.

8

<!-- Slide number: 9 -->
# Future State
1. Devices: Various devices collect raw data for traffic and transportation situational awareness including speed data, temperature data, vehicle count and classification data, object data, and data directly from vehicles including vehicle telemetry and safety information.
Devices often have compute functionality to “make sense” of raw data; however, future state advanced applications will occur via containerized software on a centralized edge computing device.
In this unsilo’d future state edge computing architecture, devices may be “dumb” having limited edge computing functionality excepting what is needed to provide raw data.
For sub-second communications, devices must communicate at the protocol level and maintain a direct connection via ethernet.
2. Traffic Signal Cabinet and Controller: The existing brain of the intersection currently controls signal phase/ timing. A current state controller may receive some raw situational awareness data from legacy sensors (like loops). Only modern traffic signal controllers have more advanced communication capabilities for IoT sensors and connected vehicles, for example.
In future state, an edge gateway with edge computing hardware and software provides the nerve center for the intersection:
Acquires, aggregates, and filters data: Collects data from various sensors including the traffic signal controller, with the protocol connects to both send and receive messages. Parses meaningful data from less immediately valuable.
Normalizes data: Converts data to user defined scale and runs lightweight machine learning models (like basic object detection) prior to data transmission. This reduces the amount of data sent to the cloud/data center while enabling sub second applications for immediate actions.
Acts on data: Enables anomaly detection and sub second detect/ notify actions using containerized database designed for sub-second query times.
Securely connects: Establishes a secure, authenticated connection (e.g., using TLS/SSL with MQTT or HTTPS) to data center/ TMC/ cloud.

### Notes:
Data Acquisition: Edge HW/ SW acquires all data before transmission to the TMC or cloud, including NTCIP protocols.
Filter: Parse meaningful data from less immediately valuable data and check for anomalies.
Normalize: Any protocol, any unit of measure.
Apply local logic and analytics: Enable real time actions across multiple devices, including safety use cases.
Aggregate: Provide data compression and short-term data storage.

<!-- Slide number: 10 -->
# Future State (cont.)
3. Network:
Cyber security must allow for inspection and restriction of any network traffic deemed unexpected at the edge.  This also allows for limiting the blast radius to an intersection versus a threat actor having the ability to gain access at the edge and traverse the entire network.
Firewalls are only one technology to be deployed in future state. Software-defined wide area networks (SDWAN) allow for a secure tunnel from the intersection/device to anywhere else on the network.  Network software can be either virtual (in the cloud) or physical making a path to deployment far easier depending on equipment available for each DOT.
Edge computing enables “zero touch provisioning” such that cyber polices and software can be enforced/ updated from a central location.
4. Applications:
Data ingestion and processing: An IoT database stores the incoming data streams from numerous edge devices: This is ideally deployed at the edge to act on real time data streams with the TMC storing raw data for longer periods.
API Gateway: Provides secure, managed endpoints (APIs) for accessing processed data, insights, and potentially control functions for devices. This includes outbound egress data for data exchanges, where applications can request, access, and sometimes manipulate (if allowed via security policies) data stores in databases.
With edge data normalized and aggregated in a “processed data store:”:
Ability to push ML/AI to devices via edge computing hardware and containerized software.(sensor data comes in; ML/AI applications make predictions and push changes to devices.)
Traffic Management Dashboards: Visualizations for operators showing real-time status, historical trends, and alerts can be developed on enterprise applications e.g. Tableau.
Traffic Management Center (TMC) Apps: Software used by traffic engineers to monitor and manage the network and all devices can access data; however, the data ingestion and processing engine resides outside of the ATMS.
N number of northbound applications for data are possible, with the only requirement that applications can ingest real-time data feeds.

### Notes:
Real-time Stream Processing: Processes incoming data streams on the fly for immediate insights, transformations, and triggering alerts. Examples: AWS Kinesis, Azure Stream Analytics, Google Cloud Dataflow, Influx DB, Timescale DB.
Raw Data Storage (Object Store): Stores the incoming raw data cost-effectively for archival, batch processing, and ML model training. Examples: AWS S3, Azure Blob Storage, Google Cloud Storage.
Processed Data Store (Database/Data Warehouse): Stores structured, cleaned, and aggregated data ready for querying and analysis. Can be NoSQL (for flexibility) or SQL/Data Warehouse (for complex analytics). Examples: AWS DynamoDB/Redshift, Azure Cosmos DB/Synapse Analytics, Google Cloud Bigtable/BigQuery.
Batch Processing / ETL: Periodically processes large volumes of raw data (e.g., daily summaries, complex aggregations). Examples: AWS Glue/EMR, Azure Data Factory/Databricks, Google Cloud Dataflow.

<!-- Slide number: 11 -->
# A. Current State: Data are collected from devices. Devices may have some analytical capabilities on each individual device. Devices minimally interact, with most data interactions across devices occurring in a traffic management application at a data center, for example an advanced traffic management system (ATMS).
Devices

ATMS

ITS Network
Traffic Signal Cabinet
11

<!-- Slide number: 12 -->
# B. Future State: Data are collected from devices. All data are transformed on a common localized edge compute “node”. Devices can interact since data interactions/ aggregation and normalization across devices occurs using containerized databases/applications that run on this node. Data are automatically unsilo’d as the edge computing node aggregates and normalizes all data prior to network transmission.
Devices

Applications
Ethernet Connection
Network
Traffic Signal Cabinet

Edge Compute
Node
12
