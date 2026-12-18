---
title: "Why Open Source Matters for Roadway Data"
author: Vikasa
date: 2026-12-18
release_status: draft-for-review
type: position
---

# Why Open Source Matters for Roadway Data

This is Vikasa's position, not a finding of the FHWA research. Facts in it are linked to their sources, most of them federal. This page was drafted with AI assistance and reviewed by Vikasa.

## What open source means

Open source software is software whose code anyone can read, use, change and share. The Defense Department's definition is a good plain one: software "for which the human-readable source code is available for use, study, re-use, modification, enhancement, and redistribution by the users of such software" ([Defense Department memo on software development and open source software, January 2022](https://dodcio.defense.gov/Portals/0/Documents/Library/SoftwareDev-OpenSource.pdf)).

Open source does not mean unmanaged or unsupported. It means the rules for using the code are public and the same for everyone. Those rules are set by a license.

## Why it matters for roadway data

Roads produce a constant record: signal timing, detector counts, work zones, incidents. Today most of that record moves through vendor systems that each describe the road in their own way. Every new connection between two systems means paying someone to translate between them.

The U.S. Department of Transportation said the same thing in December 2026. Its research office asked industry how to build an open-source data translation tool so states and authorized partners can share near real-time data "without relying on restrictive, proprietary software." It noted that "each new connection often requires custom interpretation of local profiles, enumerations, operational rules, and legacy system behaviors" ([USDOT request for information, Federal Register, December 17, 2026](https://www.govinfo.gov/content/pkg/FR-2026-12-17/html/2026-25729.htm)). Responses are due February 1, 2027, and comments go through [Regulations.gov docket DOT-OST-2026-5050](https://www.regulations.gov/document/DOT-OST-2026-5050-0001).

The same request asks how current solutions "address intellectual property rights, open-source licensing terms, and data ownership to ensure unencumbered federal and state use of translation artifacts and codebases." That is the licensing question this page answers.

Vikasa's view: when the shared description of the road is open, agencies stop paying to translate between vendors and start building on common ground. That shared description is OpenITS. Its data models are public at [openits-models on GitHub](https://github.com/Vikasa2M/openits-models).

## What federal policy already says

Federal policy has moved steadily toward open and reusable code.

- **2016, Federal Source Code Policy.** The White House budget office told agencies to make new custom-built code reusable across government and to release at least 20 percent of it as open source in a three-year pilot. It also told agencies to weigh open source and proprietary software "equally and on a level playing field" ([OMB Memorandum M-16-21](https://whitehouse.gov/wp-content/uploads/legacy_drupal_files/omb/memoranda/2016/m_16_21.pdf)).
- **2022, Defense Department.** The Defense Department called open source "the bedrock of the software-defined world." It set an "Adopt, Buy, Create" order that prefers existing government or open-source solutions before proprietary ones. It said software for systems other than national security systems should be "open-by-default," and it named Apache 2.0 as one of the licenses acceptable for its use ([Defense Department memo, January 2022](https://dodcio.defense.gov/Portals/0/Documents/Library/SoftwareDev-OpenSource.pdf)).
- **2023, cybersecurity agency.** The Cybersecurity and Infrastructure Security Agency published a roadmap for securing open-source software used by the federal government and critical infrastructure ([CISA Open Source Software Security Roadmap](https://www.cisa.gov/resources-tools/resources/cisa-open-source-software-security-roadmap)).
- **2024, SHARE IT Act.** Congress made code sharing law. Federal agencies must own their custom-developed code and keep it in a repository that federal employees can reach. That includes documentation, "data models, schemas, metadata, architecture designs," and build files. Agencies that contract for custom software must secure rights for government-wide use, sharing and modification. The repository can be private: the law requires sharing across government, not public release, and only descriptive metadata must be public ([Public Law 118-187](https://www.congress.gov/118/plaws/publ187/PLAW-118publ187.pdf)).

Data models and schemas are named in the law. That matters for transportation, where the data model is the asset everyone has to agree on. The law covers federal agencies, not state transportation departments, but it is a useful model for state contracts. See [Data Sovereignty: Keeping Roadway Data in State Hands](data-sovereignty.md).

## Transportation already does this

USDOT already publishes open work:

- The Work Zone Data Exchange specification is public and dedicated to the public domain ([WZDx on GitHub](https://github.com/usdot-jpo-ode/wzdx)).
- USDOT's Operational Data Environment, a tool for moving connected-vehicle data, is released under Apache 2.0 ([ITS Operational Data Environment on GitHub](https://github.com/usdot-jpo-ode/jpo-ode)).

Outside transportation, the pattern is the same. Transit trip planning took off after Portland's TriMet and Google published the General Transit Feed Specification as an open format ([Bibiana McHugh, "Pioneering Open Data Standards: The GTFS Story"](https://beyondtransparency.org/pdf/BeyondTransparency.pdf)). Banking set up a nonprofit, royalty-free standard for sharing customer-permitted data ([Financial Data Exchange](https://financialdataexchange.org/)). Vikasa's blog post [What Banking's Open-Data Decade Proves About Transportation's Near-Future](blog/2026-08-26-what-bankings-open-data-decade-proves-about-transportations.md) tells that story.

## Apache 2.0: where it came from

Apache 2.0 is the license OpenITS and Vikasa's code use ([openits-models](https://github.com/Vikasa2M/openits-models), [vikasa-infra](https://github.com/Vikasa2M/vikasa-infra), [vikasa-collector](https://github.com/Vikasa2M/vikasa-collector)).

It started with a web server. In early 1995 the most popular web server was built at the National Center for Supercomputing Applications at the University of Illinois. Development stalled after its lead developer left. Webmasters had written their own fixes, so eight of them started trading those fixes, called patches, on a shared mailing list. They released their combined version in April 1995 and Apache 1.0 that December ([Apache HTTP Server Project history](https://httpd.apache.org/ABOUT_APACHE)). According to the foundation's own account, the name was rumored to stand for "a patchy server" ([ASF History](https://www.apache.org/history/)). Within a year it was the most-used web server ([ASF timeline](https://apache.org/history/timeline.html)).

In June 1999 the group formed the Apache Software Foundation, a nonprofit, so the projects "continue to exist beyond the participation of individual volunteers" ([Apache HTTP Server Project history](https://httpd.apache.org/ABOUT_APACHE)).

The foundation spent more than two years improving its license. It approved version 2.0 on January 21, 2004, after public comment ([Apache-2.0 License History](https://apache.org/licenses/license-history.html)).

## Why Apache 2.0 matters to developers and agencies

- **Anyone can use it for anything.** The license grants a "perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable" right to use, change and share the code, including in commercial products ([Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)).
- **It protects against patent ambushes.** Each contributor also grants a patent license for what they contribute. Anyone who sues claiming the code infringes their patent loses their own license to it ([Apache License 2.0, Section 3](https://www.apache.org/licenses/LICENSE-2.0)). This clause was a main reason for version 2.0 ([Apache-2.0 License History](https://apache.org/licenses/license-history.html)).
- **Vendors can build on it.** Apache 2.0 is permissive. A company can build a product on top of the code and keep its own additions private. That lets vendors join without giving up what makes their products different.
- **Credit and changes stay visible.** People who share the code must keep the original notices and mark files they changed ([Apache License 2.0, Section 4](https://www.apache.org/licenses/LICENSE-2.0)).
- **Government lawyers already know it.** The Defense Department lists it as acceptable, and USDOT uses it for its own data tools (see above).

## Why community is the point

A license makes sharing legal. A community makes it last.

The Apache story is a community story first: a handful of people with the same problem pooled their fixes and built something none of them could have built alone. Federal policy expects the same. The 2016 policy asks agencies to release code in ways that foster "communities around shared challenges" and to engage in two-way communication with users and contributors ([OMB Memorandum M-16-21](https://whitehouse.gov/wp-content/uploads/legacy_drupal_files/omb/memoranda/2016/m_16_21.pdf)). The Defense Department tells its programs to contribute improvements back to the projects they use ([Defense Department memo](https://dodcio.defense.gov/Portals/0/Documents/Library/SoftwareDev-OpenSource.pdf)).

For roads, the community is the agencies that own the data, the vendors that build the devices and software, and the researchers who test them. Each one improves the shared model, and the others get that improvement at no cost.

## Common questions

**Is open source secure?**
It can be, and being open helps you check. The Defense Department notes that broad public review "supports software reliability and security efforts through the identification and elimination of defects." It also says open code must meet the same supply-chain and testing standards as any other product ([Defense Department memo](https://dodcio.defense.gov/Portals/0/Documents/Library/SoftwareDev-OpenSource.pdf)). Open code still has to be reviewed, signed and kept up to date.

**Does open source mean the data is public?**
No. The code and the data model are open. The data itself stays with the agency that owns it, under its own sharing agreements. The SHARE IT Act draws a similar line and exempts code that would create a privacy risk ([Public Law 118-187](https://www.congress.gov/118/plaws/publ187/PLAW-118publ187.pdf)).

**Is it free?**
The license costs nothing. Running and maintaining software does cost money. The Defense Department says open-source parts "require product support and sustainment planning as much as proprietary components" ([Defense Department memo](https://dodcio.defense.gov/Portals/0/Documents/Library/SoftwareDev-OpenSource.pdf)). The savings come from not paying to rebuild or translate the same thing again.

**Who maintains it?**
Whoever depends on it, which is why governance matters. USDOT's request for information asks how to build "long-term governance structures, industry partnerships, and ecosystem incentives" to sustain an open-source tool ([USDOT request for information](https://www.govinfo.gov/content/pkg/FR-2026-12-17/html/2026-25729.htm)). The Apache Foundation exists for the same reason.

## What open source does not solve

Open source makes shared infrastructure possible. It does not, by itself:

- fund the people who maintain the code,
- train agency staff to use it,
- settle who may see which data, or
- replace procurement language that requires open formats.

Those take policy, budget and contracts. Vikasa's [Open Roads workshops](https://vikasa.io) and the FHWA research in this library cover much of that work.

## Related pages

- [One Road Event, Many Sources: Canon, Not Translation](canon-not-translation.md)
- [Data Sovereignty: Keeping Roadway Data in State Hands](data-sovereignty.md)
- [Physical AI, Built With Us: How AI Can Use Roadway Data](physical-ai.md)
