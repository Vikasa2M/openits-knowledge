---
title: "The Open Road Ahead: Vikasa.io and the Case for an American Transportation Data Fabric (white paper)"
author: Michelle Maggiore, Founder, Vikasa.io
date: 2026-08-06
source: https://vikasa.io/blog-posts/the-open-road-ahead
release_status: published
---

The Open Road Ahead
Vikasa.io and the Case for an American Transportation Data Fabric
A Strategic White Paper on Open-Source Interoperability, Institutional Reform, and the
Prerequisites for AV/EV Leadership
By Michelle Maggiore, Founder, Vikasa.io
August 2026
Executive Summary
America's roadways generate more operational data every second than at any point in history — from
signal controllers and roadside sensors to connected vehicles and freight telematics. Yet the overwhelming
majority of that data remains locked inside proprietary, vendor-specific systems that cannot speak to one
another. The result is a national paradox: unprecedented instrumentation of the physical roadway, paired
with chronic data fragmentation that slows safety response, inflates procurement costs, and stalls the
deployment of automated and electric vehicle technologies at scale.
This white paper presents the business and policy thesis behind Vikasa.io, an open-source transportation
data fabric designed to free roadway data from closed systems and let it flow as shared, standards-aligned
streams that agencies, vendors, and developers can build on together. Vikasa's architecture — an
interoperability layer built on the open OpenITS vocabulary, a NATS/JetStream telemetry backbone, and
a GitOps-managed security and identity layer — is engineered specifically to solve the interoperability
deficit that has quietly become the single largest structural barrier to American leadership in automated
vehicles (AVs), electric vehicle (EV) infrastructure, and connected-vehicle (V2X) safety systems.
The paper argues four things:
1. Open data infrastructure is not a nice-to-have; it is a prerequisite. Automated and electric
vehicles cannot scale nationally on a patchwork of proprietary, agency-by-agency data silos any more
than the internet could have scaled on incompatible private networks.
2. The economics favor openness. Precedent from open transportation data standards — most
notably the General Transit Feed Specification (GTFS) — and independent economic analysis of open
data show that shared, standards-based data consistently outperforms closed, proprietary alternatives
on cost, innovation velocity, and public value (McKinsey Global Institute; Beyond Transparency: The
GTFS Story).
3. Federal policy is already moving this direction — but infrastructure has not caught up. The
National ITS Architecture's vendor-neutral standards program (USDOT ITS JPO) has, for three
decades, pointed toward the same conclusion: interoperability must be engineered in, not bolted on.
Vikasa is the missing implementation layer that turns that policy intent into operational reality.
4. Institutional reform, not just technology, is the binding constraint. The shift from proprietary
systems to shared streams requires new procurement language, new governance models, and a
The Open Road Ahead 1 Vikasa.io

redefinition of what agencies own versus what they license — reforms this paper outlines in detail.
We close with a phased roadmap for agency adoption and a governance model designed to keep the core
of Vikasa open, agencies in control of their own data, and vendors competing on value rather than on
lock-in.
I. The Interoperability Deficit: America's Transportation Data
Crisis
Every signal cabinet, roadside sensor, connected-vehicle roadside unit, and traffic management system
deployed across the United States produces data. Almost none of it is designed to be reused. Decades of
procurement practice have optimized for vendor-specific, single-purpose systems: a signal vendor's data
lives in the signal vendor's format, a camera vendor's video lives in the camera vendor's platform, and a
connected-vehicle pilot's telemetry lives wherever the pilot's integrator happened to put it. When contracts
end, so does institutional access to the data those systems generated — even though the public paid for
the sensors, the collection, and the years of operational history.
This is the structural condition Vikasa calls the cost of first: roadway data has already been paid for once,
by the public, through capital and operating budgets. Recreating it, re-licensing it, or re-integrating it every
time a new application or vendor enters the picture is a second, third, and fourth cost layered on top of a
public asset that should only need to be captured once and reused indefinitely.
The consequences compound across every layer of the system:
- Safety response is slower than it should be. Pedestrian, cyclist, and worker-safety applications
that depend on low-latency signal and sensor data cannot be deployed system-wide when every
corridor uses a different proprietary interface.
- Procurement costs escalate. Agencies pay repeatedly for point-to-point integrations between
systems that, in a standards-based world, would already speak a common language.
- Innovation is rationed to whoever holds the contract. Developers, researchers, and smaller
vendors cannot build reusable safety, mobility, or digital-twin applications without renegotiating access
system by system, agency by agency.
- Connected- and automated-vehicle deployment stalls at the pilot stage. AV and V2X systems
need consistent, trustworthy, real-time roadway data across jurisdictions to move beyond isolated
corridors — and that consistency does not exist today.
Federal policy has recognized parts of this problem for years. The USDOT Intelligent Transportation
Systems Joint Program Office maintains the Architecture Reference for Cooperative and Intelligent
Transportation (ARC-IT) specifically to provide "a common framework for planning, defining, and
integrating ITS" and to guide investment in voluntary, consensus-based, open standards so that ITS
deployments achieve "expanded impact on the user base regardless of device or solution vendor"
(USDOT ITS JPO). That is the right policy instinct. What has been missing is the operational layer that
actually implements it at the pace modern data volumes demand — an open, production-grade data fabric
rather than a reference document. That is the gap Vikasa is built to close.
The Open Road Ahead 2 Vikasa.io

