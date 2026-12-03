# D3a – Application Owner Questionnaire

> **Owner:** Backend Systems (IT) · **Status:** Draft · **Used in:** task T10, onboarding step 3a
> Discovery questions for the **application owner**, who in this organisation is both the **business and the technical owner** of the backend system. Answers go straight into that system's readiness assessment ([D3](readiness-assessment-template.md)).
> ★ = ask in the first session; enough to judge eligibility and rough complexity.

**Environment assumptions:** on-premises VMware; enterprise IdP custom-built on Active Directory and PingID; most applications sign users in with SAML; F5 BIG-IP is the API gateway; credentials follow the organisation's OAuth 2.0 standard (see [D2 §3.3](backend-solution-design.md#33-identity-end-user-first-service-account-as-fallback)).

## How to run it

The owner holds both roles, so this is **one person over two sessions**, not two parallel conversations.

| Session | Length | Covers | Who attends | Outcome |
|---|---|---|---|---|
| **1. Eligibility and business view** | ~60 min | ★ questions, plus sections 1, 2, 7, 9 | Application owner | Likely eligible or not, first view of complexity, who must attend session 2 |
| **2. Technical deep dive** | ~90 min | Sections 3, 4, 5, 6, 8 | Application owner **plus their delegates**: DBA, a developer or vendor contact who knows the access-rule logic and APIs, the VM / infrastructure administrator | Enough detail to choose read path, identity tier and access option |

**Before session 1**
* Send this questionnaire ahead, so the owner can line up delegates and documentation.
* Bring the [controls-by-layer diagram](controls-by-layer.svg) and the access-control options (D2 §3.6). Owners answer the access-rule questions far better when they can see the choices.

**Because one person holds both roles**
* **Verify technical answers independently.** There's no internal business-vs-technical check, so measure load yourself for ≥ 2 weeks (task T11) rather than relying on estimates, and confirm access rules with the differential test (T20a) rather than the description alone.
* **Keep separate sign-offs for data.** Data classification, data classes approved for LLM processing and compliance obligations (Q6, Q7, Q45) also need Security and Privacy sign-off. In D3, the owner and Security sign separately.
* **Make trade-offs explicit.** A sponsor-custodian may lean towards more access (business) or towards refusing anything risky (technical). Put the options to them (Q44) and record the decision and rationale in D3.
* **Agree their time up front (Q39).** A dual owner is often the bottleneck for the whole backend.

## 1. Business context and value

| # | Question | Why it matters | Feeds D3 |
|---|---|---|---|
| Q1 ★ | Which business processes does the application support, and how critical is it (outage impact, regulatory obligations)? | Sets the level of caution and the priority | §2 |
| Q2 ★ | Which AI use cases would you support against this system, and which would you not allow? | Scopes the published operations. Surfaces objections early. | §3 |
| Q3 | Who would use them: which roles, roughly how many people, and when? | Demand forecast and quota | §3, §4 |
| Q4 | What value do you expect (time saved, fewer manual lookups, faster answers)? | Justifies effort and prioritisation | §1 |
| Q5 ★ | What concerns you most about AI accessing this system? | Finds the real constraint (load, data, reputation) before design | §9 |

## 2. Data and sensitivity

| # | Question | Why it matters | Feeds D3 |
|---|---|---|---|
| Q6 ★ | What data does the system hold, and what is its classification? Any personal, health, financial or otherwise regulated data? | Eligibility, masking, privacy assessment | §6 |
| Q7 ★ | Is there data that must **never** be sent to an AI / LLM provider, or must not leave the environment? | Field exclusions. Data residency. | §6 |
| Q8 | Are you the data owner, or a custodian for another business owner? | Who else must sign off | §9 |
| Q9 | Are there legal, retention or contractual limits on how the data may be used or copied? | May rule out copies (ODS / replica) | §6, §7 |
| Q10 | Do free-text fields hold content from outside parties (emails, customer notes, uploaded documents)? | Prompt-injection exposure (CoC-21) | §6 |

## 3. Users and access rules

| # | Question | Why it matters | Feeds D3 |
|---|---|---|---|
| Q11 ★ | How does the application decide who can see which records: by role, record ownership, team or region, hierarchy, record status? | The biggest design driver: identity tier and access option | §6.1 |
| Q12 ★ | Are those rules held in **database tables** or in **application code**? Who can describe them precisely? | Data-driven rules allow a replica / ODS. Code-driven rules need the app's own API. | §6.1 |
| Q13 | Where do roles come from: AD groups, roles inside the application, or SAML attributes from the IdP? | Whether BIG-IP or a copy can reproduce them | §6.1 |
| Q14 | Are there field-level restrictions (e.g. salary visible only to HR)? | Masking and view design | §6 |
| Q15 | Are there delegation, "acting for" or segregation-of-duties arrangements? | Edge cases that break reproduced rules | §6.1 |
| Q16 | When someone's access is removed, how quickly must that take effect? | Acceptable revocation lag, and therefore whether copies are acceptable | §6.1 |
| Q17 | Must audit logs name the individual user for every data access? | Tier 1/2 vs a service account with audit elsewhere | §6.1 |

## 4. Identity and authentication

