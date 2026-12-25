# Question bank — batch 4 (CL-0076 to CL-0100): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0076 · Cloud Computing · Analytics database · single · difficulty 2

You are a consultant at a retailer. The retailer's sales application uses an Amazon RDS for PostgreSQL database. Finance analysts run queries that group five years of sales rows by store, product and month. These queries take an hour and slow down checkout. The analysts also want to add data from three other systems, and the combined data is expected to reach several hundred terabytes within three years. Loading the data on a schedule is acceptable. Which option fits best?

Choose one:

- A. Add a larger RDS read replica (a copy that serves reads), load the data from the three other systems into it on a schedule, and run all the analysis there.
- B. Move the sales data to a larger Amazon Aurora PostgreSQL cluster (a relational database service), load the other systems into it on a schedule, and run the analysis there.
- C. Load the sales data and the data from the three other systems into Amazon Redshift (a data warehouse service) on a schedule, and run all the analysis there.
- D. Put an Amazon ElastiCache cache in front of the database, and keep the result of every analyst query in it for reuse.

## CL-0077 · Information Security · Investigating a finding · single · difficulty 2

You are a security consultant at a customer. Amazon GuardDuty reports a high-severity finding: an IAM role is making unusual API calls. Amazon Detective was turned on in this account six months ago. The analyst must find the root cause. For that she needs one interactive, time-based view that links the finding to the role's related API calls, sign-in attempts and network traffic over the past several weeks. Which service fits best?

Choose one:

- A. Amazon Detective, which links CloudTrail, VPC flow log and GuardDuty data into one interactive view over time.
- B. Amazon Inspector, which scans EC2 instances, container images and Lambda functions for software vulnerabilities.
- C. AWS Security Hub, which collects findings from several security services and ranks them by priority.
- D. AWS CloudTrail event history, which lists the management events of the last 90 days and can be filtered in the console.

## CL-0078 · Cloud Computing · Variable relational load · ranking · difficulty 2

You are a consultant at a software company. The company runs a multitenant SaaS product on a PostgreSQL-compatible relational database, and its queries use many joins. Load is highly variable: at unpredictable times it rises to several times normal for about 20 minutes and then falls back. The company wants to pay only for the capacity it uses and to change the application as little as possible. Treat the need to change the application as the most important factor and paying only for the capacity used as the second. Rank these three options from best fit to worst.

Rank from first/best to last/worst:

- A. Aurora PostgreSQL with provisioned instances sized for the peak load, running all day.
- B. Aurora Serverless v2 with PostgreSQL compatibility, so that capacity follows demand automatically.
- C. Rewrite the application to use Amazon DynamoDB, with its data model built around key lookups.

## CL-0079 · Cloud Computing · Key-value database fit · single · difficulty 1

You are a consultant at a game company. A new game backend stores player shopping carts and session state. Every request looks up one item by its key. The application needs no joins and no SQL. The team wants a fully managed database that needs no capacity planning and answers in single-digit milliseconds at any scale. Which option fits best?

Choose one:

- A. Amazon DynamoDB, with each cart and session stored as an item looked up by key.
- B. Amazon Redshift, with each cart and session stored as a row in a warehouse table.
- C. Amazon RDS for Oracle, with carts and sessions stored in tables with foreign keys.
- D. Amazon Aurora PostgreSQL with provisioned instances and a schema with joined tables.

## CL-0080 · Technical Communication · Explaining a second Region · rating · difficulty 2

You are a consultant at a customer. Maria, the customer's operations director, is not technical. She will decide next week whether to approve the extra cost. The database already keeps copies of its data in three Availability Zones in one Region. You have proposed a second copy in another Region, which would raise the monthly database cost by about 20 percent. Maria asks, "Why do we need another copy? It is already in three places."

**Action:** Reply: "Hi Maria, a Region is a separate geographic area, and all three copies are in the same one, so a problem that affects that whole Region would affect all three. A second copy in another Region protects against that. It adds about 20 percent to the monthly database cost."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0081 · Cloud Computing · Read replica as standby · rating · difficulty 2

You are a consultant at a customer. The customer's order system uses one Amazon RDS for MySQL instance in a single Availability Zone. The requirement: if that Availability Zone fails, the database must switch to another zone automatically, and no committed order may be lost.

**Action:** Create one RDS read replica in a second Availability Zone and treat it as the standby. If the first zone fails, promote the replica.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0082 · Workstyles · Composure during an outage · ranking · difficulty 2