II. Vikasa.io: An Essential Open-Source Data Fabric
Vikasa (from the Sanskrit vikasa, "expansion, unfolding, growth") is an open-source, API-first data fabric
that normalizes signals, sensors, connected-vehicle feeds, and legacy proprietary systems into shared,
standards-aligned schemas and event streams. Rather than replacing the systems agencies already own,
Vikasa sits alongside them as an interoperability gateway: it gathers the signals, translates them into a
shared language, and lets any number of downstream applications — dashboards, analytics, safety
systems, digital twins — consume the same trusted data without agencies or vendors rebuilding the same
integration over and over.
Vikasa's stated design principles are direct and load-bearing for the business thesis:
- Open by Design — agencies keep control of their own data.
- Built for Interoperability — vendors plug into shared models instead of one-off integrations.
- Ready for Real Use — from day-to-day signal operations to digital twins, not a research prototype.
At the center of the fabric is OpenITS, an open, vendor-neutral vocabulary and shared
telemetry-and-control model for the road network — conceived in the same spirit as OpenConfig's role in
standardizing network device management. Where proprietary systems each define their own private
schema for what a signal phase, a detector call, or a vehicle trajectory means, OpenITS gives every
participant — agency, vendor, developer, or researcher — a common definition to build against, hosted
openly at `open-its.org`.
Vikasa's core value proposition rests on five outcomes stated directly in its product design: open
infrastructure stays open, applications stay innovative, agencies keep control, vendors get a bigger
addressable market, and streets get measurably smarter. This is not a zero-sum reallocation of value away
from vendors — it is a reframing of where vendors compete: on the quality, reliability, and sophistication of
what they build on top of a shared foundation, rather than on how effectively they can lock an agency into
their platform.
III. Technical Architecture: How the Fabric Works
Vikasa's architecture is organized into six functional layers. None of these layers requires an agency to rip
out and replace existing infrastructure investment — each is designed to sit alongside legacy systems and
progressively absorb more of the agency's data estate as trust and value are established.
Layer Function Core components
1. Source & Signal Layer Ingests data at the point of generation Roadway devices, sensors, signal
controllers, connected-vehicle feeds,
existing agency systems
The Open Road Ahead 3 Vikasa.io

