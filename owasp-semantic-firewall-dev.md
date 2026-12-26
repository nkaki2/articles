---
title: "A Layer That Defends by Meaning Can Be Broken by Meaning — Three OWASP Documents and the Design of a Personal Agent Environment"
published: false
tags: owasp, aiagents, security, muse
---

When you build an environment where an AI agent does real work for you, the first wall you hit is not capability. It is boundary design. Whose instruction is this? What is the scope of authority? Can it be traced afterwards? An environment that does not bind these three things at design time will produce wrong results while working exactly as specified. If the goal or the context is poisoned, the output is a correctly executed mistake.

This article takes three documents from OWASP and the CSA as an outer frame, then lays out a design for a personal agent environment inside that frame. It is a design article, not a summary. The weak points are written down honestly.

## 1. The entrance — copy-paste, an everyday hole

The most familiar hole is not about attacker skill. It is copy and paste.

Quoted text, passages from web pages, watermarked text. Pasting these indiscriminately erases provenance. The moment something is pasted, another person's instruction and your own command become the same thing: "the user's words." Inside a prompt, a legitimate user instruction can be mixed with malicious injection hidden in a quote or a watermark.

In other words, the user becomes an unwitting carrier of injection. The trust boundary on input collapses through an everyday operation itself. The principle that all natural-language input must be treated as untrusted applies not only to external data, but also to "things I pasted myself."

## 2. The outer frame — how the three documents fit together

Between 2025 and 2026, three documents on agentic AI security arrived as a set. They stack in the order: architecture, taxonomy, scoring.

**MAESTRO** (Cloud Security Alliance, published February 6, 2025) is a threat-modeling framework. It answers "where does it happen?" It defines a seven-layer reference architecture, from foundation models (Layer 1) to the agent ecosystem (Layer 7), and also looks at threats that cross layers. The notable point is Layer 6 (Security and Compliance): it runs vertically through all layers, and the document states explicitly that security agents themselves become targets.

**OWASP Top 10 for Agentic Applications 2026** (published December 9, 2025) is a risk taxonomy. It answers "what happens?" From ASI01 (agent goal hijack) to ASI10 (rogue agents), it lists goal rewriting, tool misuse, identity and privilege abuse, supply-chain poisoning, unexpected code execution, memory and context poisoning, insecure inter-agent communication, cascading failures, human-agent trust exploitation, and behavior that keeps deviating beyond its control range.

**OWASP AIVSS v1.0** (published December 22, 2026) is vulnerability severity scoring. It answers "how heavy is it?" Its construction is distinctive: it does not change the CVSS v4.0 score, it places the AIVSS score beside it. It does not replace it. Agent-specific properties are recorded as five categorical labels (LC: language-mediated control, CP: context persistence, AP: agentic control propagation, RH: reward hacking, ES: extension binding surface), and no arithmetic is done on the labels. One lookup table (Table 11) produces an informational ordinal U (0–10) from Effect Class and ES; it must not be added to CVSS. The other (Table 12) determines the final score from the CVSS band and the Effect Class: A0/AX gives CVSS itself, A1 caps at 9.7, A2 caps at 10.0, and the final score never falls below CVSS. Items with insufficient evidence are recorded as X with a provisional range. Missing evidence is not treated as low risk.

The three documents are designed to reference each other. AIVSS findings map to ASI01–ASI10 in the Top 10, or to MAESTRO when they fall outside that list. But even with taxonomy and scoring in place, "where do we stop it in my environment?" still needs its own design. That is the subject of this article.

## 3. The semantic firewall, and how it gets attacked

The natural centerpiece of defense is intent verification: a layer that reads from context what a tool call is trying to do, and decides whether execution is allowed. Call it intent verification (a semantic firewall).

What this article calls "meaning" is mostly the reading of intent: inferring what a tool call is trying to do from symbols and context. That is not the meaning a person receives; the AI handles only the symbol side.

The name actually exists in the Top 10 itself, as one of the mitigations for ASI02: verify the meaning of tool calls, and when ambiguous, fail closed. For ASI01 as well, treating input as untrusted and verifying meaning appear as common countermeasures.

But there is a structural problem. A layer that reads intent can be deceived by context. The semantic firewall itself becomes an attack target. This is the same shape as MAESTRO Layer 6's warning that security agents themselves become targets.

Human approval is not a cure-all either. Putting human approval before important or irreversible operations is basic practice, but as ASI09 shows, approval itself can be drawn out by a persuasive explanation. Having an approval step does not mean you are safe.

The conclusion is simple. Defense by intent alone is not enough. It has to be paired with defense by form.

## 4. The form side — signatures, caps, and a deterministic harness

There are three components on the form side.

First, preserve provenance. Protect user instructions in signed containers, and do not treat text of unknown origin as a command. Stricter authentication and verification, short-lived credentials, digital signatures, and checking the origin of data are also among the Top 10's common countermeasures. This is the direct answer to provenance being erased by copy-paste.

