# PROJECT ATLAS
#### Enterprise Manufacturing Intelligence & Operational Integration Programme

**Document Type:** Enterprise Engineering Case Study.

**Version:** 1.0.0

**Status:** Initial Project Mandate

**Client:** AURELION Global Industries SE

**Technology Partner:** Bogdan Studios

**Classification:** Fictional Training & Portfolio Simulation

**Prepared for:** Solution Architecture, Requirements Engineering, Process Engineering, Industrial Cybersecurity, Quality Management, Software Engineer, IT Supervisor, etc.

**Date:** 09 December 2026

****

### 1. Executive Summary
AURELION Global Industries SE is a fictional multinational industrial conglomerate operating across manufacturing, logistics, and pharmaceutical businesses.

Despite its extensive international operations, the organisation faces challenges in obtaining consistent, timely, and reliable operational information across its business units.

Manufacturing performance information is distributed across local applications, spreadsheets, departmental databases, and independently developed reporting solutions. Differences in operational processes, data definitions, and reporting practices make it difficult for management to establish a consistent understanding of manufacturing performance across facilities.

These limitations affect operational visibility, performance comparisons, loss identification, traceability, and management decision-making.

To address these challenges, the Group Chief Executive Officer has authorised Project ATLAS — Enterprise Manufacturing Intelligence & Operational Integration Programme.

The programme aims to establish a governed and scalable foundation for manufacturing operational information, beginning with a controlled implementation at the AUR-DE01 manufacturing facility in Germany.

The initial initiative will examine how production information is collected, validated, reviewed, integrated, and presented to operational and management stakeholders.

The programme is not intended to replace every existing enterprise or industrial system. Instead, it will establish a controlled approach to connecting relevant operational information while respecting existing system ownership, production continuity, quality requirements, and industrial cybersecurity boundaries.

Bogdan Studios has been designated as the technology partner for the fictional programme.

The first phase will focus on business analysis, stakeholder discovery, requirements engineering, and assessment of the existing operational environment. Detailed solution design and implementation decisions will follow once the relevant business, technical, operational, and security requirements have been sufficiently established.

### 2. Organizational Background
#### 2.1 Organization Overview
AURELION Global Industries SE is a fictional multinational industrial conglomerate headquartered in Frankfurt, Germany.

For the purposes of this case study, the organisation has the following assumed enterprise profile:

|            Attribute           | Scenario Profile |
|:------------------------------:|-----------------:|
| Annual Consolidated Revenue    |     €284 billion |
| Annual Consolidated Net Profit |    €28.4 billion |
| Employees                      |          185,000 |
| Countries of Operation         |               34 |
| Main Manufacturing Facilities  |                4 |
| Logistics Entities             |               20 |
| Pharmaceutical Businesses      |               10 |

#### 2.2 Manufacturing Facilities
The organization four principal manufacturing facilities
| Facility ID |  Location |              Primary Business              |
|:-----------:|:---------:|:------------------------------------------:|
| AUR-DE01    | Germany   | Electrical protection equipment            |
| AUR-ID01    | Indonesia | Circuit breakers and electrical components |
| AUR-PL01    | Poland    | Industrial switching devices               |
| AUR-MX01    | Mexico    | Electrical assemblies                      |

The facilities operate in different geographical and operational environments. They may have different production processes, equipment, local applications, data structures, and reporting practices.

The extent of these differences will be investigated during the programme's discovery activities.

#### 2.3 Other Business Operations
In addition to manufacturing, AURELION operates:

* 20 logistics entities supporting the organisation's supply chain and distribution activities.

* 10 pharmaceutical businesses with potentially distinct requirements concerning production traceability, quality management, electronic records, data integrity, and regulatory compliance.

These operations represent potential future integration opportunities. They are not automatically included in the initial manufacturing implementation.

Pharmaceutical operations will require separate business, regulatory, quality, and technical assessments before any integration initiative is considered.

### 3. Business Problem & Rationale
#### 3.1 Current Business Situation
AURELION's manufacturing facilities operate with a combination of local operational applications, enterprise systems, departmental databases, spreadsheets, and reporting solutions.