Layer Function Core components
2. Shared-Language & Modeling Translates vendor-specific formats into OpenITS canonical schemas; a
Layer a common vocabulary vendor-neutral telemetry-and-control
model for the road network
3. Event-Stream & Transport Layer Moves normalized data in real time to NATS/JetStream messaging backbone;
any authorized consumer clusters, streams, and accounts
provisioned per agency or partnership
4. Security & Identity Layer Establishes trust between every Mutual TLS (mTLS), JWT and
participant on the fabric nkey-based identity, PKI-managed
certificates
5. Infrastructure-Management Layer Provisions, secures, and operates the `vikasa-infra`, managed end-to-end
backbone as code through GitOps for auditability and
repeatability
6. Application & Consumption Layer Where public value is realized Traffic operations dashboards, safety
applications, freight and parking visibility
tools, planning and digital-twin
platforms, asset-management systems
Three architectural choices are worth highlighting for a policy and agency audience specifically:
Integrate once, reuse everywhere. Because the shared-language layer normalizes data into OpenITS
models before it ever reaches an application, every new consumer of the data — a new safety application,
a new analytics dashboard, a new research partner — plugs into the same interface. Agencies stop paying
for the same integration in five different forms for five different vendors.
Agencies keep the keys. The security and identity layer is built so that data-sharing permissions are
explicit, auditable, and revocable at the account and stream level. Vikasa's governance principle —
"agencies should be able to govern their own data" — is not just a value statement; it is implemented
directly in how NATS/JetStream accounts, mTLS certificates, and JWT/nkey identities are provisioned per
participant. Openness of the fabric does not mean loss of control over an agency's own data.
Infrastructure as governed code. By managing clusters, streams, accounts, and secrets through GitOps,
every change to the fabric's configuration is versioned, reviewable, and attributable — a level of auditability
that proprietary, vendor-managed platforms rarely expose to the agencies that depend on them.
This architecture directly answers the two questions every agency technology leader eventually asks about
open-source infrastructure: Who is accountable for it running reliably? and What happens to my control
over my own data? The answer to both is engineered into the identity, security, and
infrastructure-management layers rather than left to policy promises alone.
IV. Open Data as the Prerequisite for AV/EV Leadership
American transportation leadership over the next decade will be decided less by any single vehicle
technology than by whether the underlying data infrastructure can support automated and electrified
vehicles operating consistently across jurisdictions. On this point, current federal direction and Vikasa's
business thesis converge directly.
The Open Road Ahead 4 Vikasa.io

Automated vehicles need one data reality, not fifty
In April 2025, U.S. Secretary of Transportation Sean P. Duffy unveiled NHTSA's new Automated Vehicle
Framework, oriented toward greater national consistency in how automated vehicles are regulated across
jurisdictions (USDOT). That framework builds on a lineage of federal AV policy — from the 2016 Federal
Automated Vehicles Policy through AV 3.0 and AV 4.0 — whose stated goals include promoting
collaboration and transparency, modernizing the regulatory environment, and preparing the transportation
system itself for automation (USDOT Automated Vehicles Activities).
A single national regulatory standard is necessary but not sufficient. Automated vehicles operate on
physical roads whose signal timing, incident data, work-zone status, and sensor telemetry are still
fragmented across thousands of individually procured, proprietary agency systems. Regulatory
harmonization cannot, by itself, harmonize the roadway data an AV needs to perceive and respond to
real-world conditions consistently between a highway in Georgia and an arterial in Texas. That
harmonization has to happen at the data layer — which is precisely the layer Vikasa and OpenITS are built
to standardize. A single national AV standard without a single interoperable roadway data layer is a
regulatory framework without a substrate to run on.
Connected-vehicle safety cannot afford data inefficiency
The connected-vehicle stack has already lived through one hard lesson about the cost of inefficiency and
fragmentation. In November 2020, the FCC reallocated the 5.9 GHz Safety Spectrum that had been
reserved for transportation since 1999, assigning the lower 45 MHz to unlicensed Wi-Fi use and leaving
only the upper 30 MHz — well under half the original allocation — for cellular V2X (C-V2X) safety
communications (SAE International). USDOT formally objected, arguing the full 75 MHz should remain
available for vehicle-to-everything communications and that 30 MHz was inadequate. The Department lost
that argument in large part because the transportation sector had spent two decades underutilizing the
spectrum it was allocated — few automakers had deployed the DSRC systems the spectrum was originally
reserved for, and momentum had shifted to C-V2X only after the fact.
The lesson for data infrastructure is direct: spectrum and bandwidth for connected-vehicle safety data
are scarcer and more contested than they have ever been, which makes every byte of that shared
channel more valuable — and makes standards-based, non-redundant data movement a safety
imperative, not a convenience. A fabric built on efficient event-stream transport (NATS/JetStream) and
canonical, non-duplicative schemas (OpenITS) is the difference between a constrained spectrum
allocation that works and one that chokes on redundant, vendor-specific traffic.
The composite argument is straightforward: AV policy is already moving toward greater national
consistency; V2X policy has already learned that fragmented, inefficient data use squanders
scarce shared resources. Vikasa is the roadway-data layer that makes either goal achievable in
practice — applied to the everyday, urgent problem of signals, sensors, and connected-vehicle
telemetry.
V. The Economic Case for Open Transportation Data
The Open Road Ahead 5 Vikasa.io

