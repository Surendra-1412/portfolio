---
title: The Baker That Takes Bets
date: December 2, 2026
description: Building Metric, a shared merchant and transaction intelligence layer for fraud prevention across a fragmented payments ecosystem.
---

# The Baker That Takes Bets: Building a Shared Intelligence Layer for Merchant Risk

*A proposed zero-to-one idea: a shared intelligence layer for a fragmented payments ecosystem.*

<p style="text-align: center; margin: 24px 0 -18px; color: var(--text-muted); font-size: 14px;"><em>Video note: Not in the mood to read the whole post? Press play for the quick version :)</em></p>

<video controls playsinline preload="metadata" poster="/blog/assets/metric-bakery-example.jpg" aria-label="The Baker That Takes Bets video walkthrough" style="display: block; width: 100%; height: auto; margin: 32px 0; border: 1px solid var(--border-color); border-radius: 12px; background: #000;">
  <source src="/blog/assets/metric-baker-walkthrough.mp4" type="video/mp4">
  Your browser does not support embedded video. <a href="/blog/assets/metric-baker-walkthrough.mp4">Download the video</a>.
</video>

<p style="text-align: center; margin: -18px 0 32px; color: var(--text-muted); font-size: 14px;"><em>Sorry for the slop. This video was assembled by my Hermes agent.</em></p>

A bakery says it sells bread, cakes and pastries. Its paperwork looks right. Then ingredient purchases double while sales stay flat.

Is it fraud? Not necessarily. The bakery may be preparing for a festival, changing suppliers or growing. The mismatch is not a verdict. It is a question that deserves context.

A payment provider can investigate what it sees. But it may not see the same operators, beneficiaries or connected businesses appearing elsewhere in the payment ecosystem.

That is the gap **Metric** was designed to explore.

## Why this could be a zero-to-one idea

In *Zero to One*, Peter Thiel distinguishes between scaling what already exists and creating something genuinely new. In shorthand, 1→n spreads an existing model; 0→1 creates a new possibility.

Most risk tools help one institution examine the information it already has. Metric asks a different question: could payment providers, through an independent and carefully governed layer, connect permitted signals to reveal patterns no single provider can see alone?

That would be more than a better fraud dashboard. It could be a new layer of shared merchant intelligence. If built well, each participant's reliable, authorised contribution could make the network more useful to the others. That network effect is why the idea could become important infrastructure for financial trust.

The word *could* matters. This is a proposal, not a deployed service. No provider partnerships, approvals or real-world performance are claimed. Its promise depends on proving that wider context can improve decisions while protecting accuracy, privacy, fairness and due process.

![Concept poster for The Baker That Takes Bets, showing the proposed Metric intelligence network and risk model](/blog/assets/metric-baker-poster.png)

*The original concept poster. Provider logos are illustrative; no provider partnerships or approvals are claimed.*

## The problem: every provider sees only part of the picture

Payment providers maintain their own merchant records, transaction histories and investigation processes. Those systems are valuable, but they can create fragmented visibility. A merchant that is rejected by one provider may attempt to onboard elsewhere, potentially with a changed identity or a different business presentation.

The problem is not that providers do not investigate. It is that a single provider may not have enough context to connect activity across institutions.

Metric's proposed role is an **independent merchant-intelligence layer**. Each participating provider would integrate with Metric through an API and contribute only information it is authorised to share. Metric would standardise and analyse permitted signals, investigate alerts and return risk assessments to the provider.

The objective is not to make providers expose their confidential investigation databases to competitors. It is to create a common assessment framework through an independent service, with governed data flows and clear access controls.

## Two indices, because merchant risk and transaction risk are different

The original concept uses two indices on a common **0–1000 scale**. They answer different questions.

### Merchant Risk Index (MRI)

The **MRI** assesses the risk associated with the merchant as a business: its identity, declared activity, operating consistency, counterparties and available history.

| MRI component | Proposed initial weight |
|---|---:|
| Transaction behaviour | 25% |
| Operational consistency | 20% |
| Network and relationship risk | 20% |
| Business identity and verification | 15% |
| Counterparty behaviour | 10% |
| Public information (OSINT) | 5% |
| Historical risk and response | 5% |
| **Total** | **100%** |

### Transaction Risk Index (TRI)

