# Question bank — batch 10 (CL-0226 to CL-0250): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0226 — C, B, D, A

AWS Well-Architected REL13-BP02 describes the four strategies with rising cost and complexity and falling RTO and RPO. Multi-Region active/active has an RTO that can be zero. Warm standby has an RTO of minutes. Pilot light has an RTO of tens of minutes. Backup and restore has an RTO of up to 24 hours. The disaster recovery whitepaper gives the same picture: backup and restore must restore data and redeploy infrastructure first, pilot light must start the application servers first, and warm standby only has to scale up.

Sources:
- REL13-BP02 Use defined recovery strategies to meet the recovery objectives: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html
- Disaster recovery options in the cloud (Disaster Recovery of Workloads on AWS): https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html

## CL-0227 — B, D, A, C

Firm part of the order: B is first and C is last. D before A is judgment: both hold the same combined permissions, and the difference is the credential path.

From AWS: the ECS guidance recommends assigning a task role, which is separate from the role of the EC2 instance, because this follows least privilege. It recommends separate roles instead of shared roles. It strongly recommends blocking container access to the EC2 instance metadata service, so containers cannot reach the instance profile credentials, and says to use task roles instead. In awsvpc mode the setting is ECS_AWSVPC_BLOCK_IMDS=true. This is judgment, not an AWS statement: D and A hold the same combined permissions, but in D they reach only the tasks that use that role, while in A every container on the instance can read them from the metadata service, which AWS strongly recommends blocking, so D ranks above A. Plain-text long-lived keys (C) are the weakest.

Sources:
- Best practices for IAM roles in Amazon ECS: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html

## CL-0228 — B

From AWS: in pilot light, data replication is always on and core infrastructure is deployed, but the application servers are switched off, and recovery means promoting the replica, switching on or scaling up the servers, and redirecting traffic. The whitepaper separates this from warm standby, which runs a scaled-down but fully functional copy that can take traffic at reduced capacity immediately. In backup and restore only backups exist in the recovery Region. In active/active all Regions serve traffic and there is no failover.

Sources:
- Disaster recovery options in the cloud (Disaster Recovery of Workloads on AWS): https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html
- REL13-BP02 Use defined recovery strategies to meet the recovery objectives: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html

## CL-0229 — E, D, B, C, A

Firm part of the order: D comes before B, and B comes before C. E first and C before A follow the stated rules.

From AWS: for pilot light, recovery means promoting the replica database, switching on or scaling up the application servers, and redirecting traffic. The stem adds that the servers need a writable database, so the promotion comes before the server start, and that users must not be sent to Region B before it is tested, so the test comes before the redirect. This is judgment, not an AWS statement: the decision comes first because AWS says automatically started failover should be used with caution and manually started failover is often used.

Sources:
- Disaster recovery options in the cloud (Disaster Recovery of Workloads on AWS): https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html
- REL13-BP02 Use defined recovery strategies to meet the recovery objectives: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html

## CL-0230 — 1 (accepted: 1 to 2)

From AWS: Well-Architected REL13-BP02 gives backup and restore an RPO in hours and an RTO of up to 24 hours, and gives warm standby an RPO of seconds and an RTO of minutes. The whitepaper says restores from backup are control plane operations, and that without infrastructure as code the redeployment can make recovery exceed the RTO. A daily backup cannot meet a one-minute recovery point, and a restore and redeploy cannot meet a 15-minute recovery time. The plan is cheap but fails both numbers. A warm standby or multi-Region active/active design would fit.

Sources:
- REL13-BP02 Use defined recovery strategies to meet the recovery objectives: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html
- Disaster recovery options in the cloud (Disaster Recovery of Workloads on AWS): https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html

## CL-0231 — C

From AWS: a switchover is for controlled situations where everything is healthy. It synchronizes the secondary clusters with the primary before making any change, so the RPO is 0 (no data loss), and on supported versions the recovery time for reads and writes is typically under 30 seconds. Both failover methods can lose write transactions that were not replicated to the chosen secondary, and managed failover does not wait for data to synchronize. A snapshot restore loses changes made after the snapshot.

Sources:
- Using switchover or failover in an Amazon Aurora global database: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html

## CL-0232 — B, D, C, A

From AWS: for maximum resiliency, use only data plane operations in failover. The whitepaper lists Auto Scaling, data restores from backup and weighted Route 53 policy changes as control plane operations to avoid, and says Application Recovery Controller uses a highly available data plane API to change routing controls. Counting with the stated rule: hot standby has 0, warm standby has 1 (Auto Scaling), pilot light has 2 (Auto Scaling and weighted records), and backup and restore has 3.

