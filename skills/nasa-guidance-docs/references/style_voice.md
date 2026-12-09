# Writing in NASA's voice: a style guide for directive, standard and handbook clauses

How to turn a plain idea into a line that reads like a NASA directive (NPD, NPR), technical
standard (NASA-STD) or handbook (NASA-HDBK) clause. Every example is quoted verbatim from the
extracted text of the public source PDF, with document, paragraph or tag, and PDF page. What each
document type *binds* is in `force.md`; this page covers only how each type *sounds*. Style advice
is labelled "(our reading)".

Sources read: NPD 8700.1F, NPR 7150.2D, NPR 8000.4C, NPR 8621.1D, NPR 8705.2C, NASA-STD-8739.8B,
NASA-STD-7009B, NASA-HDBK-7009B, NASA-HDBK-2203 (the Software Engineering Handbook, SWEHB).

## 1. The normative words

Every NPR and standard read here defines its modal verbs in a conventions paragraph near the
front. The shapes match across documents:

> "In this NPR, all mandatory actions (i.e., requirements) are denoted by statements containing the
> term "shall," followed by a software engineering (SWE) requirement number. The terms "may" or
> "can" denote discretionary privilege or permission, "should" denotes a good practice and is
> recommended but not required, "will" denotes expected outcome, and "are/is" denotes descriptive
> material."

— NPR 7150.2D Preface P.2, p.5

> "In this NPR, a requirement is identified by "shall," descriptive material by "is," and permission
> by "may.""

— NPR 8705.2C Preface P.2, p.6

| Word | Means | Where it appears |
|---|---|---|
| **shall** | a requirement | NPR and NASA-STD requirement sentences |
| **should** | good practice, recommended, not required | Notes, handbooks, NPD conventions |
| **may / can** | permission / possibility | Notes, tailoring clauses |
| **will** | expected outcome, not a duty | descriptions of what happens next |
| **is / are** | description or fact | definitions, background, rationale |
| **must** | not defined in any conventions paragraph read here | rare; background prose and definitions |

**How each type uses them (our reading, consistent with `force.md`):**

- **NPD**: states policy and duties without `shall`. Its conventions paragraph defines only
  may/can/should/will/are-is: "In this directive, the terms "may" or "can" denote discretionary
  privilege or permission, "should" denotes a good practice and is recommended, but not required,
  "will" denotes expected outcome, and "are/is" denotes descriptive material." (NPD 8700.1F §2, p.2).
  Policy opens "It is NASA policy to…" and duties read "are responsible and accountable for".
- **NPR**: `shall` plus a role as subject, often tagged.
- **NASA-STD**: `shall`, often in the passive with a tagged object: "4.1.1.1 [M&S 40] A record of
  the intended use of M&Sshall be maintained." (NASA-STD-7009B §4.1.1.1, p.20; the missing space is
  in the extraction).
- **NASA-HDBK**: `should`, and says so: "In this Handbook, the terms "may" or "can" denote
  discretionary privilege or permission, "should" denotes a good practice and is recommended but not
  required…" (NASA-HDBK-7009B §1.2, p.11). A handbook that copies an NPR `shall` stays
  guidance (`force.md`).

`must` is not a requirement word in these documents. NPR 7150.2D uses it once, inside a Note
("either when high-complexity code must be modified", SWE-220 Note, p.34); NASA-STD-8739.8B uses it in
a definition: "Mission Critical. Item or function must retain its operational capability to assure
no mission failure (i.e., for mission success)." (§3.2, p.11). **Do not write `must` in a
requirement.**

## 2. Numbering and tags

- **Tag at the end, in brackets (NPR 7150.2D):** "The project manager shall define and document the
  acceptance criteria for the software. [SWE-034]" (p.21).
- **Tag at the front, after the paragraph number (NASA-STD-7009B):** "[M&S 6] A record of the
  assessed criticality associated with M&Suse shall be maintained." (§4.1.1.2, p.20). Its §1.2.4
  explains: "Verifiable requirement statements are designated by the acronym "M&S" (Models and
  Simulations), numbered, and indicated by the word "shall."" (p.9).
