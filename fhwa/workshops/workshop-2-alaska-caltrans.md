---
title: "Workshop 2: Alaska DOT&PF and Caltrans"
deliverable: "D15"
date: "not stated"
source_file: "D15_Workshop 2_Alaska and Caltrans.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# Workshop 2: Alaska DOT&PF and Caltrans

> Source: D15_Workshop 2_Alaska and Caltrans.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**Memorandum/ Meeting Notes**

**To:** FHWA Core Team, Digital Infrastructure Enablers Data Transformation and Governance Options, Topic HRDI-ADC-11 - How Edge Compute Enables Real-time Applications and Supports Agency Data Management

**RE:** D15_Workshop \#2 – Alaska DOT and Caltrans

**From:** 2M Transformation Services

**Date:** August 12, 2025

**Workshop Summary:**

A deep dive with Alaska DOT and Caltrans was held on August 11 from 4:00-5:30 pm virtually to review the subject research and to collect feedback on the Scalable Operations and Advanced Remote Technologies (SOAR) project. This joint effort between the Alaska Department of Transportation & Public Facilities (Alaska DOT&PF) and the California Department of Transportation (Caltrans) was awarded a SMART grant of more than \$12 million. Work focuses on leveraging Uncrewed Aircraft Systems (UAS) and drone dock technologies for infrastructure inspections and disaster response in remote areas of Alaska and California. The project also aims to establish data collection standards and tackle issues of safety, resiliency, and accessibility, offering a model for broader adoption of remote sensing and edge data aggregation policies for all DOTs.

The State of Alaska faces extreme weather, remote geographies, and limited digital infrastructure. These conditions make real-time data collection, emergency response, and infrastructure monitoring costly, delayed, and unreliable when relying solely on traditional cloud and outdated infrastructure. California relies on outdated policies for data aggregation at state data centers, which make edge applications particularly for asset digitization unreliable and slow.

A such, these states developed the SOAR project, a turnkey on-prem edge computing infrastructure deployment with network connectivity backhaul. The solution deployed was selected to withstand respective environmental conditions and data analytics/ collection deficiencies.

Leaders from these states presented their projects and respective goals, objectives, and preliminary outcomes. Notes are provided to include the edge architecture and use cases deployed by these states. Significant findings from SOAR as summarized by participants are provided.

**Edge Architecture and Use Cases:**

The edge architecture implemented in both states is a mobile edge data center connected in remote areas to Starlink. Within the solution stack, connectivity to and from the edge data center is maintained by state networks, and is SD-WAN, which is consistent with the research architecture. Here, however, the mobile edge data center is the aggregation point for regional data collection for all imagery.

The solution deployed in AL/CA is provided by the vendor Armada. Armada specializes in solving complex challenges for industries operating in remote locations including utilities, oil and gas, and for the US military. Armada integrates connectivity if needed, advanced compute at the edge, and “real-world AI,” and was easily procured from the NASPO purchasing contract, which allows states to procure technology solutions outside of a competitive RFP process. The architecture is enabled by mobile edge computing stations called “Galleons” which are co-located in a mobile trailer that includes liquid cooling capabilities.

Alaska DOT referred to the architecture as a data “chop house,” because it allows for all sensor data collected statewide to be aggregated at the edge using VPN tunnelling.

- The Armada Commander Platform provides the edge computing hardware for the SOAR project, with respective software that allows for remote monitoring of connectivity and sensors.

- Currently, sensors from cameras, drones, and connected maintenance vehicles are aggregated at the edge, but additional data sets are being pulled in for safety, including crime data from Axon body cameras.

- Data are pre-processed and condensed at the edge using advanced analytics, with AI tokening on the forefront for LiDAR and camera data. In the context of processing camera and LiDAR data, especially for applications like autonomous driving and asset digitization use cases, tokenization refers to the process of converting raw sensor data into discrete, numerical units (tokens) that can be processed by machine learning models.

- The Armada edge Commander platform becomes the single source of truth for data sent to northbound applications.

- Trimble Business and Eri are examples of applications that ingest these data and have developed software to accordingly ingest real-time data feeds via APIs.

- Trimble Business Center allows for these data to be visualized and becomes the authoritative source for post-processed analytics. California and Alaska both run Trimble Business Center. Trimble data needs are “very dense and highly accurate” for construction projects with extensive analytics needed for site calibration. The architecture implemented allows for these data to be stored only temporarily to reduce costs of long-term storage, since it can then be compressed and cataloged for BIM/ digital twin use cases.

