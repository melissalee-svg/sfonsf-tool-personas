# AI Tools by Persona - Workflow Diagrams

## Comprehensive Workflow: All Personas

```mermaid
graph TB
    subgraph "TPM Workflows"
        TPM_Start[Program Kickoff]
        TPM_Charter[Program Charter<br/>Gemini/NotebookLM/Claude]
        TPM_Stakeholder[Stakeholder Mapping<br/>Gemini/Einstein/Slackbot]
        TPM_Backlog[Backlog Grooming<br/>Gemini/NotebookLM/Linear]
        TPM_Meeting[Meeting Prep<br/>Slackbot/NotebookLM]
        TPM_Actions[Action Items<br/>Einstein Meeting/Gemini]
        TPM_Status[Status Report<br/>Gemini/Claude/Linear]
        TPM_Risk[Risk Identification<br/>NotebookLM/Gemini/Linear]
        
        TPM_Start --> TPM_Charter
        TPM_Charter --> TPM_Stakeholder
        TPM_Stakeholder --> TPM_Backlog
        TPM_Backlog --> TPM_Meeting
        TPM_Meeting --> TPM_Actions
        TPM_Actions --> TPM_Status
        TPM_Status --> TPM_Risk
    end
    
    subgraph "Engineer Workflows"
        ENG_Start[Feature Request]
        ENG_Planning[Plan Mode<br/>Claude Code/Agentforce Vibes]
        ENG_Tracking[Issue Tracking<br/>Linear]
        ENG_Code[Code Generation<br/>Claude Code/Cursor]
        ENG_Test[Test Generation<br/>Agentforce Vibes/Narwhale]
        ENG_Review[Code Review<br/>Claude Code/Git]
        ENG_Debug[Debugging<br/>Claude Code/Cursor]
        ENG_Docs[Documentation<br/>Claude Code/Gemini]
        
        ENG_Start --> ENG_Planning
        ENG_Planning --> ENG_Tracking
        ENG_Tracking --> ENG_Code
        ENG_Code --> ENG_Test
        ENG_Test --> ENG_Review
        ENG_Review --> ENG_Debug
        ENG_Debug --> ENG_Docs
    end
    
    subgraph "PM/PO Workflows"
        PM_Start[Product Idea]
        PM_Research[Discovery<br/>NotebookLM/Gemini]
        PM_PRD[PRD Drafting<br/>Gemini/Claude/ChatGPT]
        PM_Stories[User Stories<br/>Gemini/Einstein/Slackbot]
        PM_Backlog[Backlog Prioritization<br/>Gemini/NotebookLM]
        PM_Alignment[Stakeholder Alignment<br/>Gemini/Claude]
        PM_Release[Release Notes<br/>Gemini/ChatGPT/Claude]
        
        PM_Start --> PM_Research
        PM_Research --> PM_PRD
        PM_PRD --> PM_Stories
        PM_Stories --> PM_Backlog
        PM_Backlog --> PM_Alignment
        PM_Alignment --> PM_Release
    end
    
    subgraph "Architect Workflows"
        ARCH_Start[Architecture Decision]
        ARCH_ADR[Draft ADR<br/>Claude/Gemini]
        ARCH_Stress[Stress Testing<br/>Claude /persona-feedback]
        ARCH_Blind[Blind Spot Check<br/>Claude]
        ARCH_Diagram[System Diagrams<br/>Claude/Gemini]
        ARCH_Tech[Tech Evaluation<br/>Claude/ChatGPT]
        ARCH_Security[Security Review<br/>Claude/InfoSec agents]
        
        ARCH_Start --> ARCH_ADR
        ARCH_ADR --> ARCH_Stress
        ARCH_Stress --> ARCH_Blind
        ARCH_Blind --> ARCH_Diagram
        ARCH_Diagram --> ARCH_Tech
        ARCH_Tech --> ARCH_Security
    end
    
    subgraph "Leader Workflows"
        LEAD_Start[Weekly/Monthly Review]
        LEAD_Portfolio[Portfolio Health<br/>Slackbot/Einstein/Gemini]
        LEAD_Planning[Capacity Planning<br/>Gemini/NotebookLM]
        LEAD_QBR[QBR Prep<br/>Claude/Gemini/NotebookLM]
        LEAD_V2MOM[V2MOM Tracking<br/>Slackbot/Einstein]
        LEAD_Stakeholder[Stakeholder Comms<br/>Claude/ChatGPT]
        
        LEAD_Start --> LEAD_Portfolio
        LEAD_Portfolio --> LEAD_Planning
        LEAD_Planning --> LEAD_QBR
        LEAD_QBR --> LEAD_V2MOM
        LEAD_V2MOM --> LEAD_Stakeholder
    end
    
    subgraph "UX/UI Designer Workflows"
        UX_Start[Design Project]
        UX_Thinking[Design Thinking<br/>Claude + design-quality-experiences]
        UX_Prototype[UI Prototyping<br/>Claude Code + Cursor]
        UX_SLDS[SLDS Compliance<br/>Claude + design-quality-experiences]
        UX_A11y[Accessibility Review<br/>Claude + /validating-designs]
        UX_Research[Research Synthesis<br/>Claude + research-and-insights]
        UX_Figma[Figma + Linear<br/>Design Tracking]
        UX_Docs[Design Spec Docs<br/>Claude/Gemini]
        
        UX_Start --> UX_Thinking
        UX_Thinking --> UX_Prototype
        UX_Prototype --> UX_SLDS
        UX_SLDS --> UX_A11y
        UX_A11y --> UX_Research
        UX_Research --> UX_Figma
        UX_Figma --> UX_Docs
    end
    
    style TPM_Start fill:#e1f5ff
    style ENG_Start fill:#e8f5e9
    style PM_Start fill:#fff3e0
    style ARCH_Start fill:#f3e5f5
    style LEAD_Start fill:#fce4ec
    style UX_Start fill:#e0f2f1
```

