# Awesome-Manufacturing-Execution-System-Mes

# Top Manufacturing Execution System (MES) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Shop-Floor Tracking, Production Scheduling & Self-Hosted MES Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Manufacturing Execution Systems (MES)**. These tools bridge the gap between ERP planning and shop-floor execution—tracking work orders, batches, quality checks, downtime, and OEE in real time, so manufacturers can see what is actually happening on the line rather than waiting for end-of-shift reports.

**Examples** include SAP Digital Manufacturing, Rockwell Automation Plex, Tulip, Siemens Opcenter, Dassault DELMIAworks, GE Proficy, AVEVA MES, Epicor MES, Critical Manufacturing, Inductive Automation Ignition, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, led by **OpenMES**—an AGPL-3.0, self-hosted MES built specifically for small and mid-sized manufacturers (woodworking, metal fabrication, plastics, assembly) with production planning, batch tracking, OEE, and ISA-95 alignment . **Carbon** takes a broader approach—combining ERP, MES, and QMS in one AGPL-3.0 monorepo for complex assembly and configure-to-order manufacturing . **qcadoo MES** is a mature open-source option for SMEs, though its commercial edition adds REST API, Gantt planning, and ERP integrations . The gap versus SaaS is **enterprise-scale scheduling and deep ERP integration**—SAP Digital Manufacturing and Siemens Opcenter provide advanced planning and global rollouts that open-source MES platforms approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[SAP Digital Manufacturing](https://www.sap.com/)**  
  **Enterprise MES integrated with SAP S/4HANA**—production planning, shop-floor execution, quality management, and analytics. Positioned for SAP-centric manufacturers wanting MES within the SAP ecosystem.

- **[Rockwell Automation Plex](https://www.rockwellautomation.com/)**  
  **Cloud MES for discrete and process manufacturing**—production tracking, quality, traceability, and machine monitoring. Strong for automotive, food and beverage, and industrial manufacturing.

- **[Tulip](https://tulip.co/)**  
  **Frontline operations platform**—no-code app builder for shop-floor workflows, quality checks, and production tracking. Positioned for manufacturers wanting flexible, tablet-first MES without heavy IT involvement.

- **[Siemens Opcenter](https://www.siemens.com/)**  
  **Enterprise MES portfolio**—production planning, scheduling, quality, and execution for discrete and process industries. Deep integration with Siemens automation and PLM.

- **[Dassault DELMIAworks](https://www.3ds.com/)**  
  **ERP and MES for manufacturers**—production, inventory, and shop-floor control integrated with Dassault's PLM ecosystem.

- **[GE Proficy](https://www.ge.com/digital/)**  
  **Industrial software suite**—MES, SCADA, and historian for production visibility and control. Positioned for GE-centric industrial environments.

- **[AVEVA MES](https://www.aveva.com/)**  
  **MES within AVEVA's industrial software portfolio**—production management, quality, and performance analytics.

- **[Epicor MES](https://www.epicor.com/)**  
  **MES integrated with Epicor ERP**—production tracking, scheduling, and quality for Epicor customers.

- **[Critical Manufacturing](https://www.criticalmanufacturing.com/)**  
  **MES for complex, high-tech manufacturing**—semiconductor, electronics, medical devices, and precision engineering. Positioned for manufacturers needing advanced traceability and process control.

- **[Inductive Automation Ignition](https://inductiveautomation.com/)**  
  **Industrial application platform**—SCADA, HMI, and MES capabilities. **Ignition 8.3** exposes an OpenAPI-compliant REST API for configuration, tags, projects, and modules . Positioned for manufacturers wanting an integrated SCADA + MES platform with unlimited licensing.

## Open-Source GitHub Projects

- **[OpenMES](https://github.com/Mes-Open/OpenMes)**  
  **Open-source, self-hosted MES for small and mid-sized manufacturers**—AGPL-3.0, Laravel + PostgreSQL, single-command Docker deployment . **Core capabilities**: **production planner** with drag-and-drop Gantt-style scheduling across multiple lines (weekly/daily/hourly/monthly views); **work order tracking** with batch production and process templates; **issue and Andon system** with automatic blocking on critical issues; **supervisor dashboard** with real-time KPIs and **OEE** calculated per line and per shift; **traceability** with immutable audit logs and ISO 9001/AS9100-compatible audit trail . **Machine connectivity**: MQTT, Modbus TCP, and OPC UA for machine data collection; REST API; CSV/XLS import from SAP, Odoo, Comarch; PrestaShop connector . **ISA-95 aligned**: Level 3 MES with ISA-95/IEC 62264 hierarchies and MOM coverage . **Licensing**: Core AGPL-3.0; modules AFL-3.0 (permissive, may be closed); commercial licenses available for OEM/white-label and hosted/SaaS . **Best for**: small and mid-sized manufacturers (woodworking, metal fabrication, plastics, assembly) wanting free, tablet-ready MES with production tracking and OEE—accepting AGPL obligations or commercial licensing.

- **[Carbon](https://github.com/crbnos/carbon)**  
  **Open-source ERP, MES, and QMS for manufacturing**—AGPL-3.0 monorepo designed for complex assembly, contract manufacturing, and configure-to-order . **Features**: ERP, MES, QMS, custom fields, nested BoM, traceability, MRP, configurator, capacity planning, simulation, accounting, API, webhooks, and **MCP Client/Server** for AI agent integration . **Architecture**: Turborepo monorepo with separate `erp` and `mes` apps; Supabase database/auth; Redis cache; Inngest jobs . **Technical highlights**: unified auth and permissions across apps, full-stack type safety, realtime database subscriptions, ABAC and RBAC, row-level security, composable user groups, and dependency graph for operations . **Licensing**: AGPL-3.0—private repository use requires a commercial license . **Best for**: manufacturers wanting an integrated ERP+MES+QMS platform with API-first extensibility and MCP support—accepting AGPL obligations or commercial licensing.

- **[qcadoo MES](https://github.com/qcadoo/mes)**  
  **Open-source production management for small and medium companies**—AGPLv3, combining functions of large ERP systems adapted for SMEs . **Community vs. commercial**: Community version is open source; **commercial version adds full support, SaaS deployment, REST API, ERP/SCADA integrations, and advanced features like Gantt planning, warehouse material flow, and maintenance planning** . **Best for**: SMEs wanting an open-source MES foundation—accepting that REST API and advanced planning require the commercial edition.

### Additional Strong Open-Source Options

- **Inductive Automation Ignition (commercial, not open source)** — Listed in SaaS section; Ignition is proprietary commercial software, not open source .
- **Fuuz** — Commercial industrial operations platform (not open source) that integrates with Ignition and Litmus Edge for edge-to-cloud connectivity .

**Frameworks for building custom systems**: For **small and mid-sized manufacturers wanting free, self-hosted MES with production tracking and OEE**, **OpenMES** provides drag-and-drop scheduling, batch tracking, Andon system, and ISA-95 alignment—with commercial licensing available for AGPL compliance . For **integrated ERP+MES+QMS with API-first extensibility and MCP support**, **Carbon** combines all three in one monorepo—accepting AGPL obligations or commercial licensing . For **SMEs wanting an open-source MES foundation with a commercial upgrade path**, **qcadoo MES** offers a community edition with commercial add-ons for REST API and advanced planning . **No open-source project matches SAP Digital Manufacturing's S/4HANA integration depth** or **Siemens Opcenter's enterprise scheduling capabilities**—those are commercial platform strengths.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **AGPL obligations apply to OpenMES and Carbon**: Both use AGPL-3.0—if you modify and distribute or host modified versions, you must disclose source. **OpenMES** offers commercial licenses for OEM/white-label and hosted/SaaS offerings . **Carbon** requires a commercial license for private repository use . Review licensing before deployment.
- **OpenMES is the most complete dedicated open-source MES**: It covers production planning, work orders, batches, quality checks, downtime, OEE, traceability, and ISA-95 alignment—all in a single-command Docker deployment . Carbon is broader (ERP+MES+QMS) but requires more infrastructure (Supabase, Redis, Inngest) .
- **qcadoo MES's REST API is commercial-only**: The Community edition is open source, but **REST API for integration, Gantt planning, warehouse material flow, and maintenance planning require the commercial version** . Verify feature availability before committing.
- **Inductive Automation Ignition is not open source**: It is commercial software with an OpenAPI-compliant REST API in version 8.3+ . It is included in the SaaS section for context, not as an open-source option.
- **Carbon's MCP Client/Server enables AI agent integration**: This is a differentiator for teams wanting agentic manufacturing workflows—but it is part of an AGPL-3.0 codebase requiring commercial licensing for private use .

---

**Made for manufacturing engineers, operations leaders, and developers evaluating MES and shop-floor execution infrastructure.**  
Let's make MES choices more open, ISA-95-aware, and honestly scoped.
