# SFonSF Capacity Planning - Swimlane Process Flow

This diagram shows the capacity planning workflow organized by persona (swimlanes) and chronological process stages (left to right).

## Mermaid Swimlane Diagram

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#4A86E8','primaryTextColor':'#fff','primaryBorderColor':'#1a73e8','lineColor':'#5f6368','secondaryColor':'#E8F0FE','tertiaryColor':'#C8E6C9'}}}%%
flowchart LR
    %% Define Phases
    subgraph Phase1["⭐ PHASE 1: Strategic Planning"]
        direction TB
        phase1_desc[Set strategic priorities<br/>and investment decisions]
    end
    
    subgraph Phase2["📋 PHASE 2: Portfolio & Pillar Planning"]
        direction TB
        phase2_desc[Allocate capacity across<br/>pillars and initiatives]
    end
    
    subgraph Phase3["👥 PHASE 3: Resource Allocation"]
        direction TB
        phase3_desc[Assign people to<br/>initiatives and pods]
    end
    
    subgraph Phase4["🚀 PHASE 4: Execution & Tracking"]
        direction TB
        phase4_desc[Execute work and<br/>track delivery]
    end
    
    subgraph Phase5["📊 PHASE 5: Reporting & Governance"]
        direction TB
        phase5_desc[Consolidate data and<br/>report to leadership]
    end
    
    %% SFonSF Leadership Lane
    subgraph Leadership["SFonSF Leadership"]
        direction LR
        L_P1["Portfolio-level<br/>capacity views<br/><i>R</i>"]
        L_P2["Initiative priorities &<br/>investment tradeoffs<br/><i>RU</i>"]
        L_P5a["Executive reports<br/>& dashboards<br/><i>R</i>"]
        L_P5b["Pillar capacity<br/>summaries<br/><i>R</i>"]
    end
    
    %% Pillar Leaders Lane
    subgraph PillarLeaders["Sub Pillar & Pillar Leaders"]
        direction LR
        PL_P2a["Pillar capacity<br/>allocations<br/><i>Full CRUD</i>"]
        PL_P2b["Initiative priority<br/>within pillar<br/><i>CRU</i>"]
        PL_P2c["Pod definitions<br/><i>Full CRUD</i>"]
        PL_P5["Cross-pillar<br/>portfolio views<br/><i>R</i>"]
    end
    
    %% Directors Lane
    subgraph Directors["Directors / Resource Managers"]
        direction LR
        D_P3a["Team member<br/>allocations<br/><i>Full CRUD</i>"]
        D_P3b["Resource availability<br/>& headcount<br/><i>Full CRUD</i>"]
        D_P3c["Quarterly<br/>staffing plans<br/><i>CRU</i>"]
        D_P3d["Initiative resource<br/>assignments<br/><i>CRU</i>"]
    end
    
    %% Initiative Owners Lane
    subgraph STOs["Initiative Owners / STOs"]
        direction LR
        STO_P2["Initiative metadata<br/>(scope, milestones)<br/><i>CRU</i>"]
        STO_P3["Initiative resource<br/>plan<br/><i>Full CRUD</i>"]
        STO_P4a["Capacity gap flags<br/>& risk escalations<br/><i>Full CRUD</i>"]
        STO_P4b["Cross-initiative<br/>capacity views<br/><i>R</i>"]
    end
    
    %% TPMs Lane
    subgraph TPMs["TPMs / Program Leaders"]
        direction LR
        TPM_P3["Resource alignment<br/>to delivery plans<br/><i>Full CRUD</i>"]
        TPM_P4a["Initiative dependency<br/>tracking<br/><i>Full CRUD</i>"]
        TPM_P4b["Staffing risk flags<br/>& escalations<br/><i>Full CRUD</i>"]
        TPM_P4c["Delivery health<br/>dashboards<br/><i>CRU</i>"]
        TPM_P4d["Planned vs actual<br/>effort tracking<br/><i>CRU</i>"]
    end
    
    %% Product Leaders Lane  
    subgraph ProductLeaders["Product Leaders"]
        direction LR
        PROD_P2a["Product roadmap<br/>& backlog items<br/><i>Full CRUD</i>"]
        PROD_P2b["Capacity requests<br/>for product work<br/><i>Full CRUD</i>"]
        PROD_P4["Discovery &<br/>non-delivery tracking<br/><i>CRU</i>"]
        PROD_P5["Engineering capacity<br/>allocation views<br/><i>R</i>"]
    end
    
    %% Engineering Leaders Lane
    subgraph EngLeaders["Engineering Leaders"]
        direction LR
        ENG_P2["Technical debt &<br/>platform investment<br/><i>Full CRUD</i>"]
        ENG_P3["Engineering capacity<br/>& allocations<br/><i>Full CRUD</i>"]
        ENG_P4a["Delivery resource<br/>plans<br/><i>CRU</i>"]
        ENG_P4b["Cross-team<br/>dependency views<br/><i>R</i>"]
    end
    
    %% Portfolio Management Lane
    subgraph PortMgmt["Portfolio Management Pillar"]
        direction LR
        PM_P2a["Initiative definitions<br/>& classifications<br/><i>Full CRUD</i>"]
        PM_P2b["Portfolio Admin Portal<br/>(initiative metadata)<br/><i>Full CRUD</i>"]
        PM_P5a["Cross-pillar capacity<br/>consolidation views<br/><i>Full CRUD</i>"]
        PM_P5b["Executive portfolio<br/>reports<br/><i>CRU</i>"]
    end
    
    %% Finance Lane
    subgraph Finance["Finance"]
        direction LR
        FIN_P3a["Finance cost model<br/>(FTE/FTC rates)<br/><i>Full CRUD</i>"]
        FIN_P3b["Headcount &<br/>allocation inputs<br/><i>R</i>"]
        FIN_P4["Workforce<br/>forecasting data<br/><i>CRU</i>"]
        FIN_P5a["Labor investment<br/>reports<br/><i>Full CRUD</i>"]
        FIN_P5b["Initiative<br/>portfolio data<br/><i>R</i>"]
    end
    
    %% EPMO Lane
    subgraph EPMO["EPMO (Governance)"]
        direction LR
        EPMO_P2a["Portfolio planning<br/>standards & rules<br/><i>Full CRUD</i>"]
        EPMO_P2b["Portfolio Admin<br/>Portal<br/><i>Full CRUD</i>"]
        EPMO_P5a["Executive reporting<br/>templates<br/><i>Full CRUD</i>"]
        EPMO_P5b["Initiative definitions<br/>across pillars<br/><i>RU</i>"]
        EPMO_P5c["All pillar capacity data<br/>(governance audits)<br/><i>RU</i>"]
    end
    
    %% Architecture Leaders Lane
    subgraph ArchLeaders["Architecture Leaders"]
        direction LR
        ARCH_P2["Platform strategy<br/>investment tracking<br/><i>CRU</i>"]
        ARCH_P3a["Architecture capacity<br/>& assignments<br/><i>Full CRUD</i>"]
        ARCH_P3b["Technical debt<br/>registry<br/><i>Full CRUD</i>"]
        ARCH_P4["Initiative technical<br/>metadata<br/><i>RU</i>"]
        ARCH_P5["Portfolio-level<br/>views<br/><i>R</i>"]
    end
    
    %% UX/UI Leaders Lane
    subgraph UXLeaders["UX/UI Leaders"]
        direction LR
        UX_P3a["Design team capacity<br/>& allocations<br/><i>Full CRUD</i>"]
        UX_P3b["Design support requests<br/>by initiative<br/><i>Full CRUD</i>"]
        UX_P4a["Discovery & design<br/>investment tracking<br/><i>CRU</i>"]
        UX_P4b["Cross-functional<br/>initiative views<br/><i>R</i>"]
    end
    
    %% ICs Lane
    subgraph ICs["ICs (Level 7 and Under)"]
        direction LR
        IC_P3["Their own<br/>allocation record<br/><i>RU</i>"]
        IC_P4a["Their pod/initiative<br/>assignment<br/><i>R</i>"]
        IC_P4b["Capacity views<br/>(own team only)<br/><i>R</i>"]
    end
    
    %% Phase connections (showing flow across phases)
    L_P1 --> L_P2
    L_P2 --> PL_P2a
    PL_P2a --> D_P3a
    D_P3a --> TPM_P3
    TPM_P4c --> PM_P5a
    PM_P5b --> L_P5a
    
    PL_P2b --> STO_P2
    STO_P3 --> STO_P4a
    
    PROD_P2a --> ENG_P3
    ENG_P4a --> TPM_P4a
    
    FIN_P3b --> FIN_P4
    FIN_P5a --> L_P5b
    
    PM_P2b --> PM_P5a
    
    %% Styling
    classDef phase fill:#F3F3F3,stroke:#999,stroke-width:2px,color:#333
    classDef readOnly fill:#E8F0FE,stroke:#4A86E8,stroke-width:2px
    classDef fullCRUD fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
    classDef updateAccess fill:#FFF9C4,stroke:#F57F17,stroke-width:2px
    
    class Phase1,Phase2,Phase3,Phase4,Phase5 phase