Skeptics of open data initiatives in the public sector typically raise one of two objections: that opening data
destroys the revenue agencies could otherwise capture by licensing it, or that building open infrastructure
costs more than it saves. Both objections are answered directly by precedent.
The macro case
McKinsey Global Institute's landmark analysis of open data found more than $3 trillion in economic
value could be generated annually worldwide through enhanced use of open, machine-readable, freely
accessible "liquid" data across seven sectors — one of which is transportation directly (McKinsey). That
value accrues in three consistent ways: better decision-making, new products and services built on top of
the data, and improved public accountability. Every one of those three value channels maps directly onto a
stated Vikasa use case — traffic operations decision-making, third-party safety and mobility applications,
and transparent, auditable data governance.
The transportation-specific precedent: GTFS
The single most instructive case study for Vikasa's thesis is the General Transit Feed Specification. In
2005, Portland's TriMet agency partnered informally with a small Google engineering team to export its
schedule data into a simple, open, CSV-based format — deliberately choosing a low-barrier format so that
even small, under-resourced agencies could participate (Beyond Transparency: The GTFS Story). TriMet
incurred essentially no direct project cost beyond staff time; the export script itself took under an hour to
write because the agency's data was already centralized. Within a year, transit agencies in fourteen
additional U.S. cities and internationally in Japan had adopted the format. By 2013, Google Transit had
launched using the standard in hundreds of cities worldwide, and the openly published data had spawned
hundreds of third-party applications that no single government IT department could ever have built or
maintained with the same speed and creativity.
Two details from the GTFS story are directly relevant to Vikasa's design choices:
1. Neutrality had to be engineered, not assumed. The standard was originally called the Google
Transit Feed Specification, and that name alone generated resistance from vendors, competing
standards bodies, and agencies worried about being seen as handing their data to one corporate
partner. Renaming it the General Transit Feed Specification — deliberately severing the standard's
identity from any single company's brand — is credited with unlocking the broad, vendor-neutral
adoption that followed. This is precisely why OpenITS is structured as an independently branded,
vendor-neutral vocabulary rather than a Vikasa-proprietary schema: an open standard's credibility
depends on it belonging to no single commercial entity, Vikasa included.
2. The return on investment outweighed any licensing revenue agencies gave up. Early
discussion at TriMet considered charging fees for the data. Agencies concluded — and the subsequent
decade of adoption confirmed — that the economic return from enabling an ecosystem of external
developers vastly exceeded whatever licensing fees could have been collected, while also eliminating
the unstable, inaccurate practice of third parties screen-scraping agency websites for the same data.
The application to Vikasa
The direct analogy is not incidental — it is the model. Just as GTFS turned static transit schedules from a
locked, agency-by-agency asset into a shared foundation that an entire application ecosystem was built on
top of, Vikasa is designed to do the same for the much larger, much higher-stakes category of real-time
The Open Road Ahead 6 Vikasa.io