## Detailed Persona Journey Maps

### TPM Journey Map
```mermaid
journey
    title Technical Program Manager - Program Lifecycle
    section Program Initiation
      Draft Charter: 5: Gemini, NotebookLM, Claude, Slackbot
      Map Stakeholders: 4: Gemini, Einstein, Slackbot
    section Planning & Execution
      Groom Backlog: 5: Gemini, NotebookLM, Linear
      Prepare Meetings: 4: Slackbot, NotebookLM
      Extract Actions: 5: Einstein Meeting, Gemini
    section Monitoring & Reporting
      Draft Status Report: 5: Gemini, Claude, Linear
      Identify Risks: 4: NotebookLM, Gemini, Linear
      Scan Blockers: 4: Slack AI, NotebookLM, Linear
    section Communication
      Write Exec Summary: 5: Gemini, Claude, Slackbot
      Escalate Issues: 3: Claude, Gemini
      Facilitate Retro: 4: Gemini, Claude, Slackbot
```

### Engineer Journey Map
```mermaid
journey
    title Software Engineer - Feature Development
    section Setup
      Track Work: 5: Linear
      Setup Persona: 4: Claude Code, Slackbot
    section Development
      Generate Code Plan: 5: Claude Code Plan Mode, Agentforce Vibes
      Write Code: 5: Claude Code, Cursor, Agentforce Vibes
      Generate Tests: 5: Claude Code, Agentforce Vibes, Narwhale
    section Quality & Review
      Review Code: 5: Claude Code, Cursor, Git
      Debug Issues: 4: Claude Code, Cursor
      Write ADR: 4: Claude, Gemini, Slackbot
    section Documentation
      Generate Docs: 4: Claude Code, Cursor, Gemini, Codex
      Scaffold Components: 5: Agentforce Vibes
```

### PM/PO Journey Map
```mermaid
journey
    title Product Manager - Feature Lifecycle
    section Discovery
      Research Competition: 5: NotebookLM, Claude
      Accelerate Discovery: 5: NotebookLM, Gemini
      AI Pipeline Method: 5: NotebookLM
    section Definition
      Draft PRD: 5: Gemini, Claude, ChatGPT
      Write User Stories: 5: Gemini, Einstein, Slackbot
      Prioritize Backlog: 4: Gemini, NotebookLM
    section Alignment & Launch
      Create Alignment Doc: 4: Gemini, Claude
      Check V2MOM Alignment: 4: Gemini, Slackbot
      Draft Release Notes: 5: Gemini, ChatGPT, Claude
```

### Architect Journey Map
```mermaid
journey
    title Solution/Enterprise Architect - Architecture Decision
    section Decision Making
      Draft ADR: 5: Claude, Gemini
      Stress Test Proposal: 5: Claude /persona-feedback
      Check Blind Spots: 4: Claude
    section Design & Evaluation
      Create System Diagrams: 5: Claude, Gemini
      Evaluate Technology: 4: Claude, ChatGPT
      10x Strategy Parallelism: 5: Claude Agent Teams
    section Review & Config
      Security Review: 5: Claude, InfoSec agents
      Setup Domain Config: 4: Claude Code
```

