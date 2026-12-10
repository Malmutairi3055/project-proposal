# SWE301 Assignment 3: System Models and Software Architecture

## Project and Team

**Project:** University Club Registration System  
**Group:** A

- Muneerah Almutairi - 2231124933
- Awrad Alshammeri - 2231147283
- Haya Almutairi - 2231135665

[Project Proposal](PROJECT_PROPOSAL.md) | [Sprint 1 Plan](SPRINT_1_PLAN.md)

## 1. System Context Diagram

![System Context](diagrams/01_context.png)

The diagram shows the system boundary and information exchanged with the three actors. It covers all three workflows and FR-01 to FR-08. Prototype accounts are used. No external services are required because university system integration and automated external notifications are out of scope.

## 2. Use-Case Diagram

![Use Case](diagrams/02_use_case.png)

The diagram shows ten user goals covering the three workflows and FR-01 to FR-07. FR-08 applies to all protected functions. Users must sign in with the correct role before accessing their functions.

## 3. Sequence Diagrams

### 3.1 Workflow 1: Discover a Club and Apply

![Sequence 1](diagrams/03_sequence_1.png)

The student browses clubs and submits a membership request. A valid request is saved as Pending. This covers FR-01, FR-02, FR-03 and FR-08. The login shown assumes valid prototype credentials; invalid credentials stop the workflow.

### 3.2 Workflow 2: Review and Decide on a Membership Request

![Sequence 2](diagrams/04_sequence_2.png)

The Club Leader reviews pending requests and saves a decision. The saved status is available to the Student through View Request Status, which only returns that student's own requests. This covers FR-01, FR-04, FR-05, FR-06 and FR-08, and supports NFR-03 and NFR-05. Valid login credentials are assumed; invalid credentials stop the workflow.

### 3.3 Workflow 3: Maintain the Club Directory

![Sequence 3](diagrams/05_sequence_3.png)

The Administrator creates, edits or deactivates club listings. Deactivated clubs are not shown in active listings and cannot receive new requests. This covers FR-01, FR-07 and FR-08. Valid login credentials are assumed; invalid credentials stop the workflow. Deactivation keeps existing request records.

## 4. Class or Domain Model

![Class Model](diagrams/06_class_model.png)

The model shows six main domain entities, their attributes and relationships. It supports all three workflows and FR-01 to FR-08. Each prototype account has one role and the matching profile. A request belongs to one student and one club; only an assigned leader may decide it. Pending, Approved, Rejected and Withdrawn are the states listed in NFR-05; no withdrawal workflow is added because it is not defined in Assignment 1. Club assignments may involve multiple leaders or clubs; this is a design assumption.

## 5. Architecture Diagram and Decision

![Architecture](diagrams/07_architecture.png)

The diagram shows the four layers, their dependencies and the database. The Account Service supports all workflows, the Club Service handles club listings and directory changes, and the Request Service handles submission, status tracking and decisions. The Repository provides data access. Sequence diagrams show service-to-repository messages at a simplified level; the services apply the domain rules before data access. No external services are assumed. The design supports FR-01 to FR-08 and provides a basis for NFR-01 to NFR-05; these quality requirements still need testing.

### Architectural Pattern: Layered Architecture

We selected layered architecture because our system is a small web application with three roles and clear responsibilities. The presentation layer contains the Web Interface. The application layer contains the Account Service, Club Service and Request Service. The business layer handles permissions, validation and business rules. The data layer contains the Repository and Project Database.

One benefit is that each layer can be maintained and tested separately. One limitation is that passing requests through several layers can add processing overhead.

## 6. Workflow Coverage Table

| Workflow | Related use case | Sequence diagram | Main architecture component |
|---|---|---|---|
| Workflow 1: Discover a Club and Apply | Browse Active Clubs, View Club Details, Submit Membership Request (FR-02, FR-03) | 3.1 | Club Service, Request Service |
| Workflow 2: Review and Decide on a Membership Request | View Pending Requests, Approve or Reject Request, View Request Status (FR-04 to FR-06) | 3.2 | Request Service |
| Workflow 3: Maintain the Club Directory | Create Club Listing, Edit Club Listing, Deactivate Club Listing (FR-07) | 3.3 | Club Service |

Sign In (FR-01) and permission and input validation (FR-08) apply to all three workflows. The main domain entities are Club and MembershipRequest for Workflow 1, MembershipRequest and ClubLeader for Workflow 2, and Club and Administrator for Workflow 3.

## 7. Sources and AI Use

[Editable draw.io models (seven pages)](SYSTEM_MODELS.drawio)

- [Assignment 1: Project Proposal](PROJECT_PROPOSAL.md)
- [Assignment 2: Sprint 1 Plan](SPRINT_1_PLAN.md)
- SWE301 Assignment 3 instructions, version 1.1.

ChatGPT was used to draft the diagrams, explanations and workflow coverage table based on the previous assignments. The team must review the models, confirm the design assumptions and understand the diagrams before submission, following the course AI policy.