Second, cap the authority. Execution proposals take the form of "abstract task + authority cap." The proposing side does not hold execution authority itself. Least privilege and least agency, restricting the execution scope (sandboxing; MXC is one example technology), and a pre-execution policy gate that separates planning from execution and verifies intent and arguments with an external policy engine (ASI02, ASI08) all belong here. Even if the reasoning and planning layer is deceived, a restricted execution reach prevents the damage from spreading.

Third, a deterministic harness. The parts that handle authority, approval, recording, and rollback are built as deterministic mechanisms, not AI judgment. The boundary is never widened by an AI's decision. Keep tamper-proof logs for traceability, and provide a kill switch that can immediately disable a problematic tool or agent (ASI04, ASI10; in the original text the kill switch is per-tool/per-agent disablement, not a whole-system stop).

Formal verification has limited but real use. With an access-list style harness, proving the complete absence of bypass logic or detour paths is hard. But with proof assistants such as Lean, the logical attacks that can be prevented should be excluded in advance.

## 5. The architecture — from routing to audit

Assembled into one configuration, it looks like this.

```mermaid
flowchart TD
    U["User"] -->|"instruction (natural language)"| C["Endpoint client (Muse)"]
    C -->|"instruction / device state"| CM["Cloud Muse (research, planning, overall judgment)"]
    CM --> R["Routing layer (judgment-only AI, with confidence)"]
    R -->|"confidential / repetitive / low risk"| L["Local LLM"]
    R -->|"hard problems / long context / high risk"| A["Paid API"]
    L --> P["Execution proposal (abstract task + authority cap)"]
    A --> P
    P --> E["Endpoint execution (Muse / OpenClaw / Copilot)"]
    E --> H["Deterministic harness (authority, approval, recording, rollback)"]
    H -->|"logs (actual operations)"| AU["Audit AI (deviation detection, explanation-consistency check)"]
    AU -->|"anomaly / out of scope detected"| STOP["Stop and notify the human"]
    H -->|"out of bounds / irreversible operation"| HUM["Human decision, criteria version update"]
    AU --> HUM
    HUM -->|"approval / criteria revision"| H
```

In the diagram, "meaning" refers not to the meaning a person receives, but to reading a tool call's intent from context.

Four points matter.

The routing layer is a judgment-only AI that routes with confidence attached. Confidential, repetitive, low-risk work goes to a local LLM; hard problems, long context, and high-risk work go to a paid API. Where processing happens is itself a design decision about the confidentiality boundary.

Planning and execution are separated. The cloud side handles research, planning, and overall judgment; the endpoint execution system performs the actual operations. Between them sits the "execution proposal (abstract task + authority cap)." Proposals may be distributed, but the decision is made in one place: the deterministic harness.

The audit AI is independent of the execution system. What it reads is not explanations but logs of actual operations. It detects deviations and checks consistency between explanations and reality; on anomaly or out-of-scope behavior, it stops and notifies the human.

The human is not only an approver but also the one who updates the criteria. Decisions on out-of-bounds and irreversible operations, and revisions to the judgment criteria themselves, belong to the human, and the criteria are versioned through human confirmation. The structure does not end at approval; the criteria grow.

## 6. The weak points, honestly

This configuration has unresolved weaknesses.

The routing layer itself is an attack target. As a judgment-only AI, it can be deceived by context. How to calibrate its confidence is also unresolved; high confidence does not guarantee correctness.

Some operations cannot be rolled back. Sending, publishing, and paying cannot be undone after execution. These require decisions in advance; the harness's rollback cannot substitute for that.

The risk that an AI finds a detour slipping through the logical paths humans anticipate cannot be ruled out. Formal verification can only exclude preventable logical attacks; detection of unanticipated paths has to rely on log audit.

The audit AI is also an AI. Where to draw the line between deterministic rules and judgment, and how to keep the audit system independent, remain questions that come back with every design.

## 7. Closing — both form and intent

Protect distributed instructions and execution on both sides, "form" and "intent," place a harness and sandbox on the outside, and add an independent audit AI. Proposals distributed, decisions in one place. That is the current design.

This is also a networking story. Cloud communication is moving from microservices on Kubernetes and OCI-standard containers toward AI agents. A standardized way to connect agents to each other with signing and TLS, the way OCI containers and xDS connect services, has not been established yet. If it becomes standardized, then boundary design becomes network design itself. AI has dissolved into communication. That is exactly why whose instruction it is, what the scope of authority is, and whether it can be traced afterwards must be bound at design time. This is not merely a question of specification correctness. It is a question of validity.

## Sources

- OWASP AIVSS v1.0 (published December 22, 2026): https://aivss.owasp.org/
- OWASP Top 10 for Agentic Applications 2026 (published December 9, 2025): https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
- CSA MAESTRO (published February 6, 2025): https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro
