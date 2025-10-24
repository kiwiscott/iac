# Architecture Documentation Pack – Template

This pack is designed for regulated environments (e.g., FFIEC alignment).  
It contains **5 main documents + a RACI cover doc** to clarify responsibilities.  

---

## 1. High-Level Design Document (HLDD)

**Purpose:** Define service vision, scope, logical architecture, governance, and compliance linkages.  

### Sections
1. **Business Drivers & Scope**
   - Why this service exists, constraints, alignment to strategy.  
2. **Service Catalog**
   - Tiers, features, SLOs.  
3. **Logical Architecture**
   - Control plane, data plane, observability.  
   - Diagram(s).  
4. **Governance & Roles**
   - Central vs. Product Architecture Group responsibilities.  
5. **Risk & Compliance Summary**
   - References to BIA, RTO/RPO, key FFIEC expectations.  
6. **Dependencies**
   - Upstream/downstream services, third-party providers.  
7. **References**
   - Links to LLD, ADRs, Vendor Addenda, Audit Pack.  

---

## 2. Low-Level Design (LLD / Detailed Design Document)

**Purpose:** Provide technical and operational detail, showing how resilience, security, and compliance are achieved.  

### Sections
1. **Control Plane Internals**
   - State mgmt, sharding, reconciliation, config distribution.  
2. **Customer Interaction Model**
   - APIs, schemas, workflows, quotas, RBAC.  
3. **Implementation Details**
   - Secrets mgmt, logging retention, PAM integration.  
4. **Operational Procedures**
   - Commissioning, patching, upgrades, failover.  
5. **Risk & Compliance Controls**
   - RTO/RPO per tier, mapped to BIA.  
   - Logging retention and auditability.  
   - Third-party due diligence processes.  
6. **Runbooks**
   - Failover, rollback, incident response.  

---

## 3. Architecture Decision Records (ADRs)

**Purpose:** Capture rationale for significant design choices with compliance traceability.  

### ADR Template
- **ID:** ADR-###  
- **Title:**  
- **Context:** Problem statement, business/regulatory drivers.  
- **Options Considered:** List with pros/cons.  
- **Decision:** Selected option.  
- **Consequences:** Benefits, risks, limitations.  
- **Review & Approval:** Who reviewed (Arch Board, Risk, Security).  

---

## 4. Vendor Addenda

**Purpose:** Document vendor-specific implementation details and compliance considerations.  

### Per-Vendor Sections
1. **Topology & Deployment Pattern**  
   - HA pairs, clustering, cloud region architecture.  
2. **Mapping Matrix (Abstract → Vendor Objects)**  
   - VIP, pool, health check, cert mgmt.  
3. **Capacity & Performance Data**  
   - Throughput, SSL TPS, failover metrics.  
4. **Security & Compliance Features**  
   - Cipher support, logging, PAM, WAF integration.  
5. **Third-Party Risk & Due Diligence**  
   - Contractual obligations, SLA monitoring, audit rights, concentration risk.  
6. **Audit Evidence**  
   - How configs, logs, and change history can be extracted for review.  

---

## 5. Audit & Assurance Pack

**Purpose:** Provide evidence for internal audit, regulators, and external examiners.  

### Sections
1. **Change Logs**
   - GitOps history, CAB approvals.  
2. **Test Results**
   - Failover drills, WAF tuning, patch validation.  
3. **Remediation Tracking**
   - Issues identified, actions, closure evidence.  
4. **Oversight Records**
   - Board/committee minutes, KRIs, exception approvals.  
5. **Audit Mapping**
   - Table linking FFIEC expectations → control → evidence artifact.  

---

## 6. RACI Cover Document (Governance)

**Purpose:** Define review and approval responsibilities across all documentation.  

### RACI Matrix

| **Function / Document Area** | **Central Arch Group** | **Product Arch Group** | **Security / Risk** | **Audit / Compliance** | **Product Team** |
|-------------------------------|-------------------------|-------------------------|----------------------|-------------------------|------------------|
| HLDD (vision, tiers, governance) | A/R | C | C | C | I |
| LLD (control plane, ops detail) | A/R | C | C | C | I |
| ADRs (enterprise-level) | A/R | C | C | C | I |
| ADRs (product-level) | C | A/R | C | I | I |
| Vendor Addenda (mapping, capacity) | A/R | C | C | C | I |
| Risk & Compliance (BIA, RTO/RPO, PAM, third-party) | A/R | C | A/R (controls) | C | I |
| Audit & Assurance Pack | R | C | C | A | I |

**Legend:**  
- **R = Responsible** (executes)  
- **A = Accountable** (final sign-off)  
- **C = Consulted** (review input)  
- **I = Informed** (kept updated)  

---

## Usage Guidance
- Start every service with an **HLDD**.  
- Expand into **LLD** as you move from design to implementation.  
- Record all **major decisions in ADRs** (with sign-offs).  
- Capture **vendor variations in Addenda**.  
- Maintain an **Audit Pack** for evidence.  
- Use the **RACI cover doc** in reviews to demonstrate proper governance and FFIEC alignment.  