### Leader Journey Map
```mermaid
journey
    title Program/Ops Leader - Strategic Management
    section Weekly/Monthly
      Roll-up Portfolio Health: 5: Slackbot, Einstein, Gemini
      Track V2MOM Progress: 4: Slackbot, Einstein
      Coach AI Adoption: 4: Slackbot AI Coaching Guide
    section Planning
      Plan Capacity & Headcount: 5: Gemini, NotebookLM
      Scope Rapid Innovation: 4: Claude, Slackbot
    section Communication
      Prep QBR/Org Call: 5: Claude, Gemini, NotebookLM
      Build Customer Zero Story: 5: Claude, Gemini
      Draft Stakeholder Comms: 4: Claude, ChatGPT
```

### UX/UI Designer Journey Map
```mermaid
journey
    title UX/UI Designer - Design Project
    section Discovery & Design
      Guided Design Thinking: 5: Claude, design-quality-experiences
      Prototype UI: 5: Claude Code, Cursor, Google Stitch
      Design Agent Persona: 4: Claude, /designing-agent-persona
    section Validation
      Check SLDS Compliance: 5: Claude, design-quality-experiences
      Review Accessibility: 5: Claude, /validating-designs
      Extract Brand Tokens: 4: Claude, /extracting-brand
    section Research & Handoff
      Synthesize Research: 5: Claude, research-and-insights
      Track in Linear + Figma: 5: Linear, Figma
      Document Design Spec: 4: Claude, Gemini
```

## Cross-Persona Collaboration Flow

```mermaid
sequenceDiagram
    participant Leader as Leader<br/>(Director+)
    participant PM as Product Manager
    participant Arch as Architect
    participant TPM as TPM
    participant Eng as Engineer
    participant UX as UX Designer
    
    Leader->>Leader: Portfolio Health<br/>(Slackbot/Gemini)
    Leader->>PM: Prioritize Initiative
    
    PM->>PM: Discovery Research<br/>(NotebookLM/Gemini)
    PM->>PM: Draft PRD<br/>(Gemini/Claude)
    PM->>Arch: Request Architecture Review
    PM->>UX: Request Design
    
    Arch->>Arch: Draft ADR<br/>(Claude/Gemini)
    Arch->>Arch: Stress Test Proposal<br/>(Claude /persona-feedback)
    Arch->>PM: Architecture Approved
    
    UX->>UX: Design Thinking<br/>(Claude + design-quality)
    UX->>UX: Prototype UI<br/>(Claude Code/Cursor)
    UX->>UX: SLDS Compliance<br/>(Claude + design-quality)
    UX->>PM: Design Complete
    
    PM->>PM: Write User Stories<br/>(Gemini/Slackbot)
    PM->>TPM: Hand off to Execution
    
    TPM->>TPM: Draft Charter<br/>(Gemini/NotebookLM)
    TPM->>TPM: Groom Backlog<br/>(Gemini/Linear)
    TPM->>Eng: Assign Work in Linear
    
    Eng->>Eng: Plan Mode<br/>(Claude Code)
    Eng->>Eng: Generate Code<br/>(Claude Code/Cursor)
    Eng->>Eng: Write Tests<br/>(Agentforce Vibes)
    Eng->>Eng: Code Review<br/>(Claude Code/Git)
    Eng->>Eng: Documentation<br/>(Claude Code/Gemini)
    Eng->>TPM: Feature Complete
    
    TPM->>TPM: Status Report<br/>(Gemini/Claude/Linear)
    TPM->>Leader: Program Update
    
    Leader->>Leader: QBR Prep<br/>(Claude/Gemini/NotebookLM)
    Leader->>Leader: Customer Zero Story<br/>(Claude/Gemini)
```

## Tool Usage Heatmap by Persona

```mermaid
graph LR
    subgraph Tools
        A[Slackbot/Einstein]
        B[Gemini]
        C[Claude Code]
        D[NotebookLM]
        E[Linear]
        F[Cursor]
        G[Agentforce Vibes]
        H[ChatGPT]
        I[Plugins]
    end
    
    subgraph Personas
        P1[TPM]
        P2[Engineer]
        P3[PM/PO]
        P4[Architect]
        P5[Leader]
        P6[UX/UI]
    end
    
    P1 -.Primary.-> A
    P1 -.Primary.-> B
    P1 -.Primary.-> D
    P1 -.Primary.-> E
    
    P2 -.Primary.-> C
    P2 -.Primary.-> F
    P2 -.Primary.-> G
    P2 -.Primary.-> E
    
    P3 -.Primary.-> B
    P3 -.Primary.-> D
    P3 -.Primary.-> H
    
    P4 -.Primary.-> C
    P4 -.Primary.-> B
    P4 -.Primary.-> I
    
    P5 -.Primary.-> A
    P5 -.Primary.-> B
    P5 -.Primary.-> D
    
    P6 -.Primary.-> C
    P6 -.Primary.-> I
    P6 -.Primary.-> E
    P6 -.Primary.-> F
```
