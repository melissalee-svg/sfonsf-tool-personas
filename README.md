# SFonSF Capacity Planning - Personas & Process Flow

> **Purpose**: Capture personas, responsibilities, and CRUD access requirements for SFonSF capacity planning with TPMS.

**Owner**: Melissa Lee  
**Last Updated**: June 25, 2026  
**Stakeholders**: TPMS, SFonSF Leadership

---

## 📋 Quick Links

- [Swimlane Process Flow Diagram](docs/swimlane-diagram.md) - Visual process flow with personas as lanes
- [Persona CRUD Matrix](https://docs.google.com/spreadsheets/d/12SPfMMxNYXgXbAECnX11lDCwF9a6rjkFRH8GThjiTgg/edit) - Interactive spreadsheet
- [Persona Summaries](docs/personas/) - Detailed persona documentation

---

## 🎯 Overview

This repository documents the capacity planning requirements for Salesforce on Salesforce (SFonSF), organized by persona. It captures:

- **13 key personas** involved in capacity planning
- **What they do** and **what they care about**
- **60 data domains/tools** they interact with
- **CRUD access levels** for each persona-tool combination
- **Process flow** showing chronological workflow across phases

---

## 👥 13 Personas

1. **Salesforce on Salesforce Leadership** - Set strategic direction and investment priorities
2. **Sub Pillar & Pillar Leaders** - Own functional areas, drive initiative delivery
3. **Directors / Resource Managers** - Manage teams, own headcount decisions
4. **Initiative Owners / STOs** - Own specific initiatives end-to-end
5. **Portfolio Management Pillar** - Enterprise-level view, consolidate capacity data
6. **Finance** - Track workforce investment and labor costs
7. **Product Leaders** - Define what gets built, own product roadmap
8. **Engineering Leaders** - Lead engineering teams, technical delivery
9. **UX/UI Leaders** - Lead design, ensure design capacity alignment
10. **Architecture Leaders** - Define technical architecture, govern solutions
11. **TPMs / Program Leaders** - Drive delivery execution, manage dependencies
12. **EPMO (Governance)** - Set portfolio planning standards, ensure data quality
13. **ICs (Level 7 and Under)** - Practitioners doing hands-on work

---

## 🔄 Process Flow - 5 Phases

### Phase 1: Strategic Planning ⭐
Leadership sets strategic priorities and investment decisions

### Phase 2: Portfolio & Pillar Planning 📋
Pillar leaders allocate capacity across initiatives

### Phase 3: Resource Allocation 👥
Directors assign people to initiatives and pods

### Phase 4: Execution & Tracking 🚀
Teams execute work, TPMs track delivery and risks

### Phase 5: Reporting & Governance 📊
Portfolio Management consolidates data, reports to leadership

**→ [View Full Swimlane Diagram](docs/swimlane-diagram.md)**

---

## 🔐 CRUD Access Levels

- **Full CRUD** - Complete access: Create, Read, Update, Delete
- **CRU** - Create, Read, Update (no delete)
- **RU** - Read and Update only
- **R** - Read only
- **— (no access)** - No permission

---

## 📊 Key Deliverables

### 1. Swimlane Diagram
Visual process flow showing:
- Personas as horizontal lanes
- Tools/data domains as process boxes
- Chronological flow left-to-right
- Information handoffs between personas

**Format**: Mermaid diagram (renders automatically on GitHub)

### 2. CRUD Matrix
Interactive spreadsheet showing:
- Personas × Data Domains matrix
- Access levels in each cell
- Filterable/sortable views
- Legend and documentation

**Format**: Google Sheets (Sheet1 = Personas, Sheet2 = Matrix)

---

## 🚀 Quick Start

### View the Swimlane Diagram
The main process flow diagram is in [docs/swimlane-diagram.md](docs/swimlane-diagram.md). It renders automatically on GitHub.

### Access the Spreadsheet
The interactive CRUD matrix is available in [Google Sheets](https://docs.google.com/spreadsheets/d/12SPfMMxNYXgXbAECnX11lDCwF9a6rjkFRH8GThjiTgg/edit).

### Explore Personas
Detailed persona documentation is available in [docs/personas/](docs/personas/).

---

## 📁 Repository Structure

```
sfonsf-capacity-planning/
├── README.md                          # This file
├── docs/
│   ├── swimlane-diagram.md           # Main process flow diagram
│   ├── data-domains.md               # Complete list of 60 data domains
│   └── personas/                      # Detailed persona docs
│       ├── 01-sfonsf-leadership.md
│       ├── 02-pillar-leaders.md
│       ├── 03-directors.md
│       └── ... (all 13 personas)
└── .gitignore
```

---

## 🤝 Contributing

This is a living document. To suggest changes:
1. Create an issue describing the change
2. Or submit a pull request with your updates
3. Tag @melissa.lee for review

---

## 📚 Related Resources

- [Capacity Planning Google Sheet](https://docs.google.com/spreadsheets/d/12SPfMMxNYXgXbAECnX11lDCwF9a6rjkFRH8GThjiTgg/edit)
- [SFonSF Capacity Management - Persona Guide PDF](https://salesforce.enterprise.slack.com/docs/T5J4Q04QG/F0BCZPLPZRP)
- Slack Canvas: [SFonSF Capacity Management](https://salesforce.enterprise.slack.com/docs/T5J4Q04QG/F0BCZPLPZRP)

---

## 📞 Contact

**Owner**: Melissa Lee (@melissa.lee)  
**Questions?**: Reach out in Slack or create an issue in this repo

---

**Last Updated**: June 25, 2026
