<div align="center">

# Cal State LA State Vehicle Driver Program Dashboard

**Ticket dashboard for the State Vehicle Driver Program (Risk Management & EHS).**

SharePoint · Power Automate · GitHub Pages

</div>

---

## Overview

Shown on the State Driver SharePoint home page through the Embed web part.

- **Filters:** Filters by department, status, campus affiliation and year.
- **Search:** Search by ticket number or department.
- **Summary Cards:** Open tickets, oldest open ticket, tickets completed this year, and open tickets missing documents.
- **Sortable Columns:** Click a column heading to sort.
- **Ticket Links:** "Open ticket" links into SharePoint, which requires the campus sign-in.

**The data in this repository is encrypted. The dashboard is meant to be viewed from the campus SharePoint site.**

## Workflow

```mermaid
flowchart LR
  L["SharePoint list<br/>Tickets"] --> F["Power Automate<br/>flow"]
  F --> N["Encryption<br/>GitHub Actions"]
  N -->|"encrypted"| D[("data.json")]
  subgraph GP["GitHub Pages · State-Driver"]
    D --> P["index.html"]
  end
  E["SharePoint page<br/>Embed web part"] --> P
```

1. Tickets are kept in SharePoint.
2. A Power Automate flow sends the latest tickets to be published.
3. The data is encrypted before it reaches this repository.
4. The dashboard opens the data and is shown on the State Driver SharePoint home page.

## Contact

Cal State LA Risk Management & Environmental Health and Safety, rmehs@calstatela.edu.
