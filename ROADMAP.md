# Movement Systems Roadmap

_Last updated: 2026-10-23_

This roadmap coordinates public Movement Systems scholarship, development of the Human
Movement Systems Laboratory (HMS Lab), the public website, educational translation, and
integration with the wider Clinical Inquiry program.

## North Star

Movement Systems studies how robust, adaptive movement emerges from interacting
physiological, neural, muscular, mechanical, behavioral, task, and environmental
systems. The HMS Lab supplies an empirical engine for this scholarship through
observation, accessible multimodal measurement, experimentation, and computational
modeling.

The program follows a recurring cycle:

```text
observation -> question -> measurement -> evidence -> mechanism -> model -> new observation
```

The repository develops public theory, research records, methods, capability statements,
approved results, and educational translations. It contributes reviewed movement-domain
knowledge to the Clinical Inquiry Ecosystem while preserving the distinct authority of
stats4PT, Physiolog, `movement-models-`, Models4PT, and the Clinical Inference Engine.

The governing rationale is in
[docs/research-architecture.md](docs/research-architecture.md), the record structures are
in [docs/content-model.md](docs/content-model.md), and the ecosystem role is in
[docs/clinical-inquiry-integration.md](docs/clinical-inquiry-integration.md).
The developing clinician-led measurement vision is in
[docs/clinician-led-movement-measurement-vision.md](docs/clinician-led-movement-measurement-vision.md),
and the educational pathway is in
[docs/course-lab-integration.md](docs/course-lab-integration.md).

## Parallel Work Tracks

### Public Scholarship And HMS Lab

This repository owns public movement-systems theory, the HMS Lab research agenda, public
questions and methods, conservative capability records, approved results, educational
translations, and `movementsystems.org`.

### Operational Course Development

PTH6132 Movement Systems and coordinated EP&N development occur primarily in the private
PTH6132 workspace and Canvas. The private systems own syllabi, schedules, assessments,
restricted readings, instructor artifacts, and semester operations. Durable,
permission-cleared work may be promoted into this repository after review; there is no
automatic synchronization.

The established course structure and teaching transition remain documented in
[docs/curriculum-architecture.md](docs/curriculum-architecture.md). They are important
applications of the scholarship but no longer organize the entire repository.

The separate `syllabus-template` workspace will provide a generic, versioned LaTeX
baseline. It currently contains the PTH6111 source and must be genericized before the
Spring 2027 PTH6132 Movement Systems and Exercise Prescription & Nutrition syllabi are
started. Each course will receive an independent copied snapshot in private storage.

### Governed Research Storage

Raw or controlled data, identifiable records, consent and recruitment records,
confidential partner material, and unapproved research artifacts remain in approved
private storage. Public records must stand on their own without exposing private paths or
requiring private files at build time.

Publication and ownership rules are defined in
[docs/publication-policy.md](docs/publication-policy.md).

## Public Website Scope

The visible identity is **Movement Systems**, with the **Human Movement Systems
Laboratory** immediately visible as its empirical research program. The canonical public
URL is `https://movementsystems.org`.

Planned public areas are:

1. **Home**: Movement Systems, HMS Lab, current questions, and authentic public work.
2. **Theory**: concepts, mechanisms, competing explanations, evidence, and limits.
3. **Research**: questions, projects, methods, results, publications, and provenance.
4. **HMS Lab**: mission, people, verified capabilities, gaps, governance, and student
  inquiry.
5. **Measurement and Modeling**: multimodal measurement, synchronization, uncertainty,
  observability, and computational approaches.
6. **Applications**: rehabilitation, ergonomics, human performance, human-device
  interaction, and validation.
7. **Education**: durable Movement Systems resources and reviewed translations.
8. **Resources**: glossary, references, downloads, reuse terms, accessibility, and
  version information.

See [docs/site-plan.md](docs/site-plan.md) for the detailed information architecture.

## Initial HMS Lab Project Portfolio

Five proposed Movesense methodological projects establish wearable measurement
infrastructure before clinically complex work begins:

1. [Movesense acquisition and single-sensor feasibility](research/projects/movesense-opensense-foundation.md)
  verifies one-sensor acquisition non-human before any governed human feasibility.
2. [Movesense multi-sensor timing and scaling](research/projects/movesense-multisensor-scaling.md)
  progresses from two sensors through 3, 5, and 10 sensors, first non-human and then,
  when permitted, in simple staged human sessions.
