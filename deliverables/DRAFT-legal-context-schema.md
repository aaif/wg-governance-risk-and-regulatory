---
Working Group: Governance, Risk & Regulatory Alignment (AAIF)
Deliverable: Legal Context Schema (charter update, Operationalizing Governance)
Status: Draft v0.1, for WG review. Not a working group deliverable until the group approves it by consensus.
Last updated: December 3, 2026
Leads: Sean McDermott, Sriram Natarajan
License: CC-BY-4.0 (charter section 9)
---

# Legal Context Schema

**Disclosure:** the lead works on UnGovr.org and LexLint.io. UnGovr publishes the `urn:ungovr:` jurisdiction identifiers section 4 offers as a candidate (question 9); LexLint publishes the two open papers section 6 cites, and a law library that could be one source of legal-context data. The lead also proposed TRACE's `applicability-assessment` reference and GovOps' `x-jurisdictions` extension, and is listed as a contributor to Cedar RFC 101. Each is cited as one option, not the only way to do what it does.

## 1. What this is

### 1.1 Scope

The charter update ([PR #14](https://github.com/aaif/wg-governance-risk-and-regulatory/pull/14)) asks for "a standardized schema defining an agent's operative legal context (jurisdiction, delegation of authority, and compliance boundaries)."

This draft proposes what that schema should carry, what it should leave to each organization, and the questions the group needs to settle before writing it as a JSON Schema. It is a starting point for discussion, not a specification.

It has a companion. The group's best practice guide, *Operational Telemetry vs. Legal Records*, has its Layer 2 drive what a Legal Record keeps through five policy settings tied to a `legal_context_id`. This schema is the document that identifier names. Section 4 maps the five settings to fields.

"Context" here means the legal facts, classifications and constraints around a run. It is not a model's context window or an agent's memory, the subject of the proposed Agent Context and Memory working group ([working-group-proposals#5](https://github.com/aaif/working-group-proposals/issues/5)).

### 1.2 Where the line on legal work sits

The group's charter draws it. Under "Out of Scope", the working group will not "provide legal advice or compliance solutions", "endorse specific commercial solutions", or "provide legal commentary on the distribution of liability as it relates to the development or use of AI products or services". In scope are tracking regulations and standards, "regulatory alignment and misalignment", and adopting specifications for end-user verticals such as the FINOS AI Governance Framework. The charter update that adds this schema (PR #14) leaves the exclusions as they are. Beyond the charter, this draft found no Technical Committee guidance on legal work in deliverables. The Linux Foundation's antitrust notice, in each working group's README, sends questions on those matters to "your company counsel".

Within AAIF, the Security & Privacy working group draws the same line from the technical side: it may "understand regulatory requirements at a technical level" but does not interpret or prescribe regulatory compliance (its charter, out of scope). On November 12, after that day's GRR call, the proposed Attestation & Evidence working group set out its boundary with this group ([working-group-proposals#6](https://github.com/aaif/working-group-proposals/issues/6#issuecomment-6833097213)). Among GRR's questions is "What legal context applied to the action?" and among Attestation & Evidence's is "Which legal context does the record point to?". Whether a record holds up "before a regulator or a court" is for neither group: "Neither group gives legal advice." The proposal as revised for the Technical Committee's review on November 24 keeps the same line in its table of boundaries: GRR's is "What a law or regulator requires", and Attestation & Evidence's is "What a record establishes and how anyone can check it". This schema is where an organization writes down its answer to the first question and what a record points to for the second. The answer itself stays with counsel.

Other Linux Foundation projects that work near law draw it the same way:

| Project | What it does with law | Where it stops |
|---|---|---|
| FINOS AI Governance Framework | Publishes "extensive mappings to regulations, standards and guidance" beside its catalogue of risks and mitigations | It maps rules to controls; it does not say which rules bind a given firm |
| FINOS Common Domain Model, with ISDA's Digital Regulatory Reporting built on it | Shared rule logic computes regulatory reports | Each firm declares which reporting regimes apply to it and its role under each |
| OpenSSF, CRA Brief Guide for OSS Developers | Explains the EU Cyber Resilience Act's key concepts | "this guide is not legal advice"; for a specific situation, "consult your own legal counsel" |
| OpenChain (ISO/IEC 5230) | Sets what a license compliance program must have | It "does not provide legal guidance because that can only come from a legal expert assigned to advise an organization", and requires the organization to designate one |

This draft stays on the same side of that line:

- **It defines a format for counsel's conclusions and reaches none.** Facts, classifications and conclusions are kept apart, and the last two always name who made them and when (principle 1).
- **No field says that a deployment complies.** A constraint records that counsel approved it and what the engine does about it, not that it is met. No field or value calls a record defensible or admissible, or says it meets the law: the conclusions Attestation & Evidence keeps out of its own outputs.
- **The examples show the shape only.** They cite real provisions so the fields can be read, and they are not readings of what applies to any deployment.
- **The group publishes no constraint content for any law.** Who writes a constraint, and whether an organization adopts a set someone else maintains, is the organization's choice (question 4).
- **Duty, not liability.** `binds` and `carried_out_by` record whose duty counsel says a constraint is and who performs it. They say nothing about who is liable when an agent acts.
- **It endorses no product.** It names one vocabulary from the lead's organization, UnGovr's free jurisdiction identifiers, as a candidate for the group to accept or replace (question 9), and cites two of its open papers as prior art (section 6). ISO 3166 stays the default, so nothing in the schema depends on either.

## 2. The problem

Runtime policy engines (gateways, policy decision points, agent frameworks) already decide, on every call, whether an agent may take an action, whether a person must approve it, and what gets recorded. Many of those decisions depend on law, and law attaches to people and organizations, not to software. Whether a rule applies depends on who the parties to a run are, what role each one plays, and how the law reaches each of them:

- an organization, by where it is established;
- a person, by where they are;
- a system, by where it is placed on the market or put into service, or where its output is used.

[EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) Art. 2(1) and [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj) Art. 3(1) and (2) are two examples of these hooks.

An organization's counsel can decide which constraints apply to a deployment. Today there is no common way to hand that decision, and the facts it rests on, to the engine that has to act on it, or to the record that has to show it later.

Specifications are starting to carry pieces of it. TRACE can point a Trust Record at an assessor's signed statement of whether a provision applies to a party in a role (its `applicability-assessment` reference, registered in October 2026). OWASP GovOps' Authorization Capability Catalog lists the countries where a capability operates (`geography`). Cedar RFC 101, a draft policy store specification, lists the countries whose law an organization has determined applies to the decisions made under a store (`governance.jurisdictions`). SAFE v1.0 defines the approved scope an accountable principal gives an AI system. OpenSSF Gemara's policy layer, still experimental, records the regions a policy covers and the retention floors and ceilings it adopts. None of them carries the whole input an engine needs at runtime: the parties, the role each plays under each instrument, how the law reaches each one, the authority delegated, and the constraints counsel approved. Each team that needs it invents its own.

## 3. Proposed design principles

1. **The schema carries; it does not decide.** It keeps three kinds of statement apart:
    - **Facts** about a party: where an organization is established, where a person is, where a system is placed on the market.
    - **Classifications** a law makes: for example a consumer, a public body, a high-risk system.
    - **Conclusions**: that a constraint binds a party, in a role, and what the engine must do about it.

    Facts can be passed between organizations. Classifications and conclusions belong to the organization whose counsel made them: the schema records who made them and when, and never makes them. This is how the schema stays inside the charter's exclusion of legal advice and compliance solutions (section 1.2).

2. **Law binds parties, not agents.** An agent has no legal role of its own. An agent's operative legal context is the set of parties it acts for and with, the authority they have delegated to it, and the constraints that follow.
3. **A role belongs to the constraint, not the party.** One company can be a provider under one law, a controller under another and a processor for a customer, all in the same run.
4. **Who owes a duty is not always who carries it out.** A deployer's duty may be carried out by a provider's model, a tool server or a subagent.
5. **Unknown is a valid value.** Where a person is, or which role a party plays, is often not known at runtime. The schema says so rather than guessing, and each constraint says what the engine does when a fact it needs is unknown.
6. **Citable.** Every legal context has an identifier and a version, so a record can say which one was in force when a decision was made, and a later reader can tell which answers went stale.
7. **Small and neutral.** Borrow existing vocabulary (OASIS LegalRuleML, ISO 3166 codes, existing identity and delegation standards) rather than invent it. Define the document, not the engine.
8. **Written once per deployment, not once per case.** Facts that change from run to run (where a person is, where they live) arrive with the run. A constraint whose reach turns on one of them says so, and the engine applies the constraints whose conditions the run's facts meet.

```mermaid
flowchart LR
    C["Counsel<br/>approves the constraints"] -->|"writes once per deployment,<br/>a new version for each change"| L["Legal context<br/>parties and their facts, classifications,<br/>delegation, constraints"]
    R["Each run<br/>facts that change from run to run,<br/>such as where a person lives"] --> E["Policy engine<br/>selects the constraints<br/>the run's facts meet"]
    L -->|"id and version"| E
    E -->|"allow, block, require approval,<br/>record, do not record"| A["The agent's action"]
    E -->|"the id, the version and<br/>the constraints selected"| D[("Legal Record")]
```

*Figure 1. Counsel decides and the schema carries. The engine applies counsel's constraints to each run's facts, and the record names the version it relied on.*

## 4. What the schema carries

The charter names three things:

| Charter term | What the schema carries |
|---|---|
| Jurisdiction | For each party, the facts the law reaches it through (established in, located in, resident of, placed on the market in, output used in), each with its basis, either fixed for the deployment or supplied with each run |
| Delegation of authority | The approved scope, in SAFE v1.0's sense: who the agent acts for (the accountable principal), its permitted actions, targets and resources, its purpose, time limits and delegation limits, and the chain when an agent hands work to a subagent. A task request or the agent's own reading of it cannot widen the scope. For each constraint, the party that owes it and the party that carries it out |
| Compliance boundaries | The constraints counsel has approved. For each: its source (an instrument and provision, or an internal policy), the party it binds and in which role, the facts that bring it into play (`reaches_if`, the law's own hook as counsel reads it), its status, the dates it enters into force and applies from, who approved it and when, and the action the engine takes |

Each fact carries its basis, one of four values: `declared` (the party said so: an account, a configuration, a legal notice), `observed` (read from a signal at the hop where that signal exists), `resolved` (looked up from an identifier in a maintained dataset), or `unknown` (no basis).

A place is written as an ISO 3166 code: a country (`IE`), a first-level subdivision (`US-CO`), or the reserved code `EU`. Many laws attach lower, to a city or a county, where ISO 3166 has no code. For those, this draft proposes a candidate (question 9): the jurisdiction identifiers UnGovr, the lead's organization, publishes free under CC BY 4.0. They nest (the City of New York is `urn:ungovr:us/ny/city/new-york`) and each resolves to a public page for the body it names. On November 12, 2026 the list held 334,019 government bodies, every UN member state among them, with depth below the national level that varies by country; a body that is missing is added when someone reports it. A legal context that uses another vocabulary names it in `vocab`.

Proposed engine actions, a closed list:

| Action | Parameters |
|---|---|
| `allow` | none |
| `block` | none |
| `require_approval` | who approves, and what they must be shown |
| `record` | what is recorded; who holds the record (`held_by`, one party or more); whether it is written before the action, with the action blocked if it cannot be (`write_ahead`); whether content is kept or only a digest of it (`content`); how long it is kept (`retain`) |
| `do_not_record` | what is left out |

`retain` states a period, not a date: `at_least` (a floor) and `at_most` (a ceiling, after which the content is erased). A record turns the periods into dates when it is written, taking the latest floor and the earliest ceiling among the constraints that apply. A legal hold, listed at the level of the legal context with its scope and authority, suspends every ceiling it covers.

### What the companion guide's Layer 2 reads

| Layer 2 setting in *Operational Telemetry vs. Legal Records* | Where it lives in the schema |
|---|---|
| Party roles and jurisdictions | `parties` and their facts; `classifications`; the role in each constraint's `binds` |
| Material triggers and write-ahead rules | a constraint's `when`, with `action: record` and `write_ahead: true` |
| Custodial routing | `record.held_by` |
| Split-payload privacy boundary | `record.content: digest_only`, and `do_not_record` |
| Retention schedules, legal holds and erasure | `record.retain`, and `legal_holds` |

### Illustrative example

An employer established in Ireland uses a recruiting assistant built on a general-purpose model. The assistant hands CV parsing to a subagent run by a vendor established in the United States. The job is in Dublin, and candidates apply from anywhere.

The citations show the shape only. They are not a reading of what applies to any deployment. Official texts: [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [Colorado SB 26-189](https://leg.colorado.gov/bill_files/116432/download).

```mermaid
flowchart LR
    EMP["Employer, established in Ireland<br/>deployer under the AI Act,<br/>controller under GDPR"]
    RA["Recruiting assistant<br/>an agent: no legal role of its own"]
    CV["CV parser<br/>a subagent"]
    VEN["Parsing vendor,<br/>established in the US"]
    CAN["Candidate<br/>where they are and live<br/>arrive with each run"]
    EMP -->|"delegates screening,<br/>scheduling and rejections"| RA
    RA -->|"delegates CV parsing"| CV
    VEN -->|"operates"| CV
    RA -->|"screens"| CAN
    VEN -.->|"carries out the employer's<br/>duty to minimize (c-minimize)"| EMP
    CAN -.->|"a Colorado residence<br/>brings in c-co-notice"| EMP
```

*Figure 2. The example's parties. Every constraint binds the employer; the agents carry no role; the vendor carries out one of the employer's duties; and a fact about the candidate, supplied with the run, decides whether one more constraint applies.*

```yaml
legal_context:
  id: lc-0001                                # what a record cites as legal_context_id
  version: 4
  issued_by: org:example-employer            # whose counsel stands behind it
  approved: {by: "Legal department", date: 2026-11-01}
  valid: {from: 2026-11-01, until: 2027-04-30}

  parties:
    - id: org:example-employer
      kind: organization
      facts:
        established_in: {value: [IE], basis: declared}
    - id: person:candidate
      kind: natural_person
      facts:                                 # supplied with each run, not fixed here
        located_in: {per_run: true}          # where they apply from
        resident_of: {per_run: true}         # where they live; some laws use this instead
    - id: org:parsing-vendor
      kind: organization
      facts:
        established_in: {value: [US], basis: declared}

  resources:
    - id: requisition:1142
      facts:
        work_located_in: {value: [IE], basis: declared}

  classifications:                           # made by counsel, carried here
    - subject: agent:recruiting-assistant
      class: high_risk
      under: {instrument: "EU AI Act", provision: "Art. 6(2), Annex III"}
      by: org:example-employer

  delegation:                                # approved scope, per hop
    - principal: org:example-employer        # the accountable principal
      agent: agent:recruiting-assistant
      scope:
        actions: [screen_applications, schedule_interviews, send_rejection]
        resources: [requisition:1142]
        purpose: "fill requisition 1142"
        until: 2026-12-31
        may_delegate: [parse_cv]
    - principal: agent:recruiting-assistant
      agent: agent:cv-parser
      operated_by: org:parsing-vendor
      scope:
        actions: [parse_cv]
        resources: [requisition:1142]
        until: 2026-12-31
        may_delegate: []

  constraints:
    - id: c-keep-logs
      source: {instrument: "EU AI Act", provision: "Art. 26(6)"}
      binds: {party: org:example-employer, role: deployer}
      status: in_force                       # the Regulation is in force...
      applies_from: 2027-12-02               # ...this provision applies from this date
      action: record
      record:
        what: "logs the system automatically generates, to the extent they are under the deployer's control"
        held_by: [org:example-employer]
        retain: {at_least: P6M}

    - id: c-minimize
      source: {instrument: "GDPR", provision: "Art. 5(1)(c)"}
      binds: {party: org:example-employer, role: controller}
      carried_out_by: org:parsing-vendor     # its parser drops the free text
      concerns: person:candidate
      status: in_force
      action: do_not_record
      what: "CV free text not needed for the screening decision"

    - id: c-human-review
      source: {policy: "Hiring policy HP-4"}   # internal policy, not law
      binds: {party: org:example-employer}
      action: require_approval
      when: "rejection message to a candidate"
      approval: {by: "recruiter on the requisition", shown: "the message and the screening result"}
      if_unknown: require_approval

    - id: c-record-rejections
      source: {policy: "Hiring policy HP-4"}
      binds: {party: org:example-employer}
      action: record
      when: "rejection message to a candidate"
      record:
        what: "the approval, the message sent, and the screening result it rests on"
        held_by: [org:example-employer]
        write_ahead: true                    # if this cannot be written first, block the send
        content: digest_only                 # the message itself stays in a separate store
        retain: {at_least: P6M, at_most: P2Y}

    - id: c-co-notice
      source: {instrument: "Colorado SB 26-189", provision: "C.R.S. 6-1-1704(1)"}
      binds: {party: org:example-employer, role: deployer}   # counsel's reading: it does business in Colorado
      reaches_if:                            # the law's own hooks, as counsel reads them
        any:
          - {fact: person:candidate.resident_of, in: [US-CO]}
          - {fact: requisition:1142.work_located_in, in: [US-CO]}
      status: enacted                        # not yet in force...
      in_force_from: 2027-01-01              # ...from this date
      action: block
      when: "screening an application"
      unless: "the candidate has been given the notice"
      if_unknown: block                      # no residence given: no screening without the notice

  legal_holds: []                            # a hold names its scope and authority, and suspends at_most
```

Each role above (deployer, controller) is the instrument's own term. Whether the schema also needs a common role list that works across instruments is question 5 below.

### Many places, one context

A candidate can apply from any country, and from places inside it. Counsel does not write a legal context for each combination. They write one for the deployment, and a constraint whose reach turns on a fact that changes from run to run says so in `reaches_if`. Each run brings its facts, and the engine selects the constraints whose conditions they meet.

| A run where the candidate ... | Constraints selected |
|---|---|
| lives in Germany, or anywhere no constraint names | `c-keep-logs`, `c-minimize`, `c-human-review`, `c-record-rejections` |
| lives in Colorado | the same four, and `c-co-notice` from January 1, 2027 |
| gives no place of residence | the same four, and `c-co-notice` through its `if_unknown` |

This keeps counsel's work in proportion to the laws that reach the parties, not to the places a person can be:

- **Most places add nothing.** The employer is established in Ireland, so [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj) reaches its processing "regardless of whether the processing takes place in the Union or not" (Art. 3(1)), and the [AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) reaches it as a deployer established in the Union (Art. 2(1)(b)). Where the candidate is changes neither, so the four constraints with no `reaches_if` apply to every run.
- **Laws that reach through the person each use their own hook.** Colorado's [new law on automated decision-making technology](https://leg.colorado.gov/bill_files/116432/download) reaches a job applicant who is a Colorado resident, or whose opportunity in Colorado is being evaluated. New York City's [law on automated employment decision tools](https://codelibrary.amlegal.com/codes/newyorkcity/latest/NYCadmin/0-0-0-135598) bars using one "in the city" without a bias audit, while its notice duty runs to candidates who reside in the city. Where a person is and where they live are different facts, so the schema carries both.
- **A missing fact has a set answer.** `if_unknown` says what the engine does when a run cannot supply the fact. Counsel can also apply a constraint to everyone instead of tracking the fact, for example by giving every candidate the notice.
- **A fact about a person stays with the run.** Where a candidate lives is personal data. The context names the fact and the basis a run must give it, never the value. The run hands the value to the engine, and the record keeps it only where a constraint's `record` asks for it. Telemetry can carry which constraints a run selected, not the fact, in line with the draft rule in [wg-observability-and-traceability#75](https://github.com/aaif/wg-observability-and-traceability/pull/75) that telemetry carries the result of a check and none of the attributes behind it.
- **Constraints combine by rule, not by hand.** Where several apply to one action, `block` outranks `require_approval`, which outranks `allow`. Every `record` that applies is kept, with retention combined as above. Where two cannot be reconciled (a floor later than a ceiling, or `record` and `do_not_record` on the same content), the action waits for approval and the conflict goes to counsel. Question 10 asks whether the schema should fix these rules.
- **A change in one law touches one constraint.** Counsel edits that entry and issues a new version of the context. Records made under the old version still name the version they relied on.

Counsel can also adopt a set of constraints for one instrument that someone else maintains (outside counsel, an industry body, a vendor), the way firms using ISDA's Digital Regulatory Reporting take shared rule logic and declare which regimes apply to them. The legal context still says who wrote each constraint and who approved it (question 4).

## 5. Where it fits

- **Who writes it:** the organization deploying the agent (its counsel or compliance function), or a party it chooses. The schema does not care who supplies a reading, only that the reading is attributed and dated.
- **How it is made:** a legal context is a YAML or JSON file. Counsel's reading usually starts as prose, and whoever turns it into a file writes it by hand, from a template, or generates it from the organization's own records of its parties and data flows. The file is kept under version control, and each approved change is a new `version`. Any JSON Schema 2020-12 validator checks it before an engine loads it, and an editor that reads the schema can suggest fields and flag mistakes while it is written. An engine takes the file as it is, in `context`, or translated into its own policy language (CEL, Rego, Cedar); the group could specify that translation later. The example in section 4 was written by hand and checked with the Python `jsonschema` package. Question 13 asks what tooling the group should publish.
- **Who reads it:** policy engines at runtime (for example CEL in agentgateway, Rego in OPA, Cedar, and plain-language constraints a model judges against each proposed tool call), agent frameworks, and the record. In a Cedar or OpenID AuthZEN request (principal or subject, action, resource, context), the legal context rides in `context`: the engine receives the `legal_context_id`, its version, and the constraints that bind the parties to this call. Workflow engines read it too: the Workflows & Process Integration group's draft human checkpoint primitive leaves "which actions need one under a given regulation" to this group ([wg-workflows-and-process-integration#54](https://github.com/aaif/wg-workflows-and-process-integration/pull/54), open). A `require_approval` constraint is where a legal context answers that, with who approves and what they must be shown.
- **Where else it may be used:** control policies. OpenSSF Gemara's Layer 3 Policy ([`policy.cue`](https://github.com/gemaraproj/gemara/blob/main/policy.cue), experimental, on its main branch) records where a policy applies (`scope`, with `geopolitical` regions as free text) and the retention floors and ceilings it adopts, each citing the schedule entry it implements. A legal context could fill both, as the table below shows. The FINOS AI Governance Framework's proposed RFC series (finos/ai-governance-framework#435) would publish AIGF's mitigations as Gemara catalogs that such a policy imports.
- **What the record shows:** the legal context in force when a decision was made is part of what a Legal Record has to show. A record cites it by `legal_context_id` and version, as the companion guide's Layer 2 describes, with the run's facts and the constraints they selected. A TRACE record's `applicability-assessment` reference can point at the statement behind one of this schema's conclusions. FINOS AIGF's proposed runtime policy and evidence reference (finos/ai-governance-framework#340) keeps a durable decision record apart from OpenTelemetry spans, with the rule, the policy digest and the decision; the `legal_context_id` and version would be one more field there. The same goes for the Workflows group's draft audit record primitive, which records who decided, on which version and when. An evidence bundle of the kind Attestation & Evidence proposes can attest that it is whole and point to a legal context for whether it meets an obligation, the split GRR suggested on [working-group-proposals#6](https://github.com/aaif/working-group-proposals/issues/6): record completeness kept apart from regulatory sufficiency.
- **How it travels:** within one organization it is configuration. Across organizations and subagent hops, facts may travel with the call while classifications and conclusions stay with their owner. Protocol bindings (MCP `_meta`, A2A extensions, HTTP headers, W3C Baggage) are question 12 below. For telemetry, two open threads point to an answer: OpenTelemetry's proposal for opaque governance references at agent decision points ([semantic-conventions-genai#239](https://github.com/open-telemetry/semantic-conventions-genai/issues/239)), which the Observability & Traceability group's seams document supports ([#67](https://github.com/aaif/wg-observability-and-traceability/pull/67), merged November 25), and that group's draft rule that a span carries the result of a check, never the attributes behind it (#75). A `legal_context_id` and version are the same for every run of a deployment and name no person, so they can travel as such a reference. A run's facts about a person cannot.

### What a Gemara policy could read

| Legal Context Schema | Gemara Layer 3 Policy |
|---|---|
| `record.retain.at_least` | a retention obligation of kind `minimum` |
| `record.retain.at_most` | a retention obligation of kind `maximum` |
| the constraint's `source` | the obligation's `implements` citation |
| the places in `reaches_if` | `scope.in.geopolitical` |
| `legal_holds` | no counterpart yet |
| the parties and the role each plays under an instrument | `stakeholders` (added December 1): parties, roles named in free text, and the assignments the policy's responsible and accountable slots point to; no field says which instrument a role is held under |

Gemara measures a retention period from `collected-at` or from an event the policy declares, and accepts only date components (no `PT1H`). Appendix A takes the same duration form; whether `retain` should also take an anchor event is part of question 11.

## 6. Prior art to review

- **OASIS LegalRuleML Core 1.0:** jurisdiction metadata, obligation, prohibition and permission types, and temporal validity that separates a rule being in force from it being applicable. A source of field names.
- **Derivatives trade reporting:** in FpML and ISDA's Digital Regulatory Reporting (built on FINOS's Common Domain Model), each party's reporting regimes and its role under each regime are declared input, set by each firm, and shared rules compute the report: the same split between what the firm decides and what shared rules do.
- **Authorization requests:** OpenID AuthZEN Authorization API 1.0 and Cedar both take a subject or principal, an action, a resource and a context. Their `context` is where a legal context can ride.
- **Delegation:** SAFE v1.0's definition of approved scope; OAuth 2.0 Token Exchange (RFC 8693) and its `act` claim; the AAIF Identity & Trust WG's Reference Architecture v1 (October 21), which keeps delegation chains apart from accountability chains, and its work on action records and consent receipts.
- **Records:** TRACE's `applicability-assessment` reference (registered October 2026; proposed by this draft's lead in trace-spec #445), the Observability & Traceability WG's trace model and its draft `agent.accountability.*` attributes (an open pull request), FINOS AIGF's proposed runtime reference and its durable decision record (finos/ai-governance-framework#340), the Workflows & Process Integration WG's draft human checkpoint and audit record primitives (wg-workflows-and-process-integration#54), the boundary between GRR and the proposed Attestation & Evidence WG (working-group-proposals#6), OpenTelemetry's opaque governance references (semantic-conventions-genai#239), and the companion guide.
- **Policy:** OpenSSF Gemara's Layer 3 Policy, its `scope` dimensions and its `retention-obligations` (floors and ceilings, each citing what it implements, measured from collected-at or a declared anchor).
- **Proposals from the lead's organization** (UnGovr, publishing as LexLint, both CC BY 4.0): [Jurisdictional context](https://lexlint.io/open/jurisdictional-context), a way to carry, for each party to a call, which jurisdiction's law reaches it, and the source of the four basis values; and [Logs that expire](https://lexlint.io/open/logs-that-expire), on retention floors, ceilings and legal holds, the source of `retain`.
- **Capabilities:** the OWASP GovOps Authorization Capability Catalog, whose `geography` lists where a capability operates, and an `x-jurisdictions` extension proposed by this draft's lead and documented beside `geography` in the catalog's proposed format (GovOpsWG/GovOps#61, merged November 26; its editor plans to carry it into v0.3): ISO 3166-1 codes for the jurisdictions whose law the organization has determined applies, with the basis left to the control mapping.
- **Policy stores:** Cedar RFC 101, the draft policy store specification ([cedar-policy/rfcs#101](https://github.com/cedar-policy/rfcs/pull/101), an open pull request, with this draft's lead among its contributors), whose optional `governance.jurisdictions` lists, as lowercase ISO 3166-1 alpha-2 codes, the jurisdictions whose law the organization has determined applies to decisions made under the store. The list is informational, and the statute and provision behind each code stay in the control mapping. Its open questions are how to name law that is not national (EU-wide law, a US state's statutes) and whether a store should pin a dated version of the instrument behind a code; a constraint's `source` here does the second.

## 7. Proposed path

| When | What |
|---|---|
| December 2026 | This discussion draft, with a first-cut JSON Schema (Appendix A) that stays incomplete until the questions are settled. Comments on the pull request, and answers to the questions below |
| January 2027 | The schema revised to the group's answers, with YAML examples, and three worked examples: a cross-border data transfer, data access controls, subagent delegation. Joint sessions with Identity & Trust (delegation), Observability & Traceability (records), Workflows & Process Integration (approval gates), and Attestation & Evidence if its trial starts |
| February 2027 | Working group review and consensus, and a decision on where the schema lives |

## 8. Questions for the group

Thirteen questions, in four areas. Appendix A stays a first cut until they are settled, and each of its provisional parts names the question it waits on.

### 8.1 Scope and the line on legal work

What the schema covers, and where it stops so the group stays inside its charter's exclusion of legal advice and compliance solutions (section 1.2).

1. **Scope.** Does "compliance boundaries" mean counsel-approved constraints, as this draft reads it? Is the split between facts, classifications and conclusions the right way to stay inside "will not provide legal advice or compliance solutions"? The AAIF taxonomy has accepted "risk classification" with its definition pending; the proposed one ([#92](https://github.com/aaif/ws-taxonomy-landscape/pull/92)) is a deployment's own tier of potential harm, which this draft would keep apart from a classification under a named instrument.
2. **Subject.** Is the schema about the agent, or about the parties around it? This draft takes the parties and derives the agent's context from them.
3. **Sources.** Do voluntary frameworks (NIST AI RMF, ISO/IEC 42001) and internal policies belong in the schema as constraint sources, marked as such, or only binding law?
4. **Shared constraint sets.** Should a legal context be able to adopt a set of constraints someone else maintains for one instrument, recording who maintains it and who adopted it? Section 1.2 keeps the group itself from publishing any.

### 8.2 Parties, roles and delegation

Law binds parties, not agents (principle 2). How the schema names the role each party plays, and how it relates to delegation work in other groups.

5. **Roles.** Each instrument's own role terms, a common list across instruments (maker or provider, operator or deployer, user, counterparty, data subject, affected person, assessor), or both? The AAIF taxonomy has no party-role terms yet. An open proposal ([ws-taxonomy-landscape#94](https://github.com/aaif/ws-taxonomy-landscape/pull/94)) would define "principal" as "a natural or legal person whose identity, authority, or interests are represented by an agent's action", which matches principle 2.
6. **Delegation.** Adopt SAFE's approved scope and reference Identity & Trust's work, carrying only the legal side here (who owes a duty, who carries it out)? Or define delegation in this schema? Identity & Trust's Reference Architecture v1 already keeps delegation chains apart from accountability chains, its [#30](https://github.com/aaif/wg-identity-and-trust/issues/30) asks it to own delegation evidence across hops, and the Attestation & Evidence boundary leaves delegation of authority with GRR and Identity & Trust.

### 8.3 How the law reaches a run

The facts that bring a constraint into play, how sure each one is, how a place is named, and what happens when several constraints apply to one action.

7. **Hooks.** Are establishment, location, placing on the market and where output is used enough, or does the schema need others (for example where a harm occurs)?
8. **Basis.** Are `declared`, `observed`, `resolved` and `unknown` enough, or does a fact also need `verified` (checked against an authoritative register)?
9. **Place identifiers.** ISO 3166 stops one level below the country. Should a legal context name finer places with UnGovr's `urn:ungovr:` jurisdiction identifiers, the candidate in section 4, with another vocabulary, or only through `vocab`? Cedar RFC 101 has the same question open for its country codes, and says it and the GovOps catalog's `x-jurisdictions` should resolve it together, so one answer could serve all three.
10. **Selection and combination.** Should the schema fix how `reaches_if` is written and how the constraints a run selects combine (the stricter action, the latest floor and earliest ceiling, a conflict held for approval), or leave combination to each engine?

### 8.4 Records, transport and tooling

What leaves the legal context: what a record keeps, how the context travels between organizations and hops, and what the group publishes beside the schema.

11. **Records.** Are the `record` parameters (`held_by`, `write_ahead`, `content`, `retain`) the right set for the companion guide's Layer 2? Should legal holds live in the legal context, or only in the record system? Should `retain` also take an anchor event (the end of a hiring process, say), as Gemara's retention obligations do?
12. **Transport.** Is how the context travels across organizations and subagent hops in scope for the first version, or later? Section 5 notes two open telemetry threads that point to an answer for spans.
13. **Review and tooling.** Which tools and specifications should the January draft be checked against first? Should the group publish, beside the schema, a template, a validation command, or a reference translation into one policy language?

## Appendix A. Draft JSON Schema

A first cut, so the fields in section 4 can be read as a schema and the example tested against it. **It is not complete.** It is complete only when section 8 has no open questions for the group, and it was written on November 12, 2026, when 13 were open. Each part that depends on an open question names it in `$comment`. The YAML example in section 4 validates against it (JSON Schema 2020-12).

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Legal Context Schema, draft v0.1",
  "description": "First cut, written November 12, 2026, when 13 questions in section 8 of the discussion draft were open. It is complete only when section 8 has no open questions for the group. A $comment names the question each provisional part depends on.",
  "type": "object",
  "required": ["legal_context"],
  "properties": {
    "legal_context": {
      "type": "object",
      "required": ["id", "version", "issued_by", "approved", "parties", "constraints"],
      "properties": {
        "id": {"type": "string", "minLength": 1, "description": "What a record cites as legal_context_id."},
        "version": {"type": "integer", "minimum": 1},
        "issued_by": {"$ref": "#/$defs/ref", "description": "The party whose counsel stands behind this context."},
        "approved": {"$ref": "#/$defs/approval_record"},
        "valid": {
          "type": "object",
          "required": ["from"],
          "properties": {
            "from": {"$ref": "#/$defs/date"},
            "until": {"$ref": "#/$defs/date"}
          },
          "additionalProperties": false
        },
        "vocab": {
          "type": "string",
          "format": "uri",
          "description": "The vocabulary places are drawn from, when not ISO 3166 or urn:ungovr identifiers.",
          "$comment": "Question 9."
        },
        "parties": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/party"}},
        "resources": {"type": "array", "items": {"$ref": "#/$defs/resource"}},
        "classifications": {"type": "array", "items": {"$ref": "#/$defs/classification"}},
        "delegation": {"type": "array", "items": {"$ref": "#/$defs/hop"}, "$comment": "Question 6."},
        "constraints": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/constraint"}},
        "legal_holds": {"type": "array", "items": {"$ref": "#/$defs/legal_hold"}, "$comment": "Question 11."}
      },
      "additionalProperties": false
    }
  },
  "additionalProperties": false,
  "$defs": {
    "ref": {
      "type": "string",
      "pattern": "^[a-z][a-z_]*:\\S+$",
      "description": "A party, agent or resource reference, such as org:example-employer."
    },
    "date": {"type": "string", "format": "date"},
    "duration": {
      "type": "string",
      "pattern": "^P(?:\\d+Y(?:\\d+M)?(?:\\d+W)?(?:\\d+D)?|\\d+M(?:\\d+W)?(?:\\d+D)?|\\d+W(?:\\d+D)?|\\d+D)$",
      "description": "An ISO 8601 duration with date components only, such as P6M, the form OpenSSF Gemara uses for retention.",
      "$comment": "Question 11."
    },
    "place": {
      "type": "string",
      "anyOf": [
        {"pattern": "^[A-Z]{2}(-[A-Z0-9]{1,3})?$", "description": "ISO 3166-1 alpha-2, ISO 3166-2, or the reserved EU."},
        {"pattern": "^urn:ungovr:[a-z0-9]+(/[a-z0-9-]+)*$", "description": "A jurisdiction identifier in the ungovr URN namespace UnGovr publishes, for places ISO 3166 does not code."},
        {"pattern": "^[a-z][a-z0-9+.-]*:\\S+$", "description": "An identifier from the vocabulary named in vocab."}
      ],
      "$comment": "Question 9."
    },
    "basis": {
      "enum": ["declared", "observed", "resolved", "unknown"],
      "$comment": "Question 8."
    },
    "fact": {
      "oneOf": [
        {
          "type": "object",
          "required": ["value", "basis"],
          "properties": {
            "value": {
              "oneOf": [
                {"$ref": "#/$defs/place"},
                {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/place"}}
              ]
            },
            "basis": {"$ref": "#/$defs/basis"}
          },
          "additionalProperties": false
        },
        {
          "type": "object",
          "required": ["per_run"],
          "properties": {
            "per_run": {"const": true, "description": "Supplied with each run, with its own basis."},
            "from": {"type": "string", "description": "Where the run gets it, such as the application form."}
          },
          "additionalProperties": false
        }
      ]
    },
    "facts": {
      "type": "object",
      "propertyNames": {"pattern": "^[a-z][a-z_]*$"},
      "additionalProperties": {"$ref": "#/$defs/fact"},
      "description": "Keys used in the draft: established_in, located_in, resident_of, placed_on_market_in, output_used_in, work_located_in.",
      "$comment": "Question 7."
    },
    "party": {
      "type": "object",
      "required": ["id", "kind"],
      "properties": {
        "id": {"$ref": "#/$defs/ref"},
        "kind": {"enum": ["organization", "natural_person"], "$comment": "Question 2."},
        "facts": {"$ref": "#/$defs/facts"}
      },
      "additionalProperties": false
    },
    "resource": {
      "type": "object",
      "required": ["id"],
      "properties": {
        "id": {"$ref": "#/$defs/ref"},
        "facts": {"$ref": "#/$defs/facts"}
      },
      "additionalProperties": false
    },
    "source": {
      "oneOf": [
        {
          "type": "object",
          "required": ["instrument", "provision"],
          "properties": {
            "instrument": {"type": "string"},
            "provision": {"type": "string"}
          },
          "additionalProperties": false
        },
        {
          "type": "object",
          "required": ["policy"],
          "properties": {"policy": {"type": "string"}},
          "additionalProperties": false
        }
      ],
      "$comment": "Question 3."
    },
    "approval_record": {
      "type": "object",
      "required": ["by", "date"],
      "properties": {
        "by": {"type": "string"},
        "date": {"$ref": "#/$defs/date"}
      },
      "additionalProperties": false
    },
    "classification": {
      "type": "object",
      "required": ["subject", "class", "under", "by"],
      "properties": {
        "subject": {"$ref": "#/$defs/ref"},
        "class": {"type": "string"},
        "under": {"$ref": "#/$defs/source"},
        "by": {"$ref": "#/$defs/ref"}
      },
      "additionalProperties": false
    },
    "hop": {
      "type": "object",
      "required": ["principal", "agent", "scope"],
      "properties": {
        "principal": {"$ref": "#/$defs/ref"},
        "agent": {"$ref": "#/$defs/ref"},
        "operated_by": {"$ref": "#/$defs/ref"},
        "scope": {
          "type": "object",
          "required": ["actions"],
          "properties": {
            "actions": {"type": "array", "minItems": 1, "items": {"type": "string"}},
            "resources": {"type": "array", "items": {"$ref": "#/$defs/ref"}},
            "purpose": {"type": "string"},
            "until": {"$ref": "#/$defs/date"},
            "may_delegate": {"type": "array", "items": {"type": "string"}}
          },
          "additionalProperties": false
        }
      },
      "additionalProperties": false
    },
    "condition": {
      "oneOf": [
        {
          "type": "object",
          "required": ["fact", "in"],
          "properties": {
            "fact": {"type": "string", "pattern": "^[a-z][a-z_]*:[^.\\s]+\\.[a-z][a-z_]*$", "description": "A party's or resource's fact, such as person:candidate.resident_of."},
            "in": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/place"}}
          },
          "additionalProperties": false
        },
        {
          "type": "object",
          "required": ["any"],
          "properties": {"any": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/condition"}}},
          "additionalProperties": false
        },
        {
          "type": "object",
          "required": ["all"],
          "properties": {"all": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/condition"}}},
          "additionalProperties": false
        }
      ],
      "$comment": "Question 10."
    },
    "action": {"enum": ["allow", "block", "require_approval", "record", "do_not_record"]},
    "record": {
      "type": "object",
      "required": ["what", "held_by"],
      "properties": {
        "what": {"type": "string"},
        "held_by": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/ref"}},
        "write_ahead": {"type": "boolean", "default": false},
        "content": {"enum": ["full", "digest_only"], "default": "full"},
        "retain": {
          "type": "object",
          "minProperties": 1,
          "properties": {
            "at_least": {"$ref": "#/$defs/duration"},
            "at_most": {"$ref": "#/$defs/duration"}
          },
          "additionalProperties": false
        }
      },
      "additionalProperties": false,
      "$comment": "Question 11."
    },
    "constraint": {
      "type": "object",
      "required": ["id", "source", "binds", "action"],
      "properties": {
        "id": {"type": "string", "minLength": 1},
        "source": {"$ref": "#/$defs/source"},
        "binds": {
          "type": "object",
          "required": ["party"],
          "properties": {
            "party": {"$ref": "#/$defs/ref"},
            "role": {"type": "string", "description": "The instrument's own role term.", "$comment": "Question 5."}
          },
          "additionalProperties": false
        },
        "carried_out_by": {"$ref": "#/$defs/ref"},
        "concerns": {"$ref": "#/$defs/ref"},
        "reaches_if": {"$ref": "#/$defs/condition"},
        "status": {"enum": ["proposed", "enacted", "in_force", "repealed"]},
        "in_force_from": {"$ref": "#/$defs/date"},
        "applies_from": {"$ref": "#/$defs/date"},
        "approved": {"$ref": "#/$defs/approval_record", "description": "When a constraint was approved apart from the context."},
        "action": {"$ref": "#/$defs/action"},
        "when": {"type": "string"},
        "unless": {"type": "string"},
        "if_unknown": {"$ref": "#/$defs/action"},
        "approval": {
          "type": "object",
          "required": ["by", "shown"],
          "properties": {
            "by": {"type": "string"},
            "shown": {"type": "string"}
          },
          "additionalProperties": false
        },
        "record": {"$ref": "#/$defs/record"},
        "what": {"type": "string"}
      },
      "additionalProperties": false,
      "allOf": [
        {"if": {"properties": {"action": {"const": "record"}}}, "then": {"required": ["record"]}},
        {"if": {"properties": {"action": {"const": "require_approval"}}}, "then": {"required": ["approval"]}},
        {"if": {"properties": {"action": {"const": "do_not_record"}}}, "then": {"required": ["what"]}}
      ]
    },
    "legal_hold": {
      "type": "object",
      "required": ["id", "scope", "authority", "from"],
      "properties": {
        "id": {"type": "string"},
        "scope": {"type": "string"},
        "authority": {"type": "string"},
        "from": {"$ref": "#/$defs/date"},
        "until": {"$ref": "#/$defs/date"}
      },
      "additionalProperties": false,
      "description": "Suspends every retain.at_most it covers."
    }
  }
}
```
