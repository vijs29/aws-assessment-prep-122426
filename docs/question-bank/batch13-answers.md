# Question bank — batch 13 (CL-0301 to CL-0325): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0301 — C

AWS says event history shows only management events and does not show data events. AWS also says data events, such as S3 object-level API operations, are deactivated by default when you configure a trail, and that you add the bucket you want to record. So a trail with S3 data events for the bucket is the change that records downloads. A trail with only management events would repeat what event history already shows. AWS Config records the configuration of resources, not each download; that comparison is judgment, not an AWS statement. Weekly exports of event history would still contain no downloads. Nothing here recovers past downloads, which is why the stem asks about downloads from now on.

Sources:
- CloudTrail event history: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html
- AWS CloudTrail FAQs: https://aws.amazon.com/cloudtrail/faqs/

## CL-0302 — A, B, C, D

Firm part of the order: A comes first and B comes before C. D last is a judgment.

The AWS security blog says to deactivate IAM access keys instead of deleting them, because deletion cannot be undone, and to revoke active sessions. AWS says a deny policy on an IAM user's unique ID also denies the temporary sessions that the user created with GetSessionToken. It says to search CloudTrail for anything the threat actor created or changed, and to remove unauthorized resources after you have captured evidence. So A comes first because the security lead asked to contain first. B comes before C because you must know what was created before you remove it. Deleting the old key last, after the resources are removed and the investigation is closed, is judgment, not an AWS statement.

Sources:
- What to do when you suspect a security event in your AWS account: https://aws.amazon.com/blogs/security/what-to-do-when-you-suspect-a-security-event-in-your-aws-account/
- Disabling permissions for temporary security credentials: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_disable-perms.html

## CL-0303 — A, B, C, D

Firm part of the order: A and B are the only ones that can name the identity and the time from a record, and A is more direct. C depends on memory and gives no exact time. D cannot name anyone.

AWS says event history keeps the past 90 days of management events and is turned on by default. Deleting a security group is a management event, and the CloudTrail event shows who made the change and when. AWS says the Config resource timeline can be filtered to show CloudTrail events, that the resource inventory can include deleted resources, and that the link to the matching CloudTrail event appears when the event occurred in the last 90 days, so B reaches the same event with one more step than A. Asking engineers can name the identity only if someone remembers, and gives no exact time. Default instance metrics do not record who changed a security group. The ranking by directness and reliability is judgment, not an AWS statement.

Sources:
- CloudTrail event history: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html
- How to use AWS Config and CloudTrail to find who made changes to a resource: https://aws.amazon.com/blogs/mt/how-to-use-aws-config-and-cloudtrail-to-find-who-made-changes-to-a-resource
- Viewing configuration history and resource timeline - AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/view-manage-resource-console.html

## CL-0304 — 4 (accepted: 3 to 5)

The reply explains the term in plain words, gives what is known for this case, says what is not known yet, and names who is working on it. It is not a 5 because it gives no time for the next update and does not say whether customers were affected, so Marcus would have to ask again. AWS says an alarm moves to INSUFFICIENT_DATA when all data points in the evaluation range are missing (the default missing-data setting); the wording of the reply and the score are judgment.

Sources:
- Configuring how CloudWatch alarms treat missing data: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html

## CL-0305 — A

AWS lists mem_used_percent, the percentage of memory in use, among the metrics the CloudWatch agent collects on Linux. AWS says the metrics the agent collects are in addition to the metrics that EC2 sends by default. So installing the agent and alarming on that metric gives a direct memory alarm. Alarms on CPU, network or Config rules would only be indirect or would measure something else. That comparison is judgment, not an AWS statement.

Sources:
- Metrics collected by the CloudWatch agent: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/metrics-collected-by-CloudWatch-agent.html

## CL-0306 — 1 (accepted: 1 to 2)

The reply is correct that the work is outside the scope, but it is a bare refusal. It gives no reason Jonas can use, no date impact, no mention of the change request that the contract provides, and no next step. It leaves Jonas with no option and harms the working relationship. A better reply would explain the impact and offer the change request. The score is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0307 — A, B, C, D

Firm part of the order: A to C follow the order on the AWS page, because targets and tasks belong to a window. D last follows from the fact that it needs a finished run.

