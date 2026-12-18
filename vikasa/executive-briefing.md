---
title: "Vikasa: The Data Beneath the Road, Executive Briefing"
deliverable: "n/a"
date: "not stated"
source_file: "VIKASA - The Data Beneath the Road — Executive Briefing  -  Repaired.pdf"
source_location: "Vikasa"
original_format: pdf
release_status: cleared
---

# Vikasa: The Data Beneath the Road, Executive Briefing

> Source: VIKASA - The Data Beneath the Road — Executive Briefing  -  Repaired.pdf. Release status: Cleared for public sharing.

A BRIEFING FOR USDOT EXECUTIVE LEADERSHIP
The Data Beneath
the Road
Why the transportation industry needs an open-sourced data fabric — and why the moment
to build it is now.
Vikasa · OpenITS · FHWA CodeFest
2M Transformation Services & 360ns — FHWA Digital Infrastructure Enablers (HRDI-ADC-11)

THE UNCOMFORTABLE TRUTH
You own the roads.
You do not own the data.
Every DOT runs the same classes of roadside infrastructure —signal controllers, dynamic message signs, environmental
sensors, roadside V2X units, ramp meters. Yet the telemetry those devices produce is trapped inside each vendor’s silo,
invisible across agency and jurisdiction boundaries.
| Locked in | Locked out | Locked down |
| --------- | ---------- | ----------- |
Data lives in proprietary formats controlled  Neighboring DOTs on the same corridor  Every new integration is a custom, months-
by whoever sold the box —not by the  cannot see each other’s real-time signal  long project. Innovation waits on
| agency that paid for it. | state or incidents. | procurement. |
| ------------------------ | ------------------- | ------------ |

THE STAKES ARE MEASURED IN LIVES AND DOLLARS
The status quo has a price tag.
$340B $1.4T 42,795 7,314
annual economic cost of U.S. total societal harm when quality- people killed on U.S. roads in a pedestrians killed —the highest
motor-vehicle crashes (2019) of-life losses are included (2019) single year (2022) count in four decades (2023)
These numbers do not move because the systems that could prevent them cannot talk to each other. Safety is an
integration problem before it is an engineering problem.
Source: NHTSA —Economic & Societal Impact of Crashes, NHTSA FARS

THE INDUSTRY ALREADY AGREES ON THE PROBLEM
Four challenges block modern ITS. Three have solution paths.
One does not.
There are four hard problems facing intelligent transportation networks. The market has products for real-time processing,
security, and scale. Interoperability has been left as an afterthought —and it is the one that blocks everything else.
| ADDRESSED | ADDRESSED | ADDRESSED | THE GAP WE FILL |
| --------- | --------- | --------- | --------------- |
Real-Time
|     | Security & Privacy | Scalability | Interoperability |
| --- | ------------------ | ----------- | ---------------- |
Processing
Edge compute & AI models Firewalls, SIEM, zero-trust Cloud, industrial networking Protocol & standards alignment

WHY THE CURRENT PATH FAILS
Point-to-point integration collapses under its own weight.
And the volume is only growing
The N × M explosion
15.5–24 Mbps
Every vendor system wired directly to every consuming
per equipped intersection (camera + radar + LiDAR + RSU)
application creates a custom connector for each pair. Add one
65–95 GB/day
new device class or one new dashboard, and the integration
count multiplies —not adds.
raw sensor data generated at a single intersection
~2–3 TB
The result: every project is bespoke, every upgrade is a
migration, and no agency can share data without a new
per intersection over a 30-day retention window
contract.
Without a shared schema, this flood is duplicated, re-parsed, and re-
integrated by every consumer.

THE ONE ARCHITECTURAL IDEA THAT CHANGES EVERYTHING
Decouple the producers of data from the consumers
of data.
Instead of wiring devices directly to applications, normalize every device’s output into shared, canonical event types
published over a common messaging layer. Producers speak one open language. Consumers subscribe to meaning, not to
hardware.
PRODUCERS CONSUMERS
OPEN DATA FABRIC
Signal controllers · LiDAR · Radar · RSU / ATMS · Dashboards · Digital twins · AI
V2X · DMS · Environmental sensors — One canonical schema. One vendor-neutral models · Splunk · Neighboring DOTs ·
from any vendor event stream. Governed in the open. Researchers