- **Tag in parentheses (NASA-STD-8739.8B):** "…for the software component. (SASS-01)" (§4.3, p.16).
- **Decimal paragraph numbers alone (NPR 8000.4C, NPR 8621.1D):** "3.5.5 In the event of TA
  concurrence in a manager's risk acceptance decision, the manager shall report each decision
  accepting risks to safety, mission success, or physical security and cybersecurity one level up in
  the organizational hierarchy." (NPR 8000.4C §3.5.5, p.28).
- **Lettered children of a colon stem**: the stem carries the `shall` and the tag; the children carry
  no modal. In NASA-STD-8739.8B's table: "The project manager shall track the actual results and
  performance of software activities against the software plans. a. Corrective actions are taken,
  recorded, and managed to closure." (Table 1, 3.1.4 / SWE-024, p.17). Sub-items under a lettered
  item use (1), (2): NPD 8700.1F §1.b lists "(2) Complying with statutes, regulations, and directives
  and…" (p.2).

One tag per requirement. A tag never sits on a Note.

## 3. The actor

An NPR names a role as the grammatical subject. Pick one from the document's Roles and
Responsibilities chapter.

- "The project manager shall assess options for software acquisition versus development.
  [SWE-033]" (NPR 7150.2D, p.20)
- "The NASA Chief, SMA shall provide for software assurance training. [SWE-222]" (NPR 7150.2D, p.12)
- "Center Director, or designee, shall establish, document, execute, and maintain software processes
  per the requirements in this directive. [SWE-005]" (NPR 7150.2D §2.1.5, p.12)
- "The IV&V Provider shall develop and negotiate with the project an IV&VIPEP." (NASA-STD-8739.8B
  §4.4, p.50)

Two devices handle delegation and long titles:

- **Delegation sentence:** "In this directive, the phrase "the project manager shall..." means the
  roles and responsibilities of the project manager may be further delegated within the organization
  to the scope and scale of the system." (NPR 7150.2D §2.2, p.18)
- **Defined short name:** "The manager of each organizational unit (hereafter "the manager")
  shall:" (NPR 8000.4C §3.2, p.20)

**Role-then-list:** NPR 8705.2C states the role and its authority, then opens a list: "The Program
Manager is responsible for providing, maintaining, and operating the human-rated system. The
Program Manager shall:" (§1.4, p.17). An NPD uses the same shape without `shall`: "Program and project
managers are responsible and accountable for the safety and success of operations and activities
under their purview." (NPD 8700.1F §5, p.3–4).

A standard often drops the actor and makes the work product the subject ("A record of … shall be
maintained"). An NPR rarely does (our reading).

## 4. Sentence shape

**One requirement per sentence, one tag per requirement.** Joint actors are allowed; joint duties
in one sentence are not (our reading).

**Conditional lead-ins come first, then the actor:**

- "If a project has safety-critical software, the project manager shall implement the
  safety-critical software requirements contained in NASA-STD-8739.8. [SWE-023]" (NPR 7150.2D, p.26)
- "If software IV&V is performed on a project, the project manager shall provide responses to
  IV&Vsubmitted issues and risks and track these issues and risks to closure. [SWE-179]" (NPR
  7150.2D, p.25)
- "For projects reaching Key Decision Point A, the program manager shall ensure that software IV&V
  is performed on the following categories of projects: [SWE-141]" (NPR 7150.2D, p.25)
- "In the event of TA nonconcurrence in a manager's risk acceptance decision, the TA shall elevate
  the risk acceptance decision one level up in the organizational hierarchy in accordance with the
  formal dissent process (NPD 1000.0)." (NPR 8000.4C §3.5, p.28)

**Timing and qualifiers go inside the verb phrase:** "The MDAA, CHMO, CD, and the AA, MSD or
designees shall, within 24 hours, determine the mishap classification level for all mishaps within
their jurisdiction…" (NPR 8621.1D §1.2, p.8).

**Lists in the stem:** end the stem with a colon and "the following" or "including"; write each
child as a complete declarative sentence with no modal:

> "If a project has safety-critical software or mission-critical software, the project manager shall
> implement the following items in the software: [SWE-134]"
> "The software is initialized, at first start and restarts, to a known safe state."
> "The software provides error handling."

— NPR 7150.2D SWE-134, p.26

**Notes follow the requirement, unnumbered, and never bind:**

- "Note: This includes any software assurance personnel assigned to the project." (NPR 7150.2D,
  after SWE-017, p.24)