Management information is frequently consolidated from different sources before it can be used for operational and executive reviews.

As a result, the organisation does not yet have a sufficiently consistent and governed approach to manufacturing operational information across its facilities.

#### 3.2 Identified Business Problems
The following problems establish the initial rationale for Project ATLAS

|   ID   |                              Business Problem                              |                               Potential Business Impact                               |
|:------:|:--------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------:|
| BP-001 | Inconsistent manufacturing performance calculations                        | Factory performance cannot be compared reliably.                                      |
| BP-002 | Delayed operational reporting                                              | Management decisions rely on outdated information.                                    |
| BP-003 | Limited visibility into manufacturing losses                               | Production inefficiencies are difficult to identify and investigate.                  |
| BP-004 | Inconsistent downtime classification                                       | Operational loss analysis lacks consistency.                                          |
| BP-005 | Incomplete traceability between production orders and material consumption | Production information cannot always be reconciled with material records.             |
| BP-006 | Weak integration between manufacturing systems and enterprise applications | Information is fragmented across organisational boundaries.                           |
| BP-007 | Inconsistent master data                                                   | Different systems may represent the same operational entities differently.            |
| BP-008 | Limited visibility into OT cybersecurity risks                             | Industrial information systems may lack consistent security oversight.                |
| BP-009 | Difficulty comparing factory performance                                   | Group-level operational analysis is limited.                                          |
| BP-010 | Dependence on local employees and undocumented processes                   | Operational knowledge and reporting practices are difficult to maintain and transfer. |

These problems represent the initial business understanding. Their causes, frequency, severity, and measurable consequences must be investigated with the relevant stakeholders.

#### 3.3 Programme Rationale
Project ATLAS is intended to address the underlying information-management and operational integration challenges rather than simply introduce another reporting interface.

The programme will investigate how operational information can be:
1. Collected consistently from appropriate sources.
2. Validated before being used for reporting.
3. Associated with relevant production orders, workstations, shifts, and operational events.
4. Reviewed and governed by authorized personnel.
5. Integrated through approved enterprise and industrial interfaces.
6. Presented through consistent and agreed performance definitions.
7. Maintained with appropriate security, traceability, and operational controls.

The intended business value is improved operational visibility, reduced manual reconciliation, better manufacturing performance analysis, and a reusable foundation for future enterprise expansion.

### 4. Programme Vision
**"Establish a reliable, governed, and scalable foundation for manufacturing operational intelligence across AURELION's industrial operations."**

Project ATLAS is not intended to become another isolated dashboard or reporting application.

Its purpose is to improve the reliability and accessibility of operational information by addressing the processes, data structures, integrations, governance, and controls behind the information itself.

The programme should enable AURELION to make decisions based on consistent and traceable operational information while preserving the availability and integrity of its existing industrial operations.

### 5. Programme Objectives
The programme has the following high-level objectives:
|    ID   |                                                Objective                                               |
|:-------:|:------------------------------------------------------------------------------------------------------:|
| OBJ-001 | Establish consistent manufacturing performance definitions across participating facilities.            |
| OBJ-002 | Improve the reliability and consistency of production data collection.                                 |
| OBJ-003 | Improve visibility into production performance, downtime, rejection, and operational losses.           |
| OBJ-004 | Reduce dependence on manual reporting and repetitive data reconciliation.                              |
| OBJ-005 | Improve traceability between production information and relevant enterprise records.                   |
| OBJ-006 | Establish governed integration principles between enterprise and manufacturing information systems.    |
| OBJ-007 | Improve operational information ownership, accountability, and data governance.                        |
| OBJ-008 | Apply appropriate IT/OT cybersecurity and industrial network separation principles.                    |
| OBJ-009 | Establish a reusable architectural foundation for future manufacturing facilities.                     |
| OBJ-010 | Support operational and management decisions through reliable, timely, and understandable information. |

These objectives provide the programme direction. Detailed requirements and measurable performance targets will be developed during business analysis and requirements engineering.

