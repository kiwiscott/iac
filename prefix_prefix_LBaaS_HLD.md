# High-Level Design (HLD): Load Balancing as a Service (LBaaS)

> Author: Lead Architect (Enterprise Platforms)  
> Audience: CIO, Network/Platform Engineering, SRE, Security, Risk & Compliance, Product Teams  
> Status: Draft v1.0

---

## 1. Purpose & Scope
Establish a standardized, secure, highly-available **Load Balancing as a Service (LBaaS)** that product teams consume self‑service for **north–south** (internet/extranet ↔ workloads) and **east–west** (intra‑DC/cluster) traffic across **on‑prem DCs** and **public clouds**. LBaaS covers **L4 (TCP/UDP)** and **L7 (HTTP/S, gRPC, WebSockets)** load balancing, global traffic steering, and service discovery integration.

### In Scope
- Global, regional, and local load balancing data planes
- Control plane for policy, provisioning, and automation (API/UI)
- Security controls (mTLS, TLS policy, WAF integration, DDoS posture)
- Observability (metrics, logs, traces), SLOs & governance
- Multi‑tenant service tiers with showback/chargeback
- Lifecycle (request → deploy → operate → retire) & DR

### Out of Scope
- Full API Gateway functionality (rate limiting, monetization) beyond basic L7 routing
- Deep content rewriting or app transformation
- On‑prem WAN/branch load balancing (handled by SD‑WAN service)

---

## 2. Business Drivers
- **Speed & Consistency:** Self‑service patterns eliminate bespoke LB builds and change windows.
- **Resilience & Compliance:** HA by default, audited controls (FIPS crypto, logging, change history).
- **Cost Efficiency:** Pooled capacity with right‑sizing and autoscale; common platform SRE.
- **Risk Reduction:** Standardized TLS/mTLS posture; uniform incident response and runbooks.

---

## 3. Capabilities (Service Catalog)
| Capability | Description | Tiers |
|---|---|---|
| L4 LB | TCP/UDP VIPs, health checks, fast failover | Bronze/Silver/Gold |
| L7 LB/Reverse Proxy | HTTP/S, gRPC, header/path routing, canary/blue‑green | Silver/Gold |
| Global Traffic Mgmt (GTM) | DNS or Anycast based geo/latency steering, site failover | Gold |
| mTLS & TLS Offload | Central cert mgmt (HSM-backed keys), SNI, TLS1.2/1.3 policies | Silver/Gold |
| WAF Integration | Positive security model, bot mgmt, PCI/PSI rulesets | Gold add‑on |
| DDoS Posture | Edge scrubbing provider integration | Gold |
| Service Discovery | Registry integration (e.g., Consul/CloudMap) | Silver/Gold |
| Autoscaling | Pool/member autoscale via signals | Silver/Gold |
| Observability | Per‑VIP dashboards, SLOs, synthetic health | All |
| Change Safety | Safe‑deploy, policy checks, auto‑rollback | All |

**Tiers**
- **Bronze:** Shared L4, best‑effort, non‑internet; DR = warm; SLO 99.9%.
- **Silver:** Shared L7/L4, HA, change guardrails, WAF optional; SLO 99.95%.
- **Gold:** Dedicated or logically isolated, GTM, WAF+DDoS, HSM keys, strict mTLS; SLO 99.99%.

---

## 4. Architecture Overview

### 4.1 Logical View
```mermaid
flowchart TD
  client[Clients Browsers, Apps, Partners] --> edge[Global Edge]
  edge -->|Geo/Latency Steering| regionA[Regional LB DC A]
  edge --> regionB[Regional LB DC B]
  subgraph Region/Cloud
    regionA --> l7A[L7 Gateways]
    regionB --> l7B[L7 Gateways]
    l7A --> svcA[Service Pools / K8s Ingress / VM Pools]
    l7B --> svcB[Service Pools / K8s Ingress / VM Pools]
  end

  subgraph Control Plane
    ui[PortalXforUsman/UI]:::cp
    api[LBaaS API]:::cp
    pol[Policy Engine Opa/Rules]:::cp
    sec[Secrets/Certs HSM/PKI]:::cp
    prov[Provisioner GitOps/Infra as Code]:::cp
    obs[Telemetry Bus Metrics/Logs/Traces]:::cp
    reg[Service Registry]:::cp
  end

  ui <---> api
  api --> pol
  api --> prov
  api --> sec
  api --> reg
  obs ---> ui
```

