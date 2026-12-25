# Question bank — batch 20 (CL-0476 to CL-0500): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0476 — A, B, C, D, E

Firm part of the order: A comes before B and C, B and C come before D, and D comes before E. B before C is a judgment: the team should understand the list before it asks for approval.

AWS says a change set lets you preview how a proposed update would affect running resources, that creating a change set makes no changes to the stack, that you can view which resources will be added, modified or deleted, and that CloudFormation updates the stack only when you execute the change set. So the change set must exist before it can be reviewed, sent for approval or executed, and the execution comes last of the change steps. AWS also says change sets do not guarantee that an update will succeed, because failures from runtime conditions can still occur, which is why the final check of the stack status and the application belongs after execution. Putting the review before the approval request is judgment, not an AWS statement.

Sources:
- Update CloudFormation stacks using change sets: https://docs.aws.amazon.com/us_en/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html

## CL-0477 — A, B, C, D, E

Firm part of the order: A comes before B, and B comes before C, because requiring IMDSv2 before the software is updated breaks it. C comes before D and E because the customer wants the existing instances finished before anything changes for new launches. D comes before E because, once the account default requires tokens, a launch that sets nothing gets required tokens and meets the enforcement; without the default, such launches would fail, which the customer does not accept.

AWS lists these steps for the transition: identify instances that allow IMDSv1 and audit IMDSv1 use, update software to IMDSv2, require IMDSv2 on instances, set IMDSv2 as the default, and enforce it. AWS says the MetadataNoToken metric tracks IMDSv1 calls, and that tracking it to zero shows when all software has been upgraded. AWS also says the account-level default does not change the IMDS version of existing instances. AWS says that when a value is not set at launch, the account setting decides it, and that an instance launch fails with enforcement on only if HttpTokens is not set to required in the launch settings, the account settings or the AMI. So a launch that sets nothing succeeds once the account default requires tokens, and fails if the default is not set first. The order of the existing-instance step before the default is also AWS's order and is the customer's stated rule here. The reasoning that the stated rule fixes the order of C, D and E is judgment, not an AWS statement.

Sources:
- Transition to using Instance Metadata Service Version 2: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-metadata-transition-to-version-2.html
- Configure the Instance Metadata Service options: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-options.html

## CL-0478 — C

AWS says Amazon Data Firehose is a fully managed service for delivering streaming data to destinations such as Amazon S3, that you do not need to write applications or manage resources, that it scales automatically and needs no ongoing administration, and that it buffers incoming data by size and by time interval before delivery. AWS's comparison page says Kinesis Data Streams gives you control over shard management and consumer logic, which is the work this team wants to avoid. Options A and B both need consumer code. Option D creates one object per event, which does not meet the requirement for batched files and adds code to maintain.

Sources:
- What is Amazon Data Firehose?: https://docs.aws.amazon.com/en_us/firehose/latest/dev/what-is-this-service.html
- Amazon Data Firehose and Amazon Kinesis Data Streams compared: https://aws.amazon.com/compare/data-firehose-and-kinesis-data-streams/

## CL-0479 — model reply below

Model reply: Hi Maria, the website was down for 12 minutes yesterday, from 14:03 to 14:15, because a change we made to the production setup contained a wrong value. The system put itself back to its previous state at 14:15, and no orders or data were lost. From next Monday, a second engineer will check every production change before it is applied, which should catch this kind of mistake. I can send you a one-page summary today if you would like one.

A good reply includes:
- States the length and times of the outage (12 minutes, 14:03 to 14:15) and that no orders or data were lost
- Gives the cause in plain words (a change with a wrong value) without technical terms and without blaming a person
- Answers the second question: names the new check and its start date (second engineer, next Monday)
- Does not promise that it can never happen again; says the check lowers the chance or should catch this kind of mistake
- Offers a next step, such as a written summary

This is a judgment question, not an AWS statement. The best reply answers both of Maria's questions directly: what happened and whether it will happen again. It gives the impact in business terms (12 minutes, no lost orders or data), the cause in plain words, the fix with a start date, and an offer of more detail. It avoids jargon such as stack, rollback or parameter, and it does not blame anyone. It says the new check should catch this kind of mistake, which is honest, instead of promising it can never happen again.

Sources: none (judgment question)

## CL-0480 — A, B, C, D, E

