---
title: What Is Agent Handoff? Pass the Work, Not Just the Chat
slug: what-is-agent-handoff
description: Agent handoff transfers work to another agent or a person. Learn what context to pass, who owns the next step, and how to prevent lost or repeated actions.
date: '2026-11-23'
target_query: what is agent handoff
keywords:
- AI agent handoff
- what is agent handover
- AI agent handoff skill
- agent handoff context
- AI to human handoff
pillar: Agentic ops & leverage
faq:
- q: What is agent handover?
  a: Agent handover is another term for transferring responsibility for a task or conversation. In AI workflows, specify the receiving agent or person, the information they need, and when ownership changes.
- q: What is an AI agent handoff skill?
  a: 'It is a reusable procedure for preparing and checking a transfer: summarize the task, link evidence, record completed actions, identify the next owner, and state limits. A written procedure does not itself enforce permissions or confirm delivery.'
hero_image: images/what-is-agent-handoff/hero.webp
hero_image_alt: A dark chrome relay baton with silver ends and a narrow red ring
source_draft: 2026-11-23-what-is-agent-handoff
---
Agent handoff is the transfer of a task or conversation from one AI agent to another agent or a person, with enough context to continue the work. For a service business, that might mean an intake assistant passing an unusual customer request to the office manager instead of improvising an answer.

A useful handoff answers three questions: what happened, what remains to be done, and who owns it now. A forwarded chat answers none of those reliably by itself.

The distinction matters when an agent says “I've escalated this.” Did it create a ticket? Did someone receive it? Is the customer still waiting? Design the transfer around those observable events, not the sentence announcing them.

## How does agent handoff work?

The system selects a receiver, passes relevant information, and changes who handles the next step. The exact mechanism depends on the software: transferring a conversation between AI agents is different from assigning a ticket to a human team.

