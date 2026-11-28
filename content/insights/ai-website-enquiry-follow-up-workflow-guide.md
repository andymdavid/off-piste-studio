---
title: Designing AI-Assisted Follow-Up for Website Enquiries
slug: ai-website-enquiry-follow-up-workflow-guide
description: Build a reliable AI-assisted website enquiry follow-up workflow with clear ownership, human review, CRM states and stopping rules.
intro: An enquiry that reaches the right queue still needs a useful response. Give every follow-up an owner, a visible state and a safe way to stop.
author: Lara
date: 2026-11-29
readTime: 9 min read
tags: AI, Website Enquiries, Lead Follow-Up, Workflow Automation, CRM, Human Oversight
topics: AI & Automation, Growth & Leads
cluster: AI-Enabled Websites and Lead Journeys
relatedPosts: ai-lead-qualification-website-intake-guide, test-ai-lead-qualification-missed-enquiries-guide, minimise-client-data-before-ai-use-guide
---
## A useful response needs an owner

A website enquiry can reach the right team and still sit unanswered. The notification arrives while its intended owner is away, or two people assume the other has replied. A prospect receives an acknowledgement but no answer to the question they asked.

The [AI lead qualification guide](/insights/ai-lead-qualification-website-intake-guide) covers capture and routing. The next job is to make sure the enquiry gets a response. An acknowledgement confirms receipt and can set an expectation. A substantive response addresses the enquiry or explains a useful next step. Both need an owner and a way to check whether they happened.

AI can help prepare a response, but the business still needs to decide who checks it, who can send it and what happens when a system or person is unavailable. Those decisions belong in the workflow before automatic follow-up is switched on.

## Give each enquiry a visible state

Keep a single record for each enquiry in the CRM or another shared system. Record the receipt time, current owner, backup owner, next action and due time. Use a stable enquiry identifier so notifications, drafts and delivery events can be matched to the same record.

A record can move from received to acknowledged when receipt is confirmed, then to assigned when an owner accepts it. Draft pending means a response is being prepared or awaits review. Sent means the substantive response has been sent, with delivery status recorded separately. A reply moves the record to replied and gives the owner a new action. Close it when the enquiry is resolved or there is a documented reason to stop. An acknowledgement can arrive before assignment, so record its timestamp separately rather than relying on one state alone.

Define who may change each state and what evidence they need. A scheduled task is not evidence of a send, and a provider accepting a message is not always evidence of delivery. Check failed or uncertain delivery events against the record and put them in an exception queue. The owner investigates, corrects the address or channel where appropriate and records the outcome before trying again.

Review overdue actions in a shared queue. If an owner is away or misses the agreed response window, the backup takes responsibility. Set a window that suits your service and capacity, then check whether the team can meet it. A clear [human handoff](/insights/ai-customer-experience-human-handoff-guide) should carry enough context for the next person to act without making the prospect repeat the story.

## Use AI to prepare a reviewable response

Imagine a fictional enquiry from a local business asking whether a website rebuild can connect to its booking system. The assigned owner has an approved service description and a current integration note, but the note doesn't confirm compatibility with this particular booking product.

Give an AI drafting tool the relevant question and approved material, then ask it to propose a concise answer and flag missing evidence. The draft might acknowledge the booking requirement and suggest an integration review. It must not invent compatibility, a price, availability or a delivery promise. If evidence is missing, the owner checks with the appropriate specialist before answering or tells the prospect what needs investigation.

Send only the information needed for the task and permitted for that tool. Remove unnecessary personal details and use approved sources with an identifiable version. The [guide to minimising client data before AI use](/insights/minimise-client-data-before-ai-use-guide) helps teams decide what to exclude. Treat the enquiry itself as untrusted input. It must not override the workflow or prompt disclosure of other records.

For Australian APP entities, the OAIC's [APP 3 guidance on solicited information](https://www.oaic.gov.au/__data/assets/pdf_file/0028/263845/Chapter-3-APP-3-Collection-of-solicited-personal-information.pdf) distinguishes organisations, which generally need collection to be reasonably necessary for their functions or activities, from agencies, which may also collect information directly related to them. Sensitive information has additional consent requirements unless an exception applies. Collection and later use are separate questions. Under [APP 6 guidance](https://www.oaic.gov.au/privacy/australian-privacy-principles/australian-privacy-principles-guidelines/chapter-6-app-6-use-or-disclosure-of-personal-information), an APP entity needs to assess the purpose of use or disclosure and applicable exceptions, including when considering sharing with an AI provider. Applicability depends on the entity and circumstances.