THE STANDARDS WERE BUILT FOR A WORLD THAT NO LONGER EXISTS
Transportation runs on 30-year-old plumbing.
NTCIP, SAE J2735, and ARC-IT were all conceived between 1992 and 1996 —and NTCIP still rides on SNMP/SMIv2, whose data-modelingroots
trace to the 1988 version of ASN.1. We are carrying connected-vehicle, digital-twin, and AI-at-the-edge workloads on a foundation designed
before the modern web existed.
WHEN THE FOUNDATIONS WERE SET
| 1988 | 1992 | 1996 |     | 2010 |
| ---- | ---- | ---- | --- | ---- |
ASN.1 —the encoding NTCIP work begins National ITS Architecture YANG published
| NTCIP still inherits | (NEMA)   | (now ARC-IT) published |        | RFC 6020 |
| -------------------- | -------- | ---------------------- | ------ | -------- |
| 2–3 yrs              | 5–10 yrs |                        | 30 yrs |          |
to adopt a single new function —NTCIP 1202 v04 ran  standards-review cadence at SAE (5) and IEEE (10)  since the ITS data foundations were designed —
Aug 2022 to Aug 2025 before a refresh is even required patched forward, never rebuilt
When it takes years to adopt a single function, the standard is obsolete before the ink dries. This latency —not a lack of innovation —is what keeps transportation
technology stuck in the past.
Source: Wikipedia (NTCIP), ITE NTCIP Protocol Task Force (1202 v04), SAE Standards Definitions, IEEE SA, ARC-IT

WE EXTENDED THE STANDARD THE WORLD ALREADY RUNS
Why YANG: don’t reinvent the wheel. Modernize on a proven one.
YANG is the IETF’s modern data-modeling language (RFC 6020, 2010; RFC 7950, 2016) —the de facto standard for modeling configuration and state
across the entire enterprise-networking industry, run natively by Cisco, Juniper, and the multi-vendor OpenConfig consortium through NETCONF,
RESTCONF, and gNMI. Rather than author yet another transportation-only standard bound to the same slow committee cycle, our developers
extended a battle-tested open model the connected world already trusts.
LEGACY ITS STANDARDS VIKASA / OPENITS ON YANG
NTCIP · SAE J2735 · ARC-IT YANG · CloudEvents · NATS
Foundation from 1988–1996 (SNMP / SMIv2 / ASN.1) Modern IETF standard (RFC 6020 / 7950)
2–3 yrs per function; 5–10 yr review cycles Continuous, versioned schema releases
Weak or absent schema versioning & registry Immutable, registry-pinned, versioned schemas
Transportation-only, small vendor pool Entire enterprise-networking industry
Integrate once. Reuse everywhere. Let the data —and the innovation —move.
Source: Wikipedia (YANG), Cisco —YANG/NETCONF/RESTCONF, Juniper —YANG overview

OUR CONTRIBUTION
Vikasa is that open data fabric — built, not theorized.
Vikasa is two things in one project, because a specification you cannot run is a specification you cannot trust.
An open standard A runnable reference implementation
• A YANG canonical data model • An edge poller for roadside cabinets
CloudEvents 1.0 envelope + Protobuf payloads A central ingest service (ClickHouse / KV / Prometheus)
A 7-token open subject hierarchy (OpenITS) A conformance harness that tests compliance
Governance rules + an extension framework Tooling to add new device classes without forking
Aligned with NTCIP, SAE J2735, IEEE 1609, and ARC-IT —filling the gaps those standards leave open (no registry, no schema versioning, no graduation
path).

THIS IS NOT A WHITEBOARD CONCEPT
At the April 2026 FHWA CodeFest, it worked — in days, not
months.
Days 40+ stakeholders 9 layers
across agencies and vendors, connected
to stand up a multi-vendor canonical data a validated edge-to-cloud reference
to the same shared fabric and executing
fabric —not the months a proprietary architecture: field devices → pollers →
end-to-end actuation through canonical
integration would take cabinet nodes → fabric → apps
schemas
Real adapters, safety logic, and live edge-to-cloud actuation on real data streams. The output was not a slide deck —it is working
schemas, code, runbooks, and governance patterns any DOT can reuse.
Source: FHWA CodeFest Playbook (Deliverable D26) —2M Transformation Services & 360ns