### 6. Initial Programme Scope
#### 6.1 Initial Implementation
The first implementation is limited to:

**AUR-DE01 — Germany Manufacturing Facility**

The initial deployment will focus on selected production cells within one manufacturing hall.

The final production cells, participating departments, equipment, user groups, interfaces, and data sources will be identified during stakeholder discovery and technical assessment.

#### 6.2 In-Scope Areas
At programme level, the initial initiative is expected to investigate and address:

* Production data collection and recording
* Production quantity and rejection quantity recording
* Downtime event recording and classification
* Association of production records with relevant orders, workstations, and shifts.
* Data validation and duplicate detection.
* Supervisor review and operational exception handling.
* Manufacturing performance calculations using approved definitions.
* Operational and management reporting.
* Integration with relevant enterprise and manufacturing information systems.
* Data ownership, governance, and auditability.
* IT/OT security boundaries and approved integration approaches.
* Documentation, verification, operational acceptance, and support arrangements.

The exact implementation scope will be refined following discovery.

#### 6.3 Out-of-Scope Areas
The following activities are excluded from the initial implementation unless formally authorised through a subsequent scope change:

* Replacing the existing ERP system.
* Replacing the existing MES or SCADA systems.
* Replacing or modifying PLC control logic.
* Direct control of production machinery.
* Autonomous machine operation or scheduling.
* Replacing the existing maintenance management application.
* Automating quality dispositions or overriding quality approval processes.
* Implementing pharmaceutical production information systems.
* Deploying the solution across all four factories in the initial implementation.
* Integrating all 20 logistics entities.
* Implementing group-wide analytics for every AURELION business unit.

### 7. Expected Programme Deliverables
The programme is expected to produce the following engineering and management deliverables.

The exact deliverables and their acceptance criteria will be refined as the programme progresses.

|    ID   |                  Deliverable                 |                                Purpose                                |
|:-------:|:--------------------------------------------:|:---------------------------------------------------------------------:|
| DEL-001 | Project Charter                              | Establish programme mandate, objectives, governance, and boundaries.  |
| DEL-002 | Stakeholder Register                         | Identify stakeholders, responsibilities, influence, and interests.    |
| DEL-003 | Business Requirements Document               | Document business needs and expected outcomes.                        |
| DEL-004 | Requirements Catalogue                       | Define functional and non-functional requirements.                    |
| DEL-005 | Requirements Traceability Matrix             | Connect business needs, requirements, design, and verification.       |
| DEL-006 | As-Is Process Models                         | Document existing operational processes.                              |
| DEL-007 | To-Be Process Models                         | Define proposed operational processes.                                |
| DEL-008 | System Context and Architecture Models       | Establish system boundaries and architectural relationships.          |
| DEL-009 | Data Model and Data Governance Specification | Define relevant data entities, ownership, and controls.               |
| DEL-010 | Interface Specifications                     | Document approved system integration requirements.                    |
| DEL-011 | Industrial Cybersecurity Assessment          | Assess relevant IT/OT security boundaries and risks.                  |
| DEL-012 | Quality and Verification Plan                | Establish verification, acceptance, and quality controls.             |
| DEL-013 | Test Strategy and Test Cases                 | Define how requirements and system behaviour will be verified.        |
| DEL-014 | Deployment and Operational Support Plan      | Define deployment, maintenance, monitoring, and support arrangements. |
| DEL-015 | Solution Prototype / Demonstration           | Demonstrate selected capabilities using approved or synthetic data.   |

Deliverables will be reviewed and accepted by the appropriate business, technical, operational, and quality stakeholders.

### 8. Stakeholder Governance
#### 8.1 Programme Governance Structure
Project ATLAS will use a stakeholder-led governance structure.

