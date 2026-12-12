---
title: Designing AI Disclosure for Customer Service Interactions
slug: ai-customer-service-disclosure-design-guide
description: Design clear AI customer service notices that explain the assistant's role, data handling and human support, then test them in the real interface.
intro: A useful AI notice helps a customer understand who or what they are speaking with, what they can safely share, and how to get help from a person.
author: Lara
date: 2026-12-13
readTime: 10 min read
tags: AI, Customer Experience, AI Disclosure, AI Transparency, Website Design, Privacy, Accessibility
topics: AI & Automation, Websites & UX
cluster: AI and Customer Experience
relatedPosts: ai-customer-experience-human-handoff-guide, ai-customer-experience-audit-guide, ai-content-disclosure-guide-business
---
## A notice is a commitment in the interface

Imagine a customer opening a service business's website chat to ask about a delayed job. Before typing their address or account details, they need to know whether they're talking to a person, what the assistant can help with and where their message might go.

A small “AI” badge answers only part of that question. A link promising a person, a prompt asking for an account number and a privacy statement also shape what the customer expects. Each needs to match the service behind it.

The [OAIC's 2026 Australian Community Attitudes to Privacy Survey](https://www.oaic.gov.au/__data/assets/pdf_file/0023/264362/ACAPS-2026-Report.PDF) found that 79% considered being told AI is used essential when organisations use AI to make decisions, while 81% prioritised human review of those decisions. These findings concern organisational decision-making, rather than every chatbot exchange, and describe attitudes rather than legal requirements. They show why clear expectations and a meaningful route to review deserve attention.

## Put the essentials before the first message

Identify the assistant as AI in plain language where the conversation begins, before the customer is invited to enter information. Say what it can help with and provide a visible route to a person. Keep that information readable on a small screen without requiring the customer to open a policy or send a message first.

A customer might enter through a floating chat button, a service page or a returning conversation. Check each entry point, including a restored conversation, and make the assistant's identity and the human route easy to find. If the interface switches between AI and a person, make the change clear at the point it happens.

Give the assistant a bounded purpose. “I can help with general questions about our services” is more useful than a broad promise to solve any problem if the system only has access to public FAQs. If a guided form or a staffed channel would suit the task better, use the [guide to choosing between chatbots, guided forms and live chat](/insights/ai-chatbot-vs-guided-form-live-chat-website) before designing the notice.

## Make every claim match the workflow

Write the notice alongside the people who operate the service. The service owner should confirm what the assistant is allowed to answer or collect. The person responsible for privacy should check where information goes and the provider's actual settings. The support team should confirm the human contact route and its hours. Record who owns each claim and when it was last checked.

Trace a message from the browser through the AI provider, any connected tools and the business's support system. Check what the service collects, who can access it, whether it shares it, how long it retains it and whether provider settings permit other uses. The [OAIC guidance on commercially available AI products](https://www.oaic.gov.au/privacy/privacy-guidance-for-organisations-and-government-agencies/guidance-on-privacy-and-the-use-of-commercially-available-ai-products) recommends due diligence on privacy risks and provider arrangements. Link to privacy information that describes the actual service and gives customers a way to ask questions.

Don't claim that a conversation is confidential, excluded from model training or deleted after a particular period until the relevant agreements, settings and operational practice support that claim. If a provider changes, revisit the wording. If the system doesn't need sensitive information, say so before input and provide a safer way to supply necessary details. The guide to [minimising client data before AI use](/insights/minimise-client-data-before-ai-use-guide) helps establish those boundaries.

Human help needs the same care. “Talk to a person” should lead to a usable contact method, with accurate hours and a realistic expectation of what happens outside them. Test the route with the support team. The separate guide to [designing a safe human handoff](/insights/ai-customer-experience-human-handoff-guide) covers the transfer of context and responsibility once a customer leaves the assistant.

## An example notice for a website chat

The following is a hypothetical example for a business whose assistant answers general service questions and whose contact page offers a staffed route. Adapt it to the service after checking each claim.

> You're chatting with our AI assistant. It can help with general questions about our services, but it can't make decisions about your account. Please don't include sensitive personal information in this chat. Read how we handle chat information in our privacy notice. To contact our team, use our contact page for current hours and options.

In a working interface, “privacy notice” and “contact page” would link to those destinations. The first sentence identifies the interaction. The next sets a limit the business needs to test. The request to avoid sensitive information should match what the interface asks for and what staff do if a customer shares it anyway. The last sentence is useful only if the contact page shows a working route and current hours.

A staff member using AI to draft a response is a different interaction from a customer talking directly to an assistant. Decide how to explain that workflow based on its actual risks and applicable obligations. Disclosure for published articles and other material has its own editorial questions, covered in [when businesses should disclose AI-generated content](/insights/ai-content-disclosure-guide-business).

## Test what customers actually encounter

A notice approved in a document can fail in the interface. Before release, ask someone unfamiliar with the service to find the AI identity, explain what they can ask, locate the privacy information and reach a person. Watch where they hesitate, then revise the wording or placement.

Run the checks on a narrow mobile screen and at larger text sizes. Use a keyboard to open the chat, read the notice, follow both links and return to the conversation. With a screen reader, check the reading order and accessible names, including when the chat opens or a conversation changes hands. Don't rely on colour or an icon alone to communicate identity.

Some updates, such as a message that support is unavailable, may qualify as status messages. The W3C's [guidance on WCAG 2.1 status messages](https://www.w3.org/WAI/WCAG21/Understanding/status-messages) explains how qualifying messages can be programmatically conveyed to assistive technology without receiving focus. Not every disclosure is a status message. Test the actual behaviour against the applicable accessibility requirements.

Assign owners to these release checks.

- **Notice and placement:** Confirm the AI identity, purpose, limits and human route are visible before input on each entry point.
- **Privacy:** Follow the privacy link and verify its account of collection, provider use, sharing and retention against current settings and agreements.
- **Human support:** Try the contact route during and outside staffed hours. Confirm that the displayed expectation matches the service.
- **Accessibility:** Test mobile layout, keyboard access, screen reader reading order and relevant dynamic messages.
- **Maintenance:** Record the owner and repeat the checks after changes to the model, provider, data handling, interface or support hours.

After launch, review real journeys and reports of confusion, with appropriate privacy controls. An [AI customer experience audit](/insights/ai-customer-experience-audit-guide) can help identify gaps that only appear in use.

## Check the rules for the service and its customers

Privacy obligations depend on the organisation, information and circumstances. In Australia, assess whether the Privacy Act applies and how personal information is handled. Seek appropriate advice for the service rather than treating a short notice as a complete privacy assessment.

For services within the EU AI Act's scope, Article 50 includes an obligation on providers to design and develop certain AI systems that directly interact with people so individuals are informed, unless the interaction is obvious. The [European Commission's Article 50 guidance](https://publications.europa.eu/resource/cellar/caabe0cd-de39-11f1-ba80-01aa75ed71a1.0006.01/DOC_1) explains the scope, responsible actors and exceptions. The Commission says Article 50 applies from 2 August 2026. Other transparency duties address different uses. Check current law, the system's role and any applicable exceptions with qualified advice before relying on a particular implementation.

## Turn the gaps into an implementation brief

Collect the proposed notice, each claim's evidence and owner, the intended link destinations and the results of your tests in one brief. List the interface changes needed to make the notice visible and the human route usable. The website, privacy and support teams can use the brief for release and future reviews. Where the chat, contact paths or mobile layout need work, the brief can guide a [website design consultation](/services/website-design).
