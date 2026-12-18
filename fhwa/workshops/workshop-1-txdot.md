---
title: "Workshop 1: TxDOT"
deliverable: "D15"
date: "not stated"
source_file: "D15_Workshop 1_TxDOT.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# Workshop 1: TxDOT

> Source: D15_Workshop 1_TxDOT.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**Memorandum/ Meeting Notes**

**To:** FHWA Core Team, Digital Infrastructure Enablers Data Transformation and Governance Options, Topic HRDI-ADC-11 - How Edge Compute Enables Real-time Applications and Supports Agency Data Management

**RE:** D15_Workshop \#1 - TxDOT

**From:** 2M Transformation Services

**Date:** March 18, 2025

**Workshop Summary:**

A workshop for stakeholders from the Texas Department of Transportation (TxDOT) was held on March 6 from 1:00 to 3:00pm at TxDOT headquarters in Austin, Texas to review the subject research and collect feedback. There were 17 participants in-person and via Teams with additional FHWA representation on-line. Participants included representatives from TxDOT Strategic Initiatives and Innovation Division, Traffic Safety Division, Geographic Information Management Division, and Digital Delivery Division as well as TxDOT District Engineers.

At the meeting, the 2M Team provided a summary of the FHWA research and its importance; preliminary data designs to un-silo data collected from edge devices; and use cases for edge computing. Findings are summarized herein with the following of note:

- TxDOT staff prioritized low-latency applications for traffic operations as the most valuable reason to implement edge sensors and edge computing technologies. Interoperability of devices was also a priority; however, they assigned only a medium stakeholder TRL evaluation to these applications indicating that these solutions are not perceived as ready to scale.

- Privacy is of concern for TxDOT, particularly during legislative sessions. Technology solutions that even seemingly track drivers are seen as a risk to the Department and may contribute to TxDOT purchases of outsourced solutions.

- Edge applications related to cyber security had the highest stakeholder TRL value, where participants evaluated these technologies as nearly ready to scale; however, these solutions were not seen as the most important use cases as evaluated by the group.

- Vendor-led solutions and vendor silos were not identified as pressing challenges. In fact, vendor-developed and fully outsourced applications may provide perceived reduced liability, as noted above.

- Safety and work zone applications are of great interest to TxDOT; however, calibration of systems providing real-time notifications should be tested and verified as to not create false alarms for low-latency safety decisions.

- Traffic operations applications for advanced signal timing are of interest for TxDOT Districts; however, TxDOT District Engineers noted that these and other real-time systems may lack in-house workforce support. This is of concern because traffic operations staff must largely support any technologies deployed in each of TxDOT’s 25 Districts.

- The volume of data transferred by edge applications and associated cloud storage and access costs is a deterrent for large-scale edge deployments. There was interest in understanding technologies that can compress data before data transfer, and it was noted that the research institutions are discussing this with TxDOT.

- There is a desire by TxDOT to continue to engage with specific use cases for integration into the overall architecture that is being developed by 2M for this research project. Staff noted that they will collate up to five uses cases for consideration, and that 2M should follow up with TxDOT in mid-April.

**Pre-Workshop Fact Finding:**

As preliminary fact finding for the March 6 workshop, the 2M Team attended TxDOT’s first annual data conference on March 4 and 5 to better understand the agency’s direction regarding edge computing technologies, data designs, and corresponding investments. These findings were then utilized to develop discussion items for workshop participants, including:

1.  **The importance of edge computing and edge sensors to TxDOT’s programs:** Of note, TxDOT presented two LiDAR programs designed to digitize assets for BIM, including a mobile edge device that collects roadway geometric data currently deployed by TxDOT and one vendor-led program to digitize all state roadways. Current data transfer/ storage for the mobile application totals 1 terabyte per mile, and TxDOT staff noted the importance of beginning to consider data compression and sampling strategies at the edge for comparing as-builts to designs (and preliminary designs to final surveys).

2.  **The extent of TxDOT’s investments for data collection and normalization to support future AI activities:** Of note, the Snowflake platform that is utilized as a data lake by TxDOT provides all enterprise data for the Department and was a significant investment to collate all databases. However, operations data and data from BIM/ LiDAR programs noted above are not available in the Snowflake platform. While discussions included “what ifs” around utilizing the Snowflake platform for AI and advanced analytics, follow-ups by the 2M Team uncovered no operational plans to integrate traffic and other edge sensor data into Snowflake.

3.  **The promulgation of data silos via competing platforms for data collection, normalization, and analysis:** Despite significant investments in enterprise data strategies, the LiDAR and Snowflake investments as well as an enterprise investment in ESRI for geospatial data and an application for data transformation called FME were showcased with conflicting vendor-led silo’d solutions. Vendor-led solutions pre-packaged solutions were presented in addition to these significant investments using different geospatial databases, “black box” analytics, and mapping applications outside of ESRI. Data conference attendees asked questions around which tools, methods, and models were available for use by TxDOT staff particularly for AI. It is important to note that while TxDOT showcased Snowflake as the appropriate platform for AI/ machine learning applications, AI analytics were being generated by a vendor-led solution with little or no agency data; this solution was not available to all Districts. An additional vendor-led solution digitizing assets from cameras was not fully accessible across the Department, with only the enterprise investments previously noted providing ubiquitous access for TxDOT users.