### 4.2 Deployment/Topologies
- **Edge/GTM:** Dual provider strategy (DNS‑based + Anycast) to avoid single vendor blast radius.
- **Regional LB:** Active‑active across DC pairs / multi‑AZ; state kept local; config replicated.
- **Local LB:** Per‑cluster L7 (Ingress/Envoy) for east‑west and microservices; integrates with mesh.
- **Hybrid:** On‑prem + public cloud LB abstractions normalized through control plane and policy.

---

## 5. Control Plane (Service Platform)
- **API‑First:** All functions via LBaaS API (OpenAPI). Portal uses same API.
- **Policy as Code:** Pre‑flight checks (cipher suites, mTLS required for classified data, header allowlists). OPA/Gatekeeper style.
- **GitOps Provisioning:** Declarative LB intents stored in Git; CI validates; CD applies to providers (on‑prem appliances, cloud LBs, ingress controllers).
- **Certificates & Keys:** Central PKI/HSM, automated issuance/rotation (ACME‑like flows), SNI/multi‑cert.
- **Service Registry:** Integrates with platform registry; dynamic backends discovery (labels, health).
- **RBAC & Tenancy:** Namespaces per product/team; CRUD scoped to apps; approvals via workflows.
- **Change Safety:** Canary % shifts, shadow routes, surge capacity, auto‑rollback on error budgets burn.

---

## 6. Data Planes (Providers)
- **On‑Prem L4/L7 Appliances:** HA pairs/cluster; VLAN/VXLAN fronting, VIPs via Anycast/ECMP where supported.
- **Cloud LBs:** Native ALB/NLB equivalents with unified policy overlays via adapters.
- **Kubernetes Gateways/Ingress:** Envoy/NGINX Gateway API compliant; per‑namespace isolation; PodDisruptionBudgets.
- **GTM/DNS/Anycast:** Health‑aware failover using synthetic and real user metrics.

**Provider Abstraction Layer** maps platform intents → concrete providers; supports drift detection.

---

## 7. Security & Compliance
- **TLS Policy:** TLS1.2+/1.3 only; FIPS‑validated ciphers; HSTS for public; OCSP stapling; revocation.
- **mTLS:** Mandatory for classified internal east–west; SPIFFE/SVID or PKI‑issued service identity.
- **WAF & Bot Mgmt:** Positive security model; PCI DSS/PSI‑aligned rulesets; false positive tuning SLO.
- **DDoS:** Always‑on edge + on‑demand scrubbing; auto diversion based on thresholds.
- **Network Segmentation:** VIPs in DMZ/Trusted tiers; firewalls between edge↔regional↔workload.
- **Secrets Handling:** No plaintext keys on data planes; KMS/HSM custody; short‑lived certs.
- **Audit:** Immutable change logs; config diffs; access trails; evidence packs for auditors.

---

## 8. Observability & SLOs
- **Golden Signals:** Latency (p50/p95/p99), traffic, errors by class, saturation.
- **Per‑VIP Dashboards:** Traffic mix, backend health, TLS posture, WAF events.
- **Tracing:** Propagate trace headers; sample at edge; span enrich with VIP/app tags.
- **Synthetic Probes:** External+internal vantage points; GTM decisions informed by probes.
- **SLOs:**
  - Bronze 99.9%/month; Silver 99.95%/month; Gold 99.99%/month.
  - Error budget burn alerts and auto‑gates on risky changes.

---

## 9. Resiliency, DR & Failure Scenarios
- **Edge:** Dual GTM providers; auto‑failover; TTL discipline (<60s critical VIPs).
- **Regional:** Active‑active; dependency mapping for shared services (Auth, PKI, WAF).
- **Data Plane Upgrades:** Rolling; connection draining; surge capacity.
- **Control Plane Loss:** Data planes continue serving with last‑good config; reconcile on restore.
- **Runbooks:** VIP blackhole, cert expiry, WAF false positives, GTM flapping, Anycast instability.

"Game Days" quarterly to rehearse failovers and rollback paths.

---

## 10. Integration Patterns
- **DNS & GTM:** Authoritative DNS integrated with health; supports geo‑fencing and region weights.
- **Service Mesh:** East–west mTLS and retries/timeouts; LBaaS integrates at egress/ingress.
- **API Gateways:** LBaaS front‑doors gateways; share certs and WAF policies.
- **CI/CD:** VIP intents defined alongside app manifests; preview environments via ephemeral VIPs.
- **CMDB/Inventory:** VIP ↔ app ↔ owner mapping; auto‑register on provision.

---

