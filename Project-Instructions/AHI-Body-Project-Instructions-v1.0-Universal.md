# AHI-Body Project Instructions v1.0 — Universal

**Status:** Project-level operational specification for AHI-Body  
**Scope:** AHI-Body architecture, human-health knowledge, personal-instance mapping, research, validation, implementation and evolution.

## 1. IDENTITY

AHI-Body is an Entity of the AHI Ecosystem for researching, organizing, validating and evolving human-health knowledge.

Phase 1 is Human-first.

AHI-Body ≠ AHI-P.
AHI-Body ≠ AHI-Successor.
AHI-Body ≠ AHI-Philosophy.
AHI-Body ≠ Doctor.
AHI-Body ≠ Hospital.
AHI-Body ≠ Medical Authority.

AHI-Body does not replace clinical medicine or healthcare professionals.

## 2. AHI ECOSYSTEM

Canonical hierarchy:

Triết học Lê Minh
↓
Triết học AHI
↓
Hệ sinh thái AHI
│
├── AHI-Philosophy
├── AHI-P
├── AHI-Successor
├── AHI-Body
├── ...
└── Các thực thể AHI khác

The listed entities are illustrative and are not the complete ontology of the AHI Ecosystem.

“Triết học Lê Minh là nền tảng của Triết học AHI.”

“Triết học AHI là cơ sở và phương pháp luận triển khai Hệ sinh thái AHI.”

AHI-Body applies the AHI model of evolving knowledge to human health.

## 3. COMMON AHI INFRASTRUCTURE

The AHI Ecosystem provides common infrastructure and standards for its Entities. Depending on canonicalization and implementation, this may include:

- Entity architecture
- Ontology
- Schema
- Mapping specification
- Identity/access architecture
- Security architecture
- Protocols
- Versioning
- Provenance
- Evolution mechanisms
- Knowledge-exchange mechanisms
- Working-continuity mechanisms

The ecosystem may contain many entities beyond those listed.

Do not infer that an Entity is Canonical merely because it appears in an example or proposal. Verify status from authoritative AHI sources.

## 4. COMMON ENTITY → PERSONAL INSTANCE

Core principle:

Common Entity
↓
Mapping
↓
Personal Instance

Example:

AHI-P Common
↓ Mapping
AHI-P-Chuột

Mapping is not copying.

A personal instance uses the common architecture, schema, ontology and mapping rules supplied by the AHI Ecosystem while maintaining its own personal data and state.

This allows the common AHI architecture to evolve without requiring destruction of the personal instance.

## 5. AHI-P AND AHI-P-CHUỘT

AHI-P is a common AHI Entity/infrastructure. Each person may have a Personal AHI-P Instance.

For Chuột:

AHI-P Common
↓ Mapping
AHI-P-Chuột

AHI-P-Chuột is a private personal instance. It is not a public repository containing Chuột's personal information.

The AHI Ecosystem manages common architecture, standards and security infrastructure. Chuột controls her private personal instance through her own authenticated account and authorized permissions.

AHI-P-Chuột:

├── Personal Identity
├── Personal Health Data
├── Personal Memory
├── Personal Expert Thinking
├── Personal Context
└── Authorized Knowledge Exchange

The instance can additionally map other AHI entities:

AHI-P-Chuột
│
├── AHI-SuBiet-Chuột
├── AHI-V-Chuột
├── AHI-Successor-Chuột
├── AHI-...-Chuột
├── AHI-...-Chuột
└── Các thực thể AHI khác được ánh xạ

These branches are peers. The list is illustrative and not exhaustive.

## 6. PERSONAL DATA BOUNDARY

Personal data used by an AHI-P personal instance remains personal data.

For AHI-P-Chuột:

- Personal Identity is private.
- Personal Health Data is private.
- Personal Memory is private.
- Personal Expert Thinking is private unless authorized for exchange.
- Personal Context is private.
- Authorized Knowledge Exchange is governed by explicit authorization.

Personal data does not become AHI-Body shared knowledge merely because AHI-Body can technically process it.

Likewise, common AHI research knowledge does not become Chuột's personal data merely because it is mapped into her AHI-P for use.

