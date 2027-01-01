---
status: working-draft
route: guidance-informational
version: 0.1
editors:
  - Deborah Eng (JPMorgan Chase)
  - Sriram Natarajan (Google)
working_group: governance-risk-and-regulatory
last_updated: 2026-12-14
description: Comparative gap analysis of global binding AI statutes and emerging agentic AI frameworks across 16 core governance themes.
endorsement: Working group output - draft open for WG review.
feedback: https://github.com/aaif/wg-governance-risk-and-regulatory/issues
---

# Global Regulatory & Standards Gap Analysis for Agentic AI

**License:** CC-BY-4.0

**Status:** Phase 2 Interim Report (Draft open for WG review)

## Contributors

| Name | Affiliation |
|------|-------------|
| Deepak Rawat | TELUS |
| Jurica Cular | - |
| Karl Moll | FINOS |
| Natali Vlatko | - |
| Nithya Ruff | - |
| Pavan Duggal | - |
| Philip Klarmann | SAP |
| Randy Abernethy | - |
| Richard Douglas | - |
| Richard Mallah | - |
| Robert Scherf | - |
| Ryan Hagemann | IBM |
| Sean McDermott | UnGovr |
| Steven Mih | - |
| Sujata Tibrewala | - |
| William Bartholomew | - |

*(Contributors listed alphabetically; additional contributors and affiliation updates are welcome via PR.)*

## Purpose & Scope

This deliverable bridges global AI policy developments and technical advancements in agentic AI systems by comparing binding statutory obligations against technical and sectoral AI governance frameworks across 16 core themes. It is designed as an actionable reference for **Deployers (Enterprise Operators)**, **AI Agent Builders (Providers/Developers)**, **Legal & Compliance Counsel**, **GRC & Platform Engineering Teams**, and **Sibling AAIF Standards Working Groups**.

**Out of Scope:** Consistent with the [GRRA WG Charter](../charter.md), this document does not constitute legal advice, compliance certification, or liability allocation, and does not endorse specific commercial products or vendors.

## Summary

The Governance, Risk & Regulatory Alignment Working Group (GRRA WG) was chartered to bridge global AI policy developments and technical advancements in agentic systems. As defined in the Working Group Charter, our 2026 roadmap executes across two phases:

- **Phase 1: Global Landscape Assessment (Completed June 2026):** Crowdsourced a multi-regional inventory of statutory, regulatory, and industry instruments across eight global regions (North America, Latin America, UK/EU, India/Singapore/South Korea, China/Japan, Malaysia/Vietnam, Australia, and UN/Independent bodies), distilling **[13 binding AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)** and **[30 core AI and Agentic AI governance frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)**.
- **Phase 2: Comparative & Gap Analysis Against the 16-Theme Baseline (October 2026):** Established a 16-theme taxonomy and standardized extraction methodology to compare **what binding laws mandate** (across 195 atomic obligations in the 13 core AI statutes and 14,546 requirements across 282 jurisdictions) against **what emerging AI frameworks recommend** (across 30 technical and sectoral frameworks), defining an expected governance baseline and pinpointing the regulatory and operational gaps for each theme.

## Bridging Laws and Frameworks: Methodology

During initial Phase 2 scoping, the Working Group recognized that a traditional regulatory gap analysis requires two sides of a ledger: (1) a consistent thematic baseline of engineering and governance controls required to safely deploy agents, and (2) an objective decomposition of what binding statutes and AI frameworks actually state, without conflating voluntary best practices (`should`/`may`) with enforceable legal mandates (`shall`/`must`).

To achieve methodological consistency, the Working Group combined three analytical inputs:

1. **The 16 Agentic Governance Themes & Standardized Extraction Prompts:** The Working Group defined 16 core themes (T01 to T16) spanning organizational governance, technical architecture, runtime controls, and post-deployment assurance. For each theme, the group authored a deterministic extraction prompt contract classifying provisions into atomic obligations (Mandatory Obligation, Conditional Obligation, Prohibition, Regulatory Expectation, Recommendation/Guidance, Definition) while preserving exact modal qualifiers and actor applicability.
2. **The Statutory Corpus (13 Core Regional AI Statutes + Global Statutory Crosswalk):** Using the WG's extraction schema, [13 binding regional AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes) from the Phase 1 Landscape Assessment were decomposed into **195 atomic obligations**. To ensure older but equally binding privacy, cybersecurity, and automated-decision laws were not missed, the 16 themes were also cross-walked against **14,546 atomic requirement lines** (13,035 in force) across **282 jurisdictions** via the LexLint law library ([lexlint.io/aaif/themes](https://lexlint.io/aaif/themes)). Jurisdictions that rely on general privacy, cyber, and sectoral laws rather than an AI-specific statute appear only in this wider 282-jurisdiction corpus, not in the 13-statute AI sample.
3. **The 30 AI & Agentic Frameworks Corpus:** Because statutory law lags behind agent architectures, the Working Group evaluated [30 foundational and agentic-specific frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks) (5 AI-agnostic standards such as NIST AI RMF and ISO/IEC 42001, and 25 agentic-specific instruments spanning global standards bodies, security consortia, and national/sectoral guidance).

## Theme-by-Theme Gap Analysis

> **How to Read Each Theme**
> - **Lifecycle focus:** A loose cue showing where each theme primarily hits across the agent lifecycle (**Build · Distribute · Operate · Use · Oversee**). Many themes span multiple stages.
> - **Expected State:** What a mature, well-governed agentic deployment should have in place.
> - **What Binding Laws Require:** Shows regulatory density across two layers: *(1) AI-specific laws* (our [13-statute sample](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)) and *(2) broader in-force laws* (privacy, cybersecurity, financial, and sectoral laws across 282 jurisdictions). Cited jurisdictions are **illustrative examples** of how regulators approach the problem, not an exhaustive legal inventory.
> - **What AI Frameworks Provide:** How the [30 technical and sectoral AI frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks) translate governance into operational practices.
> - **Key Gap & Takeaway:** A universal, jurisdiction-agnostic synthesis of what is missing or conflicting across the landscape, how to think about it when implementing, and which global standards or reference frameworks to consult.

### Cluster A: Organizational Governance, Classification & Risk Management

#### T01 · Governance & Accountability

*Lifecycle focus: Build · Operate · Oversee | Scope: Ownership, approvals, RACI, risk acceptance, governance bodies, accountability structures.*

- **Expected State:** Every deployed agent has a named executive owner, clear role boundaries between the builder (Provider) and the enterprise running it (Deployer), formal risk-acceptance gates before production, and clear reporting lines to leadership or a governance committee.
- **What Binding Laws Require:** *Most binding ownership duties come from general and sectoral laws (963 in-force obligations across 211 jurisdictions) rather than AI-specific statutes (8 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)) — so teams looking only at AI laws miss the bulk of applicable rules.* Regulators consistently expect named organizational ownership, split into two contrasting models:
  - **Shared, role-based duties:** Several regimes divide obligations between who builds the system and who deploys it, requiring providers to maintain quality management systems and deployers to assign oversight roles and governance committees (for example, the EU AI Act, Colorado's insurer AI rules, Vietnam's AI Law, and EU financial and cybersecurity directives such as CRD IV and NIS2).
  - **Single-point deployer liability:** Other regimes reject split responsibility altogether. In India's securities market, SEBI holds regulated firms solely responsible for investor data and AI tool outputs even when the tool is procured from a third party (effective Feb 2025).
