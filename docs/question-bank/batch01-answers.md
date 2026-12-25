# Question bank — batch 1 (CL-0001 to CL-0025): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0001 — E, C, B, A, D

Firm part of the order: E and C come before B, B before A, and A before D. E before C is a judgment.

AWS says to plan the migration before installing the replication agent, and to meet the network requirements before adding source servers. After the agent is installed the initial sync starts. You then launch test instances and run acceptance tests, wait for the cutover window, and launch the cutover instance.

Sources:
- Migration workflow: https://docs.aws.amazon.com/mgn/latest/ug/migration-workflow-gs.html
- Best practices: https://docs.aws.amazon.com/mgn/latest/ug/best_practices_mgn.html
- Adding source servers: https://docs.aws.amazon.com/es_es/mgn/latest/ug/adding-servers-gs.html
- AWS Application Migration Service is now AWS Transform MGN (Jun 8, 2026): https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-mgn-rebrand/

## CL-0002 — 4 (accepted: 3 to 5)

AWS guidance is to contain quickly with steps you can reverse, and to deactivate rather than delete. Reviewing CloudTrail for what the key did is part of the same guidance. It is not a 5 because deactivating does not remove anything the attacker already created, and because a consultant does not own the account: the customer's security team should approve, since the key belongs to a live build job.

Sources:
- GuardDuty: remediating compromised credentials: https://docs.aws.amazon.com/guardduty/latest/ug/compromised-creds.html
- AWS Security Blog: what to do when you suspect a security event: https://aws.amazon.com/blogs/security/what-to-do-when-you-suspect-a-security-event-in-your-aws-account/
- Knowledge Center: troubleshoot IAM account activity: https://aws.amazon.com/ru/premiumsupport/knowledge-center/troubleshoot-iam-account-activity/

## CL-0003 — 5 (accepted: 4 to 5)

The reply gives the cause in plain words, the business impact, the next check, the two possible outcomes, what is unchanged, and a time for the next update. Updating the customer before they have to ask would be better still.

Sources: none (judgment question)

## CL-0004 — A, B, C, D

Multi-AZ keeps a synchronous standby in another Availability Zone and fails over automatically, with a recovery point of zero. A cross-Region replica uses asynchronous replication and is promoted manually. A snapshot restore is manual and holds data only up to the snapshot. A larger instance class does not add a second Availability Zone.

Sources:
- RDS Multi-AZ: https://aws.amazon.com/rds/features/multi-az
- RDS read replicas: https://aws.amazon.com/rds/features/read-replicas/?nc1=h_ls
- AWS Database Blog: choose the right RDS deployment option: https://aws.amazon.com/blogs/database/choose-the-right-amazon-rds-deployment-option-single-az-instance-multi-az-instance-or-multi-az-database-cluster
- AWS Prescriptive Guidance: RDS DR strategies: https://docs.aws.amazon.com/prescriptive-guidance/latest/dr-standard-edition-amazon-rds/sites-strategies.html

## CL-0005 — 4 (accepted: 3 to 5)

AWS strongly recommends rate-based rules in AWS WAF against HTTP request floods, and WAF can be attached to an Application Load Balancer. A rate-based rule counts requests per IP address over a trailing window (five minutes by default) and blocks IPs above the limit. Here each attacking IP is well above 300 and every real customer is below it, so the rule fits. It is not a 5 because an attacker who keeps each IP under the limit would pass, so more rules or CloudFront would be layered on.

Sources:
- AWS WAF FAQ: https://aws.amazon.com/waf/faqs/
- AWS WAF rate-based rules (DDoS resiliency whitepaper): https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/aws-waf-rate-based-rules.html
- Rate-based rules and Shield Advanced: https://docs.aws.amazon.com/waf/latest/developerguide/ddos-app-layer-rbr.html

## CL-0006 — 2 (accepted: 1 to 3)

Glacier Flexible Retrieval standard retrievals typically finish in 3 to 5 hours. Expedited retrievals take 1 to 5 minutes but are a premium feature and may not be accepted in periods of high demand unless provisioned capacity is bought. S3 Glacier Instant Retrieval returns objects in milliseconds, has a 90-day minimum, and fits data read about once a quarter.

Sources:
- S3 Glacier storage classes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html
- Archive retrieval options: https://docs.aws.amazon.com/en_es/AmazonS3/latest/userguide/restoring-objects-retrieval-options.html
- AWS News Blog: S3 Glacier Flexible Retrieval restore times: https://aws.amazon.com/blogs/aws/new-improve-amazon-s3-glacier-flexible-restore-time-by-up-to-85-using-standard-retrieval-tier-and-s3-batch-operations