Sources:
- Disaster recovery options in the cloud (Disaster Recovery of Workloads on AWS): https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html
- Data planes and control planes in Application Recovery Controller: https://docs.aws.amazon.com/r53recovery/latest/dg/data-and-control-planes.html
- REL13-BP02 Use defined recovery strategies to meet the recovery objectives: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html

## CL-0233 — C, D, A, B

From AWS: Lambda documentation recommends AWS Secrets Manager instead of environment variables to store database credentials. Lambda always encrypts environment variables at rest, by default with an AWS managed key. With a customer managed key, only users in the account with access to the key can view or manage the environment variables, so that is stronger than the default for limiting who can read the value. This is judgment, not an AWS statement: C ranks first because the password is read at run time from a secret that only the execution role may read, and it can be changed without touching the function. D ranks above A because the key limits who can view the value, but changing it still means changing the function configuration. Putting the password in source code is the weakest, because everyone with repository access can read it and it stays in the history.

Sources:
- Securing Lambda environment variables: https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars-encryption.html

## CL-0234 — A

From AWS: active-passive failover uses the failover routing policy with Primary and Secondary records. When all primary resources are unhealthy, Route 53 begins to include only the healthy secondary resources in responses. For resources that you can create alias records for, AWS says not to create health checks for them and to set Evaluate Target Health to Yes instead. For load balancers, setting Evaluate Target Health to Yes lets Route 53 route traffic away from unhealthy resources. A hand-changed record is not automatic. Latency and equal weighted records send traffic to both Regions in normal operation.

Sources:
- Active-active and active-passive failover - Amazon Route 53: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-types.html
- Values specific for simple alias records - Amazon Route 53: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-alias.html

## CL-0235 — B, C, A

Firm part of the order: A is last. B before C follows from the stated lack of Vault Lock on standard vaults.

From AWS: a logically air-gapped vault is always locked with a vault lock in compliance mode, and its backups are stored in an AWS Backup service-owned account. Cross-account copy places backups in a vault in another account in the organization, and the whitepaper says copying across accounts helps protect from events that include account compromise. A vault in the production account is reachable with the stolen production credentials. This is judgment, not an AWS statement: the separate-account vault (C) is better than A because the attacker needs a second set of administrator credentials, but the stem says it has no Vault Lock and the attacker may reach other accounts, so the air-gapped vault (B), which cannot be unlocked and holds its backups in a service-owned account, is best.

Sources:
- Logically air-gapped vault - AWS Backup: https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html
- Creating backup copies across AWS accounts - AWS Backup: https://docs.aws.amazon.com/aws-backup/latest/devguide/create-cross-account-backup.html
- Disaster recovery options in the cloud (Disaster Recovery of Workloads on AWS): https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html

## CL-0236 — model reply below

Model reply: Hi Hana, I am sorry for yesterday's outage. From 14:05 to 14:57, which is 52 minutes, the booking site was unavailable because a setting change made by my team was wrong. About 140 customers could not finish a booking, but no completed booking was lost. We reversed the change at 14:57 and the site has worked normally since. From today, a second engineer reviews every change to the production settings before it is applied.

A good reply includes:
- A direct apology and clear ownership of the cause, with no blame on others or on a vague 'issue'.
- The cause in plain words for a non-technical reader (a wrong setting change by our team), without product jargon.
- The impact in numbers: 52 minutes and about 140 customers who could not finish a booking, and that no completed booking was lost.
- What was fixed and when (change reversed at 14:57, normal since).
- What changes from today to prevent a repeat (second engineer reviews every production change). It adds no invented facts or promises, such as compensation or 'this can never happen again'.

This is a judgment question and has no AWS source. A good reply to a non-technical executive names the cause in plain words, owns it without blame, gives the size of the impact, says what was fixed and when, and says what changes so it does not happen again. It is short and offers a way to talk, and it does not add facts that are not known.

Sources: none (judgment question)

## CL-0237 — B

From AWS: the default global table mode (MREC) replicates asynchronously with last-writer-wins conflict resolution and suits applications that accept an RPO greater than zero. Multi-Region strong consistency (MRSC) replicates each change to at least one other Region before it returns success, gives an RPO of zero for acknowledged writes, and returns the latest item for strongly consistent reads from any replica. An MRSC table has exactly three Regions, either three replicas or two replicas plus a witness. The witness stores replicated write data, cannot be read or written by applications, and does not appear as a table in the account. Two separate tables or hourly backups cannot give a zero recovery point.

Sources:
- How DynamoDB global tables work: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/V2globaltables_HowItWorks.html
- Global tables with multi-Region strong consistency (MRSC): https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/global-tables-mrsc.html

