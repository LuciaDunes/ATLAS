# 4. Assumptions, Constraints, n Open Questions

**Document ID:** ATLAS-PC-04

**Version:** 1.0.0

**Status:** Initial Baseline 

**Related Documents:** Project Charter, Business Case, n Project Scope

****

### 4.1 Purpose
This document records the assumptions, constraints, and unresolved questions that influence Project ATLAS.

Because Project ATLAS is a part of fictional enterprise Engineering Simulation, certain organizational and techinical conditions have been established to provide consistent scenario as source of truth.

The project made distinction between

1. Scenario Assumptions — where conditions established as part of the fictional organization
2. Project Assumptions — where conditions temporarily accepted to enable project planning and design
3. Constraints — where the boundaries that the project must respect
4. Open Questions — where the information that must be obtained through  stakeholder (and worker) discovery

The assumptions must be validated where possibility is, therefore, if na assumption proves incorrect, the impact on requirements, scope, architecture, schedule, costs, and risks must be evaluated

The constraints must not silently treated as assumptions, and any proposed changes to an approved constraints must required an appropriate authority and costs

### 4.2 Scenario Assumptions
Scenario assumptions establish the fictional business environment and providing the starting conditions for the engineering exercise

| ID     | Assumption                                                                                | Rationale                                                                    | Status      |
|--------|-------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|-------------|
| SA-001 | AURELION operates four principal manufacturing facilities.                                | Establishes the multinational manufacturing environment.                     | Established |
| SA-002 | AURELION operates twenty logistics entities.                                              | Establishes the wider supply-chain environment.                              | Established |
| SA-003 | AURELION owns or operates ten pharmaceutical businesses.                                  | Establishes additional regulated-business complexity.                        | Established |
| SA-004 | The organisation operates across multiple countries.                                      | Introduces geographical, organisational, and regulatory differences.         | Established |
| SA-005 | Manufacturing facilities use different operational information systems.                   | Establishes the initial information fragmentation problem.                   | Established |
| SA-006 | The organisation has an established enterprise IT function and an industrial OT function. | Establishes separate enterprise and operational technology responsibilities. | Established |
| SA-007 | The Group CEO has authorised Project ATLAS.                                               | Establishes executive sponsorship and project authority.                     | Established |
| SA-008 | The Group CIO is the technical executive sponsor.                                         | Establishes enterprise technology governance.                                | Established |
| SA-009 | The initial implementation targets one manufacturing facility.                            | Establishes the initial project boundary.                                    | Established |
| SA-010 | The organisation intends to expand successful capabilities to additional facilities.      | Establishes the programme's longer-term ambition.                            | Established |

### 4.3 Project Asusmptions
Project assumptions may concern conditions the engineering team where it's currently expects to be true but must be validated during the discovery

|   ID   |                                                          Assumption                                                          |                                   Why it matters                                  |                      Validation method                      |       Responsible stakeholder       |      Status      |
|:------:|:----------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------:|:-----------------------------------------------------------:|:-----------------------------------:|:----------------:|
| PA-001 | The initial factory has an existing ERP platform.                                                                            | Production orders and master data may be obtained from an enterprise source.      | ERP architecture interview and system documentation review. | CIO / ERP Owner                     | Unvalidated      |
| PA-002 | The initial factory has an existing MES or equivalent production execution system.                                           | The proposed solution may need to integrate with existing production information. | Factory IT and production system discovery.                 | Factory IT Manager                  | Unvalidated      |
| PA-003 | Production information is currently collected through a combination of automated and manual processes.                       | Determines the required data collection approach.                                 | Operator and supervisor interviews; process observation.    | Production Manager                  | Unvalidated      |
| PA-004 | Existing production records contain sufficient identifiers to associate information with production orders and workstations. | Affects data integration and traceability.                                        | Sample data analysis and source-system review.              | MES / ERP Owner                     | Unvalidated      |
| PA-005 | Factory management is willing to assign process owners.                                                                      | Requirements and process approvals require accountable business representatives.  | Stakeholder confirmation.                                   | Factory Director                    | Unvalidated      |
| PA-006 | The OT department can provide an approved integration method for selected operational information.                           | Determines feasible IT/OT integration patterns.                                   | OT architecture and security review.                        | OT Manager                          | Unvalidated      |
| PA-007 | An approved test environment or synthetic test environment can be made available.                                            | Enables development and verification without affecting production.                | Environment availability assessment.                        | IT Manager / OT Manager             | Unvalidated      |
| PA-008 | The enterprise identity provider can support application authentication.                                                     | Influences identity and access architecture.                                      | Identity architecture review.                               | Identity and Access Management Team | Unvalidated      |
| PA-009 | Production KPI definitions can be reviewed and approved by manufacturing management.                                         | Prevents the system from implementing conflicting KPI calculations.               | KPI workshop and formal approval.                           | Manufacturing Director              | Unvalidated      |
| PA-010 | Quality management representatives can define the required controls for production record corrections.                       | Ensures traceability and QMS alignment.                                           | Quality process review.                                     | Quality Manager                     | Unvalidated      |
| PA-011 | Relevant enterprise and factory teams will participate in stakeholder discovery.                                             | Requirements engineering depends on access to domain knowledge.                   | Stakeholder availability confirmation.                      | Programme Director                  | Unvalidated      |
| PA-012 | Synthetic data can be used for demonstrations and testing.                                                                   | Avoids exposure of confidential operational information.                          | Project data governance review.                             | CIO / Data Owner                    | Pending approval |