The **TRI** assesses an individual transaction or beneficiary. A merchant may be broadly established while a particular payment, recipient or flow is unusual. Keeping these assessments separate avoids treating every transaction as a verdict on the entire business.

| TRI component | Proposed initial weight |
|---|---:|
| Transaction anomaly | 25% |
| Beneficiary intelligence | 25% |
| Graph and fund-flow relationships | 20% |
| Device and behavioural signals | 10% |
| Historical verified fraud | 10% |
| External intelligence | 5% |
| Authentication and evidence quality | 5% |
| **Total** | **100%** |

These are **proposed starting weights**, not validated production parameters. They would need to be tested against representative data, calibrated for different merchant categories and monitored for bias and drift. On this scale, a higher score means more observed risk. It is not a probability of fraud and should never be presented as proof of wrongdoing.

![Proposed Merchant Risk Index and Transaction Risk Index components and weights](/blog/assets/metric-risk-indices-high-quality.png)

*The deck's proposed MRI and TRI weights are starting points for validation, not production-calibrated settings.*

## Four intelligence engines

Metric's proposed analysis combines four complementary methods. Each looks at a different kind of evidence.

### 1. Natural Language Processing (NLP): understand the declared business

NLP is used to read and extract information from merchant documents: onboarding declarations, invoices, business descriptions and other permitted records. It can identify what a merchant says it sells, who its suppliers are and whether different documents contradict one another.

For example, an invoice may describe one line of business while the merchant's onboarding declaration describes another. NLP can surface the mismatch for verification; it cannot establish fraud by itself.

### 2. Open-Source Intelligence (OSINT): examine public information

OSINT means analysing information available from public sources. Depending on the permitted sources and applicable rules, this could include websites, public business listings, domain information, public warnings and other relevant signals.

The purpose is to add context to the merchant's declared identity and activity. A website's existence is not proof that a business is genuine, and an online allegation is not proof that it is fraudulent. Source quality and verification matter.

### 3. XGBoost: detect unusual behaviour in structured data

XGBoost is a gradient-boosted decision-tree algorithm. It can learn patterns from structured features and identify combinations that deserve closer examination.

For a merchant, features might include transaction amounts, timing, frequency, refunds, procurement and sales patterns. The model should compare activity with relevant baselines — including the merchant's own history and appropriate peer groups — rather than assume that a late-night payment is suspicious on its own.

### 4. Graph Neural Networks (GNNs): find relationships across entities

A graph represents entities as **nodes** and their relationships as **edges**. Nodes might represent merchants, accounts, beneficiaries, devices or other entities where their use is lawful and supported by reliable data. Edges represent observed relationships, such as shared beneficiaries or recurring fund flows.

Graph analysis can reveal patterns that are difficult to see when each merchant is examined separately. A group of apparently unrelated businesses may share a beneficiary network or other connections that warrant investigation.

![Diagram of four proposed analysis engines feeding analyst review and merchant and transaction risk scores](/blog/assets/metric-analysis-engines.jpg)

## Compare what a business declares with what it does

A central idea in Metric is to look beyond the transaction in isolation and ask whether the business behaves consistently with its declared operations.

Suppose a bakery declares that it procures around **500 kg of dough ingredients each month**. Its submitted records and authorised transaction data later suggest procurement closer to **1,000 kg**, while sales remain broadly flat.

That difference is a signal, not a conclusion. The business may have expanded, stocked up ahead of a festival or changed suppliers. Metric should flag the inconsistency, gather the relevant evidence and send it for review.

The comparison, in plain text:

`X - Δ ≤ actual behaviour ≤ X + Δ`

**X** is the expected level of activity; **Δ** is the acceptable deviation on either side. If observed activity falls outside this range, the system flags it for review. It does not declare fraud. In practice, the expected range would need to account for business category, seasonality, growth, location and the merchant's own operating history.

![Illustrative bakery example comparing declared procurement with observed activity](/blog/assets/metric-bakery-example-high-quality.png)

## Automation detects. Analysts verify.

No model should have the final word on whether a merchant is fraudulent.

Automated systems can produce false positives. Documents can be incomplete. Public information can be wrong. Two models can disagree. A genuine business can behave unusually for perfectly reasonable reasons.

Metric therefore includes a human investigation layer. Alerts could be raised for missing information, invoice discrepancies, model disagreement, unusual graph relationships, low confidence or unverified allegations. Analysts would review the evidence and record an outcome such as **verified, rejected or qualified**. Every decision should have an auditable record showing what evidence was considered and why the assessment changed.

