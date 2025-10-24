# Vendor Addendum – F5 BIG-IP

## 1. Introduction
Covers use of F5 appliances for on-prem data center load balancing.  

## 1.1 Purpose of this Addenda
F5 is an on-reom firewall with different capabilities from the overall Blah blah lbha 

## 2. Topology & Deployment
- HA pairs deployed per DC, active/standby.  
- Anycast VIPs advertised via ECMP.  
- Segmentation: DMZ, Trusted, Internal VLANs.  

## 3. Mapping Matrix
- VIP → Virtual Server  
- Pool → Pool  
- Health Check → Monitor  

## 4. Capacity & Performance
- Each pair supports 40 Gbps throughput.  
- SSL TPS: 200k.  

## 5. Security & Compliance
- FIPS 140-2 crypto module enabled.  
- PAM integrated via TACACS+.  
- Logs exported to SIEM via syslog.  

## 6. Infrastructure Documentation
- **Physical:** Rack layout, redundant power feeds, HA cabling.  
- **Logical:** VLAN/VRF diagrams, routing policies.  
- **Mgmt:** OOB mgmt, jump hosts, iControl REST API.  
- **Resiliency:** Sync-failover groups, rolling upgrades.  

## 7. Operational Procedures
- Config via GitOps pipeline → iControl REST.  
- Upgrade path: staged firmware, drain + sync.  

## 8. Third-Party Risk
- Annual SLA review.  
- Vendor SOC2/PCI reports archived.  

## 9. Audit Evidence
- Config backups, syslog streams, version history.  

## 10. References
- HLDD, DDD, ADR-001.  