## CL-0007 — A, B, C, D, E

AWS splits a heterogeneous migration into schema conversion first, then data migration. The converted tables and primary keys are created in the target before DMS copies data. AWS says to add secondary indexes after the full load, foreign keys after the cached changes are applied, and triggers before the application cutover, so those are outside this ranking. A full load with ongoing change capture keeps the target in sync, the data is validated, and the cutover comes last.

Sources:
- AWS Database Blog: Oracle to Aurora PostgreSQL: https://aws.amazon.com/blogs/database/how-to-migrate-from-oracle-to-amazon-aurora-postgresql-using-aws-cloudformation-part-1/
- AWS Database Blog: Oracle to PostgreSQL: https://aws.amazon.com/blogs/database/how-to-migrate-your-oracle-database-to-postgresql
- Prescriptive Guidance: on-premises Oracle to Aurora PostgreSQL: https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/migrate-data-from-an-on-premises-oracle-database-to-aurora-postgresql.html
- When can I add secondary objects to a target database during AWS DMS migration?: https://aws.amazon.com/premiumsupport/knowledge-center/dms-secondary-objects-target/

## CL-0008 — A, B, C

AWS documents scaling an Auto Scaling group on the SQS queue backlog per instance, which absorbs spikes without paying for peak all day. B meets the no-loss rule but pays for peak capacity all day. C has a capacity ceiling and a single point of failure.

Sources:
- Scaling policy based on Amazon SQS: https://docs.aws.amazon.com/autoscaling/latest/userguide/as-using-sqs-queue.html

## CL-0009 — 5 (accepted: 4 to 5)

A Site-to-Site VPN runs over the public internet, costs less and provisions faster, but its throughput and latency depend on internet conditions. AWS recommends a VPN as a cost-effective backup to a primary Direct Connect link. With only about 300 GB, this is a sound interim path. With a much larger volume, throughput would become the concern.

Sources:
- Well-Architected REL02-BP02: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel02-bp02.md
- Direct Connect resiliency recommendations: https://aws.amazon.com/directconnect/resiliency-recommendation

## CL-0010 — A, B, C

In blue/green the old version keeps running, so a rollback shifts traffic back to it almost at once. A rolling update replaces tasks in place, so once they are replaced there is no old version running to switch back to; that is reasoning, not an AWS statement. Stopping all tasks causes downtime by definition.

Sources:
- CodeDeploy blue/green deployments for Amazon ECS: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html
- AWS News Blog: built-in blue/green deployments in Amazon ECS: https://aws.amazon.com/jp/blogs/aws/accelerate-safe-software-releases-with-new-built-in-blue-green-deployments-in-amazon-ecs/

## CL-0011 — 1 (accepted: 1 to 2)

AWS recommends running EKS worker nodes and pods across multiple Availability Zones so one zone failure does not take the application down. A single zone saves some transfer cost and gives up that protection.

Sources:
- EKS data plane best practices: https://docs.aws.amazon.com/eks/latest/best-practices/data-plane.html
- EKS zonal shift: https://docs.aws.amazon.com/he_il/eks/latest/userguide/zone-shift.html

## CL-0012 — 2 (accepted: 1 to 3)

Turning on all four account-level settings is what AWS recommends. AWS also says to verify that your applications will work without public access first, and to customize the settings if you must keep some public access, such as a static website. Account-level settings override individual objects, so the website bucket would stop working.

Sources:
- Blocking public access to your Amazon S3 storage: https://docs.aws.amazon.com/AmazonS3/latest/dev/access-control-block-public-access.html
- Configuring block public access settings for your account: https://docs.aws.amazon.com/AmazonS3/latest/userguide/configuring-block-public-access-account.html

## CL-0013 — 5 (accepted: 4 to 5)

AWS says not to create root user access keys. If they exist, move the processes that use them to IAM roles with temporary credentials, and then delete the keys. AWS also recommends MFA for the root user.

Sources:
- Root user best practices: https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html
- Well-Architected SEC01-BP02: https://docs.aws.amazon.com/wellarchitected/latest/framework/sec_securely_operate_aws_account.html

## CL-0014 — 2 (accepted: 1 to 3)

SSE-S3 is the default and S3 manages its keys. SSE-KMS gives separate permissions for using the key, your own key policies, and tracking in CloudTrail. A bucket policy limits who reads the objects, but it does not give the customer control or an audit trail for each use of the key.

Sources:
- Using SSE-KMS: https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html
- S3 encrypts new objects by default: https://aws.amazon.com/ru/blogs/aws/amazon-s3-encrypts-new-objects-by-default/
- Protecting data with server-side encryption: https://docs.aws.amazon.com/AmazonS3/latest/dev/serv-side-encryption.html