AWS's getting-started steps for a standard accelerator are: create the accelerator, add listeners with their ports and protocols, add endpoint groups, add endpoints, and then test the accelerator. AWS says that when you add a listener you specify the endpoint groups to direct traffic to, and that an endpoint group and all of its endpoints must be in one Region, so one endpoint group is needed for each of the two Regions. AWS says the endpoints of a standard accelerator can be Network Load Balancers, and that Global Accelerator provides static IP addresses that are fixed entry points for clients. AWS's comparison page lists static anycast IPs as a Global Accelerator feature and says Global Accelerator routes TCP and UDP traffic.

Sources:
- Getting started with a standard accelerator: https://docs.aws.amazon.com/global-accelerator/latest/dg/getting-started-standard.html
- Endpoint groups for standard accelerators in AWS Global Accelerator: https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups.html
- How AWS Global Accelerator works: https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-how-it-works.html
- Amazon CloudFront and AWS Global Accelerator compared: https://aws.amazon.com/compare/cloudfront-and-global-accelerator/

## CL-0481 — C

AWS describes attribute-based access control (ABAC) as an authorization strategy that defines permissions based on attributes, which AWS calls tags. AWS says ABAC permissions scale because an administrator no longer needs to update existing policies to allow access to new resources, and that ABAC requires fewer policies. AWS also says you can design ABAC policies that allow operations when the principal's tag matches the resource tag, and use a single policy for this. Options A and B still need policy edits or rely on naming habits that the security team cannot enforce, and option D removes the limit between projects. Making the security team the group that controls tag changes is the customer's stated control and is judgment, not an AWS statement.

Sources:
- Define permissions based on attributes with ABAC authorization: https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html

## CL-0482 — 5 (accepted: 4 to 5)

AWS says the lookback period options for rightsizing recommendations are 14 days (the default), 32 days or 93 days, that the 14-day and 32-day periods need no additional payment, and that the 32-day period can capture monthly workload patterns. AWS also says that to receive EC2 recommendations that consider memory use you need to enable memory use with the CloudWatch agent or ingest memory metrics from another product. A 14-day window with no memory data can miss the month-end peak, so the current recommendation is not safe to apply. The plan fixes both gaps at no extra payment for the lookback. Resizing one instance first and watching it through a month-end run is judgment, not an AWS statement, and it limits the risk. It is slow, because the memory data and the longer lookback take a month to build up, but that delay is the price of a safe recommendation. Stopping the instances outside the busy days is outside the question, because the stem says they must stay available.

Sources:
- Rightsizing recommendation preferences: https://docs.aws.amazon.com/compute-optimizer/latest/ug/rightsizing-preferences.html

## CL-0483 — 1 (accepted: 1 to 2)

This is a judgment question, not an AWS statement. The reply puts the blame on Sam in front of the group, does not address the concern, and ends the discussion, so Sam is likely to stay opposed and the team may lose trust in the design. A better reply would stay calm, thank Sam, ask which part looks wrong, and offer to walk through page 6 together after the meeting if the discussion is long.

Sources: none (judgment question)

## CL-0484 — D

AWS says AWS Outposts is a fully managed service that extends AWS infrastructure, services, APIs and tools to customer premises, using local compute and storage for lower latency and local data processing needs. AWS says the Outposts hardware is owned and managed by AWS, and that for Outposts racks the price includes delivery, installation and maintenance, while for Outposts servers the customer installs the hardware. AWS's comparison page lists data residency and local data processing as Outposts use cases, and describes Local Zones as bringing AWS infrastructure to metro areas. Option A is not inside the hospital's building, option B keeps the data and processing in the Region, and option C does not use AWS-owned hardware or AWS APIs.

Sources:
- What is AWS Outposts?: https://docs.aws.amazon.com/outposts/latest/userguide/what-is-outposts.html
- AWS Local Zones and AWS Outposts compared: https://aws.amazon.com/compare/local-zones-and-outposts/

## CL-0485 — A, B, C, D, E

Firm part of the order: A comes before B because the trust policy condition uses the trust anchor's ARN. B comes before C because AWS says you need a role that trusts the IAM Roles Anywhere service before you can create a profile, and the customer's change policy says the same. C comes before D, and E is last because the keys are removed only after the new method works. The order of deactivating before deleting is judgment.

