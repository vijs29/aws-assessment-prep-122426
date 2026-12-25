# Question bank — batch 19 (CL-0451 to CL-0475): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0451 — B, E, D, C, A

The AWS tutorial defines the workload first, then documents its state by answering the questions, then saves a milestone, then reviews the improvement plan and makes improvements. AWS says a milestone records the state of a workload at a point in time, that you save one after you first complete all the questions, and that you save more milestones as you change the workload to measure progress. The improvement plan lists high risk issues before medium risk issues. The second milestone can only measure progress after the changes exist.

Sources:
- Tutorial: Document an AWS Well-Architected Tool workload: https://docs.aws.amazon.com/wellarchitected/latest/userguide/tutorial.html
- Milestones - AWS Well-Architected Tool: https://docs.aws.amazon.com/wellarchitected/latest/userguide/milestones.html

## CL-0452 — A

AWS says AWS Artifact is a self-service portal that gives customers on-demand access to AWS compliance reports, including SOC reports, and that all AWS accounts have access. A root user or an administrator IAM user can download reports after accepting the Artifact terms. AWS says you can give reports to auditors or regulators as evidence, and suggests separate IAM credentials for each auditor, limited to the reports the audit needs. AWS also says each report has a unique watermark, that reports marked confidential may be shared only within your company, with your regulators and with your auditors, and that you should use a secure sharing service and not email them or post them online. So posting one publicly is wrong. A conformance pack checks the customer's own resources and does not produce AWS's report.

Sources:
- AWS Artifact FAQs: https://aws.amazon.com/artifact/faq
- Downloading reports in AWS Artifact: https://docs.aws.amazon.com/artifact/latest/ug/downloading-documents.html

## CL-0453 — C

AWS defines operational excellence as the ability to support development and run workloads effectively, gain insight into their operations, and continuously improve supporting processes and procedures. The finding is about missing insight into operations and no routine to improve procedures. AWS defines reliability as performing the intended function correctly and consistently, security as protecting data, systems and assets, and performance efficiency as using computing resources efficiently as demand changes. The stem rules out each of those: availability is met, data access is controlled, and resources match demand.

Sources:
- Definitions - AWS Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html

## CL-0454 — 1 (accepted: 1 to 2)

AWS lists this cause of HTTP 502: the target closed the connection while the load balancer had an outstanding request, and says to check whether the keep-alive duration of the target is shorter than the idle timeout of the load balancer. Here it is: 5 seconds against 60 seconds. Raising the idle timeout to 300 seconds makes the gap larger, so more requests meet a closed connection. The fix that follows from the AWS statement is to make the target's keep-alive longer than the load balancer idle timeout. That conclusion is judgment, not a sentence on the AWS page.

Sources:
- Troubleshoot your Application Load Balancers: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html

## CL-0455 — D, C, B, A