**Workshop Notes:**

The 2M Team began the workshop by underscoring the importance of data and data analytics to the transportation ecosystem. 2M presented a summary of the FHWA research and shared that edge computing technologies can enable real-time decisions while allowing for a normalized and properly governed data strategy such that data collected by sensors might be integrated into agency enterprise data programs.

To generate discussion, 2M postulated that transportation agencies are considering ideas related to edge computing and associated data architectures namely for:

- Low-latency applications to better manage traffic operations.

- Data collection using edge devices to digitize agency assets.

- The un-silo’ing data collection and management systems to reduce vendor lock-in.

- The interoperability of data management systems with third party purchased data sets that can be used across the agency.

- Using data to make better real-time decisions for operations in lieu of performance management dashboards. (This was a discussion starter since the 2M Team understands the importance of some appropriate dashboards for agency performance management.)

Using the dashboard anecdote for discussion purposes, TxDOT staff noted that at one point recently, there were “more than 3,000 dashboards” utilized in the Department. Dashboards were noted as still extremely important for reporting; however, it was agreed that managing the transportation system might require the deployment of low-latency real time actions to improve system performance rather than solely on reporting systems that track performance over time.

TxDOT participants were further engaged in conversation around these hypotheses using the Mentimeter applications, and subsequent discussion points are noted below.

The first general question was designed to engaged participants generally around the introductory edge computing basic strategies presented by the 2M Team: Why consider edge computing?

TxDOT participants could select more than one reason for edge computing and associated data management, with the following options: interoperable solutions that can scale, data “single source of truth,” efficient data collection and management, real-time applications to improve system safety and performance, reduced vendor lock-in, and other.

Participants largely identified real-time applications as the greatest need for edge computing (17) with additional focus on interoperability. A member of the 2M Team selected ‘other” to remind participants of edge applications for cyber security.

With an understanding of the need for real-time applications, participants were then engaged in a conversation on use cases with a focus on those for low-latency decision-making.

To understand what use cases would make sense for the group, participants were asked to select their primary focus areas at TxDOT.

Participants were somewhat uniformly divided among responsibilities for traffic operations, safety, planning and construction, and data management/ security. Asset management and freight were focus areas for a smaller number of participants.

As such, discussion on use cases was focused on real-time use cases for operations and safety. Use cases related to work zone safety and traffic operations at signalized intersections were discussed. Use cases for asset digitization were identified in the Mentimeter.

- TxDOT staff discussed low-latency applications for traffic operations and safety as the most valuable reason to implement edge sensors and edge computing technologies. Specifically, use cases for signalized intersections and work zones were discussed.

- Accordingly, there was a desire by participants to push real-time data to third party applications like Waze as well as automated vehicles (Waymo and Tesla were mentioned).

- As noted in the summary: Privacy is of concern for TxDOT, particularly during legislative sessions. Technology solutions that even seemingly track drivers are seen as a risk to the Department.

- As noted in the summary: Vendor-led solutions and vendor silos were not identified as pressing challenges.

- Safety and work zone applications are of great interest to TxDOT; however, the sensitivity of the systems previously deployed were alerting workers too often and there were too many false alarms. Systems for protection of construction workers are still of great interest if they are calibrated properly.

- Traffic operations applications for advanced signal timing are of interest for TxDOT Districts. While protocols and sensors to be integrated to developed advanced signal timing applications were presented, participants did not comment on the associated technologies that must be integrated to provide this functionality.

- LiDAR and camera applications that digitize assets were documented in Mentimeter as important.

- As previously noted, TxDOT staff suggested that they will provide 3-5 use cases for demonstrative integration into the baseline data architecture that is being developed by the 2M Team.

The 2M Team then transitioned to a technology readiness level (TRL) discussion related to use cases and noted that a TRL of two or greater is relevant to edge computing and associated use cases. The purpose of this discussion was to collect feedback on how stakeholders view TRL.

The TRL Mentimeter results may indicate that:

- Edge use cases that enable low latency applications, while previously stated as important to participants, are at a medium TRL. This seems to indicate that participants feel comfortable that these use cases are proven in a lab environment but not ready to scale. This also applies to edge use cases that digitize assets, reduce data transmittal backhaul and storage costs, and incorporate edge to cloud data architectures to support data sharing. This may indicate that more work is needed to educate stakeholders and/or train staff on the technologies, benefits, deployment strategies, and on-going support needs.

- Edge use case for cyber security are a high TRL and almost ready to be scaled across the Department.

Regardless of TRL, participants then ranked their understanding of the benefits of edge computing, with low latency and interoperability ranked as having the most important edge computing benefits. Interestingly, while cyber use cases are approaching a “ready to scale” TRL, they fell to the bottom of the priority list for this stakeholder group.

**Meeting Closeout:**

TxDOT’s Division Director for Strategic Initiatives and Innovation asked for a continued “seat at the table” to discuss “a handful” of use cases that may be considered for the development of a baseline data architecture for this research project. The 2M Team will continue to collect feedback from TxDOT as follows:

- Mid-April follow-up on agency use cases.

- Meeting with agency CIO, Snowflake, ESRI, and FME Teams to discuss baseline architecture needs and understanding of edge to cloud data architecture (requested).

- Presentation of baseline architecture to TxDOT (summer/fall 2025).