- "Note: A project may have multiple software engineering requirements mapping matrices if needed
  for multiple software components on a given project." (NPR 7150.2D, after SWE-125, p.22)
- Several Notes in a row are numbered: "Note 1: The initial estimate of the direct cost is
  calculated in the first 24 hours because…" (NPR 8621.1D §1.2.3, p.10).

**Rationale is set apart from the requirement:**

- NASA-STD-7009B brackets it directly under each requirement: "[Rationale: The criticality
  assessment ensures communication of the amount of influence an M&Shas on the intended use relative
  to the consequences of that situation.]" (§4.1.1.2, p.20)
- NPR 8705.2C uses a run-in label: "Rationale: There can be a significant time period between CDR
  and ORR. This status summary ensures that human-rating remains visible during this time period, but
  without requiring a formal update and delivery of the HRCP." (§1.4, p.17)
- NPR 7150.2D carries no rationale; the SWEHB holds it per SWE in a separate "Rationale" section:
  "Software peer reviews or inspections are performed to ensure product and process quality, add
  value, and reduce risk through expert knowledge infusion, confirmation of approach, identification
  of defects, and specific suggestions for product improvements." (NASA-HDBK-2203, SWE-087 page,
  Rationale).

## 5. Vocabulary, definitions, acronyms, cross-references

**Preferred verbs (our reading, from frequency in the sources):** establish, document, maintain,
implement, perform, ensure, define, track … to closure, review and concur, record, report, require
(a supplier) to provide. Common doublets and triplets: "develop, maintain, and execute"; "taken,
recorded, and managed to closure".

**Avoided:** "try to", "as appropriate" without a decider, "best effort", "etc." inside a `shall`
(examples go in "(e.g., …)"), "must", and future tense for duties. Vague adverbs ("adequately",
"properly") are rare in requirement sentences and common in Notes (our reading).

**Acronyms** are spelled out at first use with the acronym in parentheses, then used bare: "The
NASA Chief, SMA shall make the final decision on all proposed tailoring of SWE-141, the Independent
Verification and Validation (IV&V) requirement. [SWE-223]" (NPR 7150.2D, p.12); "Center Directors
(CDs) and Program/Project Managers shall address the following elements in their Mishap
Preparedness and Contingency Plans (MPCPs):" (NPR 8621.1D §1.3, p.13). Every document read also
carries an acronym list in an appendix or §3.1.

**Definitions** live in a glossary section as "Term. Definition." or "Term: Definition.", and may
carry their own Note and source:

- "Accredit. The official acceptance of a software development tool, model, or simulation
  (including associated data) to use for a specific purpose." (NASA-STD-8739.8B §3.2, p.9)
- "Conceptual Model: The collection of abstractions, assumptions, and descriptions of physical
  components and processes representing the reality of interest…" (NASA-HDBK-7009B §3.2, p.20)
- In-line definition of a term of art: "The term "Acquirer" is used to denote a NASA organization
  that tasks one or more "Provider" organizations…" (NPR 8000.4C §1.2.1.6, p.9)

**Cross-references** name the document number, then its title on first use:

- **per**: "The project manager shall plan and implement software assurance, software safety, and
  IV&V (if required) per NASA-STD-8739.8, Software Assurance and Software Safety Standard.
  [SWE-022]" (NPR 7150.2D, p.25)
- **in accordance with**: "The project manager shall classify each system and subsystem containing
  software in accordance with the highest applicable software classification definitions…" (NPR
  7150.2D SWE-020, p.24)
- **as defined in**: "Category 1 projects as defined in NPR 7120.5." (NPR 7150.2D SWE-141, p.25)
- **the document's own name**: "this directive", "this NPR", "this Standard", "this Handbook"; NASA-STD-7009B
  §1.2.3: "References to "this Standard" refer to this NASA-STD-7009B; references to other documents
  state the specific document information." (p.9)

## 6. Requirement vs. Note vs. rationale vs. guidance