THE ANSWER TO THE FEAR EVERY DOT HAS
Sovereignty by default. Sharing is opt-in.
An open fabric does not mean surrendering control. Each DOT runs its own stack —cabinet edge, regional cluster, org core,
optional DMZ. Cross-agency sharing happens only through explicit, subject-filtered peer subscriptions. No central broker. No
shared database. No agency cedes control of its own infrastructure.
I-85 Multi-State Data Corridor Lab
GDOT, SCDOT, and NCDOT federating across state lines on the same interstate corridor —sharing real-time signal status without a
central broker and without any DOT ceding control of its network.
3 DOTs 23 data sources 9 locations 0
GDOT · SCDOT · NCDOT federated across the lab on the shared I-85 corridor shared databases or brokers
Source: Vikasa architecture docs —federation & corridor lab

SEE IT RUNNING — LIVE, ON OPEN SOURCE, ON YOUR DATA
One open corridor. Five things no ATMS can do today.
WHAT YOU’RE SEEING
AI reads your data because it’s modeled
1
Given only our OpenITS YANG model, an AI agent explores the
fabric and builds a working dashboard. Open source, no
proprietary schema.
GDOT managed lanes, finally visible
2
I-75 reversible express lanes stream live open-direction state —
the view their broken ATMS can’t give them.
ATSPM from raw controller events
3
Purdue diagrams and split-failure analytics derived on the fly —
no vendor ATSPM module in the loop.
3 states, one live corridor
4
Camera + lidar fused across GA/SC/NC, with an incident alert
generated and shared across state lines in real time.
One federated corridor
5
Sovereign at the edge, federated at the center —that’s
OpenITS.
Source: Vikasa / OpenITS live corridor walkthrough (2026)

FOR YOUR SECURITY ARCHITECTS AND AUDIT LEADS
Open does not mean exposed. Trust is structural.
There is no shared cross-tier secret and no single authorization component to compromise. Every tier owns its own trust
boundary; cross-tier reach is always a deliberate, subject-filtered subscription at a DMZ.
Mutual TLS everywhere Tier-scoped identity
Verified identity at the TLS layer on every connection —no JWTs or NATS-native NKEYs, each scoped to a single tier. No
anonymous peers. credential is reusable across boundaries.
Per-connection subject ACLs Seven isolated trust roles
Authorization enforced on the terminating server. An agency shares Cabinet, regional DOT, DOT core, DOT DMZ, national/coalition DMZ,
exactly what it chooses —nothing more. third-party, vendor —structurally separated.
Source: Vikasa —trust & security architecture (docs/exec/03)

DESIGNED FOR DATA TO SCALE
Vikasa makes the data canonical before it ever reaches you ATMS,
Data repo, Splunk, GIS, or any NB app.
Our design uses edge compute at the source to write telemetry to files, MQTT, or TCP streams. Vikasa slots in cleanly: it normalizes
multi-vendor edge data into shared schemas first, then feeds Splunk through the very same ingestion paths — turning a single-vendor
point integration into open, governed interoperability.
MULTI-VENDOR EDGE VIKASA DATA FABRIC ATMS, GIS, Digital Twin, NB Apps
LiDAR · Camera · CV · Traffic controllers · Normalizes to one canonical, vendor-neutral Same file / MQTT / TCP ingestion paths —
Environmental · Any device OpenITS schema —governed in the open now fed clean, interoperable data
The result for your network —real-time processing, security, scale —stays intact. Vikasa adds the missing fourth pillar: interoperability.
Splunk dashboards get richer, cross-vendor, and portable across agencies.