This is also how Metric should treat a legitimate merchant with a high-risk assessment. A high score should trigger proportionate review or enhanced monitoring — not automatic exclusion. Where a provider is considering an adverse action, the merchant should have a fair route to correct inaccurate information and provide relevant evidence. A review may lower the assessment when the explanation is substantiated.

## From individual alerts to organised fraud networks

The same graph intelligence that helps connect merchant records could also help reveal larger patterns involving shell businesses, mule accounts and shared beneficiaries.

Consider several merchants that appear unrelated but repeatedly route funds through overlapping beneficiaries or display other independently verified connections. Examined one at a time, each case may look isolated. Examined together, the relationships may form a cluster that deserves deeper investigation.

A cluster is **an investigative lead, not a finding of guilt**. Metric would need to preserve the underlying evidence, confidence and provenance of each connection. Any disclosure to government or law-enforcement agencies would require a valid legal basis and an appropriate formal process. The potential value is that verified, connected evidence could help investigators understand networks that are otherwise difficult to see across separate institutions.

The goal is two-sided: give legitimate merchants a fair opportunity to establish their credibility, while making it harder for organised fraud networks to move from one provider to another without their patterns being recognised.

## The data model: shared intelligence, independent governance

The concept depends on cooperation, but not on unrestricted data exchange. Each provider would independently integrate with Metric. Metric would standardise permitted information, analyse it, investigate alerts and return reports for the provider's own risk decisions.

That architecture needs governance from the beginning:

- **Purpose limitation:** collect and use information only for clearly defined, authorised security purposes.
- **Data minimisation:** request only the fields needed for a specific analysis.
- **Access controls:** restrict who can view raw data, evidence, reports and analyst notes.
- **Provider confidentiality:** do not expose one provider's confidential information to another by default.
- **Accuracy and correction:** maintain source, timestamp, confidence and correction history for material signals.
- **Retention and deletion:** define how long each data category is kept and when it must be deleted.
- **Independent audits:** test security, access, model performance and analyst decisions.
- **Merchant dispute handling:** provide a route to challenge inaccurate information, especially where an assessment may affect access to payment services.

## Where the DPDP Act fits

India's **Digital Personal Data Protection (DPDP) Act, 2023** is relevant whenever Metric or a participating provider processes digital personal data. Not every piece of company or merchant information is personal data; information relating to an identifiable individual — for example, a sole proprietor — may be.

The Act does not impose a blanket ban on payment providers using an independent security service or collaborating on fraud prevention. It does, however, place conditions on the processing of personal data. A security-company label does not itself create permission to collect or pool data.

Metric's proposed onboarding approach would be to give merchants a clear notice explaining the defined security-analysis purpose and obtain affirmative consent where consent is the applicable legal basis. Existing merchants would receive an appropriate notice and consent request for the proposed new processing. The notice and consent flow would need to be specific and understandable; a broad clause buried in general terms would not automatically authorise every data use.

The legal roles also need to be mapped for each data flow. Metric might act as a **Data Processor** when processing data on a provider's documented instructions. If it determines its own purposes and means for building an independent intelligence record, it may instead have responsibilities as an **independent Data Fiduciary** for that processing. The answer depends on the actual design, not the label in a contract.

Consent is not a shortcut around purpose limitation, security, accuracy, retention, individual rights or other applicable obligations. Nor does a provider's permission to use information for its own fraud controls automatically authorise disclosure to Metric for every independent purpose. The proposed model would need legal review, data-flow mapping and appropriately designed agreements before a live deployment.

The Act and the DPDP Rules have phased commencement. The implementation plan should therefore be checked against the provisions in force at the time of launch and designed for the full framework, rather than assuming every provision commenced on the same date.

## The idea in one sentence

**Financial trust should not depend only on what one payment provider can see; it should be informed by a wider, independently assessed and carefully governed body of evidence.**

Metric was our attempt to explore what that could look like: one intelligence layer, two distinct risk assessments, four analytical engines and human verification — designed to help protect legitimate businesses while making repeat and organised fraud harder to conceal.

---

*Project note: The original presentation was titled “Merchant Information Bureau (MIB)”. This article uses “Metric” as the product name discussed in the subsequent concept. The presentation describes a proposed concept and explicitly does not claim partnerships or approvals.*