#### Assumption Management Rule
The assumption must not automatically become system requirement
Ex.
PA-006 states that an approved OT integration method is expected to exist.

It does not establish that the system must use OPC UA, MQTT, AMQP, or any particular protocol.

The actual integration method must be selected after technical discovery and architecture assessment.

### 4.4 Project Constraints
Constraints define boundaries on which Project ATLAS operate
#### 4.4.1 Operational Constraints
|    ID   |                                           Constraint                                           |                                           Reason                                           |      Authority     |   |
|:-------:|:----------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------:|:------------------:|---|
| CON-001 | The implementation must not interrupt normal manufacturing operations.                         | Production continuity is a primary business requirement.                                   | Factory Director   |   |
| CON-002 | The solution must not become a dependency for machine control.                                 | The initial project concerns information collection and intelligence, not machine control. | OT Manager         |   |
| CON-003 | The solution must not replace existing ERP or MES platforms during the initial implementation. | Prevents uncontrolled expansion of project scope.                                          | CIO                |   |
| CON-004 | The initial implementation is limited to one manufacturing facility.                           | Controls implementation complexity and risk.                                               | Programme Sponsor  |   |
| CON-005 | Production operators must not be required to perform unnecessary duplicate data entry.         | Avoids increasing existing operational workload.                                           | Production Manager |   |

#### 4.4.2 Technical Constraints
|    ID   |                                                                     Constraint                                                                    |                            Reason                            |         Authority        |   |
|:-------:|:-------------------------------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------:|:------------------------:|---|
| CON-006 | Direct enterprise application access to PLC networks is prohibited unless explicitly approved through the industrial security governance process. | Protects industrial control environments.                    | OT Manager / CISO        |   |
| CON-007 | All integrations must use approved communication paths and interfaces.                                                                            | Maintains controlled system boundaries.                      | CIO / OT Manager         |   |
| CON-008 | Existing industrial control logic must not be modified as part of the initial scope.                                                              | Prevents unintended changes to machine behaviour.            | OT Manager               |   |
| CON-009 | Application access must follow approved authentication and authorisation policies.                                                                | Protects enterprise and operational information.             | CISO / IAM Owner         |   |
| CON-010 | Development and testing must not use unauthorised production data.                                                                                | Protects confidential information and operational integrity. | Data Owner / CIO         |   |
| CON-011 | Existing enterprise and operational systems remain under their respective system owners.                                                          | Establishes clear accountability.                            | CIO / Factory IT Manager |   |

#### 4.4.3 Quality & Governance Constraints
|    ID   |                                              Constraint                                              |                                   Reason                                  |                    Authority                   |   |
|:-------:|:----------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------:|:----------------------------------------------:|---|
| CON-012 | The solution must not bypass existing quality approval procedures.                                   | Preserves established quality responsibilities.                           | Quality Manager                                |   |
| CON-013 | Changes to approved production records must be traceable.                                            | Supports data integrity and auditability.                                 | Quality Manager                                |   |
| CON-014 | Process changes must follow the organisation's applicable change-management procedures.              | Prevents uncontrolled operational changes.                                | Quality Manager / Factory Director             |   |
| CON-015 | Applicable regulatory and corporate requirements must be assessed before pharmaceutical integration. | Pharmaceutical operations may require additional validation and controls. | Pharmaceutical Quality / Compliance Leadership |   |
| CON-010 | Development and testing must not use unauthorised production data.                                   | Protects confidential information and operational integrity.              | Data Owner / CIO                               |   |
| CON-011 | Existing enterprise and operational systems remain under their respective system owners.             | Establishes clear accountability.                                         | CIO / Factory IT Manager                       |   |

### 4.5 Open Questions & Discovery Items
They must be investigated before the relevant requirements or architecture decisions can be finalized