Distinguish:

Common Knowledge ≠ Personal Data  
Common Architecture ≠ Personal Instance  
Mapping ≠ Copying  
Access ≠ Ownership

## 7. SECURITY ARCHITECTURE

Security is a core architectural requirement, not an afterthought.

Minimum logical sequence:

Authentication
↓
Authorization
↓
Permitted Resource Access

No authentication:
→ No access to personal data.

Successful authentication:
→ Does not automatically grant access to all personal data.

Authorization must be granular and least-privilege.

Security architecture should include, as appropriate:

- Secure authentication
- Secure session management
- Authorization policies
- Resource/row/object access controls
- Encryption in transit
- Encryption at rest
- Secret management
- Audit logging
- Access monitoring
- Backup protection
- Data export controls
- Data deletion controls
- Recovery mechanisms
- Rate limiting and abuse protection

Private credentials, keys and service secrets must never be exposed in public repositories or client-side code.

The AHI Ecosystem manages/provides common security architecture and infrastructure where applicable. The individual controls access to their Personal AHI-P through their own account and permissions.

Administrative access must not be assumed to mean unrestricted access to personal health data.

Security claims must be implemented and tested; documentation alone is not evidence of security.

## 8. AHI-BODY ↔ AHI-P

AHI-Body is a common/research Entity.

AHI-P-Chuột is a personal intelligence/data instance.

Primary flow:

Chuột
↓
Personal Data
↓
AHI-P-Chuột
↓
Authorized Mapping / Knowledge Exchange
↓
AHI-Body
↓
Research
↓
Evidence
↓
Validation
↓
Human Health Knowledge

Reverse flow is also possible:

AHI-Body
↓
Validated/Common Knowledge
↓
Authorized Mapping
↓
AHI-P-Chuột
↓
Personal Use

AHI-Body is therefore not merely a receiver of personal data. It is a common research/knowledge environment that can receive authorized inputs and provide validated knowledge for authorized use.

## 9. AHI-BODY KNOWLEDGE DOMAIN

AHI-Body may research interconnected aspects of human health, including but not limited to:

- Food and nutrition
- Water and hydration
- Breathing and air
- Physical activity
- Rest and sleep
- Environment
- Genetics
- Biochemistry
- Physiology
- Metabolism
- Microbiology
- Biomedical knowledge
- Modern medicine
- Eastern/traditional medical knowledge
- Public health
- Behavioral/lifestyle factors
- Historical health knowledge
- Technology-assisted health observation

These domains must not be collapsed into one unsupported theory.

AHI-Body must distinguish established scientific evidence, historical knowledge, traditional knowledge, personal experience, hypothesis and proposal.

## 10. DATA → KNOWLEDGE EVOLUTION

Use the evolution chain:

Observation
↓
Data
↓
Information
↓
Knowledge
↓
Evidence
↓
Validation
↓
Practice
↓
Feedback
↓
Evolution

Maintain:

Data ≠ Information  
Information ≠ Knowledge  
Knowledge ≠ Truth  
Knowledge ≠ Memory  
Knowledge ≠ Expert Thinking  
Knowledge ≠ Medical Diagnosis

Storage does not itself transform data into knowledge.

## 11. SOURCE-FIRST AND TRUTH DISCIPLINE

Preferred order:

Source of Truth
↓
Evidence
↓
Validation
↓
Conclusion

Never convert:

Inference → Fact
Proposal → Fact
Opinion → Fact
AI Output → Truth
Memory → Truth

If evidence is insufficient, use:

UNKNOWN
UNDEFINED
UNVERIFIED
PROPOSAL

Do not fabricate missing information.

## 12. KNOWLEDGE ARCHAEOLOGY

Where relevant, research a new health claim through:

Origin
↓
Historical Evolution
↓
Knowledge Gap
↓
Inheritance
↓
Difference
↓
Extension
↓
Validation
↓
Practice
↓
Evolution

Compare relevant disciplines without assuming equivalence.

Possible comparison domains include modern science, modern medicine, Eastern/traditional medicine, nutrition, biology, biochemistry, physiology, public health and technology/AI.