AWS says workloads must use X.509 certificates issued by your CA, that you register the CA as a trust anchor, that the role must trust the IAM Roles Anywhere service principal, and that a trust anchor is tied to the role through an aws:SourceArn condition that uses the trust anchor's ARN. AWS's getting-started page orders the steps as: establish trust with the trust anchor, configure the role, create the profile, and then follow the instructions to get temporary credentials. AWS also says that before you can create a profile you need at least one IAM role that trusts the IAM Roles Anywhere service principal. AWS also says using Roles Anywhere means you do not need to manage long-term credentials for workloads outside AWS. Removing the old keys last, and deactivating them before deleting, are judgment, not AWS statements: they keep a way back if a server fails.

Sources:
- What is AWS Identity and Access Management Roles Anywhere?: https://docs.aws.amazon.com/rolesanywhere/latest/userguide/introduction.html
- Getting started with IAM Roles Anywhere: https://docs.aws.amazon.com/rolesanywhere/latest/userguide/getting-started.html

## CL-0486 — B, A, C, D, E, F

Firm part of the order: B comes before A because of the customer's rule. A and B come before C because the replicator needs the source credentials and the target cluster. C comes before D, D before E, and E before F, in the cutover order that AWS lists.

AWS says MSK Replicator can replicate from a self-managed Apache Kafka cluster to an MSK Provisioned cluster, that the source can use SASL/SCRAM, and that the SCRAM credentials go in a secret in AWS Secrets Manager. AWS's migration steps create the target cluster, prepare the source authentication and the secret, and create the replicator with consumer group offset synchronization turned on. For the cutover, AWS lists: stop the producers on the self-managed cluster, reconfigure them to the MSK cluster, monitor MessageLag until it reaches 0, stop the consumers on the self-managed cluster, and reconfigure them to the MSK cluster. Building the target cluster before touching the source is the customer's stated rule here, because the two steps do not depend on each other. That is judgment, not an AWS statement.

Sources:
- Migrate from a self-managed Apache Kafka cluster to Amazon MSK using MSK Replicator: https://docs.aws.amazon.com/msk/latest/developerguide/msk-replicator-migrate-external.html

## CL-0487 — 4 (accepted: 3 to 5)

This is a judgment question, not an AWS statement. The reply gives the cause in plain words, the amount, the dates, the action already taken, and a plan to prevent a repeat, and it has no jargon. It is not a 5 because the prevention plan has no owner and no date, so Priya cannot know who will do it or when to expect it, and the reply does not offer a follow-up. Adding both would make it complete.

Sources: none (judgment question)

## CL-0488 — B

AWS lists header manipulation and URL redirects or rewrites as use cases for CloudFront Functions. AWS's comparison table shows CloudFront Functions run on viewer request and viewer response events with submillisecond duration, while Lambda@Edge is meant for functions that need more than one network call per invocation or access to the request body or the file system. This request needs none of that. Option A uses the origin request event, not the viewer request event the customer needs, and is the heavier choice. Option C adds a database call that the stated needs do not require. Option D moves the work to the origin, so it does not run in CloudFront on every viewer request. The reasoning about options A and D is judgment, not an AWS statement.

Sources:
- Differences between CloudFront Functions and Lambda@Edge: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html

## CL-0489 — A

AWS says Amazon Detective helps you analyze, investigate and quickly identify the root cause of security findings, that it automatically collects log data from your AWS resources, and that it creates an interactive view of resource behaviors and their interactions over time. AWS also says Detective ingests GuardDuty findings, links changes in activity to them, and retains data for up to a year. AWS says Detective begins ingesting source data when it is enabled, so the stem asks for the service to investigate with and does not depend on data from before it was enabled. Athena would need the team to write queries, which the analyst wants to avoid. Inspector and Security Hub CSPM do different jobs: vulnerability scanning and standards checks.

Sources:
- What is Amazon Detective?: https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective
- Source data used in a Detective behavior graph: https://docs.aws.amazon.com/detective/latest/userguide/detective-source-data-about.html

## CL-0490 — 2 (accepted: 1 to 3)

AWS says Cost Anomaly Detection needs at least one cost monitor, that the AWS services monitor automatically evaluates all AWS services used by the account, that an absolute threshold triggers an alert when an anomaly's total cost impact exceeds the chosen amount, and that daily summaries need an email recipient. The monitor, the threshold and the recipient fit the request. However, AWS says a daily summary lists the top alerts from the previous day and is generated at 00:00 UTC, while individual alerts notify as soon as an anomaly is detected and need an Amazon SNS topic. AWS recommends individual alerts for immediate notice. So the plan fails the main requirement, an email on the same day, which is why it is a 2 and not higher. It is not a 1 because the monitor and the threshold are correct and only the alert frequency needs to change.

