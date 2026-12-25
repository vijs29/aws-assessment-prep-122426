# Question bank — batch 10 (CL-0226 to CL-0250): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0226 · Cloud Computing · Recovery time of DR strategies · ranking · difficulty 1

You are a consultant at a customer. The customer's board asks how the four standard AWS disaster recovery strategies differ in how fast a workload usually recovers in another Region. No workload has been chosen yet. Rank these four strategies from the shortest typical recovery time (RTO) to the longest.

Rank from first/best to last/worst:

- A. Backup and restore in the other Region.
- B. Warm standby in the other Region.
- C. Multi-Region active/active.
- D. Pilot light in the other Region.

## CL-0227 · Information Security · ECS task roles and metadata access · ranking · difficulty 2

You are a security consultant at a customer. The customer runs 30 services as Amazon ECS tasks on Amazon EC2 container instances, in awsvpc network mode. One service reads and writes one Amazon S3 bucket. The customer wants this access to follow least privilege and wants to limit what a compromised container can reach. Rank these four ways to give the service its S3 access from most secure to least secure.

Rank from first/best to last/worst:

- A. Put the S3 permissions of all 30 services on the container instance role, and let containers read the instance credentials from the EC2 instance metadata service.
- B. Give the service its own task role with only the S3 actions and the bucket it needs, and block container access to the EC2 instance metadata service.
- C. Create an IAM user with long-lived access keys and store the keys as plain-text environment variables in the task definition.
- D. Give all 30 services one shared task role that holds the combined S3 permissions of every service.

## CL-0228 · Cloud Computing · Recognizing pilot light · single · difficulty 1

You are a consultant at a customer. The customer's order system runs in Region A. In Region B the database is replicated all the time, and the core network, load balancer and security settings are already deployed. No application servers exist in Region B until they are needed. In a disaster the team promotes the database replica, starts the application servers from templates, and then redirects users. Which option names this disaster recovery strategy and describes it correctly?

Choose one:

- A. Backup and restore: Region B holds only backups, and the data stores and the servers are rebuilt from them and from templates during recovery.
- B. Pilot light: data is replicated and core infrastructure is deployed, but the servers are off, so Region B cannot serve requests until they start.
- C. Warm standby: a scaled-down but fully working copy of the whole system runs in Region B and can serve a reduced load at once.
- D. Multi-Region active/active: both Regions serve users at all times, so there is no failover step and no promotion of a replica.

## CL-0229 · Cloud Computing · Pilot light failover order · ranking · difficulty 2

You are a consultant at a customer. The customer uses a pilot light design: its database is replicated to Region B, and the application servers in Region B are off. Region A has failed. The application servers need a writable database before they pass their start-up health check. Users must not be sent to Region B until it has been tested and shown to work. The steps must be finished in order. Rank these five steps in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Redirect user traffic to Region B.
- B. Start the application servers in Region B and point them at the promoted database.
- C. Run test requests against Region B to confirm the application works.
- D. Promote the database replica in Region B to a writable primary.
- E. Decide and record that the disaster is declared and failover is approved.

## CL-0230 · Cloud Computing · Matching strategy to RTO and RPO · rating · difficulty 2

You are a consultant at a customer. The customer's online ordering system must recover within 15 minutes after the loss of its whole AWS Region, and it may lose at most one minute of orders. An engineer proposes the plan below.

**Action:** Use AWS Backup to copy a daily backup of the database and the servers to a second Region. If the first Region fails, restore the backups in the second Region and redeploy the servers from templates.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0231 · Cloud Computing · Aurora planned Region move · single · difficulty 2

You are a consultant at a customer. The customer runs an Amazon Aurora global database with its primary cluster in Region A and a secondary cluster in Region B. Next Saturday the customer will move the primary role to Region B for planned work in Region A. Both Regions are healthy, and the engine versions support all Aurora global database operations. No committed transaction may be lost, and a short pause in writes is accepted. Which operation should the team use?

Choose one:

- A. Run a managed failover, the same operation used for an unplanned outage in Region A, which does not wait for the secondary cluster to synchronize.
- B. Run a manual failover by detaching the secondary cluster in Region B and promoting it on Saturday, which stops replication from the primary.
- C. Run a switchover, which synchronizes the secondary cluster with the primary before changing roles.
- D. Restore a snapshot of the primary cluster in Region B and point the application at the restored copy, which holds data only as of the snapshot.

## CL-0232 · Cloud Computing · Control plane dependence in failover · ranking · difficulty 3

