---
title: "One Road Event, Many Sources: Canon, Not Translation"
author: Vikasa
date: 2026-12-18
release_status: draft-for-review
type: position
---

# One Road Event, Many Sources: Canon, Not Translation

This is Vikasa's position, not a finding of the FHWA research. Facts in it are linked to their sources. Statements about what OpenITS and Vikasa software do today are linked to the public code. This page was drafted with AI assistance and reviewed by Vikasa.

## What USDOT asked for

In December 2026, USDOT's research office asked industry how to build an open-source "data translation tool." The tool would let state traffic management centers, state data systems and authorized third parties "share near real time transportation data without relying on restrictive, proprietary software." It would also support in-vehicle alerts about work zones and lane closures ([USDOT request for information, Federal Register, December 17, 2026](https://www.govinfo.gov/content/pkg/FR-2026-12-17/html/2026-25729.htm)).

The request names the problem clearly: "Each new connection often requires custom interpretation of local profiles, enumerations, operational rules, and legacy system behaviors." It wants a tool that can "reduce integration effort while keeping production exchanges deterministic, reviewable, and grounded in standards." It also asks how states can share data "without connecting to a centralized repository, database, or portal" ([USDOT request for information](https://www.govinfo.gov/content/pkg/FR-2026-12-17/html/2026-25729.htm)).

Responses are due February 1, 2027, through [Regulations.gov docket DOT-OST-2026-5050](https://www.regulations.gov/document/DOT-OST-2026-5050-0001).

## Translation versus canon

USDOT calls it a translation layer. Vikasa's view is that the better answer is a canon: one shared description of the road that every system writes to once.

- **Translation** connects systems in pairs. Every new partner needs a new mapping, and every mapping has to be kept up as both sides change. With 10 systems, connecting each pair takes up to 45 mappings. With 50 systems it takes up to 1,225.
- **Canon** connects each system once, to the shared model. With 10 systems that is 10 connections. With 50 it is 50. After that, any system can read any other's data, because they all describe the road the same way.

The OpenITS project describes it this way: "With a shared model, each system is translated to OpenITS once" ([openits-models on GitHub](https://github.com/Vikasa2M/openits-models)). That is the difference. Translation is never finished. Canon is a one-time step at the source.

A canon is not a central database. Each agency keeps its data on its own systems and shares what it chooses, as USDOT's request asks. See [Data Sovereignty: Keeping Roadway Data in State Hands](data-sovereignty.md).

## How a system joins the canon

There are two ways a device or system starts speaking OpenITS.

1. **An adapter at the edge.** Vikasa's open-source collector runs on a small computer in the roadside cabinet. Adapters read each device in the language it already speaks, and the collector publishes the results as OpenITS events. Three adapters ship today: a signal controller and a message sign using the national device standard, and a set of reversible-lane gates ([vikasa-collector on GitHub](https://github.com/Vikasa2M/vikasa-collector)). For a supported device, joining is a setup step, not an integration project. A new type of device needs one new adapter, written once and shared by everyone who uses that device.
2. **Native support from the vendor.** A vendor can build OpenITS into its product, or run a small companion process next to its existing software. OpenITS's vendor guide describes the second path as "zero firmware change" ([OpenITS vendor implementation guide](https://github.com/Vikasa2M/openits-models/blob/main/docs/10-vendor-implementation.md)).

The collector is meant to be temporary. Its design record says the expected end state is that "vendors emit openits-models natively" and the collector is no longer needed ([collector design decision 0016](https://github.com/Vikasa2M/vikasa-collector/blob/main/docs/adr/0016-collector-as-transitional-shim.md)). On the wire, a device that goes through an adapter and a device that speaks OpenITS natively look the same.

## One road event, many sources

A single crash can show up in a camera feed, a detector, a message sign, a 511 report and an opted-in phone. Today, each of those systems reports it in its own way, and someone has to work out that they are the same event.

OpenITS gives every event an ID computed from the event itself, not assigned by whoever reported it. Two systems watching the same device produce the same ID without coordinating, and a device that restarts and resends an event produces the same ID again ([OpenITS event ID specification](https://github.com/Vikasa2M/openits-models/blob/main/docs/ce-id-spec.md)). That ends a common problem: one event counted twice because two systems saw it.

**What is built and what is next:**

- **Built:** one ID for one event from one device, no matter how many systems relay it.
- **Next:** matching reports of the same event from different sources, such as a sensor and a phone. The ID includes the device that observed the event, so different sources get different IDs today. Matching them is a layer above the IDs. A shared model makes that layer possible, because every source describes the event with the same fields, but it is not built yet.

## USDOT's questions, answered with a canon

| What USDOT asks | The canon approach | Status |
| --- | --- | --- |
| Share data "without connecting to a centralized repository" | Each agency publishes to its own system. Partners subscribe to what is shared. | Designed and in the reference software |
| Represent agency-specific fields, extensions and local rules (A.1) | OpenITS has a four-tier extension model, so vendors and agencies can add fields without breaking the core ([OpenITS extension model](https://github.com/Vikasa2M/openits-models/blob/main/docs/06-extension-model.md)) | Designed |
| Record each artifact's source, version and approval status (A.2) and store versioned mappings (C.3) | Dated schema snapshots in a public registry, versioned releases, and adapters tested against recorded device output | Built |
| Work with national standards such as the Traffic Management Data Dictionary and SAE J2735 (A.3) | OpenITS sits above the device standards and aligns with them, without replacing them. A bridge to the traffic management center data dictionary is expected to live outside the core ([OpenITS standards alignment](https://github.com/Vikasa2M/openits-models/blob/main/docs/05-standards-alignment.md)) | Partly built |
| Use AI to build the translation tools, or to translate live (B.3) | Use AI to help write adapters once, then run them as fixed, tested code. Do not translate live. | Vikasa's position |
| Connect traffic management systems that are not reachable from the internet (B.6) | The adapter runs inside the agency's network and sends out only what the agency shares, through a guarded point | Designed |
| Reconcile duplicate and conflicting alerts (B.8) | Shared event IDs remove duplicates from one source. Matching across sources is the next layer. | Partly built |
| Open licensing and "unencumbered federal and state use" (C.4) | OpenITS and the Vikasa collector are Apache 2.0. See [Why Open Source Matters for Roadway Data](why-open-source.md). | Built |

## Where AI fits

USDOT asks whether AI should build the translation tools or do the translation live. Vikasa's view: build, then review, then run fixed code.

Live AI translation can guess. USDOT itself asks whether an AI translator can bridge different levels of detail "without hallucinating gaps." A canon avoids the question: AI can help an engineer write an adapter faster, the adapter is tested against real device output, and then it runs the same way every time. That matches the request's own goal of exchanges that are "deterministic, reviewable, and grounded in standards" ([USDOT request for information](https://www.govinfo.gov/content/pkg/FR-2026-12-17/html/2026-25729.htm)).

The Vikasa collector already includes written instructions that AI coding assistants follow when adding a new vendor adapter, along with the testing bar each adapter must pass ([vikasa-collector on GitHub](https://github.com/Vikasa2M/vikasa-collector)). See [Physical AI, Built With Us](physical-ai.md).

## What canon does not solve

- **There is still a first mapping.** Each new type of device needs an adapter, or vendor support, before it joins. The difference is that it happens once.
- **Not every device type is covered yet.** Cameras, traffic sensors and video detection are modeled but do not have adapters yet ([vikasa-collector on GitHub](https://github.com/Vikasa2M/vikasa-collector)).
- **Matching across sources is not built.** It is the next layer, as described above.
- **A canon needs governance.** Agencies have to agree on versions, testing and how the model changes. OpenITS's design gives operators majority weight on changes to the model ([OpenITS standards alignment](https://github.com/Vikasa2M/openits-models/blob/main/docs/05-standards-alignment.md)).

## Related pages

- [How OpenITS Relates to NTCIP and Other Standards](openits-and-existing-standards.md)
- [Data Sovereignty: Keeping Roadway Data in State Hands](data-sovereignty.md)
- [Why Open Source Matters for Roadway Data](why-open-source.md)
- [Physical AI, Built With Us: How AI Can Use Roadway Data](physical-ai.md)
- [The Canonical Is Written](blog/2026-11-10-the-canonical-is-written.md)
