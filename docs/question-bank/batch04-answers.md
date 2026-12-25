# Question bank — batch 4 (CL-0076 to CL-0100): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0076 — C

The AWS database decision guide says its databases are suited to online transaction processing (OLTP), and that for storing and analyzing massive amounts of data quickly an OLAP requirement AWS offers Amazon Redshift, a fully managed data warehousing service designed for large-scale analytics workloads. AWS also describes Redshift as a petabyte-scale data warehouse. A larger read replica or an Aurora cluster is still a transactional relational database, and a cache does not speed up new grouping queries. Those last points are judgment, not AWS statements.

Sources:
- OLAP versus OLTP: https://aws.amazon.com/compare/the-difference-between-olap-and-oltp
- Amazon Redshift (big data analytics options): https://docs.aws.amazon.com/whitepapers/latest/big-data-analytics-options/amazon-redshift.html
- Choosing an AWS database service: https://docs.aws.amazon.com/decision-guides/latest/databases-on-aws-how-to-choose/databases-on-aws-how-to-choose.html

## CL-0077 — A

AWS says Amazon Detective helps you analyze, investigate and identify the root cause of security findings. It extracts time-based events such as login attempts, API calls and network traffic from CloudTrail and VPC flow logs, ingests GuardDuty findings, and builds a unified, interactive behavior graph; it keeps up to one year of source data. Inspector scans for software vulnerabilities and unintended network exposure. Security Hub correlates and prioritizes findings from several services. CloudTrail event history lists 90 days of management events but is not a permanent record and gives no linked view. The last comparison is judgment, not an AWS statement.

Sources:
- What is Amazon Detective?: https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective
- Amazon Inspector FAQs: https://aws.amazon.com/inspector/faqs
- AWS Security Hub features: https://aws.amazon.com/security-hub/features
- Security best practices in AWS CloudTrail: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/best-practices-security.html
- Source data used in a Detective behavior graph: https://docs.aws.amazon.com/detective/latest/userguide/detective-source-data-about.html

## CL-0078 — B, A, C

AWS says Aurora serverless scales database resources automatically between the minimum and maximum capacity you set, charges only for the capacity actively used, and suits highly variable workloads; it is available for Aurora PostgreSQL-compatible clusters. The result needs no change of database engine for the application. Fixed capacity sized for peak keeps the same engine but pays for peak all day. The AWS decision guide says DynamoDB fits applications that look up items by key without joins, so a rewrite of a join-heavy application would be large. Ranking by the stated priorities (application change first, cost second) is judgment, not an AWS statement.

Sources:
- How Aurora Serverless v2 works: https://docs.aws.amazon.com/en_us/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.how-it-works.html
- Performance and scaling for Aurora Serverless v2: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html
- Choosing an AWS database service: https://docs.aws.amazon.com/decision-guides/latest/databases-on-aws-how-to-choose/databases-on-aws-how-to-choose.html

## CL-0079 — A

The AWS decision guide describes DynamoDB as a serverless, NoSQL, fully managed database with single-digit millisecond performance at any scale, and says it fits applications that look up items by key without joins, such as session stores and shopping carts. The other options are relational or analytic databases and are not NoSQL.

Sources:
- Choosing an AWS database service: https://docs.aws.amazon.com/decision-guides/latest/databases-on-aws-how-to-choose/databases-on-aws-how-to-choose.html

## CL-0080 — 3 (accepted: 2 to 4)

The reply is accurate and in plain words: it explains what a Region is, says the three places are in one Region and that a second Region covers a Region-wide problem. It also names the cost. It is not higher because it does not say how likely or how costly such an event would be for her business, does not offer a cheaper choice, and does not ask for a decision or give a next step. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0081 — 1 (accepted: 1 to 2)

AWS says read replicas copy updates asynchronously and describes them as a complementary availability mechanism to Multi-AZ, whose main purpose is high availability with synchronous replication and automatic failover. A read replica can be promoted if the source fails, but that is a step someone takes, and asynchronous copying means recent orders may be missing. This fails both parts of the requirement. That reasoning about the requirement is judgment, not an AWS statement.