## CL-0238 — D, C, B, A

From AWS: Well-Architected REL13-BP02 says to avoid a strategy that is more stringent than it needs to be, and lists backup and restore with an RPO in hours and an RTO of up to 24 hours, which matches the stated targets. Cost and complexity rise from backup and restore to pilot light, warm standby and multi-Region active/active. The whitepaper says active/active is recommended only if the second Region would be fully staffed anyway. All four designs could meet the targets, so the order follows cost and complexity. This is judgment, not an AWS statement: the choice to rank by cost once targets are met.

Sources:
- REL13-BP02 Use defined recovery strategies to meet the recovery objectives: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html
- Disaster recovery options in the cloud (Disaster Recovery of Workloads on AWS): https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html

## CL-0239 — C

From AWS: the execution role holds the permissions the function needs to reach other AWS resources, so the PutItem permission belongs there. A resource-based policy gives other accounts and AWS services permission to access the function, and when an AWS service such as S3 calls a Lambda function, Lambda considers only the resource-based policy. So the invoke permission for S3 belongs in the resource-based policy. The other options put each permission in the wrong place.

Sources:
- Managing permissions in AWS Lambda: https://docs.aws.amazon.com/us_en/lambda/latest/dg/lambda-permissions.html

## CL-0240 — 2 (accepted: 1 to 3)

From AWS: S3 Replication Time Control replicates most objects in seconds, and 99.9 percent of objects within 15 minutes. It publishes replication metrics, and it sends OperationMissedThreshold and OperationReplicatedAfterThreshold events when replication takes longer than 15 minutes. So the reply overstates the promise by saying every document, and it wrongly says no watching is needed, because the metrics and events exist for this purpose. The direction is right, which is why the score is not the lowest.

Sources:
- Meeting compliance requirements with S3 Replication Time Control: https://docs.aws.amazon.com/us_en/AmazonS3/latest/userguide/replication-time-control.html

## CL-0241 — 4 (accepted: 3 to 5)

This is a judgment question and has no AWS source. The action follows the named escalation path, gives the facts and the deadline, and keeps trying the first contact. It is not a 5 because it does not say what you recommend, and it does not promise the next update time, so Elena has to ask for both.

Sources: none (judgment question)

## CL-0242 — C, E, B, D, A

Firm part of the order: C before B, B before D, and D before A. E before B follows from the first drill being before any real disaster.

From AWS: source servers must be in Continuous Data Protection before recovery instances can be launched. Recovery launches recovery instances in AWS from the replicated data. Failover to them is done outside Elastic Disaster Recovery, typically with a DNS service such as Route 53. For servers on premises, failback is done by booting the Failback Client on the source server that will receive the replicated data back from the recovery instance. AWS recommends running non-disruptive drills periodically. This is judgment, not an AWS statement: the stem asks for the first drill, which is run before any real disaster so problems are found while nothing depends on it.

Sources:
- Using Elastic Disaster Recovery for recovery and failback: https://docs.aws.amazon.com/drs/latest/userguide/failback.html
- AWS Elastic Disaster Recovery: https://aws.amazon.com/disaster-recovery/
- REL13-BP03 Test disaster recovery implementation to validate the implementation: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_dr_tested.html
- Failback to on-premises environment - AWS Elastic Disaster Recovery: https://docs.aws.amazon.com/drs/latest/userguide/failback-performing.html

## CL-0243 — C, B, A

From AWS: ECR enhanced scanning integrates with Amazon Inspector for automated, continuous scanning of repositories, scans both operating system and programming language package vulnerabilities, and updates results and sends an event to Amazon EventBridge when new vulnerabilities appear. Basic scanning covers operating system vulnerabilities only and offers manual and scan-on-push frequencies. Not scanning gives no information. Inspector re-scans an image only while it was pushed or last in use within the configured re-scan duration, so the duration must cover the storage period. So C is best, B partly fits, and A does not fit.

Sources:
- Scan images for software vulnerabilities in Amazon ECR: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html
- Configuring the Amazon ECR re-scan duration - Amazon Inspector: https://docs.aws.amazon.com/inspector/latest/user/scanning_resources_configure_duration_setting_ecr.html

## CL-0244 — B, C, A

From AWS: AWS Backup restore testing gives automated, periodic evaluation of restore viability and monitors restore job duration. AWS Backup Audit Manager has a control, Restore time for resources meet target, that evaluates whether restoring protected resources finished within the target restore time. A single manual restore does measure a real restore time, but only once and for one resource. A report of successful backup jobs shows that backups were made and says nothing about restore time. This is judgment, not an AWS statement: the ranking of the three kinds of evidence by strength.