## CL-0015 — 2 (accepted: 1 to 3)

The statement is accurate: a Multi-AZ instance failover has a recovery point of zero. But it uses terms a finance vice president does not know, and it does not answer the question about cost. A better reply would say what the downtime cost the customer last time and what the extra cost buys.

Sources:
- AWS Database Blog: choose the right RDS deployment option: https://aws.amazon.com/blogs/database/choose-the-right-amazon-rds-deployment-option-single-az-instance-multi-az-instance-or-multi-az-database-cluster

## CL-0016 — A, B, C

A gives the cause in plain words, the status, a new date and a time of confirmation. B gives a cause and a date but in terms the director may not know, and no time of next update. C gives no facts at all, so it is last.

Sources: none (judgment question)

## CL-0017 — 5 (accepted: 4 to 5)

You raise an issue outside your assignment, with evidence, and you leave the decision with the customer. This is initiative and ownership without acting beyond your authority. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0018 — 1 (accepted: 1 to 2)

Blaming the customer at 2 a.m. does not keep composure or build trust, even if the logs later support it. A better reply says you are looking into it and gives the time of the next update; the evidence is reviewed afterward. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0019 — A

AWS describes relocate as moving infrastructure from one environment to another when the cloud has equivalent mappings, for example moving a VMware software-defined data center to VMware Cloud on AWS. Refactor changes the application, repurchase replaces it with another product, and retire turns it off.

Sources:
- What is a cloud migration strategy (the 7 Rs): https://aws.amazon.com/what-is/cloud-migration-strategy
- Prescriptive Guidance: about the migration strategies: https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html

## CL-0020 — B

Transit Gateway provides a hub-and-spoke design for connecting VPCs and on-premises networks as a managed service, with no VPN overlay or third-party appliances needed, and it can connect thousands of VPCs. The AWS Well-Architected guidance lists using VPC peering to connect more than two VPCs as an anti-pattern.

Sources:
- AWS Transit Gateway (building a multi-VPC network): https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/transit-gateway.html
- Well-Architected REL02-BP04: prefer hub-and-spoke: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_network_topology_prefer_hub_and_spoke.html

## CL-0021 — D

Gateway VPC endpoints give connectivity to S3 and DynamoDB without an internet gateway or NAT device, and AWS states there is no additional charge for gateway endpoints. Interface endpoints for S3 work too, but they have an hourly charge and a per-GB data-processing charge.

Sources:
- Gateway endpoints: https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/vpce-gateway.html
- Gateway endpoints for Amazon S3: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html
- AWS Startup Security Baseline: VPC endpoints: https://docs.aws.amazon.com/id_id/prescriptive-guidance/latest/aws-startup-security-baseline/wkld-12.html

## CL-0022 — C

Compute Savings Plans apply to EC2 usage regardless of instance family, size, Region, operating system or tenancy, and also to Fargate and Lambda usage. An EC2 Instance Savings Plan is tied to an instance family in a Region. Spot Instances are a different pricing model and not a commitment discount.

Sources:
- Savings Plans types: https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html
- Savings Plans pricing: https://aws.amazon.com/savingsplans/pricing/

## CL-0023 — C

Failover routing sends traffic to a resource when it is healthy, and to a different resource when the first is unhealthy. It is how Route 53 is configured for active-passive failover. The health check on the primary record is what triggers the switch.

Sources:
- Failover routing: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-failover.html
- Active-active and active-passive failover: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-types.html

## CL-0024 — B

AWS recommends on-demand mode for new applications, unknown workloads, and unpredictable traffic with spikes. Provisioned mode suits steady, predictable traffic and needs monitoring to avoid over or under provisioning.

Sources:
- Evaluate your DynamoDB table's capacity mode: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/CostOptimization_TableCapacityMode.html
- AWS Database Blog: choose the right throughput strategy: https://aws.amazon.com/blogs/database/choose-the-right-throughput-strategy-for-amazon-dynamodb-applications

## CL-0025 — B

AWS recommends temporary credentials instead of long-term access keys, and recommends cross-account roles instead of access keys for cross-account access. The build system calls the AssumeRole API in AWS STS for the role in account B.

Sources:
- Well-Architected SEC02-BP02: use temporary credentials: https://docs.aws.amazon.com/wellarchitected/latest/framework/sec_identities_unique.html
- Well-Architected SEC03-BP09: share resources securely with a third party: https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_permissions_share_securely_third_party.html
- AWS Partner Network Blog: cross-account IAM roles: https://aws.amazon.com/blogs/apn/securely-accessing-customer-aws-accounts-with-cross-account-iam-roles

