---
title: "CodeFest Recommendations"
deliverable: "D26"
date: "2026-05-31"
source_file: "D26_Codefest Recommendations 5-31-26.docx"
source_location: "FHWA research project, Topic HRDI-ADC-11"
original_format: docx
release_status: cleared
---

# CodeFest Recommendations

> Source: D26_Codefest Recommendations 5-31-26.docx (FHWA research project, Topic HRDI-ADC-11). Release status: Cleared for public sharing.

**Memorandum/** **Interoperability Codefest Playbook**

**To:** FHWA Core Team, Digital Infrastructure Enablers Data Transformation and Governance Options, Topic HRDI-ADC-11 - How Edge Compute Enables Real-time Applications and Supports Agency Data Management

**RE:** D26_Codefest Findings: Recommendations on API‑First Governance and Open Technical Artifacts from the Interoperable Edge Codefest

**From:** 2M Transformation Services

**Date:** May 31, 2026

**1. Purpose and Forward-looking Context**

This memorandum offers policy-level recommendations to FHWA on how to move from successful lab demonstrations to a durable, national approach for governed edge data and API-first interoperability. It draws on the April 2026 Interoperable Edge Codefest, the broader Digital Infrastructure Enablers research, and extensive input from vendors, state and local agencies, and other stakeholders gathered through interviews and workshops. Together, these activities have highlighted a consistent message: the hardest problems are not the edge devices and their algorithms, but fragmented data, inconsistent interfaces, unclear ownership, and governance models that make reuse difficult and slow to scale.

Vendors and agencies have repeatedly emphasized that they can deliver innovative capabilities at the edge, but that each deployment still looks like a custom project. Interfaces are often negotiated one at a time, standards are implemented inconsistently, and procurement language rarely rewards shared patterns over bespoke integrations. At the same time, there is strong interest in a more predictable path: agencies want to own their data and avoid surprise lock-in, and vendors want a clearer signal about what good interoperability and governance look like in practice.

The purpose of this memo is to outline a forward-looking approach that responds to those realities. It recommends that FHWA use the lessons from the Codefest and the wider research to champion an API-first, standards-plus-extensions mindset, set expectations for transparency and lifecycle management around edge data, and encourage the development of shared, open technical artifacts that can be reused across projects. The goal is not to prescribe one stack, but to give agencies and vendors a common reference for how edge data should be governed so that future pilots, procurements, and research efforts build toward an interoperable national ecosystem rather than isolated successes.

**2. Direction for API-first Governance**

Looking across the research program and the Codefest, a clear direction emerges: FHWA’s role is not to pick winning products, but to shape expectations for how edge data is exposed, governed, and improved over time. Agencies and vendors are already experimenting with APIs, shared fabrics, and cross‑vendor event flows, but they are doing so in ways that are often siloed and difficult to compare. What is missing is a concise federal signal about the kind of governance patterns FHWA wants to see repeated.

An API‑first approach provides that signal. Instead of treating device protocols and point‑to‑point integrations as the primary contract, agencies can define and procure shared “data products” and event interfaces that multiple systems can publish to and consume from. This does not require a new standard for every field. It requires a consistent expectation that edge capabilities will be expressed through documented APIs and events, that those interfaces will be discoverable, and that changes will be managed as part of a lifecycle rather than as one‑off fixes embedded in custom integrations.

The Codefest and stakeholder interviews suggest that this shift is already underway in the market, but that it is uneven and fragile. Some deployments are moving toward shared fabrics and governed data models; others remain locked into proprietary feeds, file transfers, or one‑off dashboards that cannot be replicated elsewhere. By articulating a small number of API‑first governance expectations, FHWA can help agencies and vendors align their investments, reduce uncertainty about what “good” looks like, and build a runway for future guidance, pilots, and funding programs that all pull in the same direction.

**3. Expectations for Governing Edge Data**

To make this direction actionable, it is helpful to state a small set of expectations for how edge data should be governed, regardless of the specific technology stack in use. These expectations can guide agencies, vendors, and researchers without prescribing implementation details.

First, edge data should have clear ownership and stewardship. Agencies should be able to name the key data assets they are relying on at the edge, understand which internal roles are responsible for those assets, and see which vendors or partners are allowed to publish or transform that data. Governance discussions should focus not only on systems and devices, but on the data products and events that express agency responsibilities for safety, mobility, and asset management.

Second, interfaces and changes should be transparent and stable. The APIs and event structures that express those data products should be documented, versioned, and communicated in ways that allow downstream users to plan. When changes are needed, they should be managed as governed change events with appropriate notice and, where possible, backward‑compatible paths, rather than as silent updates that break existing integrations or analytics.

Third, deployments should favor interoperability and reuse over one‑off solutions. Agencies and vendors should ask early in a project whether the patterns they are using could be applied to other corridors, jurisdictions, or vendor combinations. Where possible, they should rely on shared models, topic patterns, and APIs that others can adopt, rather than inventing entirely new ones for each project. This expectation does not eliminate local variation, but it reframes it as a controlled extension of shared patterns rather than an entirely separate universe.

Fourth, governance decisions should treat security, privacy, and safety as first‑class concerns. Edge‑to‑cloud data flows touch sensitive information about roadway users, operational state, and infrastructure. Governance expectations should therefore include at least a basic articulation of how identity, access, logging, monitoring, and data minimization are addressed for key data products. An API‑first approach makes these policies easier to apply consistently, because it gives agencies a stable surface where such controls can be expressed and audited.

**4. Role of Shared and Open Artifacts**

The Codefest and related work make it clear that governance expectations alone are not enough; agencies and vendors also need tangible examples and starting points they can adapt. Shared open artifacts can play that role, and in this effort that role is increasingly being played by Vikasa, the GitHub-based open technical reference environment associated with the Codefest. Vikasa is intended to provide the machine-readable and executable artifacts that make interoperable, governed edge-data patterns concrete and reusable in practice, including canonical data models, schema and extension rules, event definitions, conformance materials, reference implementation components, and implementation guidance.

These artifacts do not have to be full reference implementations to be useful. They can be modest but well-curated examples that reduce the effort and risk of doing the right thing, especially for agencies or vendors that want to participate in a common data fabric without inventing every pattern from scratch. In practice, Vikasa shows how this can work through illustrative data models, example event families, adapter templates, validation scripts, bring-up tooling, and short implementation guides that show how different systems can participate in a shared, governed architecture.

The value of assets like these is not that every deployment will use them unmodified, but that they provide a living reference for what interoperable, governed patterns look like. Agencies and vendors can point to them in technical discussions, adapt them for local needs, and contribute improvements back over time. Vikasa is intended to function as an open-source repository governed under an Apache 2.0 model so that code, schemas, and examples can be shared, reused, and extended under clear contribution, review, and versioning practices.

For FHWA, the key question is therefore not whether to operate its own monolithic repository, but how to recognize and support open efforts that embody these principles. FHWA can lend weight to repositories and initiatives like Vikasa that are clearly focused on interoperability, keep their core artifacts openly available, and operate under simple, transparent governance arrangements. Doing so gives agencies a trusted place to look for patterns and gives vendors confidence that there is a stable, neutral home for shared technical work that benefits the broader ecosystem.

**5. How FHWA Can Advance Grassroots Efforts**

Some of the most successful interoperability efforts in other sectors have grown from small, practical communities rather than from sweeping mandates. The Codefest, the Playbook, and the emerging Vikasa repository are already serving as the early stages of that kind of living lab for governed edge data; together, they give agencies, vendors, and integrators a shared place to test ideas, compare approaches, and see how API-first concepts behave under real conditions.

Building on that foundation, the project team is organizing Vikasa as a public, open-source GitHub repository that captures the technical artifacts the Codefest relied on in a form that others can reuse and improve. The goal is to provide a neutral home for interoperability-focused examples such as event patterns, adapter templates, validation tools, conformance materials, and short how-to guides, so that future labs, pilots, and deployments do not have to start from scratch each time. Vikasa is not meant to replace the Playbook; the Playbook remains the primary narrative and operational guide, while Vikasa provides the technical assets that make the Playbook reproducible in practice.

In this context, FHWA’s most helpful role may be to notice, validate, and gently amplify these bottom-up efforts rather than trying to recreate them from the top down. By treating the Codefest, the Playbook, and Vikasa as parts of a living laboratory, FHWA can observe what actually works, reference those approaches in guidance and program language, and encourage projects to align with the underlying principles when it fits their needs. Over time, this creates a constructive cycle: small groups do the hands-on work of making interoperability real, open technical environments like Vikasa make those lessons reusable, and FHWA helps scale the most credible patterns across the broader ecosystem.

**6. Closing – Framing the Opportunity**

The research to date, and the Codefest in particular, show that the technical ingredients for edge-to-cloud interoperability already exist. Vendors can expose APIs, agencies can host messaging fabrics, and tools can validate whether data is flowing as expected. The limiting factors now are governance, consistency, and the ability to reuse patterns across projects rather than rebuilding them in isolation each time.

What makes this moment especially promising is that the project is no longer limited to abstract guidance alone. Through the Codefest, the Playbook, and the emerging Vikasa repository, the work has begun to show a practical path for turning interoperability principles into reusable technical assets and repeatable implementation patterns. In that sense, Vikasa is more than a supporting repository; it is an innovative step toward a shared technical foundation for governed edge data that agencies, vendors, and integrators can actually build from.

By articulating a small set of expectations for how edge data should be governed, recognizing and supporting open examples of good practice, and aligning programs and guidance around an API-first mindset, FHWA can help the ecosystem move from promising demonstrations to a repeatable, scalable approach. This memo is intended as a starting point for that shift. It offers a forward-looking direction that can be refined in collaboration with agencies, vendors, researchers, and standards bodies as experience accumulates.

The opportunity is to treat edge data not as a byproduct of individual systems, but as a shared, governed asset that underpins many safety, mobility, planning, and asset-management outcomes. If FHWA sets clear expectations and supports the right kinds of shared technical work, including innovative open technical environments such as Vikasa, the next generation of deployments can build on common foundations rather than starting over. That would make it easier for agencies and vendors alike to deliver interoperable, trustworthy edge capabilities at scale, while giving the broader ecosystem a clearer and more durable path forward.