- The architecture implemented allows for full automation of UAS and remote monitoring of assets. Participants noted that trust is required for all automated insights provided, since in some cases there is no double check by a human particularly in remote areas. The architecture allows for monitoring of all IoT devices connected to the platform, so management is conducted from a single pane of glass rather than through site inspections of devices. “We can clink on our edge system at any time and see all of our Alaska Marine Highway System (AMHS) vessels, all of our drones, and all of the associated connectivity and corresponding data processing.”

- Use cases are largely asset digitization for BIM, digital twins, and remote operations including automated snow plowing.

- Armada runs off State of Alaska WAN as a secure “extranet”. The mobile edge Galleon center acts as a containerized and air-gapped environment at the edge.

**About the Product:**

Armada provides advanced analytics, computer vision, and real-time decisioning directly at the edge—without building a traditional on-prem data center. Fully self-contained Galleon units deploy in ~6 weeks—no construction is needed. All operational data are kept on-site and sovereign. No connectivity is required to run workloads, generate insights, and store data – everything is self-contained at the edge. Armada provides an alternative to manual data offloads specific to drone and asset digitization needs of States; however, Armada does not traditionally market its products to transportation agencies. Alaska “found” Armada because of its military deployments in Alaska.

**Significant Findings:**

The meeting focused on leveraging edge computing and collaboration among two geographically disparate states to enhance transportation system management through improved data collection, integration, and standardization. Lessons learned from Alaska and Caltrans were largely based on the SOAR; however, participants offered a wealth of institutional knowledge regarding advancing the state of the practice in technology deployments that support AI readiness. The projects in both Alaska and California are containerized edge data center deployments designed to off-load data from unmanned arial system (UAS) drones; however, use cases for extreme weather and operations are being added to include those related to winter maintenance.

- Participants emphasized the importance of data collection from LiDAR/ camera sensors and corresponding analysis at the edge using containerized edge computing nodes as critical for the future of their respective agencies to save costs and time of both design and operations. These technologies enable asset digitization, BIM, and digital twin modelling, which was reported by participants as potentially saving 90 percent of contract change orders in the design process.

- Benefits from the deployments of edge compute infrastructure include the cost savings compared to cloud-focused solutions that charge for data ingress and egress. Participants noted that technologies like LiDAR can produce 10 terabytes of data for every 10 miles digitized. The cost of cloud ingress for a 60 mile segment of roadway could be \$30,000 or more for this data size, which calculates to a cost of cloud upload estimated at \$2,000 per mile; additional costs would be born for data analysis. With the architecture implemented as noted, these data loads are ingested and analyzed at the edge, sometimes with AI “tokens” to compress data for future use. Additionally, participants added that having a full real-time digital picture of transportation assets can save 70 percent of time spent in the field and reduce safety implications that come along with it.

- When SOAR started, it took 27 hours to process 25,000 images of data; with edge compute and the associated architecture this is down to about 30 minutes.

- Participants noted that collaboration among states is driving standardization and innovation in transportation projects via BIM. Interoperability is addressed by state-led requirements for vendors as states work together to develop standards and deliver those standards to industry.

- The need for real-time data processing and integration of various technologies was underscored. With LiDAR and camera data at the forefront, participants noted that these data are more than are “humanly possible” to analyze, and that AI will be/is being used to compress data, allowing it to be archived for machine learning.

- Concerns were raised about the inability of Federal formula funding to address innovation, the reliance on academia for innovative solutions in transportation, and consultants who charge “billable hours” to various USDOT grant and formula programs rather than buying/ implementing technology at scale. The DOT participants were leaders in using grant programs to fund proofs of concepts (PoCs) and then applying for/ receiving “Phase 2” grant money from the Federal government. Both Alaska DOT and Caltrans noted that the technology-forward grants that they received encouraged scale beyond a PoC.

- A tokenization methodology for easier data consumption across various platforms was discussed. While a new AI data mining approach, Alaska is experimenting with this methodology for camera and LiDAR data.

- While edge computing and automation is needed to enhance data processing and storage, the integration of IoT devices for real-time monitoring and management of systems beyond those covered in the remote areas of SOAR are slow to take hold. Caltrans traffic operations, for example, has implemented a “2000s approach” to data aggregation and action, and challenges in legacy systems and bureaucratic hurdles within state agencies (CA) were noted as problematic. Additionally, old applications cannot ingest new data feeds, and this often leads vendor lock-in and redeployment of legacy systems.
