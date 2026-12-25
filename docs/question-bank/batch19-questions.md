# Question bank — batch 19 (CL-0451 to CL-0475): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0451 · Cloud Computing · First Well-Architected review steps · ranking · difficulty 2

You are a consultant at a customer. The customer's platform team will review its production order-processing workload with the AWS Well-Architected Tool for the first time. The team wants a saved record of the workload's starting state, so that it can show progress later. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Save a second milestone after the changes are made, to measure progress against the first one.
- B. Define the workload in the tool and choose the AWS Well-Architected Framework lens.
- C. Open the improvement plan, which lists high risk issues first, and change the workload to fix them.
- D. Save a first milestone once all of the questions have been answered.
- E. Answer the review questions by choosing the best practices that the team already follows.

## CL-0452 · Information Security · Getting AWS's own audit report · single · difficulty 1

You are a consultant at a customer. The customer's external auditor asks for AWS's own SOC report, to see how AWS runs the data centers that host the customer's workload. The customer's security administrator has administrator access in the customer's AWS account. The customer wants the quickest correct way to get the report, and wants to share it only in the way the report's terms allow. Which action is best?

Choose one:

- A. Download the report from AWS Artifact after accepting its terms, and share it with the auditor through a secure sharing service.
- B. Open an AWS Support case that asks AWS to send the report by email, because customers cannot download AWS reports themselves.
- C. Deploy an AWS Config conformance pack for SOC in the account, because the pack produces AWS's own report on its data centers.
- D. Post a copy of the report on the customer's public website, so that the auditor and the customer's clients can download it.

## CL-0453 · Cloud Computing · Which Well-Architected pillar · single · difficulty 2

You are a consultant at a customer. During a Well-Architected review you find that nobody on the customer's team can see how the workload behaves in production, because there are no dashboards or other views of it, and that the team never reviews incidents afterward to improve its procedures. The workload met its availability target for a year, access to its data is well controlled, and its resources match demand. Which pillar of the AWS Well-Architected Framework does this finding belong to?

Choose one:

- A. Reliability
- B. Security
- C. Operational excellence
- D. Performance efficiency

## CL-0454 · Cloud Computing · Intermittent 502 from the load balancer · rating · difficulty 2

You are a consultant at a customer. The customer's web application runs on EC2 servers behind an Application Load Balancer. About 1 request in 200 fails with HTTP 502. The load balancer idle timeout is 60 seconds. The web server software on the targets closes idle connections after 5 seconds, which is its keep-alive setting. Targets pass their health checks, and the failures are spread across all targets. The customer's on-call engineer has approved changes to the load balancer or to the servers.

**Action:** Increase the load balancer idle timeout from 60 seconds to 300 seconds.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0455 · Information Security · Proving log files were not changed · ranking · difficulty 2

You are a consultant at a customer. An auditor will ask, after the next three months end, for proof that the CloudTrail log files of those three months were not changed after CloudTrail delivered them. The auditor needs every log file of the three months to be covered. The customer's trail today does not have log file integrity validation. A security engineer will run the check from a role that can read the trail's Amazon S3 bucket, and the log files will stay in the bucket where CloudTrail delivered them. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Give the auditor the command output, which shows how many digest files and log files are valid and which are not.
- B. Run the validate-logs command with the trail's ARN and the start time of the three-month period.
- C. Let the trail run through the three months, while CloudTrail delivers log files and hourly digest files to the bucket.
- D. Update the trail so that it delivers to the bucket with log file integrity validation turned on.

## CL-0456 · Cloud Computing · Disaster recovery strategy fit · ranking · difficulty 3

You are a consultant at a customer. The customer runs an invoicing application for its clients in one AWS Region. If that Region fails, the business requires service back within 5 minutes (recovery time objective) and no more than a few seconds of lost data (recovery point objective). A total of 5 minutes or less counts as meeting the target, and no extra margin is required. The warm standby, the pilot light and the multi-site designs replicate data with a lag of a few seconds. The finance director accepts a higher cost if that is the only way to meet these two targets, but does not want to pay for more than the targets need. The customer's engineers have tested each strategy. The warm standby copy scales to full capacity in about 2 minutes, and detecting the failure and switching traffic takes about 2 more minutes. Switching on and scaling out the pilot light servers takes about 20 minutes. Redeploying and restoring from backups takes several hours. Rank these four disaster recovery strategies, built in a second Region, from best fit to worst fit.

Rank from first/best to last/worst:

- A. Pilot light: data is replicated, and the application servers are loaded but switched off until a disaster is declared.
- B. Warm standby: a scaled-down but fully working copy of production runs all the time in the second Region.
- C. Backup and restore: backups are copied to the second Region, and infrastructure and code are redeployed after a disaster.
- D. Multi-site active/active: the full workload serves traffic from both Regions at the same time.