```

## Quick Reference: Process Flow by Phase

### Phase 1: Strategic Planning 🎯
**Owner**: SFonSF Leadership  
**Tools**:
- Portfolio-level capacity views (R)
- Initiative priorities & investment tradeoffs (RU)

**Output**: Strategic direction and investment priorities set

---

### Phase 2: Portfolio & Pillar Planning 📋
**Owners**: Pillar Leaders, Portfolio Management, Product Leaders, EPMO  
**Tools**:
- Pillar capacity allocations (Full CRUD)
- Initiative definitions & classifications (Full CRUD)
- Product roadmap & backlog items (Full CRUD)
- Portfolio Admin Portal (Full CRUD)

**Output**: Initiatives defined, capacity allocated to pillars

---

### Phase 3: Resource Allocation 👥
**Owners**: Directors, Finance, Engineering Leaders, Architecture Leaders, UX Leaders  
**Tools**:
- Team member allocations (Full CRUD)
- Resource availability & headcount (Full CRUD)
- Engineering capacity & allocations (Full CRUD)
- Finance cost model (Full CRUD)

**Output**: People assigned to initiatives and pods

---

### Phase 4: Execution & Tracking 🚀
**Owners**: STOs, TPMs, ICs  
**Tools**:
- Initiative dependency tracking (Full CRUD)
- Delivery health dashboards (CRU)
- Capacity gap flags & risk escalations (Full CRUD)
- Planned vs actual effort tracking (CRU)

**Output**: Work executed, progress tracked, risks flagged

---

### Phase 5: Reporting & Governance 📊
**Owners**: Portfolio Management, EPMO, Finance, Leadership  
**Tools**:
- Cross-pillar capacity consolidation views (Full CRUD)
- Executive portfolio reports (CRU)
- Labor investment reports (Full CRUD)
- Executive reporting templates (Full CRUD)

**Output**: Consolidated reports for leadership review

---

## How to Render This Diagram

### Option 1: Online Viewers
- **Mermaid Live Editor**: https://mermaid.live (paste code, export as PNG/SVG)
- **GitHub**: Create a markdown file with this code - renders automatically
- **GitLab**: Same as GitHub - native Mermaid support

### Option 2: Documentation Tools
- **Confluence**: Use Mermaid Macro plugin
- **Notion**: Use `/code` block, select Mermaid
- **Docusaurus**: Drop in markdown file
- **MkDocs**: Use `pymdown-extensions` with superfences

### Option 3: Development Tools
- **VS Code**: Install "Markdown Preview Mermaid Support"
- **IntelliJ/PyCharm**: Install Mermaid plugin
- **Obsidian**: Native Mermaid support

### Option 4: Export to Image
1. Go to https://mermaid.live
2. Paste the code
3. Click "Actions" → "PNG" or "SVG"
4. Use in presentations, documents, etc.

---

## Color Legend

- 🟩 **Green** = Full CRUD (Complete access)
- 🟨 **Yellow** = CRU or RU (Update access)
- 🟦 **Blue** = R (Read-only)
- ⬜ **Gray** = Phase headers

---

## Notes

- **Horizontal lanes** = Personas (13 total)
- **Vertical sections** = Process phases (5 total)
- **Boxes** = Tools/data domains with CRUD access
- **Arrows** = Data/information flow between stages
- Tool names are shortened for readability in diagram