3. [Movesense calibration and orientation validation](research/projects/movesense-orientation-validation.md)
  establishes calibration, sensor-fusion, coordinate, and orientation limits across the
  supported sensor-count envelope.
4. [Movesense-OpenSense interoperability](research/projects/movesense-opensense-interoperability.md)
  develops reproducible OpenSense input, calibration, and inverse-kinematics acceptance.
5. [Movesense-OpenSense and OpenCap comparison](research/projects/movesense-opencap-validation.md)
  adds synchronized video comparison only after the wearable/OpenSense method has
  explicit timing, orientation, placement, coordinate, and export limits.

Every new sensor count, task, or processing claim is tested non-human before a
corresponding human feasibility stage. Human activity requires a documented institutional
governance determination and applicable consent, privacy, supervision, and data plans.
Feasibility does not establish validity, reliability, clinical utility, or an operational
service. The OpenCap project was initially proposed as HMS-PROJ-002 and was renumbered
HMS-PROJ-005 when the intermediate projects were made explicit.

A separate sixth project,
[Ventilatory Pump Measurement and Mechanics](research/projects/ventilatory-pump-measurement-mechanics.md),
begins with accessible maximal inspiratory pressure measurement and may later extend to
chest-wall motion and thoracic modeling. It is not a stage in the Movesense sequence.

A seventh project,
[Tilt ECG Measurement and Physiology Review](research/projects/tilt-ecg-measurement-review.md),
develops a de-identified path from synchronized ECG and chest-angle acquisition through
governed physiology review and reporting. It is an in-progress development project
refining its workflow; it does not establish diagnostic validity, normative values, or
an operational service.
Its developing research questions include whether measured gravity orientation combined
with stature or direct anatomical vertical-column distances explains orthostatic
physiology better than conventional tilt angle alone, and how that relationship differs
between active and passive orthostatic stress.

The HMS Lab Zotero group provides the shared literature infrastructure across these
projects. Its scientific, method, project, and seminar collections are documented in
[research/literature/README.md](research/literature/README.md).

## Phases

### 1. Public research architecture

- [x] Reframe the repository as the public home for Movement Systems scholarship and HMS
  Lab research.
- [x] Define the relationship among HMS Lab, education, Physiolog, `movement-models-`,
  Models4PT, the Clinical Inference Engine, and the professional profile.
- [x] Formalize the private-course/public-scholarship boundary.
- [x] Define public record types for theories, questions, methods, capabilities,
  projects, results, models, and educational resources.
- [x] Define maturity states and claim-specific publication rules.
- [x] Review the accumulated HMS Lab context and promote only durable decisions into
  the governing documents.

**Exit criterion:** repository authority, private boundaries, record types, maturity
states, and cross-project ownership are explicit and non-contradictory.

### 2. HMS Lab inventory and governance

- [ ] Execute the hardware-inventory and non-human bench-acquisition milestone in
  HMS-PROJ-001 as the first operational setup work.
- [ ] Inventory exact sensors, modules, ultrasound units, mobile devices, computers,
  spaces, software, licenses, mounts, calibration tools, and related resources.
- [ ] Verify raw-data access, export formats, APIs, sampling behavior, and software
  constraints rather than inferring them from product categories.
- [ ] Define the relationship among research, education, Pro Bono Clinic observations,
  and any future clinical measurement activity.
- [ ] Review and administer the internal Pro Bono Clinic movement-measurement needs
  assessment with DPT students and supervising clinicians/faculty under an approved
  internal-planning process.
- [ ] Use that feedback to decide whether and how to design an optional educational and
  exploratory Pro Bono Clinic–HMS Lab pathway; do not imply that a service exists.
- [ ] Document IRB, consent, privacy, data governance, student supervision, ultrasound
  training, industry contracting, and intellectual-property requirements.
- [ ] Establish private research storage and backup practices before collecting data.
- [ ] Define what the first operational version of the laboratory will not attempt.

**Exit criterion:** current resources and governance are verified sufficiently to design
responsible pilot work without overstating capability.

### 3. Theory and research foundation

- [x] Establish the HMS Lab Zotero hierarchy, controlled evidence-role tags, project
  collections, duplicate cleanup, and explicit ancestor membership.
- [ ] Establish stable identifiers and templates for each public content type.
- [ ] Define foundational terms including movement, function, capacity, performance,
  constraint, variability, stability, compensation, adaptation, and control.