You are a consultant at a customer. At 9:00 a.m. a production application that you helped migrate goes down. Within minutes the customer's director sends three angry messages that blame your team and ask for an answer within ten minutes. You do not yet know the cause. The customer's escalation rule says the director must hear from the responder within ten minutes. Rank these three first actions from best to worst.

Rank from first/best to last/worst:

- A. Send no reply until you know the cause, so that you do not say anything wrong; investigate first and answer when you have the cause.
- B. Reply within ten minutes: "We are working on it. I do not yet know the cause. I will send an update at 9:30 and then every 30 minutes." Then start the investigation.
- C. Reply within ten minutes: "We are investigating and the cause is not yet known. Please send me the list of changes your team made yesterday, so that we can compare it with ours." Then start the investigation.

## CL-0083 · Cloud Computing · Blue/green database upgrade · ranking · difficulty 2

You are a consultant at a logistics company. The company runs a production Amazon RDS for MySQL database and must move it to a new major engine version. The business accepts only a short outage, and it wants the new version tested before production uses it. The team will use an RDS blue/green deployment. It will create the deployment with the same engine version as production and upgrade the green environment afterwards. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. After creation, upgrade the engine version in the green environment.
- B. Delete the old environment that RDS kept after the switchover, once the regression period has ended.
- C. Switch over, so that the green environment becomes the production environment.
- D. Create the blue/green deployment with the same engine version as production, so that a green copy of production is made and kept in sync.
- E. Run the application's tests against the upgraded green environment.

## CL-0084 · Information Security · Compromised EC2 instance · ranking · difficulty 2

You are a consultant at a customer. Amazon GuardDuty reports that an EC2 instance is querying an IP address linked to cryptocurrency mining. The customer's security team has approved you to act on this instance. Rank these four actions in the order given on the AWS GuardDuty page for remediating a potentially compromised EC2 instance, first to last.

Rank from first/best to last/worst:

- A. If malware is detected, identify and stop the unauthorized activity, for example by closing open ports and changing access policies.
- B. Identify the instance named in the finding and investigate it for malware.
- C. If you cannot identify and stop the unauthorized activity, terminate the instance and replace it with a new one.
- D. Isolate the instance with a dedicated isolation security group and remove all its other security group associations.

## CL-0085 · Cloud Computing · Cross-Region reads and recovery · single · difficulty 2

You are a consultant at a travel company. The company runs an Amazon Aurora MySQL cluster in the Ireland Region. All writes go to Ireland. Customers in Sydney need fast local reads. The company also wants to be able to bring up a writer in Sydney quickly if the Ireland Region fails, with very little data loss. Which option fits best?

Choose one:

- A. Add more Aurora Replicas in the Ireland Region and have the Sydney customers read from them over the network.
- B. Run a separate Aurora cluster in Sydney and fill it from a nightly export of the Ireland database.
- C. Create a writable Aurora cluster in Sydney and have the application write every change to both clusters.
- D. Add Sydney as a secondary Region of an Aurora global database, so reads are local and Sydney can be promoted.

## CL-0086 · Cloud Computing · Cache for hot lookups · rating · difficulty 2

You are a consultant at an online shop. A product page reads the same 2,000 popular product records from an Amazon RDS database about 8,000 times a second. The data changes a few times a day. The page must answer in microseconds for these reads, and the team agrees to change its application code.

**Action:** Add an Amazon ElastiCache cache in front of the database. The application reads the 2,000 popular records from the cache first, falls back to the database on a miss, refreshes the cached record when it changes, and sets an expiry time on each cached record as a safety net.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0087 · Information Security · Security Hub Regions · rating · difficulty 2

You are a consultant at a bank. The bank uses AWS Organizations. AWS Security Hub CSPM is enabled in the Frankfurt and Ireland Regions only. The bank also runs workloads in the Paris Region, where it has not been enabled. The security team wants to see findings from all three Regions in Frankfurt. You have the permissions needed to set up cross-Region aggregation. Rate the action as a whole, including what it tells the security team.

**Action:** Set Frankfurt as the home Region and link Ireland and Paris. Then tell the security team that findings from all three Regions now appear in Frankfurt.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0088 · Cloud Computing · RDS deployment choice · single · difficulty 2

You are a consultant at a healthcare software company. The company runs Amazon RDS for MySQL. It needs automatic failover to another Availability Zone if the writer fails. It also wants its reporting queries to run on standby copies, so that the standby capacity is not idle. It also wants a commit to finish only after at least one standby copy has acknowledged the change. The Region and the engine version support all RDS deployment options. Which option fits best?