The AWS page lists these steps in order: create a maintenance window with a schedule, choose the targets by the PatchGroup tag, and create a maintenance window task that uses the AWS-RunPatchBaseline document, where you choose to scan nodes or scan and install patches. The page says the patch baseline and patch group are set up before this procedure, which the stem states as already done. AWS also says it now recommends a patch policy in Quick Setup instead of the legacy maintenance window procedure; the stem says the customer chose maintenance windows. Reviewing the results of the first run can only come after a run has happened. That last point is reasoning, not an AWS statement.

Sources:
- Patching schedules using maintenance windows: https://docs.aws.amazon.com/en_en/systems-manager/latest/userguide/sysman-patch-scheduletasks.html
- Tutorial: Create a maintenance window for patching using the console: https://docs.aws.amazon.com/systems-manager/latest/userguide/maintenance-window-tutorial-patching.html

## CL-0308 — A

AWS says to add MFA for the root user and strongly recommends more than one MFA device for resilience. AWS strongly recommends not creating access keys for the root user. AWS also says to use an email address that is managed by the business and forwards to a group of users, and not to use it for other purposes. AWS says not to use the root user for everyday tasks. The other options create a root access key, use the root user for daily work, or skip MFA.

Sources:
- Root user best practices for your AWS account: https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html

## CL-0309 — 2 (accepted: 1 to 3)

AWS says log data is kept indefinitely by default, that you can change the retention for each log group, and that data older than the setting is deleted. AWS lists 400 days as a valid retention value. Setting 400 days on every log group keeps the audit logs and loses no needed data, so it is not harmful. It is only a 2 because the application log groups would keep 370 days more than the 30 they need, so the stated cost goal is largely not met. It also puts the cost review off for a quarter. The better action sets 30 days on the application groups and 400 on the audit group. The scoring is judgment, not an AWS statement.

Sources:
- Working with log groups and log streams: https://docs.aws.amazon.com/AmazonCloudWatch/latest/DeveloperGuide/ViewingLogData.html
- PutRetentionPolicy: https://docs.aws.amazon.com/goto/WebAPI/logs/PutRetentionPolicy

## CL-0310 — A, B, C

AWS says an organization trail logs events for the management account and all member accounts, and that users in member accounts cannot delete it, turn logging off or change it. AWS says log file integrity validation shows whether a log file was modified, deleted or unchanged after delivery. Separate trails made by each account's administrator can be changed by those administrators. Event history keeps only 90 days of management events in each account and has no S3 bucket or validation, so it fits least.

Sources:
- Creating a trail for an organization: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html
- Validating CloudTrail log file integrity: https://docs.aws.amazon.com/en_us/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html
- CloudTrail event history: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html

## CL-0311 — 1 (accepted: 1 to 2)

The action leaves the attacker's access in place for a week. The stem says the attacker's session is probably still active, and a password change that waits for the next sign-in does not act now. Reviewing CloudTrail only next week is late for finding what the attacker created. The AWS security blog says to act immediately, to revoke active sessions, and to search CloudTrail for anything the threat actor created or changed. AWS IAM guidance also says to require MFA. Any good action here contains the access now and then investigates. The scoring is judgment.

Sources:
- What to do when you suspect a security event in your AWS account: https://aws.amazon.com/blogs/security/what-to-do-when-you-suspect-a-security-event-in-your-aws-account/
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

## CL-0312 — D

AWS says EventBridge rules for AWS Health can only receive notifications for your own account, and that events for other accounts need organizational view. AWS says that with organizational view turned on, the management account or a delegated administrator account receives a single feed of AWS Health events from all accounts in the organization. AWS says it is a best practice to delegate access to a member account, which keeps the management account restricted. A rule in the management account without organizational view would still see only that account, and turning on Health in each account does not change which accounts a rule receives events for.

Sources:
- Monitoring AWS Health events with Amazon EventBridge: https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html
- Aggregating AWS Health events using organizational view and delegated administrator access: https://docs.aws.amazon.com/health/latest/ug/aggregating-health-events.html
- Aggregating AWS Health events across accounts: https://docs.aws.amazon.com/health/latest/ug/aggregate-events.html

