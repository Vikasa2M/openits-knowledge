---
title: "How OpenITS Relates to NTCIP and Other Standards"
author: Vikasa
date: 2026-12-18
release_status: draft-for-review
type: explainer
---

# How OpenITS Relates to NTCIP and Other Standards

This page explains how OpenITS fits with the standards transportation agencies already use. What OpenITS defines comes from its public documentation. What each other standard defines comes from that standard's official source. This page was drafted with AI assistance and reviewed by Vikasa.

## The short answer

OpenITS does not replace NTCIP, SAE J2735, the Traffic Management Data Dictionary, the Work Zone Data Exchange or the national ITS architecture. It sits above them as a common data layer: one consistent model where data from all of those sources is stored and shared ([openits-models on GitHub](https://github.com/Vikasa2M/openits-models)).

| Standard | What it does | How OpenITS relates |
| --- | --- | --- |
| NTCIP | How central systems talk to field devices such as signals and message signs | Same concepts, described in a transport-neutral model. Devices keep speaking NTCIP; adapters map it into OpenITS. |
| SAE J2735 | The messages broadcast to vehicles | OpenITS tracks what the roadside unit has loaded, is broadcasting or failed to load. The vehicle messages themselves stay J2735. |
| Traffic Management Data Dictionary | Center-to-center sharing between traffic management centers | Different job. A bridge from OpenITS to the data dictionary is expected to live outside the OpenITS core. |
| Work Zone Data Exchange | USDOT's open format for publishing work zone data | OpenITS's work zone vocabulary is aligned with it. |
| National ITS architecture | The federal reference for planning ITS projects | OpenITS events carry architecture labels, so agencies can show alignment in funding paperwork. |

## How does OpenITS relate to NTCIP?

NTCIP is "a family of standards that provides both the rules for communicating (called protocols) and the vocabulary (called objects) necessary to allow electronic traffic control equipment from different manufacturers to operate with each other as a system." It was developed jointly by the National Electrical Manufacturers Association, the Institute of Transportation Engineers and AASHTO ([NTCIP, About](https://www.ntcip.org/about/)).

OpenITS describes the same devices: signal controllers, message signs, weather stations, cameras, ramp meters, roadside units and traffic sensors. Its documentation calls the relationship "functional, not wire-compatible." Devices still speak NTCIP, and OpenITS software translates at the cabinet ([OpenITS standards alignment](https://github.com/Vikasa2M/openits-models/blob/main/docs/05-standards-alignment.md)).

The main difference is how the vocabulary is tied to the way data moves. NTCIP's vocabulary is bound to one communication method (SNMP). OpenITS keeps its vocabulary separate from how data moves, so it can travel over several methods without changing the model. Its documentation states the lesson directly: "locking a data model to a specific transport" is "the lesson OpenITS most wants not to repeat" ([OpenITS standards alignment](https://github.com/Vikasa2M/openits-models/blob/main/docs/05-standards-alignment.md)).

In practice, an agency does not have to replace NTCIP equipment. Vikasa's open-source collector reads NTCIP signal controllers and message signs today and publishes what they report as OpenITS events ([vikasa-collector on GitHub](https://github.com/Vikasa2M/vikasa-collector)).

## How does OpenITS relate to SAE J2735?

SAE J2735 "specifies a message set, and its data frames and data elements, for use by applications that use vehicle-to-everything" communications ([SAE J2735](https://www.sae.org/standards/content/j2735_202309/)). These are messages such as signal timing and traveler information sent to vehicles.

OpenITS does not redefine those messages. It covers the management side around them: which messages a roadside unit has loaded, what it is broadcasting, what failed and when certificates are expiring ([OpenITS standards alignment](https://github.com/Vikasa2M/openits-models/blob/main/docs/05-standards-alignment.md)).

## How does OpenITS relate to the Traffic Management Data Dictionary?

The Traffic Management Data Dictionary supports "center-to-center communications," so traffic management centers can cooperate across a corridor or region. It "often reference[s] elements of the NTCIP standards, but deal[s] with the devices at a higher level of abstraction" ([Institute of Transportation Engineers, Traffic Management Data Dictionary](https://www.ite.org/technical-resources/standards/tmdd/)).

OpenITS does not aim to replace it. The data dictionary is for exchanges between centers. OpenITS carries event-level detail from devices. A center can use both, and a bridge from OpenITS events to the data dictionary is expected to live in operator or vendor software, not in the OpenITS core ([OpenITS standards alignment](https://github.com/Vikasa2M/openits-models/blob/main/docs/05-standards-alignment.md)).

## How does OpenITS relate to the Work Zone Data Exchange?

The Work Zone Data Exchange is USDOT's open specification for publishing work zone data ([WZDx on GitHub](https://github.com/usdot-jpo-ode/wzdx)). OpenITS's work zone vocabulary cites it directly. For example, its travel directions and lane-impact values were matched to version 4 of the exchange ([OpenITS work zone types](https://github.com/Vikasa2M/openits-models/blob/main/yang/openits-work-zone-types.yang)).

## How does OpenITS relate to the national ITS architecture?

The national ITS architecture, known as ARC-IT, "provides a common framework for planning, defining, and integrating intelligent transportation systems" ([ITS Joint Program Office, ITS Architecture and Standards](https://www.its.dot.gov/resources/architecture-and-standards/reference-architecture/)). OpenITS labels its events with the matching architecture information flows and includes a tool that reports coverage. Today that tool covers five service packages, and newer device families are not yet mapped ([OpenITS standards alignment](https://github.com/Vikasa2M/openits-models/blob/main/docs/05-standards-alignment.md)).

## What is not finished

- **Testing.** The conformance kit tests against a built-in mock device today. Testing against live equipment is planned ([openits-models on GitHub](https://github.com/Vikasa2M/openits-models)).
- **Known gaps are published.** One example is a detailed comparison of message sign coverage against NTCIP 1203 ([OpenITS message sign fidelity notes](https://github.com/Vikasa2M/openits-models/blob/main/docs/reference/dms-ntcip-1203-fidelity.md)).
- **Adapters.** Three device types have adapters today. Cameras, traffic sensors and video detection are modeled but do not have adapters yet ([vikasa-collector on GitHub](https://github.com/Vikasa2M/vikasa-collector)).

## Related pages

- [One Road Event, Many Sources: Canon, Not Translation](canon-not-translation.md)
- [Why Open Source Matters for Roadway Data](why-open-source.md)
- [Data Sovereignty: Keeping Roadway Data in State Hands](data-sovereignty.md)