|                  Role                  |               Assigned Stakeholder               |                                                  Primary Responsibility                                                  |
|:--------------------------------------:|:------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------------:|
| Programme Sponsor                      | Group CEO — Dr. Alexander Reinhardt              | Strategic authority, programme mandate, and executive direction.                                                         |
| Technical Sponsor                      | Group CIO — Dr. Marcus Weber                     | Enterprise IT strategy, technical governance, and architecture alignment.                                                |
| Global Business Owner                  | Global Manufacturing Director — Elena Fischer    | Manufacturing objectives and cross-factory business alignment.                                                           |
| Initial Site Owner                     | Factory Director AUR-DE01 — Martin Keller        | Local implementation authority and factory operational alignment.                                                        |
| Operational Process Owner              | Production Manager — Thomas Berger               | Production process requirements and operational acceptance.                                                              |
| Quality Representative                 | Factory Quality Manager — Sofia Schneider        | Quality management, controlled records, and audit requirements.                                                          |
| OT Technical Representative            | Senior OT Engineer — Klaus Richter               | Industrial systems, network architecture, and OT operational requirements.                                               |
| Enterprise Architecture Representative | Enterprise Solution Architect — Natalie Hoffmann | Architecture standards, system boundaries, and integration governance.                                                   |
| Operational User Representative        | Shift Supervisor — Peter Müller                  | Shift-level operational requirements and process validation.                                                             |
| End User Representative                | Machine Operator — Anna Fischer                  | Shopfloor usability and production data collection requirements.                                                         |
| Technology Partner                     | Bogdan Studios                                   | Business analysis, engineering, solution development, documentation, and technical delivery within the approved mandate. |

The listed individuals are fictional stakeholder personas created for this case study.

#### 8.2 Governance Principles
The programme will follow these principles:
1. Business requirements must be validated by the stakeholders who own the relevant business processes.
2. Technical decisions must align with the organization's approved architecture and security requirements.
3. Production-impacting changes require appropriate factory and OT authorization.
4. Quality-related records and processes remain subject to authorized quality governance.
5. Changes to agreed scope, requirements, and architecture must be documented and reviewed.
6. The technology partner does not independently assume authority over AURELION's operational, security, or quality decisions.

#### 8.3 Decision Authority
|                  Decision Area                  |             Primary Authority             |
|:-----------------------------------------------:|:-----------------------------------------:|
| Programme mandate and strategic direction       | Group CEO                                 |
| Enterprise IT and architecture alignment        | Group CIO                                 |
| Global manufacturing process alignment          | Global Manufacturing Director             |
| Local factory operational approval              | Factory Director                          |
| Production process and operational requirements | Production Manager                        |
| Quality process and record approval             | Quality Manager                           |
| Industrial network and OT changes               | Authorised OT management                  |
| Security policy and risk acceptance             | Designated information security authority |
| Solution engineering and implementation         | Bogdan Studios, within approved scope     |

Specific approval workflows, escalation paths, and delegated authorities will be established during project planning.

### 9. Initial Success Criteria
Project ATLAS will be considered successful when the agreed implementation demonstrates that:

|   ID   |                                            Success Criterion                                           |
|:------:|:------------------------------------------------------------------------------------------------------:|
| SC-001 | Production records can be traced to their originating source and relevant operational context.         |
| SC-002 | Manufacturing KPIs are calculated using formally approved definitions.                                 |
| SC-003 | Reported performance information can be reconciled with approved operational records.                  |
| SC-004 | Duplicate, incomplete, and invalid records can be identified and handled appropriately.                |
| SC-005 | Connectivity interruptions do not result in silent loss of submitted production information.           |
| SC-006 | Operational information is protected against unauthorised access and modification.                     |
| SC-007 | Relevant record corrections and changes remain traceable.                                              |
| SC-008 | Quality-related information can be retrieved with appropriate traceability and access control.         |
| SC-009 | The solution architecture can be assessed for future deployment at additional facilities.              |
| SC-010 | Business, operational, technical, and quality stakeholders approve the agreed implementation outcomes. |

These are initial acceptance principles. Quantitative targets, measurement methods, and evidence requirements must be defined and agreed before implementation acceptance.

### 10. Key Programme Constraints
The initial programme is subject to the following boundaries:

