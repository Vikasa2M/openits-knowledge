---
title: "NODE Presentation Script"
deliverable: "n/a"
date: "2026-03-12"
source_file: "FINAL NODE preso script.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# NODE Presentation Script

> Source: FINAL NODE preso script.docx. Release status: Cleared for public sharing.

Thank you to the NODE working group for having me. I'm Michelle Maggiore, President of 2M Transformation Services. My presentation today has a plot twist, and I'm excited to share it.

Quick background: I'm a transportation engineer who has spent my entire career chasing better decisions through better data. Nine years in Silicon Valley at Cisco and IBM deploying edge and IoT solutions for smart cities, connectivity, and security. I watched some technologies take off while others failed. I learned what accelerates adoption and what stalls it. My goal today is to bring those lessons here and help us all move faster toward what works.

When FHWA issued the research topic on Digital Infrastructure Enablers, our proposal had two goals: assess edge computing's feasibility for real-time applications, and extend BIM for infrastructure data governance to streaming edge data.

Here's what we learned: edge computing is critical. Real-time safety, VRU protection, sub-second decisions—none of it works if you're backhauling everything to a data center.

And then we talked to people. Thirty vendor interviews. Practitioner workshops and interviews across Texas, Ohio, Georgia, Virginia, Nashville, Iowa, Nevada. They kept saying the same thing but different than what we expected: "Yes, we need edge. But our real problem is every device speaks a different language. Our data is locked in vendor silos. We spend months integrating the same devices over and over, and nothing scales."

That's when we realized: edge computing isn't just about where compute happens. It's about what happens to edge data. Data became the star, not instead of edge, but because of edge.

So today I'll show you how this research evolved from an edge computing study into something more powerful: a data governance roadmap that gives agencies a way out of vendor lock-in. You'll see the architecture we developed, why data interoperability is now foundational for everything we're trying to accomplish with NODE, RDI and even BIM/ digital twins, and how we're proving it works through a hands-on codefest happening next month.

We cataloged more than sixty use cases and talked to agencies and vendors across the country. They all said the same thing: every device is a silo. Data cannot flow between systems or be reused across applications.

That feedback drove us to develop an edge to cloud data architecture paired with a governance model that breaks down those silos.

Our upcoming codefest will take that architecture into the lab to prove shared schemas and adapters can actually accelerate integration.

And in general, our research surfaced four key findings.

**NEXT SLIDE**

**First: The state of the practice is lagging.** Transportation is solving 2026 problems with 2010 data architectures. Industries like banking and healthcare made this transition a decade ago—moving to real-time, API-first platforms. We're still treating data as a byproduct of devices rather than as the strategic asset it is.

**Second: Edge and cloud are converging.** What matters isn't *where* compute happens, but *how the actual data itself flows consistently* across all locations. A safety alert or signal state change should be described the same way whether it originates at the edge or in the cloud.

**Third: Data is the star, not devices.** We have heard associations frame conversations around "smarter signals" and "more pilots," or “deploy more,” but the device is just the data source. The value comes from what we do with the data after it leaves the device. Every use case we analyzed e.g. traffic optimization, safety, freight, asset management—depends on the same foundation: governed, interoperable, reusable data.

**Fourth: Data interoperability is the path forward.** Here's the “pot of gold” finding of this research: without a data governance foundation, we cannot deliver on RDI goals. NODE, BIM for Infrastructure, connected vehicles, digital twins, AND AI all assume clean, OR THEY SHOULD ASSUME CLEAN governed data flowing through a shared fabric. Without this foundation, these remain isolated pilots that can't scale.

Data interoperability isn't a nice-to-have. It's the foundation for everything else we're trying to accomplish.

Today's ITS architecture connects devices—signals talk to TMCs, cameras feed ATMS. Many physical connections exist. But **connected is not integrated.** Every sensor, every vendor requires custom integrations because devices speak different dialects. Point-to-point wiring is sort of rebuilt for every use case.

**The paradigm shift: Interoperable systems that connect data.** The future isn't about more sensors or more edge compute. It's about treating operational data as the strategic asset it is—governed through a shared fabric.

As such, we developed a Research Data Architecture. This architecture represents a fundamental shift—positioning data governance as the strategic foundation for all edge computing use cases.

We've organized nine layers into **three governance domains**:

