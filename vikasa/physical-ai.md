---
title: "Physical AI, Built With Us: How AI Can Use Roadway Data"
author: Vikasa
date: 2026-12-18
release_status: draft-for-review
type: position
---

# Physical AI, Built With Us: How AI Can Use Roadway Data

This is Vikasa's position, not a finding of the FHWA research. Facts in it are linked to their sources, most of them federal. This page was drafted with AI assistance and reviewed by Vikasa.

## Last time: how digital AI got built

The AI most people use today learned from what people put online: messages, photos and searches. Most of us were never asked.

The Federal Trade Commission studied nine large social media and video streaming companies. Its staff found they "fed users' and non-users' personal information into their automated systems, including for use by their algorithms, data analytics, and AI." It also found that people "had little or no way to opt out" ([FTC staff report press release, September 2024](https://www.ftc.gov/news-events/news/press-releases/2024/09/ftc-staff-report-finds-large-social-media-video-streaming-companies-have-engaged-vast-surveillance)).

Vikasa's short version: we put everything in the cloud, and nobody asked.

## Now: physical AI needs the road

Physical AI is AI that senses and acts in the real world: vehicles that drive themselves, signals that adjust to traffic, systems that spot a crash and warn the cars behind it. To work, it needs to know what is happening on the road right now. That means data from signals, sensors and vehicles.

The federal government already treats this kind of data as strategic. America's AI Action Plan says "high-quality data has become a national strategic asset" ([America's AI Action Plan, July 2025](https://whitehouse.gov/wp-content/uploads/2025/07/Americas-AI-Action-Plan.pdf)).

The question is whether road data goes the same way as our messages and photos.

## This time: built with us

Vikasa's answer has three parts.

1. **States keep control.** The data stays with the agency that runs the road. See [Data Sovereignty: Keeping Roadway Data in State Hands](data-sovereignty.md).
2. **People choose to share.** Drivers and travelers opt in. What they share are road events, such as a crash, a stalled car or a pothole, not who they are.
3. **Anyone can build.** The OpenITS data model is open under the Apache 2.0 license, free for anyone to use, change and build on, including commercially ([openits-models on GitHub](https://github.com/Vikasa2M/openits-models)). See [Why Open Source Matters for Roadway Data](why-open-source.md).

Shared by choice. Kept by states. Open to everyone.

## What federal policy says

- **Agencies should use AI, with safeguards.** The White House budget office told federal agencies to "lean forward on adopting effective, mission-enabling AI" while keeping "strong safeguards for civil rights, civil liberties, and privacy" ([OMB Memorandum M-25-21, April 2025](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf)).
- **Open models matter because governments hold sensitive data.** The AI Action Plan says open-source and open-weight models help government adoption "because many businesses and governments have sensitive data that they cannot send to closed model vendors" ([America's AI Action Plan](https://whitehouse.gov/wp-content/uploads/2025/07/Americas-AI-Action-Plan.pdf)). That is the sovereignty argument, applied to AI.
- **USDOT wants to share, not reinvent.** USDOT's AI compliance plan proposes "a 'share by default' culture," with "a central source code repository and a library of curated, AI-ready datasets" ([USDOT compliance plan for M-25-21, September 2025](https://www.transportation.gov/media/991)).
- **FHWA is building shared tools for states.** In June 2026, FHWA announced an AI Deployment Center of Excellence. It brings together federal, state, local, Tribal, academic and industry partners and may offer "trusted models and datasets," "reference implementations" and "procurement resources" ([FHWA AI Deployment Center of Excellence](https://highways.dot.gov/media/214256)).
- **States want AI to support people, not replace them.** AASHTO told USDOT that AI "should be used to enhance, not replace, human and institutional decision‑making" ([AASHTO comments to USDOT, March 2026](https://transportation.org/policy/wp-content/uploads/sites/56/2026/03/AASHTO-Comments-to-OST-R-on-Digital-Infra-Strategy-2026-05-05-FINAL.pdf)).

## How agencies can use AI tools now

These are Vikasa's suggestions. None of them require handing data to someone else.

- **Ask questions of your own records.** An AI assistant can answer from an agency's own reports, plans and research, and cite where each answer came from. The "Ask OpenITS" assistant built on this library is an example: it answers from the FHWA research and Vikasa documents first, and goes to the open web only when it needs to.
- **Check data quality.** AI can flag sensors that go quiet, report impossible values or disagree with their neighbors.
- **Summarize what happened.** AI can turn incident logs and work zone records into short summaries for operators, leaders or the public.
- **Spot patterns.** AI can find recurring problems across corridors, such as the same intersection backing up every Friday.
- **Draft, then review.** AI can draft reports, procurement language or public notices for staff to check and finish.

## Why AI needs a shared data model

AI learns from the data it is given. If every vendor describes the same road event differently, the AI has to guess what each one means, and different tools guess differently. A shared data model gives AI one consistent description of the road. That makes answers more consistent across vendors, agencies and states, and it makes AI tools easier to move from one place to another.

That shared description is OpenITS.

## Owners decide who trains AI

The agency that owns the roadway data decides who can train AI on it, and on what terms. This follows from sovereignty: if the data stays in the state's hands, so does the decision about AI. Contracts should say so plainly, including whether a vendor may use agency data to train its own models.

## What AI does not solve

- **AI can be wrong.** Answers should cite their sources, and people should check anything that matters.
- **People stay in charge.** AI can recommend. Decisions about safety, money and the public stay with accountable staff.
- **Privacy still needs design.** Opting in and sharing road events instead of identities help, but agencies still need privacy reviews and clear rules on data retention.
- **Risk needs managing.** The National Institute of Standards and Technology publishes a voluntary framework to help organizations manage AI risks ([NIST AI Risk Management Framework 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)).

This time, we get asked.

## Related pages

- [One Road Event, Many Sources: Canon, Not Translation](canon-not-translation.md)
- [Data Sovereignty: Keeping Roadway Data in State Hands](data-sovereignty.md)
- [Why Open Source Matters for Roadway Data](why-open-source.md)
- [We Don't Want to Be Watched. So Why Do We Keep Handing Over the Camera?](blog/2026-10-14-we-dont-want-to-be-watched-so-why-do-we-keep-handing-over-th.md)