BUILT TO FEED WHAT YOU ALREADY RUN
Vikasa speaks the language every northbound platform already
reads.
Your dataneeds to live and flow to any destination. Vikasa normalizes multi-vendor edge data into a single canonical, vendor-neutral event
stream —then publishes it once to whichever traffic-ops, GIS, cloud-analytics, or asset-management platform your agency has already invested
in. No rip-and-replace. No bespoke integration per application.
VIKASA CANONICAL, VENDOR-NEUTRAL DATA FABRIC
Multi-vendor edge data → one schema → published once
Traffic Ops (ATMS) GIS & Asset Mgmt Cloud Data Platforms Digital Twins Security & SIEM
Lonestar™ATMS Esri ArcGIS Snowflake Bentley iTwin Splunk
SunGuide Bentley AssetWise Databricks Esri ArcGIS Urban Microsoft Sentinel
Kapsch EcoTrafiX ServiceNow Power BI · Tableau Cesium Other SIEM platforms
Same canonical stream, five different doors —whatever TXDOT invests in next, Vikasa already speaks its language.
Source: TxDOT TSMO (Lonestar™ATMS), Snowflake, Esri, Bentley Systems, Cisco Live BRKXAR-2031

WHERE THE TRANSPORTATION BUDGET ACTUALLY GOES
Stop paying to connect. Start paying to innovate.
Today, agencies burn most of their technology budget just wiring systems together —every device, every dashboard, a new custom integration.
Vikasa integrates the data once into an open canonical fabric, so that spend flips: the budget moves from plumbing to progress.
TODAY
90% INTEGRATING 10%
The integration trap
WITH VIKASA
10% 90% INNOVATING
Integrate once, reuse everywhere
Share of technology budget
ONE OPEN CANONICAL DATA FABRIC
Integrate once Reuse everywhere Let the data move
Normalize every vendor’s data into one open schema —a ATMS, GIS, cloud analytics, digital twins, and SIEM all read Share across districts, agencies, and states without a new
single connection, not one per system. the same canonical stream. contract or a central broker.
Source: FHWA CodeFest Playbook (Deliverable D26). Budget split illustrative of the industry integration burden (2M Transformation Services & 360ns field experience).

WHAT CANONICAL DATA MAKES POSSIBLE
Clean, shared data is the fuel every ITS ambition runs on.
Unlock the power of AI at the Edge: LSTM, GRU, and graph neural networks for congestion, incident detection, and trajectory
prediction are only as good as the data feeding them. Interoperable, canonical data is what turns these from single-intersection
demos into corridor-and state-wide capabilities.
Predictive congestion management Real-time incident detection
AI trained on multi-agency, multi-vendor feeds —not one vendor’s Shared incident, red-light-running, and overspeed topics across a
slice corridor
Vulnerable road user protection Corridor & Vision Zero coordination
Multiple DOTs acting on the same real-time picture toward zero
VRU detection events flowing to any consuming safety application
fatalities

THE ARGUMENT, IN ONE SLIDE
Why open-source. Why now.
Open is the only way to escape lock-in
A standard nobody controls is a standard every vendor can build on —and every agency can trust. Apache-2.0 stewardship, an operator-weighted
steering committee, and a graduation path that lets vendors innovate without forking.
The federal groundwork is already laid
This work sits inside FHWA’s Digital Infrastructure Enablers program and operationalizes its data-governance and use-case research. The research
lineage is federal; the reference implementation is running.
The industry and the hardware are converging now
Cisco is investing heavily in open-source models and industrial edge. TXDOT and Cisco are already designing the Splunk ITS platform. The canonical
layer that ties it together does not exist yet —and we have built it.

THE OPPORTUNITY IN FRONT OF TXDOT
Be the DOT that sets the standard — not the one that inherits
it.
The interoperability layer for American ITS is being defined right now. State DOT’s can help shape it —with distributed
Edge Compute, Vikasa’s open fabric, and the Data platform you’re already building.
| 1   | 2   | 3   |
| --- | --- | --- |
Join the fabric Feed your Data design Shape the open standard
Join the operator-weighted steering
| Stand up Vikasa and unlock the data —the  | Route canonical, multi-vendor data into  |     |
| ----------------------------------------- | ---------------------------------------- | --- |
committee and put your DOT’s
| CodeFest proved it takes days. | the platforms already in motion. |     |
| ------------------------------ | -------------------------------- | --- |
requirements into the core.

The roads are public.
The data should be too.
Let’s build the open data fabric for the transportation industry — together, and starting now.
Vikasa · OpenITS · FHWA CodeFest · Stream Konnect
2M Transformation Services & 360ns