| Kind | Sounds like | Modal | Example |
|---|---|---|---|
| Requirement | role + `shall` + verb + object, tagged | shall | "The project manager shall define and document the acceptance criteria for the software. [SWE-034]" (NPR 7150.2D, p.21) |
| Note | clarifies scope, points elsewhere, gives an example | is, can, should, will | "Note: The term electronic access includes access to the data from NASA facilities." (NPR 7150.2D, after SWE-206, p.28) |
| Rationale | why the requirement exists; present tense, outcome-focused | is, ensures, provides | "[Rationale: A record of existing defects of problems with the M&Sprovides necessary cautions to M&Susers…]" (NASA-STD-7009B, M&S 51, p.22) |
| Guidance (handbook) | recommends, explains, hedges, may disclaim completeness | should, may | "Note: This Handbook and associated worksheet are not intended to be comprehensive or overly prescriptive." (NASA-HDBK-7009B §4.1, p.30) |
| Policy (NPD) | "It is NASA policy to…" + gerund list | none | "It is NASA policy to assure acceptable levels of flight crew safety and mission success risk by:" (NPD 8700.1F §1.a, p.1) |

A rationale never adds a duty. If it does, it is a requirement in the wrong place.

## 7. Do / don't

| Do | Don't |
|---|---|
| "The project manager shall …" | "Projects need to …" / "Teams must …" |
| One `shall`, one tag per sentence | Two duties joined by "and also shall" |
| Condition first: "If …, the … shall …" | Condition buried after the object |
| Colon stem + declarative children | `shall` repeated in every child |
| Examples in "(e.g., …)" | "etc." inside the requirement |
| "per NASA-STD-8739.8, Software Assurance and Software Safety Standard" | "per the assurance standard" |
| Why it matters in Rationale or the handbook | Why it matters inside the `shall` sentence |
| "should" in a handbook | "shall" in a handbook as if it bound |
| Spell the acronym out at first use | Bare acronym on first use |
| Verifiable object ("a record of … is maintained") | Unverifiable adverb ("adequately", "robustly") |

## 8. Ten-line checklist for a drafted clause

1. Does the document type match the modal: `shall` for NPR/STD, `should` for handbook, none for NPD?
2. Is there exactly one requirement and one tag in the sentence?
3. Is the subject a named role from the Roles chapter (or, in a standard, a work product)?
4. Does any condition ("If …", "For …", "When …") come before the actor?
5. If there is a list, does the stem end in a colon and do the children carry no modal?
6. Is every acronym spelled out at first use with the acronym in parentheses?
7. Is every cited document named by number and, on first use, title, with per / in accordance with / as defined in?
8. Can a reviewer verify compliance from a record, review or artifact the clause names?
9. Have "must", "etc.", "try to", and unowned "as appropriate" been removed from the requirement?
10. Are the why, examples and pointers moved into a Note or Rationale that adds no duty?

## 9. Five worked rewrites

Generic examples; tags shown as `[XXX-nnn]` placeholders.

1. **Plain:** "We should keep logs of what the flight software does."
   **Clause:** "The project manager shall ensure that the software records time-tagged event logs of
   commanded actions, mode transitions, and fault responses, and retains the logs for the life of the
   project. [XXX-001]"
   **Note:** "Note: The log content and retention method are defined in the software development
   plan."
   (our reading: "and retains" is a second duty; split into two tagged sentences if the two would
   be tailored separately.)

2. **Plain:** "Code should get peer reviewed before it goes in."
   **Clause:** "The project manager shall perform and record software peer reviews of each software
   code change prior to its integration into the configuration-controlled baseline. [XXX-002]"
   **Rationale:** "[Rationale: Peer review before integration identifies defects when they are least
   costly to correct.]"

3. **Plain:** "If you use an outside library, check its license and test it like your own code."
   **Clause:** "If a project uses an open source software component, the project manager shall
   satisfy the following conditions: [XXX-003]
   a. The licensing terms of the component are identified and coordinated with Center Intellectual
   Property Counsel.
   b. The component is verified and validated to the same level required for a developed software
   component of the same software classification."

4. **Plain:** "Tell the safety office quickly when tests break hardware."
   **Clause:** "The test director shall, within 24 hours of the event, report test-induced damage to
   the cognizant Safety Office in accordance with the Center Mishap Preparedness and Contingency
   Plan (MPCP). [XXX-004]"

5. **Plain (handbook):** "It's a good idea to write down what a model is for before you build it."
   **Guidance:** "The intended use of a model should be recorded early in the model's development
   life cycle, because the intended use serves as the primary guide to model development and use.
   The record can be updated as the model evolves."
   (Handbook voice: `should`, `can`, no tag, reason in the same paragraph.)