## CL-0313 — model reply below

Model reply: Hi Tom, if the order system fails, we plan to have it working again within 4 hours, so your team may not be able to take orders in it for up to that time. When it comes back, orders entered in the 15 minutes before the failure may be missing, so your team should be ready to ask customers for those orders again. We can agree with you what your team does during those 4 hours.

A good reply includes:
- States in plain words that the system can be down for up to 4 hours
- States in plain words that up to 15 minutes of recent orders may be lost
- Says what this means for the sales team in practice, such as asking customers to repeat recent orders
- Avoids the terms RTO and RPO and other jargon
- Offers a next step, such as agreeing what the team does during an outage

The best reply turns each number into a business effect Tom can act on: how long orders cannot be taken, and how much recent work may have to be repeated. It avoids the abbreviations, gives one example of action for the sales team, and offers a next step. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0314 — A, B, C, D

Firm part of the order: A is the only one that meets all three rules. B meets one rule, and C and D meet none. C ranks above D because C exposes port 22 only to the office network and D exposes it to the whole internet.

AWS says Session Manager gives node access without opening inbound ports, maintaining bastion hosts or managing SSH keys, controls access with IAM policies, and can provide a record of connections and commands. A is the only approach that meets all three rules. B still needs port 22 open on the instances for the bastion and has no command record, so it meets only the rule about separate keys. C opens port 22 on every instance, shares one key and has no record. D does the same and exposes the port to the whole internet. Ranking C above D by exposure is judgment, not an AWS statement.

Sources:
- AWS Systems Manager Session Manager: https://docs.aws.amazon.com/systems-manager/latest/userguide//session-manager.html

## CL-0315 — C

AWS says the IAM credential report has columns for the last used date, Region and service of access key 1 and access key 2 for every user. So one report gives the data for all users. AWS says to delete credentials that are no longer needed or, at the very least, deactivate them. Asking owners, or searching CloudTrail one key at a time, does not give the list in one step. The age of a key is not the date it was last used, so deleting by age could break a key that is in use.

Sources:
- Find unused AWS credentials: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_finding-unused.html
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

## CL-0316 — B

AWS says an aggregator collects Config configuration and compliance data from multiple accounts and Regions, including all accounts of an organization that have Config enabled. AWS says authorization is not required for source accounts that are part of AWS Organizations, but is required for individually listed accounts. AWS also says aggregators give a read-only view and do not allow rules to be deployed through them. So an aggregator that uses the organization as its source fits. AWS also says an organization aggregator is created from the management account or a registered delegated administrator, and that you can select the Regions to include.

Sources:
- Multi-Account Multi-Region Data Aggregation for AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html
- Creating aggregators for AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/aggregated-create.html

## CL-0317 — model reply below

Model reply: Hi Carla, thank you for raising the 12 extra databases. I cannot add them to this phase without moving the 30 April go-live, because they add about three weeks of work and the team has no spare capacity. There are two options: a written change request that moves the date or adds people, or a second phase for the 12 databases after go-live. I will send you both options with effort and dates by Friday noon, so that you and the sponsor can choose.

A good reply includes:
- Says clearly that the 12 databases cannot be added to this phase as planned
- Gives the impact: about three weeks of work and the risk to the 30 April date
- Offers options: a change request, or a second phase
- Gives a next step with an owner and a time, and says the sponsor decides
- Stays polite and does not blame anyone

The best reply says no to the request as stated, gives the reason in numbers the customer can check, offers two real choices that respect the contract, and commits to a date for the next step. It does not blame the customer or promise work the team cannot do. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0318 — A, B, C, D

The AWS page describes this order: add or select the rule, choose Manage remediation for the rule, select automatic remediation and the remediation action, enter the retries, and save. AWS says to use the describe-remediation-execution-status command to check remediation runs. So checking the result of a run can only come after the settings are saved and a noncompliant bucket is found. That last point is reasoning, not an AWS statement. AWS gives the retry setting as a number of retries within a number of seconds; the stem asks only for 3 retries.

Sources:
- Setting up auto remediation for AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/setup-autoremediation.html

## CL-0319 — A, B, C

Firm part of the order: A is best because it uses temporary credentials. B before C is a judgment.