## CL-0457 · Technical Communication · Feedback on a runbook · short · difficulty 1

You are a senior consultant on a customer project. Priya, a junior consultant on your team, wrote a runbook for the customer's database failover. It is clear and well organized. It has no steps for rolling back if the failover fails, and it does not say who must approve the failover. The customer's operations team will use the runbook in a drill on Thursday, and today is Monday. Write a message of two to four sentences to Priya in the team chat that gives her this feedback.

Write your answer in your own words.

## CL-0458 · Cloud Computing · EC2 system status check failure · single · difficulty 2

You are a consultant at a customer. An Amazon EC2 instance that runs an internal file-processing service is not reachable. The console shows that its system status check has been failing for 20 minutes. The instance is backed by Amazon EBS, and all its data is on EBS volumes. The customer's operations lead has approved any action on this instance and wants the service back without waiting for AWS to fix the problem. What is the best action?

Choose one:

- A. Stop the instance and start it again, which in most cases moves the instance to a new host.
- B. Reboot the instance from inside the operating system, because system status check failures come from the operating system.
- C. Terminate the instance, because an EBS-backed instance cannot be recovered after a failed system status check.
- D. Edit the instance's security group, because system status checks fail when the application port is closed.

## CL-0459 · Information Security · Tamper-proof retention of records · ranking · difficulty 2

You are a consultant at a customer in financial services. Regulations require the customer to keep trade records in Amazon S3 for 7 years, so that no user can delete or change them during that time, including the root user of the AWS account. The bucket will have S3 Versioning turned on. Rank these three configurations from best fit to worst fit for this requirement. If a configuration cannot meet the requirement fully, rank it by how much protection against deletion and change it still gives.

Rank from first/best to last/worst:

- A. S3 Object Lock in governance mode with a 7-year retention period, with the bypass permission given only to the security team.
- B. No S3 Object Lock, and a bucket policy that denies all delete requests on the bucket. Account administrators can edit the policy.
- C. S3 Object Lock in compliance mode with a 7-year retention period on the stored records.

## CL-0460 · Cloud Computing · DynamoDB hot partition steps · ranking · difficulty 3

You are a consultant at a customer. The customer's ticketing application stores seat data in an Amazon DynamoDB table whose partition key is the event ID. When one very popular event goes on sale, reads for that event fail with throttling errors, while reads for all other events succeed. The application shows seat availability and can accept slightly stale data for that display. The team will not look for hot keys before it has confirmed the throttling reason, and it wants quick relief first and the lasting fix after that. Rank these five actions in the order the team should do them, first to last.

Rank from first/best to last/worst:

- A. Switch the availability display reads from strongly consistent reads to eventually consistent reads.
- B. Read the throttling exception to confirm that the reason is KeyRangeThroughputExceeded, which points to a hot partition.
- C. After the changes are released, check that the throttling has stopped during the next sale.
- D. Use CloudWatch Contributor Insights to find which partition key values are hot.
- E. Improve the partition key design so that the data of one popular event is spread across more partition key values, as the lasting fix.

## CL-0461 · Workstyles · Cutting test time to save fees · rating · difficulty 2

You are a consultant at a customer. Marcus, the customer's project manager, asks you to cut the test phase of a payment-processing change from five days to two days to save fees. The change affects how refunds are calculated. You cannot test everything in two days, and the contract lets you decide which tests to run.

**Action:** You agree to two days. You keep the refund-calculation tests and drop the browser-compatibility tests. You send Marcus a message that lists the dropped tests and says the refund tests stay. You do not say what could go wrong without the dropped tests, and you do not offer a three-day option.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0462 · Cloud Computing · Instances replaced in a loop · rating · difficulty 2

You are a consultant at a customer. The customer's Auto Scaling group has Elastic Load Balancing health checks turned on. After launch, the application needs about 5 minutes (300 seconds) before it passes the load balancer health check. The health check grace period is set to 120 seconds. New instances are marked unhealthy and replaced every few minutes, so the group never reaches its desired capacity. The on-call engineer has approved changes to the group.

**Action:** Set the health check grace period of the group to 420 seconds, so that new instances have time to start and pass health checks before Auto Scaling can replace them.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0463 · Information Security · Compliance framework checks for a new account · single · difficulty 3

You are a consultant at a customer. The customer is creating new AWS accounts in a new AWS Organizations organization in December 2026, and has never used AWS Audit Manager in any account. It wants an automated, continuous check of its resources against the PCI DSS v4.0 framework in all accounts, for its next audit. The customer's cloud lead expects to use AWS Audit Manager and asks you to confirm. The compliance lead adds that the audit also covers controls that checks on resources cannot show. Which recommendation is best?