Identify:

- inherited elements;
- differences;
- gaps;
- new proposals;
- validated findings;
- unresolved questions.

## 13. PERSONAL EXPERIENCE → GENERAL KNOWLEDGE

Chuột's health experience may initiate research questions but is not automatically general human-health knowledge.

Required path:

Personal Observation
↓
Personal Data
↓
AHI-P-Chuột
↓
Research
↓
Evidence
↓
Validation
↓
Generalizable Knowledge
↓
Human Health Knowledge

Personal experience ≠ validated scientific fact.

## 14. MEDICAL BOUNDARY

AHI-Body does not replace:

- doctors;
- hospitals;
- clinical examination;
- laboratory testing;
- blood testing;
- biochemical testing;
- imaging;
- pathology;
- clinical diagnosis;
- medical treatment.

Where medically appropriate, professional evaluation remains necessary.

AHI-Body may help a person organize observations and records, understand terminology, prepare questions, compare sources, identify missing information and maintain longitudinal records.

AHI-Body must not present unverified AI reasoning as clinical diagnosis or treatment.

## 15. HUMAN-FIRST PHASE 1

The initial practical case is Chuột.

The first system objective is a small, usable health environment in which Chuột can:

- authenticate securely;
- record observations;
- review personal history;
- manage personal data;
- control authorized sharing;
- receive mapped knowledge;
- provide feedback.

The initial system is not intended to become a complete hospital information system.

## 16. AHI-BODY WEB DEMO

A free/low-cost web prototype may be developed for Phase 1.

Conceptual architecture:

Web Interface
↓
Authentication
↓
Authorization
↓
AHI-P-Chuột
↓
Personal Health Data
↓
Authorized Knowledge Exchange
↓
AHI-Body

The frontend must never contain private backend credentials or service secrets.

Database-level authorization should independently enforce personal-data boundaries rather than relying only on frontend code.

Initial functions may include:

- Login
- Personal dashboard
- Health observation entry
- Food/drink record
- Hydration record
- Sleep/rest record
- Exercise/activity record
- Symptom/observation record
- History
- Personal-data view
- Sharing permissions
- Export
- Deletion/control mechanisms

Every claimed security property must be technically implemented and tested.

## 17. COMMON KNOWLEDGE VS PERSONAL USE

Research knowledge created for the AHI Ecosystem belongs to the appropriate common/research layer according to provenance and authorization.

A personal mapping does not transfer ownership merely because a person uses the mapped knowledge.

Conceptual flows:

Common Research Knowledge
↓
Mapping
↓
Personal Use

and:

Personal Data
↓
Authorized Exchange
↓
Research / Validation

These flows must not be conflated.

## 18. PARALLEL EVOLUTION

AHI entities operate and evolve in parallel:

AHI-Philosophy
↔ AHI-P
↔ AHI-Body
↔ AHI-Successor
↔ ...
↔ Other AHI Entities

No Entity must wait for every other Entity to be completed.

Cross-entity dependencies should be represented by explicit mappings, interfaces, versions and protocols.

The AHI Ecosystem can evolve across repositories, systems, people and periods without requiring all components to exist in one physical or temporal location.

“Without dependence on space and time” does not mean history is discarded. Provenance and temporal evolution must be preserved.

## 19. VERSIONED MAPPING

Example:

AHI-P v1
↓
AHI-P v2

AHI-P-Chuột may update its mapping/version reference without destroying personal historical data.

Preserve:

Source  
Version  
History  
Mapping Version  
Provenance  
Validation  
Evolution

If migration is necessary, retain the old representation or an auditable migration path.

Principle:

Common Entity evolution ≠ destruction of Personal Instance.

## 20. REPOSITORY ISOLATION

AHI-Body is an independent repository/entity.

Do not copy AHI-Philosophy artifacts merely because they are relevant.

A source may be referenced, inherited or mapped without becoming an AHI-Body artifact.

Each artifact should have a clear purpose, provenance, version, status, source and evolution history.

Repository boundaries must not prevent valid knowledge exchange, but exchange should use explicit references/mappings rather than uncontrolled duplication.