Choose one:

- A. A single-AZ DB instance with a larger instance class and a daily snapshot.
- B. A Multi-AZ DB cluster with one writer and two readable reader instances in three zones.
- C. A Multi-AZ DB instance deployment with one standby in a second zone, with reporting queries run on the standby.
- D. A single-AZ DB instance with a read replica in a second zone that the team promotes by hand after a failure, with reporting queries run on the replica.

## CL-0089 · Technical Communication · Cost against downtime · ranking · difficulty 2

You are a consultant at a customer. Raj, the customer's finance vice president, is not technical. The customer's online shop runs on one database server with no standby. A standby copy that switches over automatically would cost $3,000 a month. The shop had two outages of 40 minutes in the last 12 months, and each cost about $50,000 in lost orders. Raj asks, "Can we skip the standby and save $3,000 a month?" Rank these three replies from best to worst.

Rank from first/best to last/worst:

- A. "You can skip it, but then the shop is down whenever the server fails, and each outage like the last ones costs about $50,000. I would advise keeping it."
- B. "If we skip it, the recovery point objective is undefined and the recovery time depends on restoring from a snapshot, so I would not advise it."
- C. "You can skip it, but a failure then stops the shop until the server is rebuilt. The standby costs $36,000 a year and last year's two outages cost about $100,000. Please tell me by Friday if you want to keep it."

## CL-0090 · Cloud Computing · DynamoDB table restore · ranking · difficulty 2

You are a consultant at a ticketing company. Yesterday at 14:05 a faulty release overwrote the status of many items in an Amazon DynamoDB table. Point-in-time recovery was already on, with a recovery period of 35 days. The release record shows the first bad write at 14:03. The team wants the data as it was just before the error, and it will switch the application over only after the restored data is checked. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Restore the table to that time, which creates a new table.
- B. Choose a restore time just before the first bad write, using the release record.
- C. Check the restored data in the new table.
- D. Point the application to the restored table.

## CL-0091 · Information Security · GuardDuty setup · single · difficulty 1

You are a consultant at a customer. A new security lead plans to turn on Amazon GuardDuty in an account. Her plan has four steps: turn on VPC flow logs and DNS logging for all VPCs, create a CloudTrail trail, install a security agent on every EC2 instance, and only then enable GuardDuty. Which advice is correct?

Choose one:

- A. Follow the plan, because GuardDuty reads only logs that the customer has already stored in an S3 bucket first, with the trail and flow logs running.
- B. Enable GuardDuty now, but install a security agent on every instance first, because GuardDuty produces no finding at all without that agent.
- C. Create the trail first, because GuardDuty cannot read CloudTrail events unless a trail delivers them to GuardDuty, then enable GuardDuty.
- D. Enable GuardDuty now. It reads CloudTrail management events, VPC flow logs and DNS logs by itself; an agent is needed only for Runtime Monitoring.

## CL-0092 · Cloud Computing · Lambda database connections · single · difficulty 2

You are a consultant at a ticket seller. Thousands of short-lived AWS Lambda functions connect to an Amazon Aurora MySQL cluster. During sales the database returns "too many connections" errors. The team also wants the functions to use IAM authentication and not keep database passwords in code. Which option fits best?

Choose one:

- A. Give each Lambda function more memory, so that every function finishes sooner and holds its connection for less time.
- B. Open a new database connection for every call and close it right after, so that no connection stays open.
- C. Place RDS Proxy between the functions and the cluster, so that it pools and shares the database connections.
- D. Add an Aurora Replica and send every connection from the functions to the replica, because it has more spare capacity.

## CL-0093 · Workstyles · Composure in a meeting · rating · difficulty 2

You are a consultant at a customer. In a live status meeting with the customer's executives, the customer's vice president says that your team's change caused last night's failed batch job. You have not looked at the logs yet.

**Action:** Say: "I understand why this worries you. I have not seen the logs yet, so I cannot say what caused it. I will review them right after this meeting and send you what I find."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0094 · Cloud Computing · DynamoDB Region recovery · ranking · difficulty 2

You are a consultant at a gaming company. The company keeps player profiles in one Amazon DynamoDB table in one Region. If that Region becomes unavailable, the game must keep reading and writing profiles from a second Region, without waiting for a manual restore, and with as little data loss as possible. The team also wants the least custom code. Rank these three designs from best fit to worst.

Rank from first/best to last/worst:

- A. Export the table to another Region every night, and restore it there if the first Region fails.
- B. Turn the table into a global table with a replica in the second Region, and send traffic there if the first Region fails.
- C. Create a second table in the other Region and change the application to write every profile change to both tables.

## CL-0095 · Information Security · Audit log design · ranking · difficulty 2

You are a consultant at a customer that uses AWS Organizations with 40 accounts. An auditor requires a record of API activity in all accounts and all Regions that is kept for two years, and the customer must be able to show that no log file was changed or deleted. Rank these three designs from best fit to worst.

Rank from first/best to last/worst:

- A. Use only the 90-day event history in the console of each account, without creating a trail.
- B. Create a trail in each account that delivers to an S3 bucket in the same account and keeps the files for two years, with log file integrity validation turned off.
- C. Create a multi-Region organization trail that delivers to an S3 bucket in a separate log archive account, with log file integrity validation on.

## CL-0096 · Technical Communication · Is the extra cost worth it · short · difficulty 2

You are a consultant at a customer. Lena, the customer's owner, is not technical. You proposed an Aurora global database with a second Region, which costs $4,500 more each month. Lena writes: "Last year a Region problem took our website down for 3 hours and we lost about $20,000. Is the extra cost worth it?" You do not know how often a Region problem happens. You know that a cheaper design exists that recovers more slowly: it keeps backups in a second Region and rebuilds the database there after a failure. Write a reply of two to four sentences to Lena.

Write your answer in your own words.

## CL-0097 · Cloud Computing · Aurora read scaling · single · difficulty 1

You are a consultant at a media company. The company runs an Amazon Aurora MySQL cluster with one writer instance. About 85 percent of the traffic is read-only, and read load is growing. If the writer fails, another instance in the cluster should take over automatically. The application now sends all connections to the writer. Which option fits best?

Choose one:

- A. Add Aurora Replicas to the cluster but keep sending all connections to the cluster's writer endpoint, because the replicas take over reads on their own.
- B. Add Aurora Replicas to the cluster and send the read-only connections to the cluster's reader endpoint.
- C. Move to a larger writer instance class and keep one instance, since a larger instance can serve all the reads.
- D. Take a manual snapshot every hour and restore it into a new cluster whenever the writer fails.

## CL-0098 · Cloud Computing · DAX benefit · ranking · difficulty 3

You are a consultant at a retailer with four Amazon DynamoDB tables. The team wants to add DynamoDB Accelerator (DAX) where it helps most. Table 1: reads outnumber writes 50 to 1, most reads repeat the same few thousand items, and eventually consistent reads are fine. Table 2: reads outnumber writes 15 to 1, about 70 percent of reads repeat the same items, and eventually consistent reads are fine. Table 3: writes outnumber reads 5 to 1, about half of the reads repeat the same items, and eventually consistent reads are fine. Table 4: every read must be strongly consistent. Rank these four tables from the one that benefits most from DAX to the one that benefits least.

Rank from first/best to last/worst:

- A. Table 2: 15 to 1 reads to writes, 70 percent repeated reads, eventually consistent.
- B. Table 4: every read must be strongly consistent.
- C. Table 1: 50 to 1 reads to writes, mostly repeated reads, eventually consistent.
- D. Table 3: writes outnumber reads 5 to 1, half of the reads repeated, eventually consistent.

## CL-0099 · Information Security · Vulnerability scanning · rating · difficulty 2

You are a consultant at a bank. The bank has 12 AWS accounts with EC2 instances, container images in Amazon ECR and Lambda functions. It wants new software vulnerabilities found automatically, including ones published after a workload was deployed, and it wants to work on the most serious findings first. The bank also wants each finding fixed within an agreed time, but has not yet named who is responsible for fixing. The accounts are managed one by one, not through AWS Organizations. Rate the action on how well it meets all of these requirements.

**Action:** Enable Amazon Inspector for EC2, ECR and Lambda in each of the 12 accounts, and have the security team review the findings each week, starting with the highest Inspector risk scores (the score Inspector gives each finding to help rank them).

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0100 · Workstyles · Own mistake under pressure · short · difficulty 2

You are a consultant at a customer. Two hours ago you ran a clean-up script and found just now that it deleted a test table that the customer's tester needs for a demonstration at 3:00 p.m. today. No one has noticed yet. Last night's backup contains the table, and restoring it takes about 30 minutes. The table has not changed since the backup, and you are allowed to restore it yourself. It is 11:00 a.m. Write a message of two to four sentences to Tom, the customer's project manager.

Write your answer in your own words.