You are a consultant at a customer. The customer wants its Region failover to depend as little as possible on control plane operations, because control planes are designed for lower availability than data planes. For this question, count only these three kinds of control plane operation: changing Auto Scaling capacity, restoring a data store from backup, and changing weighted Amazon Route 53 records. Changing an Application Recovery Controller routing control state through its data plane API does not count. The question is about counting only these three kinds. The hot standby already runs at full size. The warm standby runs below full size and needs one Auto Scaling change to reach full size. Rank these four designs from the fewest control plane operations during failover to the most.

Rank from first/best to last/worst:

- A. Backup and restore: restore the data stores from backups, raise Auto Scaling capacity from zero, and change weighted Route 53 records.
- B. Hot standby: the full capacity already runs in the second Region, and the only failover step is to change routing control states through the Application Recovery Controller data plane.
- C. Pilot light: raise Auto Scaling capacity from zero in the second Region, and change weighted Route 53 records.
- D. Warm standby: raise Auto Scaling capacity in the second Region, then change routing control states through the Application Recovery Controller data plane.

## CL-0233 · Information Security · Database password for a Lambda function · ranking · difficulty 2

You are a security consultant at a customer. A developer needs to give an AWS Lambda function the password for the customer's database. The customer wants as few people and systems as possible to be able to read the password, and wants to be able to change the password without changing the function's code or configuration. Rank these four options from most secure to least secure.

Rank from first/best to last/worst:

- A. Store the password in a Lambda environment variable that uses the default encryption at rest.
- B. Write the password into the function's source code in the code repository.
- C. Store the password in AWS Secrets Manager, let only the function's execution role read that secret, and read it when the function runs.
- D. Store the password in a Lambda environment variable that is encrypted with a customer managed AWS KMS key whose access is limited to the security team and the function owners.

## CL-0234 · Cloud Computing · Route 53 active-passive failover · single · difficulty 2

You are a consultant at a customer. The customer's site is served by an Application Load Balancer in Region A. A standby Application Load Balancer exists in Region B. Region B must receive user traffic only when the Region A load balancer is unhealthy, and the switch must happen without anyone editing DNS. The customer wants Route 53 to use the health of the load balancer targets and does not want separate health checks for them. Which DNS design meets this?

Choose one:

- A. Two failover alias records: Primary for the Region A load balancer and Secondary for the Region B load balancer, with Evaluate Target Health set to Yes.
- B. One simple record that points to the Region A load balancer, which the team changes to the Region B load balancer after staff notice an outage.
- C. Two latency records, one for each Region's load balancer, so that each user is sent to the Region that has the lowest latency for that user.
- D. Two weighted records with a weight of 50 each, one for each Region's load balancer, so that traffic is shared by both Regions in equal parts at all times.

## CL-0235 · Cloud Computing · Protecting backups from account compromise · ranking · difficulty 2

You are a consultant at a customer. The customer is worried that an attacker who gets administrator credentials for the production AWS account could delete its recovery points in AWS Backup. The attacker could later also gain administrator access to other accounts in the customer's AWS organization. No Vault Lock is configured on any of the customer's standard backup vaults. All of the customer's resource types are supported by every option below. Rank these three places for a copy of the recovery points from the best protection against that threat to the worst.

Rank from first/best to last/worst:

- A. A standard backup vault in the production account, with default settings.
- B. A logically air-gapped vault that receives a copy of the recovery points.
- C. A standard backup vault in a separate AWS account in the same organization, filled by cross-account copy.

## CL-0236 · Technical Communication · Email after a self-caused outage · short · difficulty 2

You are a cloud consultant on a customer's delivery team. Yesterday from 14:05 to 14:57 the customer's online booking site was unavailable. A change that your team made to a load balancer setting caused it. About 140 customers could not finish a booking during that time. No completed booking was lost, and customers were asked to try again. Your team reversed the change at 14:57, and the site has worked normally since. From today, a second engineer reviews every change to production settings before it is applied. Hana, the customer's operations director, is not technical and has asked in writing what happened. Write an email of three to five sentences to Hana. State how long the outage lasted.

Write your answer in your own words.

## CL-0237 · Cloud Computing · DynamoDB zero RPO across Regions · single · difficulty 3

You are a consultant at a customer. The customer stores payment instructions in a DynamoDB table in two Regions, Region A and Region B. After a Regional failure, no acknowledged write may be lost, and an application in either Region must be able to read the latest version of any item. The application uses only single-item reads and writes, and the customer accepts higher write latency. A third Region that DynamoDB supports for this purpose is available, but the customer does not want a third copy of the data that it must manage. Which design fits?

Choose one:

- A. A global table in the default mode with replicas in Region A and Region B, which replicates writes asynchronously and resolves conflicts by last writer.
- B. A global table with multi-Region strong consistency, with replicas in Region A and Region B and a witness in the third Region.
- C. Two separate tables, one per Region, where the application writes to both and retries a failed write later.
- D. A table in Region A only, with an on-demand backup copied to Region B every hour.

## CL-0238 · Cloud Computing · Choosing the least costly strategy that meets targets · ranking · difficulty 2

You are a consultant at a customer. The customer has an internal reporting tool. If the AWS Region is lost, the business accepts an RTO of 24 hours and an RPO of 12 hours. The tool is rebuilt from templates, and the budget for disaster recovery is small. Rank these four designs from the best fit for these requirements to the worst.

Rank from first/best to last/worst:

- A. Multi-Region active/active, with the tool running in two Regions at all times.
- B. Warm standby, with a scaled-down copy of the whole tool always running in a second Region.
- C. Pilot light, with the database replicated and core resources deployed in a second Region and the servers off.
- D. Backup and restore, with backups copied to a second Region every 6 hours and the infrastructure redeployed from templates when needed.

## CL-0239 · Information Security · Lambda execution role and resource-based policy · single · difficulty 2

You are a security consultant at a customer. An Amazon S3 bucket must call an AWS Lambda function when a file arrives. The function must then write one item to an Amazon DynamoDB table. The customer wants least privilege. Which permission setup is correct?

Choose one:

- A. Put both permissions in the function's execution role: one that lets only that bucket invoke the function, and one that allows PutItem on that one table only.
- B. Put both permissions in the function's resource-based policy: one that lets only that bucket invoke the function, and one that allows PutItem on that one table only.
- C. Add a resource-based policy on the function that lets only that bucket invoke it, and give the execution role PutItem on that one table only.
- D. Put the permission that lets only that bucket invoke the function in the execution role, and PutItem on that one table only in the resource-based policy.

## CL-0240 · Cloud Computing · S3 Replication Time Control promise · rating · difficulty 2

You are a consultant at a customer. The customer's compliance team wants new documents in an Amazon S3 bucket in Region A to be copied to a bucket in Region B within 15 minutes. You will turn on S3 Replication Time Control on the replication rule. Sam, the customer's compliance manager, asks what he can rely on.

**Action:** Reply: "Hi Sam, once we turn on Replication Time Control, every document will reach Region B within 15 minutes, so you do not need to watch the replication."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0241 · Workstyles · Escalating when the decision maker is silent · rating · difficulty 2

You are a consultant at a customer, working the night shift of a planned migration cutover. The runbook says that Tom, the cutover lead, alone decides whether to continue or roll back. The decision point is 04:00, and it is now 02:30. You see that the copy of the main database is falling behind: the lag grew from 2 minutes to 9 minutes in one hour. The runbook names Elena, the deputy cutover lead, as the contact if Tom does not respond. You have called Tom twice in 20 minutes and got no answer.

**Action:** Call Elena now, as the runbook says. Tell her that the lag grew from 2 to 9 minutes in one hour, that the decision point is 04:00, and that Tom has not answered two calls. Keep trying to reach Tom.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0242 · Cloud Computing · Elastic Disaster Recovery lifecycle · ranking · difficulty 2

You are a consultant at a customer. The customer will protect 12 on-premises servers with AWS Elastic Disaster Recovery and recover them in AWS. The plan covers the whole life of the protection, from set-up through a real disaster to going back to the data center. Rank these five actions in the order they happen, first to last.

Rank from first/best to last/worst:

- A. After the data center is repaired, fail back to it with the Elastic Disaster Recovery Failback Client.
- B. Launch recovery instances from the replicated data after the disaster is declared.
- C. Install the replication agent on the servers and wait until they reach Continuous Data Protection.
- D. Point users to the recovery instances with DNS, for example with Amazon Route 53.
- E. Run the first drill, before any disaster, that launches drill instances to test the recovery, without affecting the source servers.

## CL-0243 · Information Security · Scanning stored container images · ranking · difficulty 1

You are a security consultant at a customer. The customer's Python and Node.js services run from container images stored in Amazon ECR, and images stay in the repositories for months. The customer wants to learn quickly when a newly published vulnerability affects an image that is already stored, in operating system packages and in programming language packages. Rank these three approaches from best fit to worst.

Rank from first/best to last/worst:

- A. Do not scan images, and rely on the version tag of the base image.
- B. Use ECR basic scanning, which scans for operating system vulnerabilities on push.
- C. Use ECR enhanced scanning with Amazon Inspector, with continuous scanning turned on and the re-scan duration set to cover the whole time images are stored.

## CL-0244 · Cloud Computing · Proving restore time to auditors · ranking · difficulty 2