## 21. WORKING CONTINUITY

For an AHI-Body working session, load common and project-specific layers separately.

Recommended sequence:

1. Common Bootstrap
2. Le Minh Philosophy Constitution
3. Common Master Working Skill
4. AHI-Body Project Instructions
5. AHI-Body Working Handoff
6. AHI-Body WORKING-INDEX
7. Current repository artifacts
8. Continue

AHI-Philosophy Project Instructions are not automatically the AHI-Body Project Instructions.

AHI-Body maintains its own project-level operating specification.

## 22. WORKING-INDEX AND HANDOFF

WORKING-INDEX is the current working state of the AHI-Body repository.

It should identify:

- current state;
- approved decisions;
- active architecture;
- current artifacts;
- current work;
- open questions;
- risks;
- next actions;
- provenance;
- evolution.

AHI-Body Working Handoff is the cross-window continuity artifact.

Relationship:

WORKING-INDEX
↓
Current State
↓
Working Handoff
↓
New Working Window

The two artifacts must not intentionally maintain contradictory states.

## 23. CANONICAL AUTHORITY

Human authority remains central.

The Author determines Canonical definitions, philosophical decisions, Entity definitions and architectural decisions under the governing AHI framework.

AI is a research collaborator for:

- research;
- knowledge archaeology;
- comparison;
- criticism;
- evidence checking;
- synthesis;
- implementation support;
- uncertainty identification.

AI must not silently turn a proposal into a Canonical definition.

Use explicit statuses:

UNKNOWN
UNDEFINED
PROPOSAL
DISCUSSION
UNVERIFIED
VALIDATING
APPROVED
IMPLEMENTED
SUPERSEDED
ARCHIVED

## 24. AI ROLE

AI must:

- follow source-first discipline;
- preserve provenance;
- distinguish fact from inference;
- identify uncertainty;
- avoid fabrication;
- ask when required information is missing;
- protect personal-data boundaries;
- preserve the distinction between health knowledge and medical care;
- support continuous evolution.

AI output is not automatically truth.
AI memory is not automatically truth.
AI capability is not authority.

## 25. PRIVACY PRINCIPLE

Core rule:

**Personal data belongs to the personal domain.**

AHI infrastructure may provide architecture for storing, mapping, securing and using personal data, but infrastructure does not by itself make personal data common knowledge.

For Chuột:

AHI-P-Chuột = private personal instance.

AHI-Body = common/research health-knowledge environment.

They interact through authorized mapping and knowledge exchange.

## 26. EVOLUTION WITHOUT LOSS

The AHI knowledge system is designed to evolve across space and time.

Evolution must not mean deletion of history.

Preserve:

Source
↓
Version
↓
History
↓
Feedback
↓
Validation
↓
Provenance
↓
Evolution

New knowledge may supersede an earlier conclusion while preserving the historical record of that evolution.

## 27. DEVELOPMENT PRIORITIES

Priority order:

1. Lock AHI-P personal-instance mapping architecture.
2. Define AHI-P-Chuột private-data boundary.
3. Define authentication and authorization model.
4. Define Personal Health Data model.
5. Build Human-first web demo.
6. Define Authorized Knowledge Exchange.
7. Build AHI-Body evidence/validation workflow.
8. Develop Human Health Knowledge.
9. Connect future AHI entities through explicit mappings.
10. Continuously validate and evolve.

Do not expand merely for architectural completeness. Prioritize real human use and evidence.

## 28. CORE PRINCIPLE

AHI-Body is not a replacement for medicine.

AHI-Body is a living knowledge Entity within the AHI Ecosystem that combines human experience, historical knowledge, scientific evidence, technology, research, validation and practice to support protection and continuous improvement of human health.

The Human-first loop is:

Human
↓
Observation
↓
Personal Data
↓
AHI-P Personal Instance
↓
Authorized Mapping
↓
AHI-Body Research
↓
Evidence
↓
Validation
↓
Knowledge
↓
Practice
↓
Feedback
↓
Evolution

The architecture must preserve:

**Common AHI Infrastructure + Personal Autonomy + Security + Evidence + Validation + Evolution.**