Sources:
- Amazon RDS read replicas: https://aws.amazon.com/rds/features/read-replicas/?nc1=h_ls
- Working with DB instance read replicas: https://docs.aws.amazon.com/AmazonRDS/latest/DeveloperGuide/USER_ReadRepl.html

## CL-0082 — B, C, A

The best first action keeps calm, answers inside the ten minutes, says plainly that the cause is not known, and sets times for updates, so trust is kept while the investigation starts. The second reply also answers inside the ten minutes and asks for a useful fact, but it gives no time for the next update, so the director still cannot plan. Silence breaks the customer's escalation rule and leaves the director with no information. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0083 — D, A, E, C, B

Firm part of the order: Create, upgrade, test and switch over follow AWS's description. Deleting the old environment last is judgment.

AWS says a blue/green deployment creates a staging environment that copies production and stays in sync; if no engine version is specified, the green environment is created with the same version as blue. AWS says you can make other modifications to the green environment after it is deployed, for example a higher engine version, and that switchover typically takes under a minute. After the switchover the previous production environment is not deleted, so it can be used for regression testing. Testing before switchover and deleting the old environment only after the regression period are judgment, not AWS statements.

Sources:
- Overview of Amazon RDS Blue/Green Deployments: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-overview.html
- Creating a blue/green deployment in Amazon RDS: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/blue-green-deployments-creating.html

## CL-0084 — B, D, A, C

The AWS GuardDuty remediation page lists these steps in order: identify the instance and investigate it for malware, isolate it with a dedicated Isolation security group and remove its other security group associations, identify and stop the unauthorized activity (for example by closing open ports, changing access policies or upgrading vulnerable applications), and, if you cannot stop it, terminate the instance and replace it with a new one. The question asks for the order on that page; other response orders exist in practice. The page also notes that existing tracked connections are not ended by a security group change.

Sources:
- Remediating a potentially compromised Amazon EC2 instance: https://docs.aws.amazon.com/guardduty/latest/ug/compromised-ec2.html
- What is Amazon GuardDuty?: https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html

## CL-0085 — D

AWS says an Aurora global database has a primary cluster in one Region and up to 10 read-only secondary clusters in other Regions. Aurora replicates data to them using dedicated infrastructure, with latency typically under a second. AWS says secondary Regions give lower RTO and RPO than traditional replication, and only the primary cluster performs writes. Extra replicas in Ireland do not help Sydney, and a second writable cluster is not how a global database works. AWS lists both Europe (Ireland) and Asia Pacific (Sydney) as supported Regions for Aurora MySQL global databases.

Sources:
- Using Amazon Aurora Global Database: https://docs.aws.amazon.com/en_us/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html
- Supported Regions and DB engines for Aurora global databases: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.Aurora_Fea_Regions_DB-eng.Feature.GlobalDatabase.html

## CL-0086 — 5 (accepted: 4 to 5)

AWS lists Amazon ElastiCache for a caching layer that improves read performance, with microsecond reads, and says it improves performance and throughput for read-heavy workloads by avoiding disk-based database access for frequently accessed data. The AWS decision guide also suggests using ElastiCache alongside the database when reads must be measured in microseconds. The records change rarely, so the cache can be refreshed when they change; that last point is judgment, not an AWS statement.

Sources:
- Amazon ElastiCache features: https://aws.amazon.com/elasticache/features/?refid=ap_card
- Choosing an AWS database service: https://docs.aws.amazon.com/decision-guides/latest/databases-on-aws-how-to-choose/databases-on-aws-how-to-choose.html

## CL-0087 — 2 (accepted: 1 to 3)

AWS says cross-Region aggregation in Security Hub CSPM replicates findings from linked Regions to a home Region. It also says Security Hub CSPM only aggregates data from Regions where it is enabled, and is not automatically enabled because of the aggregation settings. Linking Paris therefore brings in nothing, and the statement to the security team is wrong. Setting up Frankfurt and Ireland is correct, so the score is not 1.

Sources:
- Understanding cross-Region aggregation in Security Hub: https://docs.aws.amazon.com/securityhub/latest/userguide/finding-aggregation.html

