---
title: "Designing APIs for AI Agents: Lessons from United's Ban"
description: "United Airlines banned autonomous AI booking agents. System architects must redefine identity, rate limits, and compliance for AI runtimes."
categories: ["Engineering", "AI/ML"]
tags: ["ai agents", "platform engineering", "api design", "security", "system architecture"]
labels: ["agent-workflows", "security", "agent-runtimes"]
---
When autonomous AI software moves from simple text prompts to executing real transactions, enterprise system boundaries crumble. United Airlines recently drew a line in the sand by updating its ticketing policies to explicitly ban third-party AI agents, including tools like Meta's Muse and OpenAI's dots, from reserving flights or checking in passengers. According to reporting from [CBS News](https://www.cbsnews.com/news/united-airlines-bans-ai-agents-booking-flights/), United restricted these automated tools across its direct web platforms and indirect agency channels.

This decision is not a knee-jerk pushback against modern software. It is a rational response to fundamental architectural flaws in how web systems handle identity, resource allocation, and regulatory compliance when headless clients operate on behalf of humans. Web infrastructure was built around two distinct paradigms: human-driven browser sessions with interactive controls, or tightly governed API partner agreements. Autonomous AI agents belong to neither category. They run with user-delegated authority, query endpoints at unthrottled velocity, and execute high-consequence mutations without the cognitive friction that traditional frontend interfaces rely on.

## The Security and Identity Dilemma

The immediate failure point in agentic execution is identity delegation. To book a flight, an AI assistant needs access to account credentials, stored credit cards, and loyalty identifiers like MileagePlus numbers. In a standard user session, authentication assumes a human is sitting in front of a rendered DOM, reviewing confirmation modals and making explicit choices. When a user hands raw login tokens or session cookies to a background LLM agent, the application security perimeter evaporates.

The core issue is ambient authority. An agent given full session privileges can inadvertently alter seat assignments, drain accumulated points, or execute unintended purchases when responding to ambiguous model outputs or prompt injection attacks. Standard web sessions do not feature granular, context-aware boundaries that distinguish between a human clicking a confirmation button and a background script iterating over JSON payloads.

Consider bare-metal architecture projects like [BoltOS](https://github.com/adriantips/boltossource), where system calls, memory spaces, and ring-3 userland abstractions are isolated at the hardware boundary with explicit capability checks. Modern web platforms lack this isolation model for software delegates. Most REST endpoints treat a valid bearer token as absolute permission to execute whatever action the token scopes allow. When an AI tool holds those scopes, every downstream system call operates without fine-grained user confirmation, turning software agents into unmonitored execution vectors inside corporate production environments.

## Infrastructure Economics and Unbounded Traffic

Behind the security concerns lies an economic infrastructure crisis. AI agents do not search for flights like human shoppers. A human opens two or three tabs, compares prices across a handful of dates, and makes a selection within ten minutes. An AI agent running an optimization loop might hit backend search endpoints hundreds of times a second to model complex itineraries, evaluate fare rules, or monitor micro-fluctuations in seat inventory across multiple carriers.

For engineering teams maintaining search clusters, this traffic pattern creates massive operational expense without a proportional increase in transaction revenue. Search infrastructure in travel platforms relies on heavy caching and expensive database lookups. Traditional rate limiters rely on IP reputation or CAPTCHA challenges to block abusive scrapers. But when high-frequency requests originate from authenticated user sessions backed by legitimate cloud IP ranges, traditional web application firewalls struggle to differentiate helpful consumer assistants from aggressive automated bots.

United continues to permit established travel aggregators like Kayak, Hopper, and Google Flights because those organizations operate under strict commercial agreements with defined API quotas, revenue sharing models, and predictable infrastructure overhead. Unstructured third-party agents bypass these bilateral agreements. They consume enterprise compute cycles while stripping away the airline's direct customer touchpoints, ads, and ancillary upsells. Platform architects cannot treat AI agent traffic as benign user traffic when the server costs scale quadratically against static conversion rates.

## Regulatory Integrity and Legal Boundaries

Beyond server metrics and credential leaks, autonomous agents clash directly with regulatory enforcement. Federal aviation safety rules require travelers to personally verify in-person or through explicit digital acknowledgments that their checked baggage contains no hazardous materials or prohibited items like loose lithium batteries.

When an automated agent triggers a flight check-in endpoint via a scheduled background job, it bypasses this statutory compliance step. The airline assumes full legal liability if an automated script signs off on safety declarations without explicit human confirmation. Software systems cannot delegate regulatory accountability to an autonomous probabilistic model.

This compliance wall forces software architects to rethink execution lifecycles. System state changes are not purely technical state transitions; they carry legal non-repudiation requirements. If an agent performs an action that requires a sworn legal confirmation or physical presence proof, the underlying backend API must reject synthetic client signatures. The endpoint must enforce a cryptographically verifiable human-in-the-loop attestation step. Building systems that blindly accept automated payload submissions opens enterprises to immediate regulatory penalties.

## Designing Policy-Aware Agent Interfaces

Blocking AI traffic entirely is a short-term patch, not a long-term architectural solution. Industry strategies are already diverging. While United chose strict blocking to protect infrastructure and policy compliance, competitors like Southwest Airlines took a different path by making flight inventory natively viewable to ChatGPT users directly within controlled boundaries.

This divergence points to the future of enterprise platform design. We need dedicated agent runtimes and structured protocol boundaries rather than relying on legacy web frontends scraped by headless bots.

To build platforms capable of handling autonomous agents safely, engineering leaders must implement four distinct operational layers:

First, systems require delegated agent identity standards with restricted capability scopes. Instead of sharing primary login credentials, protocols like OAuth must evolve to issue short-lived, transaction-bound tokens. An agent should receive permission to query pricing for a specific route on a specific date, but lack authorization to complete a purchase without secondary step-up authentication.

Second, backend platforms must expose explicit agent-native endpoints with dedicated pricing and rate-limiting structures. If third-party tools require real-time availability data, that data should flow through structured, cached GraphQL or gRPC interfaces designed for programmatic consumption, separating agent queries from human web traffic.

Third, transactional APIs must incorporate policy enforcement engines at the gateway level. Before an execution payload reaches backend microservices, an isolated policy layer must verify whether the requested action requires mandatory human interaction, such as baggage declarations or identity verification.

Finally, platform engineers must build non-repudiation audit logs for agent actions. Every mutation initiated by an AI delegate needs a traceable audit trail recording the model identifier, session context, prompt metadata, and approval state.

The ban issued by United Airlines is a warning shot for software platform teams across every industry. Building web applications under the assumption that clients are always human-operated browsers is no longer viable. Teams that proactively construct secure, policy-aware interfaces for software agents will maintain operational stability, while those relying on brittle web scraping blocks will find party solutions failing under rising cloud costs and policy drift.

## Further Reading

- [CBS News: United Airlines bans AI agents from booking flights](https://www.cbsnews.com/news/united-airlines-bans-ai-agents-booking-flights/)
- [BoltOS Architecture & Source Repository](https://github.com/adriantips/boltossource)