| # | Question | Why it matters | Feeds D3 |
|---|---|---|---|
| Q18 ★ | How do users sign in today: SAML through the enterprise IdP, Windows integrated (Kerberos), or local application accounts? | Most apps here use SAML. Shapes the SAML→OAuth and BIG-IP SSO options. | §2, §6.1 |
| Q19 | For SAML: which NameID and attributes identify the user and their roles, and how are users matched to accounts in the application? | Needed for the RFC 7522 exchange and BIG-IP SSO mapping | §6.1 |
| Q20 ★ | Does the application have an API? How does it authenticate (OAuth/JWT, SAML, Kerberos, basic auth, API key, PAT)? | Tier 1 feasibility, or the PAT fallback | §2, §6.1 |
| Q21 | Can the application trust a user identity passed by BIG-IP (trusted header, or Kerberos constrained delegation)? | Lets a legacy app reach tier 1 without changing the app | §6.1 |
| Q22 | Does it support acting as a user ("act as", impersonation, proxy user) for a service account? | Tier 2, option F, for code-driven rules | §6.1 |
| Q23 | What are the policies for service accounts and PATs: allowed scopes, expiry, rotation, IP binding? | Whether the fallback can meet CoC-05e | §6.1 |

## 5. Interfaces and integration

| # | Question | Why it matters | Feeds D3 |
|---|---|---|---|
| Q24 ★ | Which interfaces exist (REST, SOAP, database, MQ, files), and are they documented? | Interface exposure score | §2, §8 |
| Q25 | Which integrations and consumers use them today, and how heavily? | Shared capacity. Proven paths to reuse. | §2, §4 |
| Q26 | Do any "read" operations have side effects: updating last-viewed stamps, taking locks, writing audit rows, triggering jobs? | Read-only really being read-only | §5 |
| Q27 | Is direct database access permitted (by the vendor, or by policy)? Can read-only views or roles be created? | Read path P3; options B, G, H | §5, §7 |
| Q28 | Are there known limits on page sizes, query complexity or timeouts? | Catalogue limits and timeouts (CoC-11, 12.8) | §5 |

## 6. Capacity and performance

| # | Question | Why it matters | Feeds D3 |
|---|---|---|---|
| Q29 ★ | What do normal and peak load look like, and when are the peaks (month-end, batch windows, seasonal)? | Headroom and allowed time windows | §4 |
| Q30 | What are the hard limits (connections, sessions, licences, VM CPU/memory)? Any recent performance incidents? | Quota ceiling. Whether per-user sessions are safe. | §4 |
| Q31 | Can the VMs be given more resources on VMware if needed, and who approves that? | A cheap alternative to a replica on-premises | §4 |
| Q32 | Is there a DR copy, standby, reporting database or existing ODS? How current is it? | Read paths P1 / P2 without new infrastructure | §4 |
| Q33 | Can the database limit resources for specific accounts (Resource Governor / Resource Manager / WLM)? | Enforced capacity protection | §4 |
| Q34 | If AI and human users compete for capacity, who should win? Are there blackout periods? | Quota priority, kill-switch policy | §4 |

## 7. Vendor, licensing and lifecycle

| # | Question | Why it matters | Feeds D3 |
|---|---|---|---|
| Q35 ★ | Is it a vendor package or built in-house? What is its support status, and is an end-of-life date known? | Investment risk. Who can make changes. | §2 |
| Q36 | Do the licence terms say anything about API, integration or "indirect" access, or named users? | Possible cost or breach (task T12) | §7 |
| Q37 | Are upgrades planned that would change interfaces or access rules? | Re-testing; build timing | §7 |

## 8. Environments, operations and change

| # | Question | Why it matters | Feeds D3 |
|---|---|---|---|
| Q38 ★ | Is there a non-production environment with realistic, masked data and production-like access rules? | Load and differential access testing; often a hidden cost | §7 |
| Q39 | Which delegates and SMEs are available, and how much of your and their time can the project have? | Effort and schedule risk | §7 |
| Q40 | What are the change windows, freezes and approval steps? Does the vendor need notifying? | Non-development effort; timeline | §7 |
| Q41 | What monitoring exists today, and who gets alerted? | Building the monitoring layer | §7 |
| Q42 | Who can authorise throttling or disconnecting the AI consumer during an incident? | OLA, kill switch (CoC-24) | §9 |

## 9. Risk, governance and success

| # | Question | Why it matters | Feeds D3 |
|---|---|---|---|
| Q43 ★ | Who must approve AI access to this system, and what would make you say no? | Sign-off path; hard constraints | §9 |
| Q44 | What residual risk would you accept, e.g. coarse data only, or a short revocation delay? | Choosing between tiers and options | §1, §9 |
| Q45 | Are there compliance obligations (audits, regulators, contracts) that AI access must satisfy? | Evidence required | §9 |
| Q46 | Would this system suit a pilot? What would success look like? | Pilot selection; measuring outcomes | §1 |

## Questions for other teams (not the application owner)

| Team | Question |
|---|---|
| IAM (AD / PingID) | Can the IdP issue SAML assertions server-side for a signed-in user, for the RFC 7522 exchange? Is there an OAuth 2.0 authorization server, and which grants does it support? |
| Network / F5 | Which BIG-IP modules are licensed? Does APM support OAuth token validation, per-client grant restrictions and Kerberos constrained delegation in our version (task T04)? |
| Security / Privacy | Which data classes may be sent to which LLM providers? What evidence is needed for sign-off? |
| VMware / infrastructure | Lead time and approval for adding VM resources, or standing up a replica / reporting copy |