AWS says that when you turn on log file integrity validation, CloudTrail creates a hash for every log file that it delivers and, every hour, delivers a digest file that references the log files for the last hour and contains a hash of each. The digest files that cover the three months therefore exist only if validation is turned on before the period starts, so that step comes first (this is reasoning from AWS's description, not a sentence on the page). The validate-logs command needs the trail ARN and a start time, checks the log files that the digest files reference, and reports files that are valid or INVALID. AWS says the command validates files in the location where CloudTrail delivered them, so the files must stay there. The output can only be handed over after it has been produced. Running the command after the period ends follows from the auditor's request in the stem.

Sources:
- Validating CloudTrail log file integrity: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html
- Validating CloudTrail log file integrity with the AWS CLI: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-cli.html

## CL-0456 — B, D, A, C

Firm part of the order: B is best because it meets both targets (about 4 minutes in total) at lower cost than D. D meets both targets but costs more than needed. A and C miss the 5-minute target, and C misses it by the most.

AWS lists the strategies in increasing order of cost and complexity and decreasing recovery time and recovery point: backup and restore (recovery point in hours, recovery time of 24 hours or less), pilot light (minutes, tens of minutes), warm standby (seconds, minutes), and multi-Region active-active (near zero, potentially zero). AWS says to avoid a strategy that is more stringent than needed, because it adds cost. With the tested times in the stem (about 2 minutes to scale up plus about 2 minutes to switch), warm standby meets 5 minutes, and its recovery point is seconds, so it is cheaper than active-active and still fits. Active-active also meets the targets but is the most complex and costly. Pilot light needs extra action before it can serve requests, and the stem's tested time of about 20 minutes misses 5 minutes. Backup and restore misses it by hours. Putting a strategy that meets the targets above one that misses them is judgment based on the stem's statement that cost may rise to meet the targets.

Sources:
- REL13-BP02 Use defined recovery strategies to meet the recovery objectives: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html
- Disaster recovery options in the cloud: https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html

## CL-0457 — model reply below

Model reply: Hi Priya, the runbook is clear and well organized, and the numbered steps will be easy for the operations team to follow in the drill. Two things are missing: steps for rolling back if the failover fails, and the name of the person who approves the failover, which you can ask the customer's operations lead for. Without them, the team could be stuck in the middle of the drill on Thursday. Could you add both by Wednesday noon? I am happy to review it with you on Tuesday afternoon.

A good reply includes:
- Names a specific strength of the runbook, not general praise
- Names both gaps: no rollback steps and no named approver
- Explains why they matter, which is the Thursday drill
- Asks for a specific change by a specific time and offers help, for example to find the approver or to review the runbook together, without rewriting it for her
- Uses a respectful tone and does not blame Priya

This is a judgment question with no AWS source. Good written feedback to a teammate names one specific strength, states the gaps as facts, gives the reason they matter, asks for a clear action by a date, and offers help. It avoids blame and avoids general words such as 'sloppy' or 'good job'.

Sources: none (judgment question)

## CL-0458 — A

AWS says system status checks monitor the AWS systems on which the instance runs and detect problems that need AWS involvement to repair. When one fails, you can wait for AWS to fix it or resolve it yourself, and for an EBS-backed instance you can stop and start it, which in most cases migrates the instance to a new host. Rebooting is the kind of action AWS gives for instance status check failures, which are the customer's to fix, not for system status check failures. Terminating and replacing is the option AWS gives for instance-store instances, and it loses their data. Security groups are not part of the system status check.

Sources:
- Status checks for Amazon EC2 instances: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html

## CL-0459 — C, A, B

AWS says that in compliance mode a protected object version cannot be overwritten or deleted by any user, including the root user, and that its retention mode cannot be changed and its retention period cannot be shortened. In governance mode, users with special permission (s3:BypassGovernanceRetention) can still change or delete the object, so a permitted user could break the requirement. AWS also says Object Lock works only in buckets with S3 Versioning turned on, and that it has been assessed by Cohasset Associates for SEC 17a-4, CFTC and FINRA environments. Only C meets the requirement. A still protects each object version from overwrite and deletion for 7 years, except for the few users who hold the bypass permission. B gives the least protection: it is not a retention lock, it does not stop overwrites, and any administrator who can edit the policy can remove the deny rule. The comparison of A and B is judgment, not an AWS statement on the Object Lock page.

Sources:
- Locking objects with Object Lock - Amazon S3: https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html

## CL-0460 — B, D, A, E, C

Firm part of the order: B comes before D, D before E, and E before C. A before E follows from the stem's wish for quick relief first and the lasting fix after.

AWS says that when individual partitions exceed their throughput limits, DynamoDB returns a KeyRangeThroughputExceeded throttling reason, and its first diagnosis step is to identify the throttling reason. AWS then lists enabling Contributor Insights to find which keys are hot, and the read mitigations in this order: switch to eventually consistent reads, which consume half the read capacity units and can immediately double the effective read capacity, and improve the partition key design as the long-term fix. Confirming the cause comes before finding the hot keys, and the redesign needs the hot keys. The stem asks for quick relief first, so the read change comes before the redesign, and the final check comes after the change. The stem's wish for quick relief first and the position of the final check are judgment, not AWS statements.

Sources:
- Key range throughput exceeded (hot partitions) - Amazon DynamoDB: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/throttling-key-range-limit-exceeded-mitigation.html

## CL-0461 — 3 (accepted: 2 to 4)

You protect the part of the change with the most money at risk and you tell the customer what was dropped, so there is no hidden cut in quality. It is not a 4 or 5 because you do not tell Marcus the risk of the dropped tests, you offer no option such as a three-day plan, and you do not ask Marcus to accept the risk. A strong reply states the trade-off in plain words and lets the customer choose. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0462 — 4 (accepted: 3 to 5)

AWS describes the health check grace period as the minimum time a new instance stays in service before Auto Scaling can terminate it for failing a health check, and says its purpose is to stop Auto Scaling from acting on load balancer failures while an instance is still initializing. With a start time of about 300 seconds, 420 seconds leaves margin. AWS also says that a grace period that is too high reduces the effectiveness of health checks, and strongly recommends setting a default instance warmup as well. The action does not mention warmup, so it is not a 5. The 420-second margin choice is judgment.

Sources:
- Set the health check grace period for an Auto Scaling group: https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-check-grace-period.html

## CL-0463 — C

AWS says Audit Manager is no longer open to new customers: from April 30, 2026 customers cannot set it up in new accounts or for new organizations, and AWS suggests Conformance Packs in AWS Config instead. This question depends on the service status in December 2026 and should be rechecked if AWS changes Audit Manager availability again. AWS's mapping lists a conformance pack template for PCI DSS v4.0. AWS says AWS Config recording must be turned on before a conformance pack is deployed, and that conformance packs can be deployed across an organization. AWS also says a pack holds only the technical controls that can be evaluated as Config rules, and that no Config rule verifies things such as documented security policies, so other evidence is still needed. AWS Artifact holds AWS's own reports and agreements, and CloudTrail event history records API activity, not resource state.

Sources:
- AWS Audit Manager availability change: https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html
- Services in Maintenance - AWS General Reference: https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html
- Conformance Packs for AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html
- Prerequisite for Conformance Packs for AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/cpack-prerequisites.html
- Managing Conformance Packs Across all Accounts in Your Organization: https://docs.aws.amazon.com/config/latest/developerguide/conformance-pack-organization-apis.html
- AWS Artifact FAQs: https://aws.amazon.com/artifact/faq
- Working with CloudTrail event history: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html

## CL-0464 — C, A, B

AWS says the maximum concurrency setting limits the number of concurrent instances of the function that an SQS event source can invoke, and that reserved concurrency should be at least the total maximum concurrency of the SQS event sources on the function. The AWS Compute Blog says maximum concurrency helps prevent overwhelming downstream systems and avoids messages returning to the queue because functions were throttled. With reserved concurrency alone, the blog says that once the function hits that limit, messages go back to the queue or to a dead-letter queue, so the cap on the database is kept but messages are throttled. The Lambda page says an event source mapping can process up to 1,250 invocations at the same time, so unchanged settings can overwhelm a 20-connection database.

Sources:
- Configuring scaling behavior for SQS event source mappings - AWS Lambda: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
- AWS Compute Blog: Introducing maximum concurrency of AWS Lambda functions when using Amazon SQS as an event source: https://aws.amazon.com/blogs/compute/introducing-maximum-concurrency-of-aws-lambda-functions-when-using-amazon-sqs-as-an-event-source

## CL-0465 — D

AWS says Reachability Analyzer analyzes the path between a source and a destination by building a model of the network configuration, and that it does not send packets or analyze the data plane. If the path is not reachable, it shows the component or components that block the path. It requires the source and destination to be in the same Region and supports only resources with an IPv4 address, which the stem states. It does not consider the health of the targets. Rebooting does not locate a network block, and opening the port to all addresses is a security risk that may not fix a network ACL or route problem. Traffic mirroring needs traffic and adds work. That comparison is judgment.

Sources:
- How Reachability Analyzer works: https://docs.aws.amazon.com/vpc/latest/reachability/how-reachability-analyzer-works.html

## CL-0466 — 4 (accepted: 3 to 5)

AWS says event history is a record of the past 90 days of management events in a Region and cannot be extended, and recommends creating a trail or an event data store for an ongoing record. AWS says log file integrity validation makes it computationally infeasible to modify or delete log files without detection. AWS recommends a multi-Region trail because it captures activity in all enabled Regions. The action uses those facts and tells the auditor the limit and the trail start date, so it does not hide the gap. It is not a 5 because it does not offer other evidence for the older nine months, such as AWS Config history if recording was on, or change tickets. That last point is judgment, not an AWS statement.

Sources:
- Working with CloudTrail event history: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html
- Validating CloudTrail log file integrity: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html
- How CloudTrail works: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/how-cloudtrail-works.html

## CL-0467 — C, A, E, B, D

Firm part of the order: C comes before A, because AWS says Compute Optimizer produces no recommendations until you opt in. The order of the later steps follows the operations lead's rules in the stem.

AWS says Compute Optimizer does not analyze resources or generate recommendations until you opt in, and that after opt-in it looks at the specifications of the resources and at their CloudWatch use metrics for the last 14 days. The instances have run for months, so the metrics exist, and no waiting step is needed. The recommendations must be read before they can be tested. The stem says production changes need a staging test first and an approved window, so staging comes before production. Comparing results is last because it needs the change. These later orderings follow the stem's rules and are judgment, not AWS statements.

Sources:
- What is AWS Compute Optimizer?: https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html

## CL-0468 — B, C, E, A, D

AWS says a credential report lists the users in the account and the status of their credentials, including passwords, access keys and MFA devices, and can be generated as often as once every four hours. AWS says to review a user's recent service-level activity (last accessed information) before removing the user, so that you do not remove access from someone who is still using it. AWS says deactivation keeps credentials for later use, while deleted users and access keys cannot be restored. The stem requires owner confirmation before deletion, so deletion is last.

Sources:
- Generate credential reports for your AWS account: https://docs.aws.amazon.com/IAM/latest/UserGuide/credential-reports.html
- Remove or deactivate an IAM user: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_remove.html

## CL-0469 — 5 (accepted: 4 to 5)

AWS says to set the source queue's visibility timeout to at least six times the function timeout, so that Lambda can retry if the function is throttled, and that messages can become visible again and be processed more than once if the function runs longer than the visibility timeout. AWS recommends a maxReceiveCount of at least 5 on the source queue's redrive policy. AWS says that by default an error returns all messages of the batch to the queue, and that partial batch responses return only the failed messages. The action applies all three statements to the stated numbers.

Sources:
- Creating and configuring an Amazon SQS event source mapping - AWS Lambda: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
- Amazon SQS visibility timeout: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html

## CL-0470 — model reply below

Model reply: Hi Omar, thank you for handling Saturday's outage: finding the full disk within 20 minutes kept the outage short. One thing to change next time: your updates used command names and server labels, and Elena told us she could not tell whether the service was back. For the next incident, please start each update with one plain sentence on what is affected and whether it works now, then the next update time, and keep the technical details below that. If it helps, I can send you the update template I use.

A good reply includes:
- Gives specific praise: found the cause in 20 minutes
- Names the specific problem: commands and server labels, and Elena could not tell if the service was back
- Gives a concrete way to do it next time, such as plain status first and the next update time
- Offers help or an example
- Keeps a respectful tone and does not blame Omar

This is a judgment question with no AWS source. Good feedback starts with specific, true praise, describes the effect on the reader (Elena could not tell the service state), says what to do next time in concrete words, and offers help. It is private, short and free of blame.

Sources: none (judgment question)

## CL-0471 — B

AWS lists this cause of HTTP 504: the network ACL for the subnet did not allow traffic from the targets to the load balancer nodes on the ephemeral ports (1024 to 65535). The fix is to allow that traffic. The targets here answer, but the answers cannot reach the load balancer. A longer idle timeout, a longer keep-alive (an HTTP 502 cause) or more targets do not remove the network ACL block.

Sources:
- Troubleshoot your Application Load Balancers: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html

## CL-0472 — C, D, A, B

Firm part of the order: C is strongest because it covers the whole 12 months. B is weakest because it is a statement, not a record. D above A follows from the auditor's rule in the stem that system-generated records rank above manual captures.

AWS says Config conformance pack and rule dashboards give a timeline that shows how the compliance posture of a resource changed over time, and that the get-resource-config-history command returns the configuration changes, including compliance status at each change, for a time period, not just the current state. AWS says an advanced query exports the current configuration of selected resources. The s3-default-encryption-kms rule checks whether S3 buckets are encrypted with AWS KMS. The auditor asks about all of the last 12 months, so only C covers the period. A current-state export is a system-generated record, and a screenshot is a manual capture of the same current state; the stem's auditor rule puts the export above the screenshot. A statement is not a record. The auditor's rating rule is a stated assumption, not an AWS statement.

Sources:
- AWS Audit Manager availability change: https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html
- Conformance Packs for AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html
- s3-default-encryption-kms - AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/s3-default-encryption-kms.html

## CL-0473 — D, B, E, A, C

AWS says the output of a review identifies risks as high risk issues and medium risk issues. AWS recommends a recap email one day after the review, a high risk issue prioritization meeting two to three days after, beginning the improvement plan one week after (duration 90 or 180 days, with mitigations for each priority issue), and then a cadence of follow-up meetings and follow-up reviews as routine tasks.

Sources:
- Improving your workload - AWS Well-Architected Tool: https://docs.aws.amazon.com/wellarchitected/latest/userguide/improving-your-workload.html

## CL-0474 — 2 (accepted: 1 to 3)

AWS lists backup and restore with a recovery point in hours and a recovery time of 24 hours or less, and calls it the low cost and low complexity option. Warm standby has a recovery point in seconds and a recovery time in minutes, and runs an always-on copy. AWS says to avoid implementing a strategy more stringent than needed, because it adds unnecessary cost. Warm standby meets the targets, so it is not a 1, but it pays for much more than the targets need.

Sources:
- REL13-BP02 Use defined recovery strategies to meet the recovery objectives: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html
- Disaster recovery options in the cloud: https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html

## CL-0475 — B

The best action fits the quality work to the risk inside the agreed cost: it checks what would hurt most, which are wrong or missing records and a failed rollback, and it tells the customer in writing which checks were skipped, so the customer can decide on more. Option A spends the customer's money without approval, C hides a known risk, and D delays all work and gives the customer no safe choice. This is a judgment question with no AWS source.

Sources: none (judgment question)

