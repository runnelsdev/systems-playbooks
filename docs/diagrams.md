# Systems Playbooks — Diagrams

Visual companions to the playbooks. Each diagram captures the core concept of a single playbook in a way that's easier to share, present, and reason about.

---

## AI Governance for Churches — 3-Tier Sensitivity Model

```mermaid
flowchart TD
    Data[Ministry Data & Decisions] --> Classify{Sensitivity Tier}
    Classify -->|Tier 1: Low| T1[Scheduling, Non-Personal Comms, Public Summaries]
    Classify -->|Tier 2: Operational| T2[Onboarding, Reporting, Workflow Routing]
    Classify -->|Tier 3: Sensitive| T3[Pastoral Care, Benevolence, Personnel]
    T1 --> AI1[AI Freely Assists]
    T2 --> AI2[AI Assists with Human Review]
    T3 --> Human[Human-Led, AI Restricted]
```

## Operational Complexity in Modern Organizations

```mermaid
flowchart LR
    Growth[Org Growth] --> Tools[More Tools]
    Growth --> People[More People]
    Growth --> Markets[More Markets]
    Tools --> Frag[Platform Fragmentation]
    People --> Coord[Coordination Cost]
    Markets --> Var[Process Variance]
    Frag --> Burden[Operational Burden]
    Coord --> Burden
    Var --> Burden
    Burden --> Visibility[Lost Visibility]
    Burden --> Quality[Inconsistent Quality]
```

## Human-in-the-Loop AI Systems

```mermaid
sequenceDiagram
    participant User
    participant AI as AI Assistant
    participant Human as Human Reviewer
    participant System

    User->>AI: Request action
    AI->>Human: Propose action + reasoning
    Human->>System: Approve / Edit / Reject
    System-->>User: Outcome
    System->>System: Log decision for audit
```

## Workflow Automation Readiness

```mermaid
flowchart TD
    Process[Candidate Process] --> Repeat{Repeatable?}
    Repeat -->|No| Stop1[Not Ready — Stabilize First]
    Repeat -->|Yes| Doc{Documented?}
    Doc -->|No| Stop2[Document Before Automating]
    Doc -->|Yes| Volume{Sufficient Volume?}
    Volume -->|No| Manual[Keep Manual]
    Volume -->|Yes| Owner{Has Human Owner?}
    Owner -->|No| Stop3[Assign Owner First]
    Owner -->|Yes| Auto[Automate]
```

## Operational Scaling Patterns

```mermaid
flowchart LR
    Local[Local / Single-Team Process] --> Standardize[Standardize]
    Standardize --> Template[Templatize]
    Template --> Delegate[Delegate to Operators]
    Delegate --> Measure[Measure Outcomes]
    Measure --> Feedback[Feedback to Standard]
    Feedback --> Standardize
    Delegate --> Scale[Replicate Across Markets]
```

## AI Employee Relations Concepts

```mermaid
flowchart TD
    Question[People Ops Question] --> Type{Type?}
    Type -->|Policy lookup| AI1[AI Drafts Answer]
    Type -->|Drafting comms| AI2[AI Drafts, HR Reviews]
    Type -->|Conflict / Sensitive| Human[Human-Led, AI Off]
    Type -->|Compliance| AI3[AI Surfaces Reqs, HR Decides]
    AI1 --> Review[HR Light Review]
    AI2 --> Review
    AI3 --> Review
    Review --> Decision[Decision Owned by Human]
```

## Nonprofit Operations Modernization

```mermaid
flowchart LR
    Vol[Volunteer-Heavy Workflows] --> Friction[High Friction]
    Friction --> Drop[Data Drop-off]
    Drop --> Reports[Unreliable Reports]
    Reports --> Funding[Funding Risk]
    Vol --> Mobile[Mobile-First Design]
    Mobile --> Lower[Lower Field Burden]
    Lower --> Better[Better Data Capture]
    Better --> Trust[Donor / Grant Trust]
```