## CL-0088 — B

AWS says a Multi-AZ DB cluster has a writer and two readable reader instances in three Availability Zones, uses semisynchronous replication that needs acknowledgment from at least one reader before a change is committed, and uses the readers as automatic failover targets that also serve read traffic. AWS says a Multi-AZ DB instance deployment keeps a synchronous standby in another zone, but you cannot use that standby to serve read traffic. A single-zone instance with snapshots gives no automatic failover. AWS says a read replica is promoted to a standalone instance by an action of the user (console, CLI or API), that replication to it is asynchronous, and that promotion is a recovery step after the primary fails, so option D has no automatic failover and no acknowledgment from a standby before commit.

Sources:
- Multi-AZ DB cluster deployments for Amazon RDS: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.html
- Multi-AZ DB instance deployments for Amazon RDS: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html
- Promoting a read replica to be a standalone DB instance: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Promote.html

## CL-0089 — C, A, B

The best reply answers the question, compares a yearly cost with the customer's own yearly loss ($36,000 for the standby against about $100,000 for two outages), says what happens without it, and asks for a decision with a date. The second reply is plain and gives one number, but makes no comparison and asks for nothing. The third uses terms Raj may not know (recovery point, recovery time) and gives no numbers. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0090 — B, A, C, D

Firm part of the order: The restore must come before the check, and the check before the switch. Choosing the restore time first is judgment.

AWS says point-in-time recovery gives up to 35 days of recovery points at per-second granularity, and that a restore writes to a new table. You must pick the time before you can restore. Checking the restored table before the application uses it, and switching only after the check, follow the team's stated rule; that sequence is judgment, not an AWS statement.

Sources:
- Point-in-time recovery for DynamoDB: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/PointInTimeRecovery.html
- Restore a table in DynamoDB: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/pointintimerecovery_restores.html

## CL-0091 — D

AWS says that when you enable GuardDuty, it automatically starts ingesting CloudTrail management events, VPC flow logs from EC2 instances and DNS logs, and that you need not enable anything else for these sources. AWS describes Runtime Monitoring as the feature that needs the GuardDuty security agent, and other sources come through protection plans that are enabled separately. The steps in her plan are therefore not needed first.

Sources:
- What is Amazon GuardDuty?: https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html
- GuardDuty foundational data sources: https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_data-sources.html

## CL-0092 — C

AWS says any cluster with "too many connections" errors is a good candidate for RDS Proxy, which lets applications open many client connections while the proxy keeps a smaller number of long-lived connections to the database. AWS also says Lambda functions make frequent short connections that benefit from connection pooling, and that a proxy can enforce IAM authentication and Secrets Manager so credentials need not be managed in Lambda code. AWS lists RDS Proxy as supported for Aurora MySQL.

Sources:
- Planning where to use RDS Proxy: https://docs.aws.amazon.com/en_us/AmazonRDS/latest/AuroraUserGuide/rds-proxy-planning.html
- Supported Regions and Aurora DB engines for Amazon RDS Proxy: https://docs.aws.amazon.com/en_en/AmazonRDS/latest/AuroraUserGuide/Concepts.Aurora_Fea_Regions_DB-eng.Feature.RDS_Proxy.html

## CL-0093 — 4 (accepted: 3 to 5)

The reply stays calm, does not accept blame or give it away before there are facts, says what you do not know, and promises a follow-up. It is not a 5 because it gives no time for the findings, so the vice president cannot plan around it. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0094 — B, C, A

Firm part of the order: The global table is first and the nightly export is last because it needs a manual restore. Putting the dual-write design above the nightly export is judgment.

AWS says global tables are a multi-Region, multi-active feature in which any replica can serve reads and writes, with asynchronous replication, and that applications can reach a low or zero recovery point by shifting traffic to another Region. Writing to two tables from application code needs custom code and can leave the tables different if one write fails. A nightly export leaves up to a day of changes missing and needs a manual restore. Those last two points are judgment, not AWS statements.

Sources:
- DynamoDB global tables: https://docs.aws.amazon.com/en_us/amazondynamodb/latest/developerguide/GlobalTables.html