AWS says to prefer temporary credentials over long-term credentials such as access keys, and says workloads do not need long-lived IAM user credentials. The AWS blog on GitHub Actions says an OpenID Connect identity provider removes the need for IAM user access keys, and that a trust policy can limit access to one organization, repository and branch. B and C both use long-term keys. A key stored as an encrypted secret and rotated is safer than a key written in the repository, where anyone who can read the code can read it. That last comparison is judgment, not an AWS statement.

Sources:
- Use IAM roles to connect GitHub Actions to actions in AWS: https://aws.amazon.com/blogs/security/use-iam-roles-to-connect-github-actions-to-actions-in-aws
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

## CL-0320 — 4 (accepted: 3 to 5)

AWS says that when log file integrity validation is on, CloudTrail creates a hash for every log file it delivers and delivers a signed digest file every hour. AWS also says enabling it does not itself validate the files: you validate them, for example with the AWS CLI. AWS says validation shows whether a log file was modified, deleted or unchanged after delivery; the page does not say it prevents changes. The action turns the feature on and plans the validation before each audit, so the auditor gets actual results about changes. It is a 4, not a 5, because it only detects changes and does not protect the log files or the digest files, which sit in the same bucket, from being changed or deleted. AWS names S3 MFA Delete as one way to protect the digest files. The scoring is judgment, not an AWS statement.

Sources:
- Validating CloudTrail log file integrity: https://docs.aws.amazon.com/en_us/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html

## CL-0321 — B

AWS says the default is missing, where the alarm moves to INSUFFICIENT_DATA if all data points are missing. AWS says breaching treats missing data points as bad and breaching the threshold. AWS gives the example that for a metric that continually reports data, treating missing points as breaching may be right, because missing data may mean something is wrong. notBreaching would treat a crash as good, and ignore would keep the current state, which hides the crash. Option D would page the team but would leave the alarm in INSUFFICIENT_DATA, and the stem requires the alarm to move to ALARM when the job stops publishing.

Sources:
- Configuring how CloudWatch alarms treat missing data: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html

## CL-0322 — model reply below

Model reply: Hi Elena, our checks found 3 online storage areas whose files could be seen by anyone on the internet. We have already closed 2 of them, and our records show no sign that anyone outside the company read the files. The third belongs to the marketing team and is used by a campaign, so its lead, Ahmed, must approve the change by Thursday, and we will close it as soon as he does and tell you when it is done.

A good reply includes:
- Says in plain words that files in 3 storage areas could be seen by anyone on the internet
- Says that 2 are already fixed and that the records show no sign of outside reading, without claiming that no one could have seen the files
- Names the owner of the third (Ahmed, marketing) and the Thursday approval date
- Says what will happen next and that Elena will be told
- Avoids technical terms and does not blame anyone

The best reply states the risk in terms a chief executive understands, gives the current status in numbers, names the owner and the date for the open item, and says when Elena will hear again. It avoids the terms the stem rules out and does not blame the marketing team. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0323 — A, B, C, D

AWS says composite alarms determine their state from other alarms with Boolean rules, can reduce alarm noise by notifying only at an aggregated level, and can notify an Amazon SNS topic. AWS lists AT_LEAST, AND and NOT operators and gives examples like AT_LEAST(2, ALARM, (...)) and ALARM(x) AND NOT ALARM(y). A meets all three wishes. B meets wishes 1 and 2. C meets only wish 1 because one server is enough to notify. D meets none.

Sources:
- Composite alarms: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarm-combining.html

## CL-0324 — D

AWS says to require human users to use temporary credentials when accessing AWS, and to rely on temporary credentials instead of long-term credentials such as access keys where possible. Removing the long-term keys removes the credential that does not expire. Rotating keys once a year, copying keys to a file server, or adding a second key leaves long-term keys in place and adds exposure.

Sources:
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

## CL-0325 — 5 (accepted: 4 to 5)

The reply declines to add the work silently, gives the numbers that matter (6 working days, go-live moving from Friday 12 March to Monday 22 March), offers the change request as the way forward with a time, names the person who decides, and says the current work stays on its dates. It is polite and gives Ravi a real choice. This is judgment, not an AWS statement.

Sources: none (judgment question)