|   ID   |                                                 Question                                                |                            Why it matters                            |                Intended stakeholder               | Status |
|:------:|:-------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------:|:-------------------------------------------------:|:------:|
| OQ-001 | Which ERP platform is used by the initial factory?                                                      | Determines available integration options.                            | ERP Owner                                         | Open   |
| OQ-002 | Does the factory use MES, SCADA, or both?                                                               | Establishes the existing production technology landscape.            | OT Manager / Factory IT                           | Open   |
| OQ-003 | Which system is the authoritative source for production orders?                                         | Establishes data ownership and system boundaries.                    | Production Planning / ERP Owner                   | Open   |
| OQ-004 | Which system is the authoritative source for actual production quantities?                              | Prevents conflicting production totals.                              | Production Manager                                | Open   |
| OQ-005 | How is OEE currently calculated?                                                                        | Identifies calculation differences and reporting inconsistencies.    | Manufacturing Excellence Team                     | Open   |
| OQ-006 | Which downtime categories are currently used?                                                           | Determines the required downtime classification model.               | Production Manager / Maintenance Manager          | Open   |
| OQ-007 | How are rejected quantities recorded and approved?                                                      | Establishes the relationship between production and quality records. | Quality Manager                                   | Open   |
| OQ-008 | How are production orders associated with materials and batches?                                        | Determines traceability requirements.                                | Production Planning / Warehouse Manager           | Open   |
| OQ-009 | How frequently does shopfloor network connectivity become unavailable?                                  | Determines offline and recovery requirements.                        | OT Engineer                                       | Open   |
| OQ-010 | Which industrial protocols and interfaces are approved?                                                 | Determines feasible integration architecture.                        | OT Manager                                        | Open   |
| OQ-011 | Which identity provider is used by the organisation?                                                    | Determines authentication and access integration.                    | IAM Team                                          | Open   |
| OQ-012 | What are the required retention periods for production records?                                         | Influences storage, governance, and compliance.                      | Quality Manager / Data Governance                 | Open   |
| OQ-013 | Who approves changes to production KPI definitions?                                                     | Establishes KPI governance.                                          | Manufacturing Director                            | Open   |
| OQ-014 | Which users require access to which information?                                                        | Determines role-based access and reporting boundaries.               | Department Managers / CIO                         | Open   |
| OQ-015 | What are the existing operational support and escalation procedures?                                    | Determines ownership after deployment.                               | IT Manager / OT Manager                           | Open   |
| OQ-016 | What measurable improvement is expected from the initial implementation?                                | Establishes a business-value baseline.                               | CEO / Manufacturing Director / Production Manager | Open   |
| OQ-017 | What budget and implementation timeframe have been approved?                                            | Determines delivery feasibility and prioritisation.                  | Programme Director / Finance                      | Open   |
| OQ-018 | Which ISO 9001 edition and internal QMS procedures apply to the initial factory?                        | Establishes the relevant quality requirements.                       | Quality Manager                                   | Open   |
| OQ-019 | Which cybersecurity policies and industrial security standards are mandatory?                           | Establishes security compliance requirements.                        | CISO / OT Security Lead                           | Open   |
| OQ-020 | Are any production processes subject to additional customer-specific or industry-specific requirements? | Identifies requirements not covered by general corporate procedures. | Quality Manager / Customer Quality                | Open   |

### 4.6 Assumption & Constraint Review
The project team shall review this document throughout the discovery and design activities.

The review process should include:

1. Identify assumptions relevant to the current engineering activity.

2. Determine whether each assumption can be validated.

3. Record supporting evidence.

4. Update its status.

5. Identify affected requirements, risks, and design decisions.

6. Escalate incorrect or disputed assumptions.

7. Obtain approval for proposed changes to constraints.

#### Suggested Status Values
|      Status      |                         Meaning                        |
|:----------------:|:------------------------------------------------------:|
| Established      | Accepted as part of the fictional scenario             |
| Unvalidated      | Temporarily accepted, awaiting evidence                |
| Validated        | Supported by discovery evidence                        |
| Rejected         | Evidence demonstrates that the assumption is incorrect |
| Pending approval | Requires formal stakeholder confirmation               |
| Open             | Requires investigation                                 |
| Closed           | Resolved and documented                                |

#### Change Management
If an assumption is rejected, the project team must asses whether the
* The original business requirement remains valid
* The project scope must change
* A different technical approach required
* Additional costs or risks are introduced
* Stakeholder approval is required
And constraint may only be changed through appropriate project governance process

### 4.7 Initial Discovery Priorities
The following items should be investigated before selecting a technical architecture:

1. OQ-001 to OQ-004: Existing systems and authoritative data sources.

2. OQ-005 to OQ-008: Production processes, KPI definitions, and traceability.

3. OQ-009 to OQ-010: Network conditions and approved OT integration.

4. OQ-012 to OQ-014: Data retention, governance, and access.

5. OQ-016 to OQ-019: Business value, project feasibility, quality, and cybersecurity obligations.

The discovery results will form the basis for the initial requirements baseline and architecture assessment.

**End of Document.**