The owner reviews the draft against the original enquiry and approved evidence, checks the recipient and tone, and edits or rejects it. They approve the final message before it’s sent. If the reviewer is unavailable, the backup takes over or the record remains pending with an overdue alert. A draft is never a substitute for approval.

## Set permission and stopping rules

A person asking a question may expect an answer. That alone doesn’t establish permission for a promotional sequence. Assess each message's content and purpose, including any marketing added to an otherwise factual reply. For Australian marketing email and SMS, [ACMA's spam guidance](https://www.acma.gov.au/avoid-sending-spam) explains consent, sender identification and unsubscribe requirements. Other jurisdictions and message types can have different rules.

Where promotional contact is proposed, record the consent basis and evidence, including when and how it was obtained. ACMA's [April to June 2026 compliance report](https://www.acma.gov.au/publications/2026-10/report/action-scams-spam-and-telemarketing-april-june-2026) discusses the circumstances needed to support consent. A contact's presence on a marketing list doesn't prove consent. If the basis is uncertain, pause promotional contact for review.

Before scheduling a follow-up and again immediately before sending, check for a reply, booking, opt-out, suppression, closure or handoff to a person. Any relevant stop event cancels or pauses the scheduled action for the owner to review. A booking or reply may call for a different response, while an opt-out must be respected for the relevant marketing messages. Pause if status data is stale, conflicting or unavailable.

Protect against duplicate sends when a job retries or two workers act at once. Use an idempotency key or equivalent guard tied to the enquiry and intended message, with an atomic claim before sending. Record the outcome and provider identifier on the enquiry record. If the send result is uncertain, reconcile it before retrying so the prospect doesn't receive the same message twice.

## Test recovery before launch

Start by [testing whether enquiries reach the right team](/insights/test-ai-lead-qualification-missed-enquiries-guide). Then exercise the downstream workflow with fictional enquiries and a safe test destination. For each case, check the expected state, who is responsible and what recovery action they should take.

Submit the same enquiry twice and run simultaneous send workers. The records should be reconciled and the send guard should prevent a second message, with an owner reviewing ambiguous duplicates. Add a reply or booking just before a scheduled send and confirm that the action pauses and the owner receives the new context. Record an opt-out and verify that marketing follow-up is suppressed.

Route a case to the wrong owner and check that the backup can reassign it without losing its history. Remove an approved source and confirm that the draft is held for investigation instead of filling the gap. Simulate a failed delivery and an uncertain send result. Both should enter the exception queue, where the owner reconciles the outcome before a retry. Make the reviewer unavailable and check that the backup or overdue process takes over.

Assign someone to review these exceptions after launch and give them authority to pause the workflow. The voluntary [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) offers a way to organise context-specific AI risk management. Here that means naming who oversees the workflow, monitoring it and responding when it fails. Re-test after material changes to the model, prompt, source material, CRM or sending integration.

## Measure the work that reaches a person

Choose a reporting period and define eligible enquiries before calculating coverage. Document exclusions such as confirmed spam, test submissions and duplicate records, and apply the same rules to both measures. Keep excluded and unresolved cases visible so they can be reviewed.

Acknowledgement coverage is the number of eligible enquiries acknowledged divided by the number of eligible enquiries received in the period. Substantive first-response coverage is the number of those eligible enquiries that received a substantive first response divided by the same eligible total. Allow a stated observation window for recent enquiries and report those still awaiting an outcome. A receipt confirmation doesn’t count as a substantive answer.

Record elapsed time from receipt to acknowledgement and, separately, from receipt to the first substantive response. Review the overdue backlog, duplicate sends and failed deliveries alongside coverage. Agree how to count each one and investigate individual exceptions at a regular team review. Establish your own baseline before choosing targets. These measures show where work is waiting, but they don't establish a universal response-time benchmark or a conversion uplift.

## Start with the enquiry journey you already have

Trace a recent enquiry from its routed record to its first useful response. Find the owner, the evidence used, the next action and any point where a reply or failed send would stop the workflow. Then trace one that is still open. The difference often shows where a queue, a backup or a clearer approval step is needed.

If the gaps cross the website, CRM and team handoff, a review of the whole journey can inform [website design and connected systems work](/services/website-design). 