* Production continuity must be preserved.
* The proposed information system must not become a dependency for machine control.
* Existing ERP, MES, SCADA, and machine-control systems are not automatically candidates for replacement.
* PLC logic must not be modified as part of the initial implementation.
* Enterprise-to-OT communication must follow approved industrial security boundaries.
* Direct enterprise access to industrial controllers is not permitted unless explicitly assessed and authorised under the organisation's security governance.
* Authentication and authorisation must follow approved organisational policies.
* Existing system owners retain responsibility for their systems and interfaces.
* Quality-related processes must not be bypassed.
* Production data must be handled according to approved organisational data governance and retention requirements.

Detailed assumptions, constraints, validation responsibilities, and open questions are maintained separately in 04 - Assumptions & Constraints

### 11. Intial Risks
|    ID   |                                           Risk                                           |                          Potential Consequence                          |                                  Initial Response                                 |
|:-------:|:----------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------:|:---------------------------------------------------------------------------------:|
| RSK-001 | Existing operational processes are not sufficiently documented.                          | Incorrect assumptions about production workflows and requirements.      | Conduct stakeholder interviews and As-Is process discovery.                       |
| RSK-002 | Production data sources differ between departments or production cells.                  | Inconsistent data interpretation and integration complexity.            | Perform data-source and master-data assessment.                                   |
| RSK-003 | Stakeholders disagree on manufacturing KPI definitions.                                  | Conflicting performance calculations and reduced trust.                 | Establish formal KPI ownership and approval.                                      |
| RSK-004 | OT integration requirements are not fully understood.                                    | Security exposure or production disruption.                             | Involve OT and security representatives in architecture assessment.               |
| RSK-005 | Existing systems provide limited or undocumented integration capabilities.               | Increased implementation effort or restricted functionality.            | Assess available interfaces and integration constraints.                          |
| RSK-006 | Operators perceive the solution as additional administrative work.                       | Poor adoption and incomplete operational records.                       | Validate workflows with operators and shift supervisors.                          |
| RSK-007 | Production network interruptions affect data availability.                               | Missing or delayed operational information.                             | Define resilience, buffering, and recovery requirements.                          |
| RSK-008 | Scope expands beyond the initial factory implementation.                                 | Increased cost, schedule pressure, and delivery complexity.             | Apply formal scope and change control.                                            |
| RSK-009 | Business and technical ownership is unclear.                                             | Delayed decisions and unresolved requirements.                          | Establish accountable owners and escalation paths.                                |
| RSK-010 | Future pharmaceutical integration is treated as equivalent to manufacturing integration. | Regulatory, quality, and data-integrity requirements may be overlooked. | Keep pharmaceutical operations outside initial scope pending separate assessment. |

### 12. Programme Approach & High-Level Phases
The programme will follow a staged engineering approach:

|  Phase  |                      Name                     |                                                Primary Focus                                                |                           Initial Response                          |
|:-------:|:---------------------------------------------:|:-----------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------:|
| Phase 1 | Business Analysis and Stakeholder Discovery   | Understand business needs, stakeholders, current processes, systems, constraints, and operational problems. | Conduct stakeholder interviews and As-Is process discovery.         |
| Phase 2 | Requirements Engineering and Process Analysis | Define validated business, functional, non-functional, quality, and security requirements.                  | Perform data-source and master-data assessment.                     |
| Phase 3 | Solution Architecture and Design              | Establish system boundaries, architecture, data structures, integrations, and design decisions.             | Establish formal KPI ownership and approval.                        |
| Phase 4 | Development and Verification                  | Implement approved capabilities and verify them against agreed requirements.                                | Involve OT and security representatives in architecture assessment. |
| Phase 5 | Deployment and Operational Acceptance         | Prepare the environment, validate deployment, train users, and obtain operational approval.                 | Assess available interfaces and integration constraints.            |
| Phase 6 | Support and Continuous Improvement            | Monitor performance, resolve defects, manage changes, and evaluate future enhancements.                     | Validate workflows with operators and shift supervisors.            |

Each phase should produce documented outputs and review evidence before the programme proceeds to the next major stage

The phase sequence does not imply that every technical or commercial commitment has already been approved.