- [ ] Refine persistence, coordination, variability, adaptation, context, and timescale
  as candidate movement-system constructs without prematurely fixing one metric.
- [ ] Develop the clinician-led field and longitudinal measurement concept note toward a
  reviewed research program and eventual white paper.
- [ ] Develop the first theory records with scale, timescale, observables, competing
  explanations, and measurement limits.
- [ ] Create a representative experiment matrix spanning rehabilitation, ergonomics,
  wearable validation, human-device interaction, physiological-movement integration,
  and fundamental movement science.
- [ ] Select controlled, portable, and computational pilot projects from that matrix.
- [ ] Map repeated experiment requirements to capability gaps before purchasing.

**Exit criterion:** the project has a coherent theoretical vocabulary, a prioritized
research agenda, and pilot questions that determine measurement needs.

### 4. Methods and capability development

- [ ] Define acquisition, calibration, synchronization, data-quality, and uncertainty
  procedures for selected pilot methods.
- [ ] Establish readiness checks for OpenCap/video, Movesense, BIOPAC, ultrasound, and
  any external-force measurement used by a pilot.
- [ ] Build a common-timeline strategy for multimodal observations where required.
- [ ] Define reproducible analysis and model-development practices.
- [ ] Create capability records that separate proposed, in-development, and operational
  functions.
- [ ] Develop the initial purchasing plan only after repeated gaps are demonstrated.

**Exit criterion:** selected methods have documented limits and readiness criteria, and
public capability claims are supported by evidence.

### 5. Public content and publication workflow

- [ ] Implement templates for all public record types.
- [ ] Classify existing repository materials under the public content model.
- [ ] Establish citation, accessibility, copyright, provenance, privacy, and scientific
  review requirements.
- [ ] Create an explicit publication manifest or allowlist.
- [ ] Define versioning for protocols, results, and model exports.
- [ ] Create automated checks for restricted files, missing maturity states, and broken
  public relationships where practical.

**Exit criterion:** every website candidate has a type, owner, permission status,
maturity state, limitations, review record, and stable identifier.

### 6. Website foundation

- [x] Build a Next.js static-export site in this repository, after consulting the bundled
      Next.js documentation for the installed version.
- [x] Configure GitHub Pages and HTTPS at `movementsystems.org`.
- [x] Configure the custom domain and DNS records during the first approved release.
- [x] Provide manual GitHub Actions deployment and a daily static rebuild for current
  public Zotero metadata.
- [x] Serve the static export from the domain root without a `/movement-systems` base
  path.
- [ ] Add checks for static builds, broken links, accessibility, and restricted files.
- [x] Keep the site usable without authentication and without links to Canvas shells.

**Exit criterion:** an approved static build deploys to GitHub Pages, refreshes only
public Zotero metadata automatically, and remains independent of private storage and
sibling repositories.

### 7. Initial public site

- [x] Build the Movement Systems and HMS Lab orientation for the first approved release.
- [x] Restructure the HMS Lab as a navigation hub with dedicated About, Projects, People,
  Participate, and Library pages.
- [x] Publish HMS-PROJ-001 through HMS-PROJ-007 at their stated maturity.
- [x] Publish a Zotero-backed literature directory and project collection links with
  daily static synchronization.
- [ ] Publish a small set of foundational theory records.
- [ ] Publish one research question and linked project record at its actual maturity.
- [ ] Publish verified method and capability records without implying unsupported
  services.
- [ ] Publish one reviewed model or simulation with assumptions and provenance.
- [ ] Publish one durable educational translation linked back to its scientific records.
- [x] Test accessibility, mobile presentation, links, metadata, and maturity labels for
  the initial orientation release.

**Exit criterion:** visitors can understand the scientific program, distinguish current
work from plans and results, and inspect at least one complete question-to-method-to-
interpretation pathway.

### 8. Computational and ecosystem integration

- [ ] Select a movement question before selecting a model or engine.
- [ ] Pilot the Clinical Inquiry Ecosystem contribution contract with one gait concept.
- [ ] Create a provenance record and experiment in `movement-models-`.
- [ ] Map relevant movement concepts to physiological mechanisms in Physiolog.
- [ ] Separate the research model, public scientific interpretation, and educational
  representation.
- [ ] Use OpenSim for analysis when it answers a defined question.
- [ ] Use SCONE when prediction, control, or optimization is instructionally necessary.
- [ ] Export reviewed, browser-ready artifacts to this repository without making the
      website depend on local engine source trees.
