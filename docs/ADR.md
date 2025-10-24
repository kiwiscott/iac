# ADR-001: Dual GTM Providers for LBaaS

## Context
FFIEC Outsourcing guidance requires concentration risk mitigation.  
Single GTM vendor creates a risk of global traffic disruption.  

## Options
- Use one GTM vendor (simpler ops, higher risk).  
- Use two GTM vendors (complexity, lower concentration risk).  

## Decision
Adopt dual GTM providers (Provider A + Provider B).  

## Consequences
- Increased operational complexity.  
- Improved resilience and compliance posture.  
- Requires regular cross-vendor failover testing.  

## Approval
- Central Architecture: ✅  
- Security/Risk: ✅  
- Product Arch: ✅  