**Field and Device Dokmain:** Where the physical world becomes digital. Sensors, controllers, LiDAR, connected vehicles generate data streams. This handles device onboarding, edge security, local filtering. At lower maturity, devices are added ad hoc. At higher maturity, agencies manage these as centralized, governable edge nodes.

**Data Plane—the heart of interoperability:** This is the data fabric that transforms vendor-specific signals into a shared language through:

- **Canonical schemas**—standard definitions that work across vendors

- **Shared APIs and messaging**—multiple applications consuming the same governed streams

- <span class="mark">**Schema contracts**—a single source of truth</span>

<span class="mark">Key terms: *Canonical* means "signal state" means the same thing from any vendor. *Data Fabric* orchestrates disparate sources into one unified network without physically consolidating everything</span>.

At lower maturity, each system has its own formats with point-to-point integrations. At higher maturity, agencies govern common schemas through machine-readable APIs—enabling application reuse across vendors and deployments.

**Application Domain:** Where governed data becomes intelligence—safety algorithms, signal optimization, digital twins, asset management. Applications consume reusable data products rather than building custom pipelines to raw feeds.

**Why this matters:** Stakeholder interviews revealed the barrier isn't lack of sensors—it's lack of data interoperability. By establishing a governed Data Plane, agencies break vendor lock-in. Canonical schemas act as "rules of the road"—new devices onboard by conforming to contracts, applications deploy once and scale across intersections and jurisdictions.

This isn't just technology—it's treating transportation data as a strategic public asset. Just as banking demanded interoperable cores and secure APIs, transportation must demand the same.

We've reached the point where more pilots, more sensors, more cloud projects won't move the needle unless we fix the data architecture itself.

Clean, governed, interoperable data is now the prerequisite for <span class="mark">scaling</span> safety, competing in a \$50B+ AI/IoT market, escaping vendor lock-in, and making digital twins actually work across the whole network rather than in one-off demonstrations.

**"How" We Get Started – its a Grassroots Lab, Not Top-Down Standards**

Our research codefest proves these concept. We've organized domain teams around traffic signals, VRU detection, freight and truck parking, connected vehicles, shared data services, and legacy ATMS. These teams meet weekly to line up real devices, agree on shared data formats, and publish open APIs.

The April 14-15 Codefest is the proof point: developers will "hack" interoperability in **days instead of months** using these shared schemas and adapters.

Then we package everything—published data formats, sample code, validation tools, governance recommendations, and a codefest playbook—so any DOT can replicate and scale this approach without reinventing integrations project by project.

Our experience so far with agencies, vendors, and developers in the lab suggests that this approach is both technically feasible and well received. Participants are responding very positively to having concrete schemas, adapters, and validation tools they can apply in real projects.

I would welcome the chance to continue this discussion with NODE, whether that is a deeper technical session, a review of the full deck and supporting memos, or exploring where this roadmap might align with your ongoing initiatives. Thank you.

Thank you again for the opportunity to share this work. What you have seen today is a condensed version of a larger body of research and technical material. The full presentation walks through the detailed use case catalog (which we are happy to provide separately), the edge to cloud architecture, the governance concepts behind the data plane, and the specific patterns we are testing in the upcoming codefest.

**ARC‑IT (National ITS Architecture)**

- The national ITS architecture focuses on services and interfaces: it tells agencies which centers and field devices should exchange information and which communications standards they can use, but it does not say how to design databases, data models, or analytics platforms.

- 

- Because of that, each vendor system or center usually keeps its own database and its own way of structuring data. Agencies can follow the ITS architecture and still end up with several disconnected data sets that are hard to combine or analyze together.

- 

- Traditional standards like NTCIP make this worse because they bundle together both the message format (how the data are structured) and the communications method (how messages are transported). NTCIP was designed decades ago for low‑bandwidth, point‑to‑point polling of controllers, not for modern streaming data and shared data platforms, so it tends to lock agencies into older data models and transport patterns.

- 

- The Edge Data Architecture Addendum fills these gaps by defining a shared “data plane” and common schemas that sit above any one product, protocol, or database. It decouples data structure from transport: devices and systems can still speak NTCIP or other protocols at the edge if needed, but once data land in the data plane they are translated into modern, consistent schemas and exposed through APIs and streams.

- 

