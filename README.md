# Uzima Borehole Drilling System — Relational Database Design

End-to-end systems analysis, relational schema design (3NF), and technical documentation for **Uzima Borehole Drilling System**, a multi-service water engineering and drilling operations platform.

## Highlights
- **Multi-Variable Cost Engine:** Modeled relational tables and calculated queries to automate pricing across borehole drilling (*symmetric, core, geo-technical*), pump installations (*submersible, solar, hand pumps* scaled by depth and tank elevation), tank capacity tiers, and custom plumbing specifications.
- **3NF Schema & Referential Integrity:** Normalized six core entities (`Clients`, `DrillingProjects`, `PumpInstallations`, `TankInstallations`, `PlumbingAndMaintenance`, `Payments`) with primary/foreign key constraints and input validation rules.
- **Full Documentation:** View the complete system architecture and schema breakdown in [`DATABASE_DESIGN.md`](./DATABASE_DESIGN.md).