roadway signals, sensors, and connected-vehicle telemetry. The economic mechanism is identical: an
agency's marginal cost to open a data stream it already collects is small; the ecosystem value created
downstream — in safety applications, freight visibility tools, digital twins, and AV/EV-supporting
infrastructure — is large; and the "cost of first" (data already paid for once by the public) is never repaid a
second, third, or fourth time through redundant proprietary integrations.
VI. Institutional Reform: From Proprietary Systems to Shared
Standards
Technology alone does not shift an agency's data posture. The transition from proprietary, vendor-locked
systems to shared, standards-aligned streams requires deliberate institutional reform across four
dimensions.
1. Procurement language must require interoperability, not merely permit it
Federal funding conditions have proven to be one of the most reliable levers for interoperability at scale in
other infrastructure domains. Agencies and their federal funding partners should adopt equivalent
language for signal, sensor, and connected-vehicle procurements: any system purchased with public funds
must expose its data through open, documented interfaces aligned to OpenITS (or an equivalent
vendor-neutral standard) as a contractual condition of sale — not as an optional add-on negotiated after
the fact.
2. Data ownership and licensing terms must be renegotiated at the contract
level
The "cost of first" problem persists because standard technology contracts routinely leave data ownership
ambiguous or default to the vendor. Institutional reform means agencies explicitly asserting, in every new
and renewed contract, that operational data generated by publicly funded infrastructure is a public asset
the agency owns outright and can route through an open fabric such as Vikasa — with the vendor's
platform treated as one consumer of that data rather than its sole custodian.
3. Governance structures must separate "who builds the standard" from "who
sells on top of it"
The GTFS case shows precisely why this separation matters: an open standard perceived as belonging to
one commercial actor loses credibility with the broader ecosystem, no matter how good the technology is.
Vikasa's own governance model is explicitly structured around this principle — an open project with formal
governance and clear stewardship, designed to protect the openness of the core, clarify how decisions are
made, and create a trusted structure for agencies, vendors, and contributors alike. Institutional reform
inside agencies means recognizing and rewarding this separation when evaluating vendors: a vendor that
builds on an open standard it does not control should be viewed more favorably in procurement scoring
than a vendor asking an agency to adopt its private standard.
4. Workforce and organizational structures must shift from "systems
operators" to "data stewards"
The Open Road Ahead 7 Vikasa.io

Agencies have historically organized IT and ITS staff around individual vendor systems — the signal
system team, the camera system team, the CAD/AVL team. A shared data fabric requires a
complementary function: staff responsible for the agency's data as an asset class in its own right,
independent of which vendor system originally produced it. This is a governance and staffing reform as
much as a technical one, and it is the reform most often underestimated in transportation technology
modernization efforts.
VII. Roadmap for Agency Adoption
Vikasa's adoption path is designed to minimize the risk any single agency takes at any single step,
following the same "alongside, not instead of" principle embedded in the technical architecture.
| Phase | Timeframe | Agency actions | Vikasa/ecosystem actions |     |
| ----- | --------- | -------------- | ------------------------ | --- |
Phase 1 — Assess & Pilot 0–6 months Inventory existing signal, Deploy `vikasa-infra` and a
|     |     | sensor, and                | NATS/JetStream instance       |     |
| --- | --- | -------------------------- | ----------------------------- | --- |
|     |     | connected-vehicle data     | scoped to the pilot corridor; |     |
|     |     | sources and current        | map pilot data sources into   |     |
|     |     | contractual data-ownership | OpenITS schemas               |     |
terms; select one corridor or
use case (e.g., signal
operations or a safety
application) for a pilot
Phase 2 — Prove Value 6–18 months Run the pilot application Publish pilot results and open
|     |     | (traffic operations dashboard,  | schemas for community and |     |
| --- | --- | ------------------------------- | ------------------------- | --- |
|     |     | safety alerting, or freight     | vendor review; expand     |     |
|     |     | visibility) against live fabric | adapter coverage to       |     |
|     |     | data; measure                   | additional device types   |     |
integration-time and cost
savings versus prior
point-to-point approach
Phase 3 — Institutionalize 18–36 months Update procurement Expand governance
|     |     | language to require        | participation to include the |     |
| --- | --- | -------------------------- | ---------------------------- | --- |
|     |     | OpenITS-aligned interfaces | agency as a formal           |     |
|     |     | for new and renewed        | stakeholder; publish         |     |
|     |     | contracts; formalize       | reference adapters for       |     |
|     |     | data-ownership terms in    | common legacy systems        |     |
agency policy; stand up an
internal data-stewardship
function
Phase 4 — Scale Across 3–5 years Extend the fabric from the Support multi-agency
the Network pilot corridor to the full federation of streams;
|     |     | signal/sensor/CV network;      | contribute agency-specific  |     |
| --- | --- | ------------------------------ | --------------------------- | --- |
|     |     | connect agency data streams    | schema extensions back into |     |
|     |     | to regional and state partners | the open OpenITS standard   |     |
over shared, governed
channels
| The Open Road Ahead |     | 8   |     | Vikasa.io |
| ------------------- | --- | --- | --- | --------- |