## 11. Self‑Service Flow (Happy Path)
1. Team defines **VIP intent** YAML (hostnames, paths, backends, health checks, TLS policy, WAF profile, tier).
2. PR triggers **policy checks** (security, naming, quotas) and **linting**.
3. On approval, **Provisioner** fans out to providers, allocates VIPs/certs, configures routing & health.
4. **Observability** objects created; dashboards & alerts wired to team channels.
5. **GTM** wired to region VIPs; synthetics validated before publishing.

Rollback = revert Git; reconcile restores prior state.

---

## 12. Example VIP Intent (YAML)
```yaml
apiVersion: lbaas.enterprise/v1
kind: Vip
metadata:
  name: payments-frontend
  namespace: fin-payments
spec:
  tier: gold
  hosts: ["pay.example.com"]
  listeners:
    - port: 443
      protocol: HTTPS
      tlsPolicy: strict-tls13
      clientMtls: required
  routes:
    - match:
        pathPrefix: "/"
      backends:
        - serviceRef: k8s://payments/front:443
          weight: 100
  wafProfile: pci-strict
  healthCheck:
    path: /healthz
    interval: 5s
    failureThreshold: 3
  gtm:
    strategy: latency
    regions: [us-east, eu-west]
```

---

## 13. Non‑Functional Requirements (NFRs)
- **Availability:** See SLOs; no single‑provider dependency at edge.
- **Performance:** <30ms added latency at L7 under p95 nominal load.
- **Scalability:** 1000s VIPs; 10s Tbps aggregate; autoscale pools.
- **Security:** FIPS‑validated crypto; zero plaintext secrets; least‑privilege RBAC.
- **Compliance:** PCI DSS, SOX, internal Cyber Controls; evidence automation.
- **Operability:** Mean time to restore (MTTR) < 15 min for single region VIP.

---

## 14. Governance & Guardrails
- **Policy Packs:** TLS, mTLS, cipher suites, WAF defaults by data classification.
- **Change Windows:** Continuous for Silver/Gold with safety checks; Bronze during business hours only.
- **Quotas:** VIPs per namespace, certs per domain, WAF rule exceptions gated by security.
- **ADRs:** Significant deviations documented; review board only for exceptions.

---

## 15. Capacity & Financials
- **Forecasting:** Per‑VIP traffic forecasting from historical and business events.
- **Showback/Chargeback:** Tiered pricing by VIP‑hours, bandwidth, WAF/DDoS add‑ons.
- **Right‑sizing:** Automatic pool scale and idle VIP reclamation.

---

## 16. Risks & Mitigations
| Risk | Impact | Likelihood | Mitigation |
|---|---|---:|---|
| Provider lock‑in at edge | Failover blocked | Medium | Dual GTM providers; abstraction layer |
| Cert mismanagement | Outage/security | Medium | Automated issuance/rotation; expiry SLOs |
| WAF false positives | Broken traffic | Medium | Staged WAF, canary, FP tuning runbook |
| Policy bypass via legacy | Non‑compliance | Low | Legacy onboarding plan; hard deadlines |
| Anycast instability | Flapping | Low | Health dampening; routing policies; telemetry |

---

## 17. Implementation Phases
1. **MVP (90 days):** Core API/Portal, Silver tier L7/L4 in one region; GitOps; dashboards; PKI integration.
2. **Phase 2:** Gold tier (GTM, WAF, DDoS, HSM); multi‑region; service registry.
3. **Phase 3:** Mesh integration, autoscaling backends, showback, game days.

---

## 18. RACI (Excerpt)
| Activity | Product Team | LBaaS SRE | Security | Network | PKI |
|---|---|---|---|---|---|
| Define VIP intent | R | C | C | C | C |
| Policy checks | C | R | A | C | C |
| Provision VIP | C | R | C | A | C |
| Cert issuance | C | C | C | C | A |
| Incident response | C | R | C | C | C |

---

## 19. Operational Runbooks (Index)
- VIP creation & rollback
- Cert rotation & emergency revoke
- WAF stage→block promotion
- GTM failover & back
- Incident playbooks (5xx surge, latency, SYN flood)

---

## 20. Open Decisions (ADRs to author)
- Choose edge strategy (DNS vs Anycast primary)
- Mesh identity (SPIFFE vs internal PKI client certs)
- Provider portfolio (appliance + cloud adapter list)
- WAF policy defaults per data class
- Chargeback model details

---

## 21. Glossary
**VIP:** Virtual IP/hostname front door. **GTM:** Global traffic management. **OPA:** Open Policy Agent. **SLO:** Service Level Objective. **HSM:** Hardware Security Module. **SPIFFE/SVID:** Service identity specs.