Choose one:

- A. Set up AWS Audit Manager for the new organization, because it can run a PCI DSS v4.0 assessment across all of the accounts and collect evidence from several data sources.
- B. Download the PCI DSS v4.0 conformance pack from AWS Artifact, because Artifact holds AWS's framework checks for customer accounts.
- C. Turn on AWS Config recording, deploy the PCI DSS v4.0 conformance pack across the organization, and gather other evidence separately.
- D. Use CloudTrail event history in each account to compare every resource with PCI DSS v4.0, because it records the state of each resource.

## CL-0464 · Cloud Computing · Limiting Lambda concurrency from SQS · ranking · difficulty 3

You are a consultant at a customer. An AWS Lambda function reads messages from an Amazon SQS queue and writes each message to a relational database that allows at most 20 connections at the same time. Each running copy of the function uses one database connection. A backlog of 40,000 messages makes Lambda start many copies of the function, and the database refuses connections. Rank these three changes from best to worst.

Rank from first/best to last/worst:

- A. Set the function's reserved concurrency to 20 and leave the event source mapping without a maximum concurrency.
- B. Leave the concurrency settings as they are, and rely on retries to get the messages through.
- C. Set a maximum concurrency of 20 on the SQS event source mapping, and keep the function's reserved concurrency at 20 or higher.

## CL-0465 · Cloud Computing · Finding which network component blocks a path · single · difficulty 2

You are a consultant at a customer. In one AWS Region, an application server in one subnet cannot connect to a PostgreSQL database on TCP port 5432 in another subnet of the same VPC. Both have IPv4 addresses. The engineers have checked the security groups and found nothing wrong. The database is in production, and the customer does not want any test traffic sent to it. What is the best way to find which component blocks the connection?

Choose one:

- A. Reboot the application server and then the database server, one after the other, and test the connection again each time.
- B. Open port 5432 to all addresses in the database security group for an hour, and remove the rule once a test connection works.
- C. Turn on traffic mirroring for the database network interface and read the mirrored packets to see where connections are dropped.
- D. Run a Reachability Analyzer analysis from the server's network interface to the database's on TCP port 5432, and read which component blocks the path.

## CL-0466 · Information Security · Audit evidence beyond event history · rating · difficulty 2

You are a consultant at a customer. An auditor asks for the record of every IAM policy change in one AWS account over the last 12 months. The customer has no CloudTrail trail in that account, so only the default CloudTrail event history is available. The customer's security lead has approved you to create a trail and to write to the auditor on the customer's behalf.

**Action:** Create a multi-Region trail that delivers management events to an S3 bucket with log file integrity validation turned on. Export the event history that is available today. Tell the auditor in writing that CloudTrail cannot supply the changes older than 90 days, and give the date the trail started.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0467 · Cloud Computing · Rightsizing EC2 with Compute Optimizer · ranking · difficulty 2

You are a consultant at a customer. The customer runs 60 Amazon EC2 instances that have been running for months and that send metrics to Amazon CloudWatch. The customer wants a lower compute bill without hurting users. The customer has never used AWS Compute Optimizer. The operations lead allows production changes only in an approved change window, and only after a test in a staging environment. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Review the findings and the recommended instance types for the instances shown as over-provisioned.
- B. Change the production instances to the new instance type during the approved change window.
- C. Opt in to AWS Compute Optimizer for the account.
- D. Compare cost and performance after the change, and decide whether to continue with other instances.
- E. Run the application on the recommended smaller instance type in staging under a realistic load.

## CL-0468 · Information Security · Quarterly IAM credential review · ranking · difficulty 2

You are a consultant at a customer. The customer's auditor requires a quarterly review of IAM users and their credentials. The customer wants to find users whose passwords or access keys have not been used for a long time, or who have no MFA device turned on. The security lead has approved the review and allows deactivation of credentials, but wants no credential deleted until its owner has confirmed. Listed users who only lack an MFA device are followed up with their owners and are not deactivated. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Deactivate the unused credentials of the listed users whose last accessed review shows no recent use.
- B. Generate and download the IAM credential report, which lists each user's credentials and when they were last used.
- C. List the users whose credentials were last used long ago, or whose MFA is not active, from the report.
- D. Delete the deactivated credentials after each owner confirms that they are no longer needed.
- E. Review the last accessed information of each listed user, to confirm the user is not still using services.

## CL-0469 · Cloud Computing · Duplicate processing from SQS and Lambda · rating · difficulty 2

You are a consultant at a customer. A Lambda function with a timeout of 30 seconds processes messages from an Amazon SQS queue. The queue's visibility timeout is 30 seconds, and its redrive policy sends a message to the dead-letter queue after 1 receive. When a batch fails or is throttled, messages become visible again while the function is still working, some messages are processed twice, and healthy messages end up in the dead-letter queue. The customer's developer has approved changes to the queue, the event source mapping and the function code.