You are a consultant at a customer. Auditors ask the customer to show that its databases and file systems can be restored within the stated recovery time of four hours. The customer has made daily AWS Backup backups for two years and has never restored one. Rank these three kinds of evidence from the strongest proof of the four-hour restore time to the weakest.

Rank from first/best to last/worst:

- A. A monthly report from the backup tool that shows every backup job in the last two years finished successfully, with the size of each backup and the date it was made.
- B. A monthly AWS Backup restore testing plan that restores sample resources and records restore job duration, plus an Audit Manager control that checks restore time against four hours.
- C. A single manual restore of one database that an engineer timed once with a stopwatch, with the result written up in a short note for the auditors.

## CL-0245 · Information Security · Inspector scanning for Lambda functions · rating · difficulty 2

You are a security consultant at a customer. The customer has 40 AWS Lambda functions that use the Python 3.12 runtime. It has two needs. First, find known vulnerabilities in the third-party libraries the functions use. Second, find security flaws in the code its own developers wrote. Amazon Inspector is not yet turned on for Lambda.

**Action:** Activate Amazon Inspector Lambda standard scanning for all 40 functions, and review the findings every week.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0246 · Cloud Computing · Replication and version deletes · single · difficulty 3

You are a consultant at a customer. The customer replicates an S3 bucket in Region A to a bucket in Region B for disaster recovery. Versioning is on in both buckets. The replication rule uses the current replication configuration with a Filter element, and delete marker replication is not turned on. An attacker with stolen credentials sends DELETE requests that name specific object version IDs for 1,000 objects in the Region A bucket. What is the state of those object versions in the Region B bucket?

Choose one:

- A. They are deleted in Region B as well, because replication copies every deletion within minutes.
- B. They are deleted in Region B only if S3 Replication Time Control is also turned on for the rule.
- C. They are replaced in Region B by delete markers, which hide the objects from normal reads.
- D. They stay in Region B, because S3 does not replicate the deletion of a specific object version.

## CL-0247 · Technical Communication · Email about an exposed access key · short · difficulty 2

You are a cloud consultant at a customer. On Monday at 09:10 an engineer found that an access key for the customer's build system had been posted to a public code repository on Sunday at 22:00. The key was deactivated at 09:25 on Monday. The account's activity log shows no use of the key from outside the customer's network between 22:00 and 09:25. The customer's security lead is checking all other keys this week. Priya, the customer's chief executive, is not technical and has written, "Should I be worried?" Write a reply of two to four sentences to Priya.

Write your answer in your own words.

## CL-0248 · Information Security · Lambda code signing · single · difficulty 2

You are a security consultant at a customer. Developer credentials were stolen at another company, and the customer fears the same could happen to it. The customer's AWS Lambda functions are packaged as .zip files. The customer wants these functions to reject any code that was not signed by its build pipeline, even when the deployment request comes from valid developer credentials. Those credentials cannot change code signing settings or use the signing profile. Which setup meets this?

Choose one:

- A. Create a code signing configuration that lists the pipeline's AWS Signer profile as allowed publisher, set it to Enforce, and attach it to the functions.
- B. Create a code signing configuration with the pipeline's signing profile as publisher, but set it to Warn, so that unsigned code is flagged in the logs.
- C. Activate Amazon Inspector Lambda standard scanning on the functions, and review the findings each week.
- D. Encrypt the functions' environment variables with a customer managed AWS KMS key.

## CL-0249 · Cloud Computing · Running a disaster recovery drill · rating · difficulty 2

You are a consultant at a customer. The customer protects 12 on-premises servers with AWS Elastic Disaster Recovery. The servers are replicating, the stated RTO is two hours, and the customer has never tested recovery. The business forbids any interruption of the live servers or of live users during the test.

**Action:** Run a drill. Launch drill instances for all 12 servers from the replicated data in an isolated test subnet, without redirecting any user traffic. Time the work from the moment the drill starts, as if a disaster had just been declared, until the application passes its tests. Compare the time with the two-hour RTO, write every problem and fix into the runbook, and end the drill instances afterwards. Repeat the drill on a fixed schedule.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0250 · Workstyles · Reporting possible data exposure · rating · difficulty 1

You are a consultant at a customer. On Monday morning you notice that a storage bucket that holds customer order records can be read by anyone on the internet. You do not know how long it has been like this. The customer's incident process says to report suspected exposure of customer data to the security lead, Omar, immediately. You are not allowed to change the customer's settings without approval. The customer's weekly status meeting is on Thursday.

**Action:** Write the finding in your notes and bring it up at Thursday's status meeting, so that the whole team can discuss it.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