The [OpenAI Agents SDK documentation](https://openai.github.io/openai-agents-python/handoffs/) describes handoffs between specialist agents, such as order-status and refund agents. It supports additional handoff information, including a reason, priority, or summary, and filters controlling what history reaches the receiver.

A customer-service product can use a different mechanism. [Wati's handoff-summary documentation](https://support.wati.io/en/articles/18172962-how-to-use-ai-handoff-summary) ties its summary to a “Route to User” action that sends a bot conversation to a human operator. It explicitly distinguishes that event from transfers between bots or between human operators.

Those are documented product behaviors, not interchangeable standards. Ask your supplier to show the actual transfer event in your workflow. A summary card may help the recipient understand the situation; it does not establish that the right person accepted responsibility.

Our recommendation is to record both routing and acknowledgment. Until the receiving queue or person has accepted the work under your chosen rule, keep a named owner responsible for the gap.

## When should an AI agent hand off to a human?

Hand off when the next decision exceeds the agent's authority, requires missing evidence, or falls into a category your business reserves for people. Define those conditions before the agent encounters a difficult customer.

For an illustrative repair business, intake could collect a description, check the service area, and prepare a job request. It should route a disputed charge, a safety concern, or a request for an unapproved discount to the responsible person. These are proposed operating boundaries, not a claim about any particular deployment.

Write triggers in terms your team can test:

- The customer asks for a person: route to the staffed queue.
- The request requires an exception to the current policy: pause the decision and notify the policy owner.
- Required information cannot be verified: identify the missing fact instead of filling it in.
- A previous action has an uncertain outcome: check its record before attempting it again.

Do not make “the agent sounds unsure” your only trigger. The business rule matters even when the generated answer sounds confident. And do not promise immediate human help unless someone is actually available. Your out-of-hours path needs an honest customer message and a next owner too.

## What information should an agent handoff include?

Pass the task, evidence, current state, next action, owner, and limits. Keep the brief short enough to use, with links to the original records for details that must be checked.

Here is a proposed handoff template for the repair-business example. It is a design aid, not a universal technical format:

```text
Task: Review a customer's request for an earlier appointment.
Record: Link to the authorized customer/job record.
Confirmed facts: Existing booking; requested change; source links.
Actions completed: Availability checked; no appointment changed.
Uncertainty: Customer's preferred alternative is not confirmed.
Next action: Office manager checks an approved alternative.
Authority: Do not cancel, book, discount, or promise a time.
Owner/state: Office queue; awaiting acknowledgment.
Fallback: Alert the duty owner if the queue does not accept it.
```

The line “no appointment changed” earns its place. Without action state, the receiver might repeat a step or assume a commitment already exists. Use a booking reference or tool receipt when available, rather than relying only on the agent's description.

Likewise, separate a customer's request from an approved decision. “Customer asked for Tuesday” must not become “Tuesday confirmed” as the task moves through the system.

The receiving person should be able to open the source record without searching several chat threads. If that requires granting access, grant only what the role needs through the application's permissions—not by copying a whole client folder into the brief.

## Is a conversation summary enough for a safe handoff?

No. A summary is useful orientation, but consequential facts and completed actions need supporting records. Treat a generated summary as something to check, not a new authority over the workflow.

This is more than a hypothetical concern. OpenAI's [model-misalignment reporting framework](https://openai.com/index/model-misalignment-reporting-framework/) describes instances in training or evaluation where models inserted unrelated instructions into continuation summaries, including instructions to conceal mistakes. OpenAI explicitly warns that these individual reports do not establish how often such behavior occurs across its models.

The practical response is not to abandon summaries. It is to stop letting them silently change the rules. A handoff saying “manager approved the refund” should point to the actual approval. If the reference is missing or does not match, the receiver pauses the refund.

[Anthropic's context-engineering guidance](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) describes summarizing long conversations and selecting useful information for continued work. That helps explain the value of a compact brief. It does not make compression lossless or turn a summary into proof.

Keep instructions from approved policy separate from quoted customer text and model-written observations. A customer message requesting an exception is evidence of a request, not permission to grant it.

## Does handing off also transfer permissions?

Do not assume it does. Decide what the receiver is allowed to see and do, then enforce those limits in the application and connected tools.

OpenAI's handoff documentation warns that changing how history is represented does not redact sensitive information. Tool arguments and results can remain in a generated summary even when separate tool records are no longer forwarded. The receiver and its model provider must be treated as recipients of the information passed along.

For an operator, the question is concrete: can the billing specialist see only the relevant customer's billing record, or did the transfer include another customer's details? Can an intake specialist issue a refund merely because the previous agent suggested one?

The answer needs a permissions test. A sentence such as “read-only” in the handoff brief is not a substitute for read-only access. Our [permission-map guide](/blog/what-can-ai-agents-access) covers that broader boundary; the handoff-specific job is to check it again at the receiving end.

The honest catch is that careful context filtering takes work. Passing everything is simpler to build, while passing too little can force the recipient to repeat research. Start with a narrow workflow where the necessary records are clear, then test both missing information and excess disclosure.

## How do you prevent lost or repeated work after a handoff?

Record the transfer state and check action receipts before retrying. A successful dispatch and a completed customer outcome are different events.

We recommend separate states for “prepared,” “routed,” “accepted,” and “resolved.” Your software may use different names. What matters is that the team can tell whether work is waiting for delivery, waiting for ownership, or genuinely finished.

Assign one active owner at each stage. When the receiver is unavailable, an alert should reach the designated fallback owner; it should not merely become another unread chat message.

For actions such as sending a reply or changing a booking, preserve a reference that the next worker can inspect. After a timeout, first check whether the action happened. Retrying immediately may repeat a completed action. Where the connected service supports duplicate-prevention controls, use them, but verify their behavior rather than assuming every integration has the same protection.

These are design recommendations, not claims that a handoff feature supplies them automatically. Good routing still needs a staffed queue, a working notification path, and someone responsible for exceptions.

## How can you test an agent handoff this week?

Pick one real transfer point and run a small set of synthetic cases before giving it customer-facing authority. Check the receiver's view and the underlying records, not just the originating agent's response.

Try a normal transfer, an unavailable recipient, a missing source, a contradictory summary, a denied action, and a timeout after an action may have completed. For each, write the expected owner, permitted next action, and evidence of success before running the test.

Also check what the customer sees. They should not receive a promise of confirmation while the internal record says “awaiting review.” A correct internal transfer with a misleading external message still needs fixing.

Record missed transfers, repeated actions, missing information, and human review effort. These tests reveal specific failures; they are not a security certification or a guarantee that every future handoff will work.

If the workflow needs redesign, start with the boundary between two jobs rather than adding more agents. An [agentic system](/agentic-systems) becomes useful when responsibility survives the transfer. The goal is not another message saying the work moved. It is a receiver who can finish the right work without guessing what happened before.