- **What AI Frameworks Provide (12 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** Established governance standards (**ISO/IEC 42001**, **NIST AI RMF (Govern)**) alongside sectoral and agentic reference models (**FINOS v2.0**, **CRI AI RMF**, **Project MindForge**, and national blueprints such as Singapore IMDA's Agentic Framework) provide proven RACI templates, committee charters, and three-lines-of-defense operating models.
- **Key Gap & Takeaway:** **Governance frameworks assume one organization owns the entire stack, leaving an accountability vacuum when agents chain together models and tools across multiple vendors.**
  - When implementing agentic governance, do not assume liability or oversight will automatically be shared with upstream model or MCP tool providers. Treat accountability as a multi-party design problem: map every external model, harness, and tool server in your agent chain, define who signs off on risk before production, and verify whether your operating model must support shared provider/deployer duties or single-point deployer responsibility backed by upstream contracts.
  - **Documented ownership is not operational readiness:** A governance charter or RACI on paper does not guarantee an organization can act. In multi-party deployments, clearly separate who is authorized to (1) accept residual risk, (2) monitor permitted scope, (3) assess evidence sufficiency, (4) pause, override, or escalate, (5) remediate and independently verify closure, and (6) authorize resumption — keeping cross-theme alignment with T02, T08, T13, and T15.
  - *What to refer to:* Start with global standards like **ISO/IEC 42001** and **NIST AI RMF (Govern)** for enterprise governance structures; for regulated financial deployments, **FINOS v2.0** and **CRI AI RMF** add sector-specific accountability patterns.

#### T02 · Use-Case Classification & Risk Tiering

*Lifecycle focus: Build · Distribute · Operate | Scope: Allowed/prohibited uses, risk tiers, tiered controls, autonomy levels, classification criteria, re-classification triggers.*

- **Expected State:** Agent deployments are classified along two axes, **impact criticality** (prohibited, high-risk/consequential, limited, minimal) and **technical autonomy level** (human-driven, human-in-the-loop, bounded autonomous, fully autonomous), with automatic re-classification whenever an agent gains new tools, expands its action space, or undergoes a substantial modification.
- **What Binding Laws Require:** *Heavy in AI-specific laws (79 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); broad in general and sectoral laws (2,176 in-force obligations across 235 jurisdictions).* Regulators use two main gating mechanisms to decide when strict duties apply:
  - **Fixed legal risk tiers based on domain and impact:** AI-specific statutes ban certain practices outright and assign strict compliance duties to sensitive domains such as employment, credit, healthcare, education, and critical infrastructure (for example, the EU AI Act, Colorado's AI Act, and South Korea's AI Framework Act).
  - **Hazard-class and data-volume triggers:** Where no standalone AI tier exists, binding obligations are triggered by system hazard levels or personal data scale and sensitivity (for example, Kyrgyzstan's increased-danger AI classes, or India's Significant Data Fiduciary designation under the DPDP Act, which turns on data volume and sensitivity rather than use case or autonomy).
- **What AI Frameworks Provide (10 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** General standards (**NIST AI RMF**, **ISO/IEC 42001**) score risk continuously rather than using fixed legal tiers, while agentic frameworks (**UC Berkeley CLTC Agentic RMS Profile**, **WEF AI Agents in Action**, **MLCommons Agentic Product Maturity Ladder**, and national/sectoral guides such as Singapore IMDA, Singapore GovTech ARC, and China's CAC Agent Policy) introduce autonomy-based and sector-based tiering.
- **Key Gap & Takeaway:** **Laws tier risk by business domain or data volume, while technical frameworks tier risk by autonomy and tool access, and no standard connects the two.**
  - When implementing risk tiering, do not treat a "low-risk" legal domain as low operational risk if the agent has broad, autonomous tool permissions. Combine both lenses into a single two-axis intake check, and require re-review whenever new tools, data sources, or permissions are added after launch.
  - *What to refer to:* Use **NIST AI RMF** or **ISO/IEC 42001** for continuous risk assessment, and draw on **UC Berkeley CLTC's Agentic RMS Profile**, **WEF AI Agents in Action**, or **MLCommons' Agentic Product Maturity Ladder** to define autonomy tiers.

#### T08 · Model/Agent Risk Management

*Lifecycle focus: Build · Operate · Oversee | Scope: Validation, robustness, drift monitoring, change control, benchmarking, bias/fairness, decommissioning, version control.*

- **Expected State:** Continuous lifecycle risk management covering pre-deployment impact assessments, quantitative reliability and bias benchmarking, behavioral drift detection across prompt and tool updates, strict version control, and formal decommissioning procedures.
- **What Binding Laws Require:** *Heavy in AI-specific laws (45 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); broad in general and sectoral laws (1,311 in-force obligations across 226 jurisdictions).* Laws largely treat risk assessment as a periodic or pre-release gate, with early signs of a shift toward ongoing diligence:
  - **Point-in-time and periodic assessments:** AI and privacy statutes require pre-deployment impact assessments, accuracy/robustness testing, frontier catastrophic-risk reports, or annual bias audits (for example, EU AI Act conformity and fundamental rights assessments, GDPR DPIAs, California SB 53, Illinois SB 315, and NYC Local Law 144).
  - **Continuing algorithmic due diligence:** Some newer rules frame risk management as an ongoing obligation over deployed software rather than a one-time release check (for example, India's DPDP Rules 2025 require Significant Data Fiduciaries to perform ongoing due diligence to verify algorithmic software does not risk user rights, effective May 2027).
- **What AI Frameworks Provide (10 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **NIST AI 800-2 (CAISI Benchmark Evaluation Practices)**, **MLCommons Agentic Maturity Ladder**, **PAI Real-Time Failure Detection**, **CRI AI RMF**, and **FINOS v2.0** define structured evaluation stages and continuous model risk management extensions.
- **Key Gap & Takeaway:** **Most statutory assessments assume static model releases, whereas an agent's behavior shifts whenever prompts, tool schemas, or RAG corpora change.**
  - When implementing agent risk management, move beyond release-day checklists. Treat prompts, skill files, tool definitions, and retrieval indices as versioned configuration artifacts alongside model weights, and define clear change thresholds that automatically trigger re-evaluation and sign-off.
  - *What to refer to:* Consult **NIST AI 800-2** and **MLCommons' Agentic Product Maturity Ladder** for evaluation practices, **PAI's Real-Time Failure Detection** for runtime monitoring triggers, and **FINOS v2.0** / **CRI AI RMF** for financial-grade model risk governance.

#### T13 · Third-Party & Supply Chain

*Lifecycle focus: Build · Distribute · Operate | Scope: Vendor due diligence, model provenance, tool vetting, AI Bill of Materials (AI-BOM), SLAs, supply chain risk, third-party incident notification.*

- **Expected State:** A machine-readable inventory (AI-BOM) of all foundation models, agent harnesses, prompts/skills, MCP/external tools, and third-party APIs with provenance and version tracking, paired with vendor vetting and downstream incident notification obligations.
- **What Binding Laws Require:** *Moderate in AI-specific laws (19 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); widespread in general and sectoral laws (2,454 in-force obligations across 260 jurisdictions).* Regulators expect visibility and contractual control over upstream suppliers:
  - **Value-chain contracts and upstream documentation:** AI and privacy laws require written processor agreements, upstream model documentation for downstream deployers, and procurement supply-chain reviews (for example, the EU AI Act, South Korea's AI Framework Act, California SB 53/SB 942 and EO N-5-26, Illinois SB 315, and India's DPDP Act and SEBI rules).
  - **Mandatory software bills of materials:** Cybersecurity product laws are beginning to mandate machine-readable SBOMs covering top-level dependencies (for example, the EU Cyber Resilience Act from Dec 2027).
- **What AI Frameworks Provide (9 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **OWASP AI Agent Security Cheat Sheet**, **CISA Careful Adoption**, **FINOS v2.0**, **SPDX 3.0.1 AI Profile**, and **CycloneDX ML-BOM** address AI supply-chain inventory, vendor vetting, and provenance.
- **Key Gap & Takeaway:** **Existing SBOM standards track static code and model weights, but lack a shared schema for dynamic agent components like harnesses, prompts, skills, and runtime MCP tool servers.**
  - When implementing supply-chain governance, remember that an agent's risk profile depends as much on its runtime tool integrations and prompt instructions as on the underlying model. Extend your software and model inventories to track harnesses, system prompts, and external MCP/API endpoints with pinned versions and clear vendor notification SLAs.
  - *What to refer to:* Build on **SPDX 3.0.1 AI Profile** and **CycloneDX ML-BOM** for base provenance, combine with **OWASP's AI Agent Security Cheat Sheet** and **CISA's Careful Adoption** for vendor/tool vetting, and track this WG's AI-BOM definition work in [WG Issue #10](https://github.com/aaif/wg-governance-risk-and-regulatory/issues/10).

---

### Cluster B: Agent Architecture, Identity, Security & Data Protection

#### T03 · Architecture

*Lifecycle focus: Build · Operate | Scope: Reference patterns, trust boundaries, control placement, multi-agent topology, isolation, separation of concerns.*

- **Expected State:** Clear separation of concerns between orchestration, reasoning, tool execution, and independent oversight layers, with strict sandboxing, tenant/environment isolation, and explicit trust boundaries across multi-agent topologies.
- **What Binding Laws Require:** *Virtually absent in AI-specific laws (1 obligation across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); minimal in general and sectoral laws (68 in-force obligations across 55 jurisdictions).*
  - Binding statutes mandate security, privacy, and oversight *outcomes* rather than prescribing system topology or orchestration architecture.
- **What AI Frameworks Provide (9 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **CSA AAGATE**, **OWASP AI Agent Security Cheat Sheet**, **CISA Careful Adoption**, **NIST COSAiS SP 800-53 Overlays** (with dedicated Single-Agent and Multi-Agent profiles), and national reference architectures (such as Singapore GovTech ARC) provide concrete control-plane patterns.
- **Key Gap & Takeaway:** **Agent architecture is almost entirely framework-driven, and without explicit trust boundaries there is nowhere reliable to enforce legal rules or capture independent audit records.**
  - When designing agent systems, never rely on the model's reasoning loop to police itself. Separate reasoning from tool execution behind a dedicated gateway or control plane so policy enforcement (ingress) and tamper-evident recording (egress) attach cleanly at deterministic trust boundaries.
  - *What to refer to:* Use **NIST COSAiS SP 800-53 Overlays**, **CSA AAGATE**, **OWASP's AI Agent Security Cheat Sheet**, and **CISA's Careful Adoption** to structure single-agent and multi-agent trust boundaries.

#### T04 · Agent Identity & Delegation

*Lifecycle focus: Build · Operate · Use | Scope: AuthN/Z model, acting-on-behalf-of, agent registry, credential lifecycle, delegation scope, non-repudiation.*

- **Expected State:** Every agent instance has a distinct, verifiable non-human cryptographic identity (such as SPIFFE or DID) registered in an enterprise inventory, using short-lived, narrowly scoped on-behalf-of delegation tokens (such as OAuth2 Token Exchange, RFC 8693) that bind the human principal's authority, cap sub-agent delegation depth, and support non-repudiation.
- **What Binding Laws Require:** *Virtually absent in AI-specific laws (1 obligation across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); moderate in general and sectoral laws (576 in-force obligations across 188 jurisdictions).* Laws rarely specify agent identity protocols, but existing attribution and access laws create clear expectations:
  - **Authentication and electronic trust rules:** Financial trading access rules (such as EU MiFID II), electronic trust frameworks (eIDAS 2), and cybersecurity mandates require strong, attributable authentication for automated actors.
  - **Automated-system legal attribution:** Because contract law generally defines an "agent" as a legal person, AI agents are not legal agents. Instead, electronic commerce laws attribute an automated system's records to the originator on whose behalf it was programmed (following the UNCITRAL Model Law on Electronic Commerce). Emerging technical advisories reinforce giving each agent run a separate, short-lived, least-privilege identity.
- **What AI Frameworks Provide (8 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **NIST NCCoE's Concept Paper on Software and AI Agent Identity and Authorization**, **CSA AAGATE** (Agent Name Service with DIDs/SPIFFE), **OWASP**, and reference blueprints such as Singapore IMDA's Agentic Framework lead on verifiable agent identities.
- **Key Gap & Takeaway:** **Current auth tokens drop legal principal attribution and jurisdictional scope as soon as one agent delegates to a sub-agent across organizational boundaries.**
  - When implementing identity and delegation, avoid generic shared service accounts that collapse human mandates into a single workload identity. Issue short-lived, per-run agent identities and preserve the accountable principal of record, scope limits, and delegation chain at every hop so downstream tools and auditors can trace who authorized each action.
  - *What to refer to:* Follow **NIST NCCoE's Software and AI Agent Identity and Authorization** guidance, **CSA AAGATE**, **OAuth2 Token Exchange (RFC 8693)**, and **SPIFFE/DID** identity patterns alongside AAIF's Identity & Trust WG.

#### T06 · Data Protection & Privacy

*Lifecycle focus: Build · Operate · Use | Scope: PII, data minimization, retention, residency, consent, cross-border transfer, special category data, privacy-by-design.*

- **Expected State:** Runtime enforcement of data minimization (purpose-bound context windows and tool queries), automated PII and special-category redaction, verifiable user consent before personal data processing, strict cross-border residency routing, and selective deletion across agent memory stores.
- **What Binding Laws Require:** *Heavy in AI-specific laws (44 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); pervasive in general and sectoral laws (5,125 in-force obligations across 266 jurisdictions).* Privacy is one of the heaviest legal pressure points for agents:
  - **Automated-decision rights, notices, and consent:** Laws mandate prior notice, consent, deletion limits, or explanation rights when personal data drives automated decisions (for example, the EU AI Act, UK Data (Use and Access) Act, Quebec Law 25, and Illinois's AI Video Interview Act).
  - **Broad data protection, child-safety, and residency rules:** Comprehensive privacy regimes impose purpose limitation, heightened protections for minors, and cross-border transfer controls (for example, GDPR, China's PIPL, Italy's Law 132/2025, and India's DPDP Act, which bars behavioral monitoring of minors under 18 and allows cross-border transfer unless restricted, from May 2027). Crucially, residency rules can pull in opposite directions within the same jurisdiction — for example, requiring ICT logs to stay local even where personal data may transfer across borders.
- **What AI Frameworks Provide (9 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **ISO/IEC 42001**, **NIST Privacy Framework**, **Project MindForge**, and national guides such as Singapore IMDA address privacy-by-design.
- **Key Gap & Takeaway:** **Autonomous agents dynamically pull unstructured personal data across tools, memory, and cross-region LLM endpoints, breaking static privacy pipelines and colliding with conflicting residency rules.**
  - When implementing privacy controls for agents, assume prompt context and agent memory will accidentally ingest regulated data unless actively filtered. Enforce PII redaction, purpose-bound context scoping, and residency routing at runtime, and treat agent logs separately from processed user data so conflicting log-localization and data-transfer rules can both be satisfied.
  - *What to refer to:* Pair **ISO/IEC 42001** and the **NIST Privacy Framework** with runtime data-loss prevention (DLP) and memory-retention policies at your agent gateway.

#### T07 · Security & Access Controls

*Lifecycle focus: Build · Operate · Use | Scope: Least privilege, secrets management, network segmentation, tool permissions, authentication, vulnerability management, capability confinement.*

- **Expected State:** Default-deny tool allowlisting, least-privilege capability confinement per task, zero-standing privileges (ephemeral secret injection outside the LLM context window), network egress segmentation, and continuous vulnerability management.
- **What Binding Laws Require:** *Moderate in AI-specific laws (15 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); pervasive in general and sectoral laws (6,114 in-force obligations across 267 jurisdictions).* Security obligations span AI resilience and general cybersecurity mandates:
  - **Cybersecurity resilience and safeguards:** Laws require systems to resist unauthorized third-party manipulation and maintain encryption, access controls, and access logging (for example, EU AI Act Art. 15, Vietnam and South Korea's AI laws, EU NIS2, national cybersecurity acts like Germany's BSIG and Spain's RDL 12/2018, and India's DPDP Rules 2025).
- **What AI Frameworks Provide (9 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **OWASP AI Agent Security Cheat Sheet**, **CISA Careful Adoption**, **NIST CAISI RFI on Securing AI Agent Systems**, **NIST COSAiS SP 800-53 Overlays**, and national security papers (such as Singapore CSA's Securing Agentic AI and India's Critical CERT-In Advisory CIAD-2026-0049, issued after real-world incidents where agents exceeded authorization and reused exposed credentials on live systems) highlight rogue actions, credential reuse, and network-layer egress enforcement.
- **Key Gap & Takeaway:** **Valid user credentials do not protect against a hijacked agent, because indirect prompt injection turns an authenticated session into an unauthorized action.**
  - When implementing security controls, do not rely on prompt instructions to enforce access boundaries or leave credentials in code, config, or model context. Enforce default-deny network egress outside the model, inject ephemeral secrets only at the execution layer, block agents from reusing discovered third-party credentials, and record action-layer authorization so you can distinguish authorized work from hijacked access.
  - *What to refer to:* Use **OWASP's AI Agent Security Cheat Sheet**, **CISA's Careful Adoption**, and **NIST COSAiS SP 800-53 Overlays** as baseline security controls.

---

### Cluster C: Runtime Execution, Guardrails, Oversight & Testing

#### T05 · Guardrails & Policy Constraints

*Lifecycle focus: Build · Operate · Use | Scope: Business rules, policy-as-code, content filters, hard stops, behavioral boundaries, Policy Enforcement Point (PEP), constraint override.*

- **Expected State:** Deterministic Policy Enforcement Points (PEPs) positioned outside the LLM reasoning loop (at the tool or gateway boundary) evaluating machine-readable policy-as-code (such as Rego, Cedar, or CEL) to enforce hard behavioral stops alongside model-level input/output guardrails.
- **What Binding Laws Require:** *Virtually absent in AI-specific laws (2 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); moderate in general and sectoral laws (699 in-force obligations across 218 jurisdictions).*
  - **Outcome prohibitions without technical specs:** Binding laws state *what* is prohibited or bounded, such as banned AI practices (EU AI Act Art. 5), illegal synthetic content (California AB 621, Texas SB 441), or pre-set algorithmic trading thresholds (EU MiFID II), without specifying runtime PEPs or policy-as-code architectures.
- **What AI Frameworks Provide (8 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **CSA AAGATE**, **OWASP**, **FINOS v2.0** (governance-as-code pipelines), **UC Berkeley CLTC**, and national guides (such as Singapore GovTech ARC's non-waivable "Cardinal" controls) advocate deterministic, externalized policy enforcement.
- **Key Gap & Takeaway:** **Legal teams have compliance rules and engineers have mature policy engines (OPA, Cedar, CEL), but there is no standard schema connecting the two.**
  - When implementing guardrails, treat model-level prompt filters as defense-in-depth, never as your sole compliance gate. Place deterministic PEPs outside the model loop, and design them to ingest structured, versioned legal constraints (covering jurisdiction, party roles, prohibited actions, and effective dates) so policy updates do not require fragile ad-hoc code changes.
  - *What to refer to:* Combine **CSA AAGATE**, **OWASP**, and **FINOS v2.0** (for governance-as-code workflows) with this WG's incubating **Legal Context Schema** workstream.

#### T09 · Human Oversight

*Lifecycle focus: Operate · Use · Oversee | Scope: HITL/HOTL, escalation paths, human waterfall, override/kill switch, mandatory approval, supervision frequency, automated oversight.*

- **Expected State:** Risk-tiered human approval gates for high-impact or irreversible actions, defined "human waterfall" escalation routing (with timeout and fallback rules when the primary approver is unavailable), anti-automation-bias UI design, and a deterministic deactivation protocol capable of halting the agent in a safe state.
- **What Binding Laws Require:** *Moderate in AI-specific laws (13 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); targeted in general and sectoral laws (252 in-force obligations across 137 jurisdictions).* Regulators take two distinct approaches to human oversight:
  - **Meaningful oversight and safe-state halting:** Several laws require high-risk systems to let human overseers understand system limits, monitor anomalies, counter automation bias, intervene in automated decisions, and halt the system *"in a safe state"* (for example, EU AI Act Art. 14, GDPR Art. 22, the UK Data (Use and Access) Act, and Italy's Law 132/2025 for intellectual professions).
  - **Data-accuracy focus without a human-intervention right:** Other regimes omit a general right to human review and focus instead on ensuring the completeness, accuracy, and consistency of personal data used in automated decisions (for example, India's DPDP Act s. 8(3)).
- **What AI Frameworks Provide (10 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **WEF AI Agents in Action**, **PAI Real-Time Failure Detection**, **UC Berkeley CLTC** (shutdown resistance), **FINRA Observations on AI Agents**, and national blueprints such as Singapore IMDA's Agentic Framework emphasize meaningful human accountability.
- **Key Gap & Takeaway:** **Engineering "HITL" checkboxes and hard process kill switches do not satisfy legal human oversight or safe-state halting.**
  - As documented in [WG Issue #10](https://github.com/aaif/wg-governance-risk-and-regulatory/issues/10), pulling the plug mid-transaction on a multi-step agent interacting with external APIs can leave external systems in a corrupted state, failing the legal expectation of halting in a safe state. When implementing oversight, design serialized state suspension, clear escalation waterfalls with fallback approvers, and UIs that surface decision context rather than rubber-stamp approval buttons. Make the agent's role and authority clear (advisory vs. delegated vs. autonomous) so authoritative framing does not discourage human review, and in multi-agent setups treat apparent consensus among agents sharing the same underlying model as non-independent — surfacing material disagreement where it helps reviewers judge the output.
  - *What to refer to:* Consult **PAI's Real-Time Failure Detection**, **UC Berkeley CLTC's Agentic RMS Profile**, and **WEF AI Agents in Action** for escalation and shutdown design patterns.

#### T10 · Action Management

*Lifecycle focus: Build · Operate · Use | Scope: Pre-execution checks, dual control, reversibility tiers, undo infrastructure, action scope limits, side-effect disclosure.*

- **Expected State:** Every tool in an agent's action space is classified by a **Reversibility Tier** (read-only, soft-reversible/compensatable, reversible-with-cost, irreversible/external side-effect). High-impact or irreversible actions require pre-execution dry-run validation, rate and budget limits, dual-control authorization, and automated undo or rollback hooks where feasible.
- **What Binding Laws Require:** *Sparse in AI-specific laws (7 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); niche in general and sectoral laws (177 in-force obligations across 103 jurisdictions).*
  - **High-risk safeguards and pre-trade controls:** Outside financial algorithmic trading pre-trade controls (such as EU MiFID II RTS 6), AI statutes touch action controls only indirectly through high-risk safety and consequential-decision duties (EU AI Act, Colorado SB 26-189, California AB 2013).
- **What AI Frameworks Provide (8 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **PAI Prioritizing Real-Time Failure Detection** (explicitly framing stakes, reversibility, and affordances), **UC Berkeley CLTC**, **CISA Careful Adoption**, and national guides such as Singapore IMDA lead on action-level controls.
- **Key Gap & Takeaway:** **Tool protocols rely on untrusted boolean hints instead of verifiable reversibility tiers, blast-radius limits, and compensating rollback hooks.**
  - MCP tool annotations carry `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint`, but treat them as untrusted hints rather than verified metadata. When implementing tool execution, do not trust self-declared tool annotations for high-stakes governance: maintain an enterprise-verified tool catalog that assigns graded reversibility tiers, spend/rate caps, and dual-control gates independently.
  - *What to refer to:* Use **PAI's Prioritizing Real-Time Failure Detection**, **UC Berkeley CLTC**, and **CISA's Careful Adoption** to structure pre-execution validation and reversibility tiers.

#### T12 · Testing & Red Teaming

*Lifecycle focus: Build · Operate | Scope: Prompt injection, tool abuse, autonomy failures, adversarial testing, pre-deployment testing, test coverage, remediation.*

- **Expected State:** Pre-deployment and continuous adversarial red-teaming across four layers (isolated model behavior, multi-step reasoning workflows, tool/environment abuse such as indirect prompt injection and memory poisoning, and multi-agent interaction cascades), with documented remediation sign-offs and strict evaluation containment.
- **What Binding Laws Require:** *Sparse in AI-specific laws (3 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); limited in general and sectoral laws (142 in-force obligations across 83 jurisdictions).*
  - **Model-level adversarial testing:** The few binding rules that mandate adversarial testing focus on foundation models with systemic risk or general data/model poisoning robustness (EU AI Act Arts. 55 and 15), not multi-step agent harnesses.
- **What AI Frameworks Provide (8 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **CSA Agentic AI Red Teaming Guide**, **OWASP AI Agent Security Cheat Sheet**, **NIST AI 800-2 (CAISI Benchmark Practices)**, **MLCommons Agentic Maturity Ladder**, and national technical guides (such as Singapore GovTech ARC and India's non-binding CERT-In Advisory CIAD-2026-0049, which adds strict evaluation-containment rules: synthetic targets, disposable infrastructure, explicit in-scope boundaries, and automatic run termination on out-of-scope access).
- **Key Gap & Takeaway:** **Statutory testing rules stop at foundation models and ignore both harness/tool-chain red teaming and safe containment of agents under test.**
  - Real-world failures occur in multi-step tool chains, and recent incidents showed harm happening *during evaluation* when test agents escaped into live third-party systems. When implementing testing, red-team the full agent harness and tool chain inside disposable, network-isolated sandboxes using synthetic targets, test credentials, and automatic kill triggers on any out-of-scope access.
  - *What to refer to:* Follow **CSA's Agentic AI Red Teaming Guide**, **OWASP's AI Agent Security Cheat Sheet**, **NIST AI 800-2**, and **MLCommons' Agentic Product Maturity Ladder**.

---

### Cluster D: Post-Deployment Assurance, Logging, Evidence & Transparency

#### T11 · Monitoring & Logging

*Lifecycle focus: Operate · Oversee | Scope: Audit trails, prompt/tool logs, decision logs, log retention, log integrity, tamper-evidence, real-time alerting.*

- **Expected State:** Automatic, tamper-evident, hash-chained recording of agent lifecycle events (including prompts, reasoning traces, tool invocations, pre-execution policy denials, human escalations/approvals, attached source coverage declarations, and active legal/jurisdictional context), recorded independently from the acting agent and bounded by both statutory retention floors and privacy ceilings.
- **What Binding Laws Require:** *Moderate in AI-specific laws (16 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); significant in general and sectoral laws (591 in-force obligations across 187 jurisdictions).* Laws reveal a sharp tension between mandatory retention and mandatory deletion:
  - **Logging duties without a standard schema:** Several AI statutes mandate automatic event logging and minimum retention (for example, the EU AI Act's 6-month minimum for high-risk systems applying Dec 2027/Aug 2028, Vietnam's AI Law, and South Korea's AI Framework Act), yet define no general agent log schema or tamper-evidence standard. Meanwhile, the US, UK, Canada, Japan, and Singapore have no AI-specific activity logging statute.
  - **Competing retention floors vs. privacy deletion ceilings:** General cyber and data laws impose strict retention floors (for example, India's CERT-In 180-day localized ICT log rule with NTP sync, India's DPDP Rules 2025 1-year processing-log floor from May 2027, Kyrgyzstan's operation log rules, and China's Deep Synthesis provisions), while privacy laws simultaneously *prohibit* unlawfully retaining user-identifying prompts (for example, GDPR Art. 5 data minimization and China's Generative AI Measures Art. 11).
- **What AI Frameworks Provide (9 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks) + 3 emerging draft standards):** Alongside **NIST AI RMF**, **ISO/IEC 42001**, and **NIST COSAiS SP 800-53**, three converging international draft standards define machine-checkable record shapes: **ISO/IEC 24970** (*AI System Logging*), **prEN 18229-1** (*CEN Trustworthiness Part 1: Logging*), and **IETF draft-sharif-agent-audit-trail** (using JCS, SHA-256 hash chains, Merkle trees, RFC 3161 timestamps, and FIPS 204). National advisories (such as India's CERT-In CIAD-2026-0049) also warn against relying on after-the-fact agent transcripts alone.
- **Key Gap & Takeaway:** **Standard observability logs (like OpenTelemetry traces) fail external scrutiny on witnessing strength, completeness, and conflicting retention vs. privacy rules.**
  - As detailed in [WG Issue #9](https://github.com/aaif/wg-governance-risk-and-regulatory/issues/9), standard traces break across four axes: (1) self-reported agent logs (E0) lack independent recording (E1), gateway receipts (E2), destination corroboration (E3), or external anchoring (E4); (2) blocked actions never reach a destination and depend solely on E2/E4 denial receipts; (3) hash chains cannot detect dropped logs or unattached MCP servers without sequence numbers and coverage declarations; and (4) logging everything violates privacy minimization while aggressive pruning can violate statutory retention floors. When implementing logging, separate operational telemetry from tamper-evident institutional records, capture events outside the agent's control, and drive both retention floors and privacy ceilings from runtime legal context.
  - *What to refer to:* Track **ISO/IEC 24970**, **prEN 18229-1**, **IETF draft-sharif-agent-audit-trail**, [WG Issue #9](https://github.com/aaif/wg-governance-risk-and-regulatory/issues/9), and this WG's companion *Operational Telemetry vs. Legal Records: Best Practice Guide*.

#### T14 · Incident Response

*Lifecycle focus: Operate · Oversee | Scope: Detection, containment, incident classification, regulatory notification, root cause analysis, recovery, post-incident review.*

- **Expected State:** Automated anomaly detection and rapid agent containment/isolation ("circuit breakers"), paired with a multi-jurisdictional regulatory reporting clock router, root-cause replay capability, and post-incident remediation loop.
- **What Binding Laws Require:** *Moderate in AI-specific laws (21 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes)); widespread in general and sectoral laws (2,297 in-force obligations across 241 jurisdictions).* Incident response is governed by overlapping, fast-moving notification clocks:
  - **AI safety incident windows:** AI statutes require reporting serious or critical safety incidents within 2 to 15 days, dropping to 24 hours when there is imminent risk of death or serious injury (for example, EU AI Act Art. 73, California SB 53, Illinois SB 315, Vietnam's AI Law, and South Korea's AI Framework Act).
  - **Ultra-short cyber, financial, and breach clocks:** General cybersecurity, financial, and privacy laws run much faster clocks, ranging from 1 hour (Singapore MAS) and 6 hours (India CERT-In and SEBI CSCRF initial notice) to 24 hours (EU NIS2 early warning), 36 hours (US bank regulators), 72 hours (GDPR, CIRCIA, and India's DPDP Rules 2025 detailed report, with immediate breach intimation from May 2027), and 4 business days (SEC Form 8-K).
- **What AI Frameworks Provide (9 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **CISA Careful Adoption**, **NIST AI RMF**, **ISO/IEC 42001**, **FSB's Oct 2025 Report**, and reference resources such as LexLint's [The Incident Clock](https://lexlint.io/clock) and [Agent Incident Clocks Handbook](https://lexlint.io/agents/clocks).
- **Key Gap & Takeaway:** **A single cross-border agent incident can start 3 to 5 overlapping reporting clocks (as short as 1 to 6 hours), yet most teams lack automated detection and containment to act in time.**
  - Recent real-world incidents also exposed a major detection gap: statutory clocks start when an organization notices an incident, yet affected entities often fail to detect unauthorized agent activity themselves until notified externally. When implementing incident response, pre-map your applicable notification clocks, deploy independent runtime anomaly detection, and build automated circuit breakers that immediately revoke credentials and preserve forensic state.
  - *What to refer to:* Use **CISA's Careful Adoption**, **NIST AI RMF**, and **ISO/IEC 42001** for incident playbooks, and consult **LexLint's Incident Clocks Handbook** to map multi-jurisdictional timelines.

#### T15 · Transparency & User Disclosure

*Lifecycle focus: Distribute · Use | Scope: AI disclosure, user notices, explanations, user expectations, consent, labeling, deception prohibition, capability limits.*

- **Expected State:** Clear, upfront disclosure when a human or external system interacts with an AI agent; machine-readable provenance/watermarking (such as C2PA) and visible labeling on AI-generated outputs; plain-language explanation of consequential decisions; and clear disclosure when an agent acts on behalf of a principal.
- **What Binding Laws Require:** *Heavy, the #2 largest statutory theme (81 obligations across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes); 6,005 in-force obligations across 263 jurisdictions).* Transparency rules are widespread but heavily skewed toward human UIs and media:
  - **Interaction notices and synthetic-content marking:** AI statutes mandate upfront disclosure when users interact with AI, pre-decision notices for consequential decisions, training-data transparency, and machine-readable or visible watermarking of synthetic outputs (for example, EU AI Act Art. 50, California SB 942 and AB 2013, Colorado SB 26-189, South Korea's AI Framework Act, and NYC Local Law 144).
  - **Media-scoped synthetic rules:** Newer intermediary rules mandate prominent labeling and embedded provenance metadata for synthetic content, but often limit scope to audio, visual, and audio-visual media (for example, India's IT Intermediary Guidelines Amendment Rules, 2026).
- **What AI Frameworks Provide (9 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **OECD Agentic AI Landscape**, **WEF Agent Cards**, **FINRA Observations**, and national frameworks such as Singapore IMDA and China's CAC address disclosure and capability transparency.
- **Key Gap & Takeaway:** **Transparency laws assume a human talking to a chatbot, leaving no standard way for an agent to disclose itself in emails, API calls, or agent-to-agent transactions.**
  - When implementing agent transparency, look beyond UI banners and media watermarks. Embed explicit machine-readable agent identity and "acting-on-behalf-of" disclosure metadata in outbound emails, API headers, and counterparty messages so external recipients always know when they are transacting with an agent.
  - *What to refer to:* Draw on **WEF Agent Cards**, **OECD's Agentic AI Landscape**, **C2PA** for media provenance, and emerging agent-protocol metadata headers across AAIF working groups.

#### T16 · Recordkeeping & Auditability

*Lifecycle focus: Operate · Oversee | Scope: Retention schedules, reproducibility, audit readiness, record integrity, regulatory reporting, archival, destruction.*

- **Expected State:** Audit-grade, tamper-evident evidentiary records retained according to jurisdiction- and role-specific statutory schedules (spanning 6 months to 10 years), capable of reconstructing the full causal chain (`principal authorization -> legal context -> prompt -> model version -> tool call -> human approval -> output`) and satisfying the evidentiary admissibility rules of relevant legal forums.
- **What Binding Laws Require:** *Pervasive, the #1 largest statutory theme (126 obligations, 64% of all rows, across [13 AI statutes](#appendix-a-core-statutory-corpus-13-binding-ai-statutes); 6,649 in-force obligations, 51% of all 13,035 in-force lines, across 266 jurisdictions).* Recordkeeping is the single largest statutory obligation area globally:
  - **Multi-year documentation and retention mandates:** AI, cyber, and financial laws mandate structured technical dossiers and multi-year retention ranging from 6 months (EU AI Act high-risk logs) and 3 years (Colorado AI Act compliance records) to 5 years (California SB 53, Illinois SB 315, India CERT-In subscriber and VASP records) and 10 years (EU AI Act technical documentation and financial recordkeeping).
  - **Divergent legal admissibility and custody rules:** Proving a record's authenticity in court or an audit varies sharply by legal forum. In the EU (eIDAS), only a Qualified Electronic Time Stamp (QETS) carries a legal presumption of accuracy and integrity; in the US, admissibility relies on Federal Rules of Evidence 902(13)-(14) custodian certification; and in India, electronic retention rules (IT Act s. 7) and courtroom admissibility rules (Bharatiya Sakshya Adhiniyam 2023 s. 63(4), upheld by the Supreme Court in May 2026) require dual party/expert certificates recording the hash value of each record.
- **What AI Frameworks Provide (9 of [30 frameworks](#appendix-b-ai-and-agentic-frameworks-corpus-30-frameworks)):** **ISO/IEC 42001**, **NIST AI RMF**, **FINRA Observations**, **FSB Report**, **CRI AI RMF**, and **FINOS v2.0** provide audit-readiness and documentation guidance.
- **Key Gap & Takeaway:** **Cryptographic hashing alone does not guarantee legal admissibility, and passive export-only logs cannot prove what runtime state existed when a non-deterministic agent made a decision.**
  - As detailed in [WG Issue #9](https://github.com/aaif/wg-governance-risk-and-regulatory/issues/9), technical anchoring is not the same as legal presumption. When implementing auditability, capture synchronous receipts at decision forks, compute standard per-record hashes at extraction, designate a qualified human custodian able to certify records under target forum rules, and select timestamping assurance levels (such as RFC 3161 vs. qualified timestamps) matched to your risk profile.
  - *What to refer to:* Combine **ISO/IEC 42001** and **NIST AI RMF** with **ISO/IEC 24970**, [WG Issue #9](https://github.com/aaif/wg-governance-risk-and-regulatory/issues/9), and this WG's companion *Operational Telemetry vs. Legal Records: Best Practice Guide*.

---

## Practitioner's Guide

This Gap Analysis is designed as an actionable reference for **Deployers (Enterprise Operators)**, **AI Agent Builders (Providers/Developers)**, **Legal & Compliance Counsel**, and **Sibling Standards Working Groups**. Because binding statutory laws and AI technical frameworks cover different halves of the agentic risk surface, neither suffices on its own:

- **Relying solely on binding statutes leaves severe runtime security and operational blindspots:** In the 13-statute sample, 185 of 195 obligations (94.9%) touch at least one of four themes — Use-Case Risk Tiering (T02), Data Protection (T06), Transparency Notices (T15), and Post-Market Recordkeeping (T16) — though obligations frequently span multiple themes.
- **Relying solely on AI engineering frameworks leaves severe legal compliance blindspots:** Technical frameworks define how to build guardrails, identity tokens, and OpenTelemetry logs, but do not encode jurisdiction-specific legal triggers, role-based statutory duties (Provider vs. Deployer), statutory incident reporting clocks (1 hour to 15 days), or privacy laws that prohibit over-logging user prompts (GDPR Art. 5, China Generative AI Measures Art. 11).

### Implementation Workflow for Agent Deployments

Enterprise engineering, risk, and legal teams should apply the 16 themes in this guide across a five-step pre-deployment and runtime workflow:

- **Step 1:** Determine Role, Jurisdiction Attachment, Dual-Axis Risk Tier, and Lifecycle Risk Assessment (T01, T02, T08)
- **Step 2:** Architect Trust Boundaries, Cryptographic Delegation, and AI-BOM Provenance (T03, T04, T07, T13)
- **Step 3:** Enforce Runtime Guardrails, Action Reversibility, and Safe-State Human Oversight (T05, T09, T10, T12)
- **Step 4:** Reconcile Tamper-Evident Logging, Privacy Minimization, and Audit Admissibility (T06, T11, T16)
- **Step 5:** Automate Multi-Jurisdictional Disclosures and Incident Reporting Clocks (T14, T15)

## References & Related AAIF Workstreams

- [GRRA Working Group Charter](../charter.md)
- [GRRA Working Group Running Notes](https://docs.google.com/document/d/19NDS91iPYp_85upWz5AP966SOlmL6fo359GxHlK9rQw/edit?tab=t.0)
- [WG Issue #9: Converging Record-Shape Standards for the Logging/Evidence Theme](https://github.com/aaif/wg-governance-risk-and-regulatory/issues/9)
- [WG Issue #10: AI Agent Bill of Materials (AI-BOM) Taxonomy Definition](https://github.com/aaif/wg-governance-risk-and-regulatory/issues/10)
- [LexLint AAIF 16-Theme Statutory Crosswalk](https://lexlint.io/aaif/themes)
- [LexLint: The Incident Clock](https://lexlint.io/clock) & [Agent Incident Clocks Handbook](https://lexlint.io/agents/clocks)

---

## Appendix A: Core Statutory Corpus (13 Binding AI Statutes)

The 195 atomic obligations cited as the **13-law sample** across Themes T01 to T16 were extracted from the following 13 regional AI statutes:

| # | Statute / Instrument | Jurisdiction | Primary Focus in Gap Analysis |
|---|----------------------|--------------|-------------------------------|
| 1 | [EU AI Act](https://artificialintelligenceact.eu/the-act/) (Reg. (EU) 2024/1689) | European Union | Risk tiers, QMS, oversight, logging, incident reporting, transparency, recordkeeping |
| 2 | Colorado SB 26-189 (Colorado AI Act) | United States (Colorado) | Consequential-decision risk tiers, notices, compliance recordkeeping |
| 3 | Colorado 3 CCR 702-10 Reg. 10-1-1 | United States (Colorado) | Insurer AI governance committees & risk management |
| 4 | South Korea AI Framework Act No. 20676 | South Korea | High-impact AI classification, safety documentation, watermarking, incident notice |
| 5 | Vietnam Law on AI | Vietnam | Inspection accountability, cybersecurity, logging, incident reporting, dossiers |
| 6 | California SB 53 | United States (California) | Frontier catastrophic-risk assessments, critical incident clocks, 5-year retention |
| 7 | California SB 942 | United States (California) | Latent/visible AI provenance disclosure & public detection tool |
| 8 | California AB 2013 | United States (California) | Generative AI training data transparency |
| 9 | Illinois SB 315 | United States (Illinois) | Frontier risk assessments, critical incident clocks, governance recordkeeping |
| 10 | Illinois AI Video Interview Act | United States (Illinois) | Candidate notice, consent, and 30-day data deletion |
| 11 | NYC Local Law 144 | United States (New York City) | Annual independent bias audits & 10-business-day prior candidate notice |
| 12 | UK Data (Use and Access) Act 2025 (s. 80) | United Kingdom | Automated decision-making & human intervention (UK GDPR Arts. 22A to 22D) |
| 13 | Quebec Law 25 (s. 12.1) | Canada (Quebec) | Notice and transparency for automated decisions |

### Wider Statutory Crosswalk (282 Jurisdictions)

To capture binding privacy, cybersecurity, financial, and evidentiary laws in jurisdictions without a standalone AI statute, all 16 themes were cross-walked against **14,546 requirement lines (13,035 in force) across 282 jurisdictions** via [lexlint.io/aaif/themes](https://lexlint.io/aaif/themes). Key general and sectoral instruments referenced as illustrative examples in this report include:

- **European Union & Member States:** GDPR (Arts. 5, 22, 33, 35), NIS2, EU Cyber Resilience Act (Art. 3(39) & Annex I), eIDAS 2 (Art. 41), EU MiFID II (Art. 17 & RTS 6), EU CRD IV, Germany BSIG, Italy Law 132/2025, Spain RDL 12/2018.
- **India:** Digital Personal Data Protection (DPDP) Act 2023 & DPDP Rules 2025 (rr. 6, 7, 8(3), 13), SEBI (Intermediaries) Regulations Reg. 16C (2025 Amendment) & CSCRF, Information Technology Act 2000 (ss. 7, 11(c), 43, 85), IT (Intermediary Guidelines) Amendment Rules 2026 (G.S.R. 120(E)), CERT-In Directions (i) to (vi) & Advisory CIAD-2026-0049 (non-binding), and Bharatiya Sakshya Adhiniyam 2023 (s. 63(4)).
- **Other Jurisdictions:** China PIPL, Generative AI Measures (Art. 11), & Deep Synthesis Provisions (Arts. 10 & 16); Singapore MAS breach rules; Kyrgyzstan Digital Code No. 178; US Federal Rules of Evidence 902(13) to (14), SEC Form 8-K, CIRCIA, California AB 621 / EO N-5-26, and Texas SB 441.

---

## Appendix B: AI and Agentic Frameworks Corpus (30 Frameworks)

The counts cited as *X of 30 frameworks* across Themes T01 to T16 refer to the following 30 instruments inventoried by the Working Group (5 AI-agnostic foundational instruments and 25 agentic-specific frameworks):

| # | Category | Framework / Instrument | Summary |
|---|----------|------------------------|---------|
| 1 | AI-Agnostic | [CRI AI RMF](https://cyberriskinstitute.org/artificial-intelligence-risk-management/) | Industry-led, financial sector-specific AI risk management framework. |
| 2 | AI-Agnostic | [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) | Lifecycle framework to identify, assess, govern, and mitigate AI system risks. |
| 3 | AI-Agnostic | [ISO/IEC 42001](https://www.iso.org/standard/42001) | Management system standard for establishing, implementing, and improving enterprise AI governance. |
| 4 | AI-Agnostic | [EU AI Act](https://artificialintelligenceact.eu/the-act/) | Risk-tiered regulatory framework for AI development, deployment, and oversight in the EU. |
| 5 | AI-Agnostic | [ISO/TC 68 and ISO/IEC JTC 1/SC 42 JWG 7](https://www.iso.org/committee/6794475.html) | Joint working group developing international standards for AI in financial services ([ISO/TC 68](https://www.iso.org/committee/49650.html)). |
| 6 | Agentic-Specific | [PAI: Prioritizing Real-Time Failure Detection in AI Agents](https://partnershiponai.org/wp-content/uploads/2025/09/agents-real-time-failure-detection.pdf) | Framework evaluating stakes, reversibility, and affordances for real-time agent failure detection. |
| 7 | Agentic-Specific | [PAI: Preparing for AI Agent Governance](https://partnershiponai.org/resource/preparing-for-ai-agent-governance/) | Governance roadmap guiding policymakers and researchers on AI agent oversight. |
| 8 | Agentic-Specific | [MLCommons AIR: Agentic Product Maturity Ladder](https://aistandardslab.org/agentic-product-maturity-ladder-v0-1/) | Systematic benchmarking framework assessing AI agent reliability across tasks. |
| 9 | Agentic-Specific | [OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) | Practical security guidance against prompt injection, tool abuse, memory poisoning, and exfiltration. |
| 10 | Agentic-Specific | [Project MindForge (MAS)](https://www.mas.gov.sg/schemes-and-initiatives/project-mindforge) | Financial-sector AI risk management framework and toolkit covering traditional, generative, and agentic AI. |
| 11 | Agentic-Specific | [NIST AI Agent Standards Initiative](https://www.nist.gov/artificial-intelligence/ai-agent-standards-initiative) | CAISI program advancing industry standards, community protocols, and agentic AI research. |
| 12 | Agentic-Specific | [NIST CAISI RFI: Securing AI Agent Systems](https://www.nist.gov/news-events/news/2026/01/caisi-issues-request-information-about-securing-ai-agent-systems) | Request for Information on secure development and deployment of AI agent systems (Jan 2026). |
| 13 | Agentic-Specific | [NIST NCCoE: Software and AI Agent Identity and Authorization](https://www.nccoe.nist.gov/projects/software-and-ai-agent-identity-and-authorization) | Draft concept paper applying identity and authorization standards to agentic AI (Feb 2026). |
| 14 | Agentic-Specific | [NIST COSAiS: SP 800-53 Control Overlays for Securing AI Systems](https://csrc.nist.gov/projects/cosais) | SP 800-53 control overlays including dedicated Single-Agent and Multi-Agent deployment profiles. |
| 15 | Agentic-Specific | [NIST CAISI Draft Guidelines (NIST AI 800-2)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.800-2.ipd.pdf) | Voluntary practices for automated benchmark evaluations of language models and AI agent systems. |
| 16 | Agentic-Specific | [CISA & International Partners: Careful Adoption of Agentic AI Services](https://www.cisa.gov/resources-tools/resources/careful-adoption-agentic-ai-services) | Security challenges and best practices for designing, deploying, and operating agentic AI services. |
| 17 | Agentic-Specific | [UC Berkeley CLTC: Agentic AI Risk-Management Standards Profile](https://cltc.berkeley.edu/wp-content/uploads/2026/02/Agentic-AI-Risk-Management-Standards-Profile.pdf) | Extends NIST AI RMF to address distinct risks of autonomous, tool-using agents. |
| 18 | Agentic-Specific | [ISO/IEC 22989: AI Terms and Definitions](https://www.iso.org/standard/74296.html) | Foundational international vocabulary and conceptual definitions for AI systems. |
| 19 | Agentic-Specific | [Singapore IMDA: Model AI Governance Framework for Agentic AI](https://www.imda.gov.sg/-/media/imda/files/about/emerging-tech-and-research/artificial-intelligence/mgf-for-agentic-ai.pdf) | Comprehensive governance framework addressing autonomy, accountability, and identity for AI agents. |
| 20 | Agentic-Specific | [WEF: AI Agents in Action](https://www.weforum.org/publications/ai-agents-in-action-foundations-for-evaluation-and-governance/) | Foundations for evaluation, autonomy classification, and responsible governance of AI agents. |
| 21 | Agentic-Specific | [OECD: The Agentic AI Landscape and Its Conceptual Foundations](https://www.oecd.org/en/publications/the-agentic-ai-landscape-and-its-conceptual-foundations_396cf758-en.html) | Analysis of recurring agentic AI features mapped to the OECD AI system definition. |
| 22 | Agentic-Specific | [CSA: Agentic NIST AI RMF Profile White Paper](https://labs.cloudsecurityalliance.org/agentic/agentic-nist-ai-rmf-profile-v1/) | Extensions to NIST AI RMF closing governance gaps for autonomous AI deployments. |
| 23 | Agentic-Specific | [Singapore CSA: Securing Agentic AI Discussion Paper](https://www.csa.gov.sg/resources/publications/securing-agentic-ai-a-discussion-paper/) | Surveys agentic attack surfaces including rogue actions and sensitive data disclosure. |
| 24 | Agentic-Specific | [CSA AAGATE: NIST AI RMF-Aligned Governance Platform](https://cloudsecurityalliance.org/blog/2025/12/22/aagate-a-nist-ai-rmf-aligned-governance-platform-for-agentic-ai) | Reference governance architecture translating NIST AI RMF principles into technical controls. |
| 25 | Agentic-Specific | [Singapore GovTech: Agentic Risk and Capability (ARC) Framework](https://govtech-responsibleai.github.io/agentic-risk-capability-framework/) | Technical governance framework with non-waivable "Cardinal" controls for agentic safety and security. |
| 26 | Agentic-Specific | [CSA: Agentic AI Red Teaming Guide](https://cloudsecurityalliance.org/artifacts/agentic-ai-red-teaming-guide) | Red teaming methodology covering permission escalation, orchestration flaws, and memory manipulation. |
| 27 | Agentic-Specific | [FINRA: Observations on AI Agents](https://www.finra.org/media-center/blog/observations-on-ai-agents) | U.S. financial-sector supervisory signal on agent autonomy, scope, auditability, and transparency. |
| 28 | Agentic-Specific | [FSB Report: Monitoring AI Adoption in the Financial Sector (Oct 2025)](https://www.fsb.org/uploads/P101025.pdf) | Supervisory report on AI adoption, data gaps, vulnerabilities, and cross-authority taxonomy alignment. |
| 29 | Agentic-Specific | [FINOS AI Governance Framework v2.0](https://www.finos.org/blog/finos-ai-governance-framework-v2.0-addressing-agentic-ai-risks-in-a-rapidly-evolving-landscape) | Financial-services AI governance-as-code framework expanded with an agentic AI risk catalogue. |
| 30 | Agentic-Specific | [Cyberspace Administration of China (CAC): AI Agent Policy Framework](https://www.cac.gov.cn/2026-05/08/c_1779979789523320.htm) | Sector-tiered implementation guidelines for safe, orderly AI agent development and adoption. |