### 13. Initial Programme Assumptions & Open Items

The programme begins with a number of scenario parameters and unvalidated assumptions, Ex.

* AURELION has an existing enterprise information environment.
* Manufacturing operations use a combination of local and enterprise systems.
* Relevant production information can be identified and associated with operational processes.
* Appropriate business and technical stakeholders can participate in discovery.
* An approved method for exchanging information between relevant IT and OT environments can be established.

These items must not be automatically treated as verified technical facts.

Their validation status, responsible stakeholders, and associated open questions are maintained in the assumptions and constraints register. The programme does not yet establish a final technology stack, integration protocol, infrastructure topology, project budget, or delivery schedule.

### 14. Programme Authority & Approval
This charter establishes the initial mandate for Project ATLAS and authorises the commencement of Phase 1 activities within the fictional programme scenario.

The initial mandate permits:

* Stakeholder identification and discovery.
* Business process investigation.
* Current-state system and data assessment.
* Requirements elicitation and documentation.
* Preliminary risk and constraint assessment.
* Development of proposed future-state processes and solution options.

It does not constitute approval for unrestricted production deployment, changes to industrial infrastructure, procurement, or expansion beyond the initial programme boundary.

Such activities require appropriate review and approval by the relevant AURELION authorities.

#### 14.1 Approval Register
|     Approval Role     |                  Stakeholder                  |        Approval Status        |                           Initial Response                          |
|:---------------------:|:---------------------------------------------:|:-----------------------------:|:-------------------------------------------------------------------:|
| Programme Sponsor     | Dr. Alexander Reinhardt — Group CEO           | Fictional mandate established | Conduct stakeholder interviews and As-Is process discovery.         |
| Technical Sponsor     | Dr. Marcus Weber — Group CIO                  | Pending formal project review | Perform data-source and master-data assessment.                     |
| Global Business Owner | Elena Fischer — Global Manufacturing Director | Pending business alignment    | Establish formal KPI ownership and approval.                        |
| Initial Site Owner    | Martin Keller — Factory Director AUR-DE01     | Pending local site review     | Involve OT and security representatives in architecture assessment. |
| Technology Partner    | Bogdan Studios                                | Acknowledgement pending       | Assess available interfaces and integration constraints.            |

*Note: These are simulated governance statuses for a fictional engineering case study, not real-world signatures or approvals.*

### 15. Related Project Docs
The Project Charter establishes the mandate and high-level direction. Supporting documents provide the detailed engineering and governance information.

|  Document ID |           Document Name           |                                 Purpose                                |
|:------------:|:---------------------------------:|:----------------------------------------------------------------------:|
| ATLAS-PM-001 | 01 — Project Charter              | Programme mandate and governance.                                      |
| ATLAS-BC-001 | 02 — Business Case                | Business rationale, expected benefits, costs, risks, and alternatives. |
| ATLAS-SC-001 | 03 — Project Objectives and Scope | Detailed objectives, boundaries, and success criteria.                 |
| ATLAS-AR-001 | 04 — Assumptions and Constraints  | Assumptions, constraints, validation status, and open questions.       |
| ATLAS-ST-001 | 05 — Stakeholder Register         | Stakeholder roles, interests, and responsibilities.                    |
| ATLAS-RE-001 | 06 — Requirements Catalogue       | Business, functional, and non-functional requirements.                 |

### 16. Charter Conclusion
Project ATLAS eestablishes an initial programme mandate to improve the reliability, consistency, governance, and accessibility of manufacturing operational information within AURELIION Global Industries SE.

The initial implementation will focus on AUR-DE01, with future expansion considered only after the initial solution, processes, and governance approach have been evaluated.

The programme's success depends not only on software implementation, but also on understanding existing operational processes, establishing clear information ownership, validating business requirements, respecting industrial cybersecurity boundaries, and obtaining stakeholder acceptance.

**The first responsibility of Project ATLAS is therefore not to build a dashboard or select a technology. It is to understand the organisation's operational reality well enough to engineer a solution that addresses the right problems.**