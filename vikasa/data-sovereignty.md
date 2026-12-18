---
title: "Data Sovereignty: Keeping Roadway Data in State Hands"
author: Vikasa
date: 2026-12-18
release_status: draft-for-review
type: position
---

# Data Sovereignty: Keeping Roadway Data in State Hands

This is Vikasa's position, not a finding of the FHWA research. Facts in it are linked to their sources, most of them federal. This page was drafted with AI assistance and reviewed by Vikasa.

## What data sovereignty means here

For roadway data, sovereignty means three things. The agency that runs the road owns the data the road produces. That agency decides what to share, with whom and on what terms. And the agency holds the keys: the network, the accounts and the access rules, so that no vendor or outside platform holds them on its behalf.

Vikasa's short version is "sovereign at the edge, federated at the center." Each agency keeps its data on its own systems. Agencies share through a common language, so the shared picture can exist without any one party holding everyone's data.

## Much of the digital infrastructure is already in place

Many state transportation departments already run their own fiber networks along their highways, with hubs along the way where field equipment connects. They built these networks to link cameras, signals, message signs, weather stations and sensors to their traffic management centers. Much of what a state-run data layer needs is already in the ground.

- **Georgia is building fiber along its interstates.** The Georgia Department of Transportation's federally funded interstate program will expand 651 miles of network infrastructure along the interstates. Phase 1 puts broadband along I-75 from the Florida line to State Route 92 north of Atlanta, plus I-475 and I-575 ([Georgia DOT broadband fact sheet, July 2025](https://www.dot.ga.gov/systems/ProjectDocuments/0019550&0019551/Broadband%20Fact%20Sheet.pdf)). The department expected Phases 1 and 2 to be complete in 2026 ([Georgia DOT 2025 Freight and Logistics Implementation Plan](https://www.dot.ga.gov/InvestSmart/Freight/GeorgiaFreight/HB617_2025_FLIP.pdf)).
- **Georgia already plans to process data near the road.** Its connected vehicle roadmap says "edge systems can locally process data, run applications, and forward the most relevant data" instead of sending everything to one central system. It adds that this "reduces cost for data processing on any cloud service" ([Georgia DOT Connected Vehicle Roadmap 2.0](https://www.dot.ga.gov/systems/ProjectDocuments/Programs/ConnectedVehicles/GDOT_CVRoadmap_Roadmap_2.0_v1.3.pdf)).
- **Hubs are part of the design.** Wisconsin's fiber backbone runs the full length of I-94, from Illinois to Minnesota. It has thirteen major connection points that "serve as regional hubs to aggregate traffic to and from field equipment deployed in their region" ([Wisconsin DOT I-90/94 fiber backbone report](https://rosap.ntl.bts.gov/view/dot/4086/dot_4086_DS1.pdf)).
- **Utah shows the scale.** By 2022, the Utah Department of Transportation's fiber network covered more than 3,252 miles. About 37 percent of it is owned by the department and about 63 percent comes through resource sharing. The department estimates it avoided $105.8 million in costs ([FHWA case study on Utah](https://highways.dot.gov/media/195106)).
- **Arizona and Texas are adding more.** The Arizona Department of Transportation has installed fiber-optic conduit along I-17 and I-19 and is installing it along I-40 ([Arizona DOT](https://azdot.gov/adot-blog/big-step-forward-broadband-internet-access-greater-arizona)). The Texas Department of Transportation's freight plan calls for a network "along state-owned routes" and for sharing fiber "across multiple agencies to help reduce public-sector telecommunications costs" ([TxDOT fiber optic cable system statewide expansion strategy](https://ftp.dot.state.tx.us/pub/txdot/tpp/freight-planning/fntop/strategies/fiber-optic-cable-system-statewide-expansion.pdf)).
- **Federal guidance and rules support it.** The Federal Highway Administration calls "Shared Resource" agreements, which trade highway right-of-way access for fiber capacity, "a beneficial, cost-effective means for State DOT's to obtain the telecommunications infrastructure necessary for Intelligent Transportation Systems" ([FHWA guidance on telecommunications in limited access highway right-of-way](https://www.fhwa.dot.gov/utilities/001222.cfm)). Since 2022, every state that receives federal highway funds must name a broadband utility coordinator and coordinate fiber installation with its transportation plans ([FHWA broadband infrastructure deployment rule, 23 CFR 645 Subpart C](https://www.federalregister.gov/documents/full_text/html/2021/12/03/2021-26231.html)).

Vikasa's view: a state with fiber and hubs along its highways already owns the hard part. The hubs are natural places to run small amounts of computing. What is missing is a shared data layer that runs on that network and at those hubs, under the state's control.

## Deployable on commercially available hardware

Sovereignty only works if a state can run the software on equipment it can buy, from more than one supplier, without a special box tied to one vendor. Roadway computing is already moving that way.

- **Traffic controllers already run an open operating system.** The Advanced Transportation Controller standard, an industry standard for traffic signal and roadside controllers, defines an "open architecture hardware and software platform" built on a Linux operating system ([Institute of Transportation Engineers, Advanced Transportation Controller standards](https://www.ite.org/technical-resources/standards/atc-controller/)).
- **Federal roadside software runs in standard containers.** FHWA's open-source CARMA Streets software is "an edge-computing unit" for intersections ([FHWA-HRT-21-107](https://www.fhwa.dot.gov/publications/research/operations/21107/21107.pdf)), and it uses Docker containers as its "primary deployment mechanism" ([CARMA Streets on GitHub](https://github.com/usdot-fhwa-stol/carma-streets)). Containers package software so it can run on many kinds of commercial computers.
- **Phones and vehicles are already sensors.** FHWA notes that "with the proliferation of smartphones," agencies can use vehicle probe, navigation app and connected car data to improve operations ([FHWA Innovator, Crowdsourced Data for Improved Operations and Safety](https://www.fhwa.dot.gov/innovation/innovator/issue96/page_02.html)).
- **Federal buying law prefers commercial products.** Federal agencies must, "to the maximum extent practicable," state requirements so that commercial products can meet them and buy commercial products where they fit ([41 U.S.C. 3307](https://uscode.house.gov/us/usc/t41/s3307/)). States are not bound by this law, but it is the same principle.

Vikasa's view: the deployable stack has four commercially available layers. The network carries the data: routers and switches, many of which can host small applications. Roadside and vehicle computers run an open operating system. Phones and connected vehicles act as sensors. Computers with AI accelerators handle heavier processing at hubs or centers. Vikasa's open-source collector is built to run on "a small Linux host inside the cabinet" ([vikasa-collector on GitHub](https://github.com/Vikasa2M/vikasa-collector)), not on special hardware. A state can choose its suppliers at each layer and change them later, because the data model stays the same.

Naming a type of hardware here does not mean any vendor endorses or partners with Vikasa.

## Keeping the data on the state's network

When roadway data stays on the agency's own network, the agency decides what leaves it. That matters for security, for privacy and for cost.

FHWA's security guide for traffic management centers already points in this direction. It recommends that agencies "strategically isolate critical infrastructure devices/systems, to limit risk exposure," and treats network separation as "a key strategy for isolating at-risk systems from core/enterprise systems" ([FHWA, Transportation Management Center Information Technology Security, Chapter 7](https://ops.fhwa.dot.gov/Publications/fhwahop19059/chap7.htm)).

This does not mean sealing the network off. Software updates, federal and regional data feeds, and traveler information all have to cross the boundary. The defensible design is state-owned fiber carrying a private government network, reachable only through a few guarded points that the state controls.

## What the states have asked for

In March 2026, the American Association of State Highway and Transportation Officials told USDOT that data interoperability is "a defining challenge." It asked that federated data sharing "rely on common, open standards and distributed APIs that allow each state to maintain its own data systems, with national discoverability, quality transparency, and standards conformance." It also asked for governance and security rules "that define ownership, security, and accountability" ([AASHTO comments to USDOT on a national transportation digital infrastructure strategy](https://transportation.org/policy/wp-content/uploads/sites/56/2026/03/AASHTO-Comments-to-OST-R-on-Digital-Infra-Strategy-2026-05-05-FINAL.pdf)).

That is the sovereignty model in the states' own words: each state keeps its own systems, and the shared standard is what connects them.

## Federal precedent

No federal law requires state transportation departments to keep their data on their own networks. But federal law and policy already set the pattern.

- **The SHARE IT Act (2024).** Congress decided that custom code paid for by the federal government belongs to the government. That includes the code's documentation and its "data models, schemas, metadata, architecture designs." Agencies must keep these in a repository that federal employees can reach, and contracts must secure rights for government-wide use, sharing and change ([Public Law 118-187](https://www.congress.gov/118/plaws/publ187/PLAW-118publ187.pdf)). The law applies to federal agencies, not to states. It requires sharing across government, not public release. For states it is a model: the government that pays for the system owns the system's description of the world.
- **Regional ITS architectures (since 2001).** Federal rules already require each region that uses federal funds for intelligent transportation systems to have a regional architecture. It must list "any agreements (existing or new) required for operations," the information exchanges between systems, and the standards that support interoperability ([23 CFR 940.9](https://www.ecfr.gov/current/title-23/chapter-I/subchapter-K/part-940/section-940.9)). States already write down who shares what with whom. Sovereignty asks them to make sure they own those exchanges, too.
- **USDOT's December 2026 request.** USDOT's request for information on an open-source data translation tool asks how solutions address "data ownership to ensure unencumbered federal and state use of translation artifacts and codebases" ([USDOT request for information, Federal Register, December 17, 2026](https://www.govinfo.gov/content/pkg/FR-2026-12-17/html/2026-25729.htm)). State use is named alongside federal use.

## Sovereignty and AI

The agency that owns the roadway data decides who can train AI on it, and on what terms. Contracts should say whether a vendor may use agency data to train its own models. See [Physical AI, Built With Us](physical-ai.md).

## How OpenITS fits

OpenITS is the shared language. Its data models are public under the Apache 2.0 license at [openits-models on GitHub](https://github.com/Vikasa2M/openits-models). A state can run OpenITS-based software on its own network and keep its own data. It can share only what it chooses, in a form other states and vendors already understand.

As Vikasa put it in [The Canonical Is Written](blog/2026-11-10-the-canonical-is-written.md): "Agencies govern their own data and share what they choose. Vendors compete on value."

## What a state can do now

These are Vikasa's suggestions, not legal advice.

1. Write contracts so the agency owns its roadway data and the data models, schemas and mappings built for it. The SHARE IT Act's list of components is a useful model.
2. Require that data be exportable in an open, documented format at any time, at no extra cost.
3. Say where the data lives. Make the agency's network the default, and require the agency's approval for anything that leaves it.
4. Record data-sharing agreements in the regional ITS architecture, as the federal rule already expects.
5. Specify hardware by function and performance, not by brand, so more than one supplier can compete.
6. Use the state's fiber and hubs for the shared data layer, not just to carry device traffic back to the traffic management center.

## What sovereignty does not solve

- **A private network is not automatically secure.** It still needs the controls FHWA's security guide describes.
- **Owning a network takes people.** Utah's statewide fiber team was four full-time employees and seven contracted staff ([FHWA case study on Utah](https://highways.dot.gov/media/195106)). Not every state has that capacity, and many local agencies do not have their own fiber. Fiber that is planned or under construction is not yet a working network.
- **Sovereignty is not isolation.** Data that never leaves the state cannot help a traveler crossing a state line. The point is that the state decides what to share.
- **Commercially available does not mean plug and play.** Each device still has to be configured, secured and maintained, and not every commercial device can host outside software.
- **Cloud services are not ruled out.** A state can use outside computing and still be sovereign, if the contract keeps ownership, access and exit in the state's hands.

## Related pages

- [One Road Event, Many Sources: Canon, Not Translation](canon-not-translation.md)
- [Why Open Source Matters for Roadway Data](why-open-source.md)
- [Physical AI, Built With Us: How AI Can Use Roadway Data](physical-ai.md)