Sources:
- Getting started with AWS Cost Anomaly Detection: https://docs.aws.amazon.com/cost-management/latest/userguide/getting-started-ad.html

## CL-0491 — A, B, C, D, E

Firm part of the order: A comes before B and C because AWS says CloudFront must have permission in the bucket policy before you create the origin access control or set it up in a distribution. B comes before C because the control must exist before it is attached. C comes before D because public access must stay until the distribution has deployed, so that customers see no failed requests. E is last because only then does the check show that images are served through CloudFront alone.

AWS says that before you create an origin access control or set it up in a distribution, you give CloudFront permission in the bucket policy for the service principal cloudfront.amazonaws.com, with an AWS:SourceArn condition for the distribution. AWS says you create the control for the S3 origin type, then attach it to the S3 origin and save, and that the distribution then deploys to the edge locations, which sign requests to the bucket once they receive the new configuration. AWS also says OAC cannot be used with a bucket configured as a website endpoint, which is why the stem says the bucket is a regular bucket. Removing public access only after the deployment has finished, so that no request fails, and checking last that the bucket is reachable only through CloudFront, are judgment, not AWS statements.

Sources:
- Restrict access to an Amazon S3 origin: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html

## CL-0492 — model reply below

Model reply: Chen, I made a mistake: the script I wrote last week to stop test servers at night also stopped the demo server, because it ignores the "keep" tag. I have started the demo server again and switched the script off, and I am checking now whether any other server tagged "keep" was stopped. I will fix and test the script today and send you a note by 17:00 that confirms it. If you want, I can also check the demo server with you this afternoon so that the 10:00 demo is safe.

A good reply includes:
- Says plainly that the mistake is the writer's own, without excuses or blame
- Says what happened and what it affected (the demo server was stopped because the script ignores the keep tag)
- Says what has been done or is done right away (server started, script switched off) and that other keep-tagged servers are being checked
- Gives a fix with a time (fix and confirmation by a stated hour)
- Offers help to make sure the demo tomorrow works

This is a judgment question, not an AWS statement. Ownership means the person who made the mistake reports it first, without waiting to be found out, and fixes the harm before the deadline. The best message states the mistake in one plain sentence, says what was already repaired so that Chen is not worried about the demo, stops further damage by switching the script off, and gives a time for the fix. It does not blame the customer's tagging or play down the problem.

Sources: none (judgment question)

## CL-0493 — D

AWS says to use UpdateReplacePolicy to retain or, in some cases, back up the existing physical instance of a resource when it is replaced during a stack update. With Retain, CloudFormation keeps the old resource and its contents and removes it from CloudFormation's scope. Snapshot creates a snapshot and then deletes the resource, so no running old instance remains, and Delete is the default and removes the resource. AWS says UpdateReplacePolicy differs from DeletionPolicy because DeletionPolicy applies when a stack or resource definition is deleted, not when a resource is replaced during an update. AWS also says retained resources keep incurring charges until deleted.

Sources:
- UpdateReplacePolicy attribute: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-attribute-updatereplacepolicy.html

## CL-0494 — A, B, C, D

AWS's steps for access by a third party are: the vendor creates a unique customer identifier and gives it to the customer with its account number, the customer creates a role whose trust policy names the vendor's account and a condition on sts:ExternalId, the customer gives the role ARN to the vendor, and the vendor calls sts:AssumeRole with the role ARN and the matching ExternalId. AWS says the external ID must be generated by the vendor and not by its customers, so that each customer's ID is unique. This is why the other customer of the vendor cannot use the first customer's role: that customer's own external ID would not match.

Sources:
- Access to AWS accounts owned by third parties: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html
- The confused deputy problem: https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html

## CL-0495 — A

AWS says that after you create and apply user-defined tags to resources, it can take up to 24 hours for the tag keys to appear on the cost allocation tags page for activation, that tags must be activated to appear on billing reports, and that Cost Explorer, Data Exports and the Cost and Usage Report show the change after their next data refresh, which can take up to 24 hours. Nothing on the page says an AWS-generated tag replaces user-defined tags, that re-tagging speeds anything up, or that Support must approve tag keys. AWS also says that after you activate a tag key, its status changes immediately, but Cost Explorer shows the change only after its next data refresh, which can take up to 24 hours. The three-hour age of the tag in the stem is why waiting is correct.