- [ ] Separate every public representation from any proposed Models4PT population
  knowledge contribution.

**Exit criterion:** each model addresses a defined question, is reproducible at its
source, states assumptions and limits, and does not acquire clinical validity merely by
executing successfully.

### 9. Education, collaboration, and sustainability

- [ ] Genericize, compile, document, and version the reusable `syllabus-template` package.
- [x] Establish self-contained Spring 2027 PTH6132 and Exercise Prescription & Nutrition
  syllabus copies in the GitHub repository.
- [ ] Continue project-authored PTH6132 development in GitHub and operational delivery
  in Canvas.
- [ ] Promote durable public educational resources through the publication gate.
- [ ] Evaluate learning and usability without publishing identifiable data.
- [ ] Establish the weekly HMS Lab Seminar and pathways for student participation;
  Fridays from 1:00–2:00 p.m. in Samuel Read Hall, Room 216 remain tentative.
- [ ] Establish foundational measurement-science learning for every DPT student through
  Movement Systems and optional curricular or extracurricular HMS Lab pathways for
  deeper development.
- [ ] Define method-specific clinical translation criteria from technical development
  through exploratory, evidence-qualified, and routine use.
- [ ] Develop public collaboration materials only from authentic operational work.
- [ ] Pursue industry conversations without implying partnerships before they exist.
- [ ] Update the professional profile to show HMS Lab and computational clinical inquiry
  as complementary parts of one program.
- [ ] Publish content, method, result, and model provenance appropriate to each record.
- [x] Register `movementsystems.org` as the canonical public domain.

**Exit criterion:** research, education, public communication, and collaboration can be
maintained without ambiguous ownership, unsupported capability claims, or dependence on
one course offering.

## Workspace Responsibilities

- `movement-systems`: public movement theory, HMS Lab research records, methods,
  capabilities, approved results, educational translations, current project-authored
  course development, and the public website.
- Canvas: operational semester delivery, assessments, submissions, grades, and restricted
  course interactions.
- `physiolog`: authoritative physiological explanations and physiological teaching
  simulations.
- `movement-models-`: movement ontology, model provenance, engine mappings,
  computational experiments, and reviewed educational exports.
- `Models4PT`: integration of evidence and domain mechanisms into curated population
  causal knowledge; it is distinct from `movement-models-`.
- `Clinical Inference Engine`: patient-specific reasoning using versioned population
  knowledge and individual information.
- `opensim-core`: forked upstream engine source; modify only for a justified engine
  contribution.
- `scone-core`: forked upstream simulation and optimization source; modify only for a
  justified engine contribution.
- `scollinspt`: professional identity, ecosystem discovery, and explanation of HMS Lab
  and computational clinical inquiry as one program.

The detailed contract is in
[docs/workspace-integration.md](docs/workspace-integration.md).

## Current Status

The repository is public. Its research architecture, public/private boundary, content
types, maturity states, website information architecture, and cross-repository ownership
are now documented. The earlier curriculum and syllabus scaffolds remain as project
history and public context; operational course development has moved to the private
PTH6132 workspace.

Phase 1 is complete. The next public-repository work is Phase 2: build a verified
laboratory inventory and governance map. HMS-PROJ-001 is the first bounded setup project,
beginning with Movesense hardware/firmware inventory and non-human bench acquisition.
HMS-PROJ-002 then measures multi-sensor timing and scales acquisition from two through
ten sensors before HMS-PROJ-003 and HMS-PROJ-004 address orientation and OpenSense.
HMS-PROJ-005 adds OpenCap as the first multimodal comparison. Theory and other
pilot-question development can proceed in parallel when it does not require unverified
capability claims.

The Course–Lab Integration Framework, clinician-led measurement research vision, draft
Pro Bono Clinic needs assessment, and deferred website-update backlog now preserve the
current planning direction. The next integration action is review of those drafts,
followed by appropriately governed internal feedback from DPT students and supervising
clinicians/faculty. This planning does not authorize patient-facing measurement,
research use of responses, or website publication, and it does not replace the current
HMS-PROJ-001 non-human one-sensor bench recording next step. Website implementation and
deployment require separate review and explicit approval.

Website implementation remains intentionally deferred until representative theory,
question, method, capability, and project records can exercise the content model. The
[Spring 2027 semester map](content/curriculum/spring-2027-semester-map.md) remains a
useful historical planning record, while current project-authored revisions belong in
the tracked course materials and repository planning documents.