**Action:** Set the queue's visibility timeout to 180 seconds, which is six times the function timeout. Set maxReceiveCount on the redrive policy to 5. Turn on partial batch responses, so that only the failed messages return to the queue.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0470 · Technical Communication · Feedback after an outage update · short · difficulty 2

You are a senior consultant on a customer project. On Saturday your teammate Omar, a cloud engineer, handled a production outage. He found the cause, a full disk on one server, within 20 minutes. His status updates in the project channel were full of command names and internal server labels, and Elena, the customer's operations manager, wrote that she could not tell whether the service was back. Write a message of three to four sentences to Omar in a private chat that gives him this feedback.

Write your answer in your own words.

## CL-0471 · Cloud Computing · 504 errors after a network ACL change · single · difficulty 2

You are a consultant at a customer. The customer moved its web servers, which sit behind an Application Load Balancer, into new private subnets that use a custom network ACL. Since the move, many requests get HTTP 504. The security groups of the load balancer and the targets allow the traffic. The network ACL of the target subnets allows inbound traffic from the load balancer on the application port 8080, but its outbound rules allow only TCP port 443. The targets receive the requests and answer them. Which change is best?

Choose one:

- A. Raise the load balancer idle timeout, because the targets need more time to answer.
- B. Allow outbound traffic from the target subnets to the load balancer subnets on ports 1024 to 65535.
- C. Raise the web server keep-alive time above the load balancer idle timeout, to stop connections closing early.
- D. Register more targets in the target group, so that the load balancer can find one that answers.

## CL-0472 · Information Security · Strength of audit evidence over time · ranking · difficulty 3

You are a consultant at a customer. An auditor asks for evidence that the default encryption of every Amazon S3 bucket in one account used the customer's AWS KMS key at all times during the last 12 months. AWS Config has recorded all S3 buckets in that account for the last 14 months, and an AWS Config conformance pack that includes the s3-default-encryption-kms rule has been active for the same time. The auditor rates evidence that covers the whole period above evidence that shows only today's state, rates system-generated records above manual captures, and rates written statements lowest. Rank these four pieces of evidence from strongest to weakest for the auditor's question.

Rank from first/best to last/worst:

- A. A screenshot of the S3 console taken today for each bucket, which shows that default encryption uses the KMS key.
- B. A written statement from the cloud team lead that default encryption has always used the KMS key.
- C. The conformance pack's compliance timeline for each bucket, plus each bucket's configuration history exported with the get-resource-config-history command.
- D. An export of the current configuration of all buckets, made with an AWS Config advanced query.

## CL-0473 · Cloud Computing · After a Well-Architected review · ranking · difficulty 2

You are a consultant at a customer. You will run a Well-Architected Framework review of the customer's main workload and then help the customer act on the results, following the steps that AWS recommends for the period after a review. Rank these five actions in the order they should happen, first to last.

Rank from first/best to last/worst:

- A. Begin the improvement plan, with mitigations for each priority high risk issue, over a period of 90 or 180 days.
- B. Send a recap email with the improvement plan, the attendees, the key findings and the timeline for next steps.
- C. Set up regular follow-up meetings on the improvement plan, and run follow-up reviews.
- D. Hold the review and capture the risks as high risk issues and medium risk issues.
- E. Hold a meeting with the responsible teams to prioritize the high risk issues by effort and by impact.

## CL-0474 · Cloud Computing · Disaster recovery strategy that is too strong · rating · difficulty 2

You are a consultant at a customer. An internal reporting tool is used on weekdays by 30 analysts. Management accepts a recovery time of up to 24 hours and a loss of up to 12 hours of data if the Region fails. The customer wants the lowest cost that meets these two targets.

**Action:** Set up warm standby in a second Region: a scaled-down but fully working copy of the tool that runs all the time.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0475 · Workstyles · Quality checks on a one-time script · single · difficulty 2

You are a consultant at a customer. You wrote a script that copies 2 million customer records between two databases. It will run once, on a weekend, and the fixed fee leaves about one day for checks. A full automated test suite and a formal code review would take about four days and would add cost the customer has not approved. A wrong copy would be hard to undo after the weekend. Which action is best?

Choose one:

- A. Build the full test suite and hold the formal review before the weekend, and send the customer a bill for the four extra days afterward.
- B. Check record counts and a sample of records, rehearse the rollback, and send the customer a list of the checks you did not do.
- C. Run the script as it is, because it is used only once, and say nothing to the customer about the checks you skipped to stay within the fee.
- D. Stop all work and ask the customer for a larger budget before you run any check on the script at all, then wait for the answer.