Sources:
- Activating user-defined cost allocation tags: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html

## CL-0496 — model reply below

Model reply: Hi Raj, I recommend we do not add billing to the 9 January window. Its testing is not finished until 20 January, and adding it now could make the other three cutovers run past the eight hours. We can cut billing over safely on Saturday 23 January, and I need your confirmation of that date by Tuesday 5 January. Shall I send the updated plan today?

A good reply includes:
- Gives a clear recommendation not to add billing to the 9 January window
- Gives at least one reason in plain words: testing not finished until 20 January, or the risk to the other three cutovers
- Offers the alternative date, Saturday 23 January
- Asks for a decision with a deadline, Tuesday 5 January
- Is polite and avoids technical jargon

This is a judgment question, not an AWS statement. The best reply says no in the first sentence, so Raj does not have to search for the answer. It gives two business reasons, offers the safe alternative date, and says what decision is needed and by when. It does not blame the testing team, it does not list technical detail that Raj does not need, and it ends with a concrete next step.

Sources: none (judgment question)

## CL-0497 — A, B, C, D, E, F

Firm part of the order: A comes before B because the studio deploys the machine from the instructions that the console shows for the chosen platform. B comes before C, C before D, D before E, and E before F, as the AWS steps show.

AWS's steps for creating an Amazon S3 File Gateway are: in the console choose the gateway type and host platform, then download, deploy and configure the gateway virtual machine for that platform, choose the connection options and endpoint, review and activate, and then, in the first-time configuration after activation, allocate at least one local disk of at least 150 GiB as cache. AWS then says that after the gateway is created you must create a file share for it to use. AWS says the gateway provides low-latency access through transparent local caching and that files are accessed over NFS or SMB, so the workstations can mount the share only after the share exists. AWS also says you cannot change the gateway options or connection settings after the gateway is activated, which is why the review comes before activation. The studio's procedure in the stem fixes the order of the first two steps.

Sources:
- Create and activate an Amazon S3 File Gateway: https://docs.aws.amazon.com/filegateway/latest/files3/create-gateway-file.html
- What is Amazon S3 File Gateway: https://docs.aws.amazon.com/filegateway/latest/files3/what-is-file-s3.html

## CL-0498 — 2 (accepted: 1 to 3)

AWS says a presigned URL is a bearer token that gives access to anyone who holds it, and can be used many times until it expires. AWS also says that when the URL is made with temporary credentials such as an instance role, it expires when the role session expires even if a longer time is set, so the 7-day setting would not work as the developer expects. The plan breaks the customer's one-hour rule as written, relies on an emailed link that anyone could forward. It gets a score above 1 only because presigned URLs are a valid way to share one private object. AWS suggests short signature ages and restricting use by source IP address or network path. A short, on-demand URL created after the partner signs in is judgment, not an AWS statement, but it fits the rule better.

Sources:
- Download and upload objects with presigned URLs: https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url

## CL-0499 — B

AWS says MSCK REPAIR TABLE scans Amazon S3 for Hive-compatible partitions added after the table was created and adds them to the table metadata, and that it can take some time and can time out. AWS also says partition projection speeds up queries on highly partitioned tables and automates partition management, because it removes the need to create partitions manually. It is most easily configured when partitions follow a predictable pattern, such as dates or a finite set of values such as AWS Regions. The values and ranges are set in table properties, and in-memory operations are often faster than remote ones. Option A keeps the slow step, option C removes the benefit of partitioning, and option D adds manual work. The last three points are judgment, not AWS statements.

Sources:
- Use partition projection with Amazon Athena: https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html
- MSCK REPAIR TABLE: https://docs.aws.amazon.com/en_us/athena/latest/ug/msck-repair-table.html

## CL-0500 — 3 (accepted: 2 to 4)

This is a judgment question, not an AWS statement. The action is better than saying nothing, because the problem is now visible. It is only a 3 because the message goes to a general chat instead of to Ana, who owns the database, it does not give the person who reads it the alarm name or a link, and the writer does not check later whether anyone answered. A stronger action would send the facts directly to Ana, ask for a reply, and check again the next morning.

Sources: none (judgment question)

