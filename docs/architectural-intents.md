# Core AWS SA Pro Architectural Intents

Source: document provided by Vijay on 2026-12-24 (file AWS_ARCHITECTURAL_INTENT_DOCUMENT.docx). Author not recorded.
Checked 2026-12-24: no contradiction with the verified AWS facts. Note: it has no Sustainability pillar, so it is not the Well-Architected Framework (six pillars).
Use: checklist for ranking questions; each practice question names the intent it tests.

1. Governance & Scale - Multi-account; Delegation; Guardrails
   Multi-account strategy, delegated responsibilities, centralized controls, blast radius isolation, guardrails.

2. Security First - Least privilege; Isolation; Encryption; Auditability
   Least privilege access, strong isolation, encryption to protect data, auditability through preventive and detective controls.

3. Availability & Resilience - Multi-AZ; Fault isolation; DR strategy (RTO/RPO)
   Resources across multiple Availability Zones, faults isolated to prevent widespread outages, disaster recovery strategies with clear RTO and RPO.

4. Performance & Latency - Regional placement; Caching; Edge services
   Resources placed in regional locations, caching and edge services to optimize the data path and reduce user-perceived latency.

5. Cost Optimization - Tiering; Right-sizing; Elastic consumption
   Tier resources by usage, right-size infrastructure to requirements, use elastic consumption to scale up or down without over-provisioning.

6. Operational Excellence - Managed services; Automation; Reduced human intervention
   Use managed services, automate processes, reduce the need for human intervention.

7. Scalability & Elasticity - Decoupling; Event-driven design; Async processing
   Decouple components, adopt event-driven designs, implement asynchronous processing to handle varying workloads.

8. Data Strategy - Durability; Replication; Consistency trade-offs
   Ensure durability, use replication to safeguard data, make informed decisions about consistency trade-offs, including when eventual consistency is acceptable.

9. Deployment & Change - CI/CD; Zero downtime; Rollback safety
   CI/CD, zero downtime during updates, rollback safety to maintain system stability.

10. Hybrid & Migration - Connectivity; Coexistence; Incremental transition
   Reliable connectivity, coexistence between legacy and cloud environments, incremental transitions to minimize risk, disruption and downtime.