Phase Timeframe Agency actions Vikasa/ecosystem actions
Phase 5 — Regional & 5+ years Participate in Mature governance into a
National Interoperability cross-jurisdictional data durable, multi-stakeholder
sharing for AV corridor steward of the OpenITS
readiness and V2X standard, analogous to the
deployment, consistent with role ARC-IT and GTFS's
national AV framework goals community played in their
respective domains
Two adoption principles cut across every phase:
- Start with a use case, not a mandate. Every successful open transportation data standard — GTFS
included — began as a solution to one agency's concrete operational problem, not a top-down
data-sharing directive. Vikasa's pilot phase is deliberately scoped the same way.
- Never require an agency to give up control to gain interoperability. At every phase, the agency
retains the ability to revoke access, audit usage, and set the terms of what leaves its own security
boundary — because the identity and security layer of the architecture is built to enforce exactly that
from day one.
VIII. Governance and Stewardship
Vikasa's long-term credibility as the shared data fabric for American roadway infrastructure depends on
governance that is open in spirit and grounded in structure — formal enough to give agencies and vendors
confidence to build on it, and open enough that no single company, including Vikasa's own commercial
partners, can capture the standard for private advantage.
The governance model rests on three durable commitments:
1. The open core stays open. Apache-style open licensing governs the right to use and modify the
OpenITS schemas and Vikasa's reference implementation; no participant, including Vikasa's
commercial affiliates, can revoke that right retroactively.
2. Commercial activity happens around the core, not inside it. Consistent with how the
open-source ecosystem broadly monetizes shared standards, value capture for Vikasa's commercial
partners comes from services, integration, and product layers built on top of the open fabric — not from
controlling access to the standard itself. This mirrors the lesson of GTFS's rebrand from a single
company's namesake to a general, ownerless standard.
3. Agencies are structural stakeholders in governance, not just downstream users. Because
agencies are the ones taking on adoption risk and providing the deployment scale that gives the
standard real-world credibility, governance is designed to give agency, vendor, and developer voices
formal standing in how the standard evolves — the same three-way credibility structure that made
GTFS's growth self-sustaining once early adopter agencies began recruiting the next wave
themselves.
The Open Road Ahead 9 Vikasa.io

IX. Conclusion: The Prerequisite, Not the Add-On
American transportation policy has, piece by piece, already been moving toward the conclusion this paper
makes explicit: greater national consistency in AV deployment requires more than a regulatory rulebook;
V2X safety cannot afford wasted bandwidth on redundant proprietary traffic; and open, vendor-neutral
interoperability is achievable without surrendering local control. What has been missing is the connective
layer that turns those separate policy conclusions into one coherent, operational reality for the signals,
sensors, and connected-vehicle data that every AV, every V2X deployment, and every smart corridor
ultimately depends on.
Vikasa.io is built to be that layer: an open-source data fabric that treats roadway data as the public asset it
already is, engineered so that agencies keep control, vendors compete on value, developers build without
starting over, and the streets get demonstrably smarter — corridor by corridor, agency by agency, until the
shared standard is simply how American transportation infrastructure works. The roadmap in this paper is
deliberately incremental because the goal is not disruption for its own sake; it is the durable, boring,
essential infrastructure work of making sure the next decade of American transportation leadership is built
on a data foundation that can actually support it.
Sources Cited
- McKinsey Global Institute, How government can promote open data and help unleash over $3 trillion
in economic value — mckinsey.com
- USDOT ITS Joint Program Office, ITS Architecture and Standards (ARC-IT) — its.dot.gov
- USDOT, Trump's Transportation Secretary Sean P. Duffy Unveils New Automated Vehicle
Framework (April 24, 2025) — transportation.gov
- USDOT, Automated Vehicles Activities — transportation.gov/AV
- SAE International, Vehicle safety communications landscape clarifies with controversial FCC ruling
(November 2020) — sae.org
- Beyond Transparency, Pioneering Open Data Standards: The GTFS Story (Brett Goldstein) —
beyondtransparency.org
- Vikasa.io, product and architecture pages — vikasa.io and vikasa.io/about
The Open Road Ahead 10 Vikasa.io