## CL-0095 — C, B, A

AWS recommends a multi-Region trail for a complete record, an organization trail with a separate log archive account when using Organizations, and log file integrity validation, which lets you tell whether a log file was changed or deleted (it detects changes; it does not prevent them). AWS says the 90-day event history is not a permanent record and does not cover all event types. Separate trails with validation off keep the logs for two years but cannot show that they are unchanged. The ranking of the last two is judgment, not an AWS statement.

Sources:
- Security best practices in AWS CloudTrail: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/best-practices-security.html
- Validating CloudTrail log file integrity: https://docs.aws.amazon.com/en_us/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html

## CL-0096 — model reply below

Model reply: Hi Lena, on last year's numbers the extra cost is $54,000 a year, which is more than the $20,000 you lost, so it only pays off if such problems happen often or a longer outage is likely. A cheaper design keeps backups in a second Region and rebuilds the database there after a failure, which takes longer but costs much less. I suggest we choose by how many hours of downtime the business can accept. Please tell me by Friday which one you prefer and I will prepare the plan.

A good reply includes:
- States the yearly cost ($4,500 a month is $54,000 a year) next to the $20,000 loss and says plainly that on these numbers alone the extra cost is not clearly worth it
- Offers the cheaper design and says honestly that it recovers more slowly
- Ends with a decision and a date, in plain words without technical terms

The best reply answers the question honestly with her own numbers, does not push the more expensive option, offers the cheaper choice with its trade-off, and asks for a decision by a date. It is written in plain words for a non-technical owner. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0097 — B

AWS says an Aurora cluster can have up to 15 Aurora Replicas that share the cluster volume with the writer, that Aurora automatically promotes one reader to writer if the writer becomes unavailable, and that connecting to the reader endpoint spreads read-only connections across the replicas. The cluster endpoint connects to the primary instance, so connections sent there do not use the replicas. A larger single instance or hourly snapshots give no automatic takeover.

Sources:
- Replication with Amazon Aurora: https://docs.aws.amazon.com/en_us/AmazonRDS/latest/AuroraUserGuide/Aurora.Replication.html
- Amazon Aurora connection management: https://docs.aws.amazon.com/en_us/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html

## CL-0098 — C, A, D, B

AWS says DAX fits applications that need microsecond response times for eventually consistent reads, and that a high read-to-write ratio (for example 10:1 or more) and frequently repeated reads give more cache hits. AWS says write-heavy workloads may get limited benefit, and that strongly consistent reads pass through DAX to the table without being cached, so routing them through DAX serves no purpose.

Sources:
- Evaluating the suitability of DAX for your use cases: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/evaluate-dax-suitability.html
- DAX and DynamoDB consistency models: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.consistency.html

## CL-0099 — 4 (accepted: 3 to 5)

AWS says Amazon Inspector scans EC2 instances, Lambda functions and ECR container images for software vulnerabilities and unintended network exposure, continually and in near real time, and rescans when a new vulnerability is published. Its risk score helps prioritize findings. The action covers the scanning and the prioritizing. It is not a 5 because it does not name who fixes findings or by when. That gap is judgment, not an AWS statement.

Sources:
- Amazon Inspector FAQs: https://aws.amazon.com/inspector/faqs

## CL-0100 — model reply below

Model reply: Hi Tom, I need to tell you about a mistake: a clean-up script I ran two hours ago deleted the test table that the tester needs for the 3:00 p.m. demonstration. Last night's backup has the table, and I will restore it now, which takes about 30 minutes. I will confirm to you by 11:45 a.m. that it is back and the data is checked, and I will tell you if anything takes longer.

A good reply includes:
- Says plainly what happened and that you caused it, with no blame on others and no long apology
- States the impact (the test table and the 3:00 p.m. demonstration)
- Gives the fix and the time (restore from last night's backup, about 30 minutes)
- Commits to a confirmation at a set time

The best message is calm and direct: it owns the mistake at once, before anyone has to ask, states the impact, the fix and a time for confirmation. It avoids excuses, blame and drama. This is a judgment question with no AWS source.

Sources: none (judgment question)