- This approach lets agencies keep using existing field protocols where they make sense, choose whatever databases or tools they prefer behind the scenes, and still get integrated, reusable data for analytics and new applications.

More on ArcIT

- Defines ITS services, system types (centers, field devices, vehicles), and the information flows and standards that can connect them.

- Focuses on “who talks to whom” and “which standards can be used” for each interface.

- Is technology‑ and vendor‑neutral; it does not specify how agencies design databases, data models, platforms, or data governance.

- Leaves each center or vendor system to manage its own schemas, storage, quality rules, and access controls.

- Agencies can be fully ARC‑IT‑compliant and still end up with fragmented, non‑integrated data sets scattered across multiple systems.

**Edge Data Architecture Addendum**

- Provides an implementation‑oriented design for a shared edge‑to‑cloud data platform, with explicit layers from field devices through a common data plane into applications.

- Requires that signal, VRU, CV, video, BIM, and other data first land in a shared data plane where they are normalized into canonical event schemas and enriched with standard metadata.

- Bakes in governance: quality checks, security, access control, and lineage are enforced once in the shared data plane instead of being re‑implemented in every system.

- Exposes governed data through common APIs and event streams so new applications plug into the fabric rather than building custom one‑off integrations.

**Why the Addendum Is Needed (on top of ARC‑IT)**

- ARC‑IT alone does not tell agencies how to avoid creating new data silos every time they add a system or vendor; it describes interfaces, not a shared data platform.

- Without the Addendum, agencies can exchange messages using standards but still store and manage data in incompatible ways, making cross‑cutting analytics and reuse difficult.

- The Addendum gives agencies a concrete blueprint for turning many ARC‑IT‑style point‑to‑point interfaces into a single, governed, reusable data fabric that supports integration, analytics, and innovation over time.

> **DEFINITIONS**

- **Canonical schemas**  
  A canonical schema is a single, agreed‑upon template for a type of data.  
  Example: one standard “signal event” template that says exactly which fields are required (time, location, phase, detector state, etc.) and how they are named and formatted, so every system describes signal events the same way.  
  The goal is “define it once, use it everywhere” instead of each vendor or system inventing its own data format.

- **Data fabric**  
  A data fabric is the shared plumbing that lets data move and be reused across many systems without copying it into one big database.  
  In our context, it is the combination of streaming tools, storage, metadata, and APIs that makes agency data—signals, VRUs, CV, video, BIM—discoverable, trustworthy, and easy for applications to plug into.  
  You can think of it as the agency’s “data utility grid” that any approved application can connect to, rather than wiring a new point‑to‑point integration every time.

- **Data plane (shared data layer)**  
  The data plane is the part of the architecture where data from devices and systems actually land, are cleaned up, standardized, and secured.  
  It is where canonical schemas live, where we attach metadata like asset IDs and location, and where we enforce quality checks and access control before applications see the data.

- **Governed data / data governance**  
  Governed data means there are clear rules for who owns the data, who can use it, how good it needs to be, and how long it is kept.  
  Governance is the process and tooling that enforce those rules—approvals, roles, quality checks, audits—so that data can be trusted and reused.

- **APIs (application programming interfaces)**  
  An API is a documented doorway that software uses to ask another system for data or send it data in a predictable way.  
  In this work, APIs are the standard way applications plug into the shared data plane instead of reaching directly into each vendor’s database.

- **Digitization,** in our work, means that roadway devices and systems stop just producing occasional reports for people and instead continuously send structured, machine‑readable messages that other systems can subscribe to and act on in real time. A loop detector, camera, or connected vehicle is “digital” to the extent it is constantly turning what happens on the road into clear data events and can also receive structured commands in return, all through documented interfaces rather than custom one‑off integrations.

- Roadway Digital Infrastructure is what you get when that continuous digitization is wrapped in a governed edge‑to‑cloud architecture: a shared data plane, common data definitions, messaging, storage, and rules for quality, security, and access so roadway data is treated as a core public asset instead of being trapped inside individual systems or vendor platforms. We say RDI requires this kind of architecture because without a governed data fabric and data plane, agencies can deploy sensors, controllers, and cloud tools, but they stay stuck with fragmented data, one‑off integrations, and limited ability to reuse information across safety, mobility, planning, freight, asset management, BIM, digital twins, and AI.

-