Sources:
- Restore testing - AWS Backup: https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html
- Controls and remediation - AWS Backup Audit Manager: https://docs.aws.amazon.com/aws-backup/latest/devguide/controls-and-remediation.html
- REL13-BP03 Test disaster recovery implementation to validate the implementation: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_dr_tested.html

## CL-0245 — 2 (accepted: 1 to 3)

From AWS: Lambda standard scanning scans application dependencies in functions and layers for package vulnerabilities. Scanning the customer's own custom code is a separate Lambda code scanning type, which must be activated after standard scanning. Python 3.12 is a supported runtime for both scan types. The action meets the first need and does not meet the second, so it meets half of the stated needs. A weekly review of findings adds little to that, so the score is 2.

Sources:
- Scanning AWS Lambda functions with Amazon Inspector: https://docs.aws.amazon.com/inspector/latest/user/scanning-lambda.html
- Supported operating systems and programming languages for Amazon Inspector: https://docs.aws.amazon.com/inspector/latest/user/supported.html

## CL-0246 — D

From AWS: if a DELETE request names an object version ID, S3 deletes that version in the source bucket but does not replicate the deletion to the destination buckets, which protects data from malicious deletions. With the current replication configuration (a Filter element), S3 also does not replicate delete markers by default. Replication Time Control only affects replication time. The whitepaper adds that replication does not protect against corruption, because bad data is replicated too, so versioning and point-in-time backups are still needed.

Sources:
- What does Amazon S3 replicate?: https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-what-is-isnot-replicated.html
- Disaster recovery options in the cloud (Disaster Recovery of Workloads on AWS): https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html

## CL-0247 — model reply below

Model reply: Hi Priya, a secret key for our build system was posted publicly by mistake on Sunday at 22:00, and we switched it off at 09:25 on Monday. The activity records show that nobody outside our network used it, so we have no sign that any data was touched. Our security lead is checking all other keys this week, and I will tell you the result as soon as it is done.

A good reply includes:
- A direct answer to the question: no sign of harm, stated as what the records show. It must not say that nothing was accessed or that there is no risk.
- What happened in plain words: a build-system key was posted publicly on Sunday at 22:00 and switched off at 09:25 on Monday.
- The evidence in plain words: the activity records show no use from outside the customer's network.
- What happens next: the security lead is checking all other keys this week, and a promise to report the result.
- No unexplained product terms such as access key, CloudTrail or IAM.

This is a judgment question and has no AWS source. A chief executive wants a direct answer first, then the facts, the evidence and the next step. The reply should say what the records show and not claim more than they show. It should use plain words and give a clear next step.

Sources: none (judgment question)

## CL-0248 — A

From AWS: Lambda code signing with AWS Signer verifies that functions and layers are unaltered before deployment, which protects against actors who gained credentials to create or update functions. A code signing configuration lists allowed publishers, and its policy for untrusted artifacts is either Warn, which allows the deployment, or Enforce, which blocks it. Inspector scans for vulnerabilities and does not check who built the code. Encrypting environment variables does not check the code either. Container image functions do not support code signing, which is why the stem says the functions are .zip packages.

Sources:
- Lambda code signing with AWS Signer: https://docs.aws.amazon.com/lambda/latest/dg/governance-code-signing.html
- Scanning AWS Lambda functions with Amazon Inspector: https://docs.aws.amazon.com/inspector/latest/user/scanning-lambda.html

## CL-0249 — 5 (accepted: 4 to 5)

From AWS: Elastic Disaster Recovery drills are non-disruptive tests that launch drill instances using the same process as recovery, without affecting source servers or ongoing replication, and AWS recommends running them periodically. Well-Architected REL13-BP03 says to test regularly that the RTO and RPO are met and to use runbooks during the test to document problems and find fixes before the next test. The action respects the no-interruption rule, measures the result against the RTO, records lessons, and repeats.

Sources:
- Using Elastic Disaster Recovery for recovery and failback: https://docs.aws.amazon.com/drs/latest/userguide/failback.html
- AWS Elastic Disaster Recovery: https://aws.amazon.com/disaster-recovery/
- REL13-BP03 Test disaster recovery implementation to validate the implementation: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_dr_tested.html

## CL-0250 — 1 (accepted: 1 to 2)

This is a judgment question and has no AWS source. The process says to report suspected exposure to the security lead immediately. Waiting three days leaves customer data exposed and breaks the stated process. A good action would message Omar now with what you saw and when, and leave the change to the people who may approve it.

Sources: none (judgment question)

