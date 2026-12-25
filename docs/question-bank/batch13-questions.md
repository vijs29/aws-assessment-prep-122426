# Question bank — batch 13 (CL-0301 to CL-0325): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0301 · Cloud Computing · Recording file downloads · single · difficulty 2

You are a consultant at a retail customer. The customer's security team wants to answer this question for future cases: who downloaded a given file from the S3 bucket named finance-archive, and when? The account has never had a CloudTrail trail. The team searched CloudTrail event history and found changes to the bucket settings, but no record of any file download. Which change lets the team answer the question for downloads from now on?

Choose one:

- A. Create a trail that records all management events in every Region and delivers the log files to a protected S3 bucket.
- B. Turn on AWS Config recording for S3 buckets, so each file download is stored as a configuration change.
- C. Create a trail that records S3 data events for the finance-archive bucket and delivers the logs to a separate S3 bucket.
- D. Search CloudTrail event history every week and export the results before they pass the 90-day limit.

## CL-0302 · Information Security · Leaked access key response · ranking · difficulty 2

You are a consultant at a customer. A developer posted a configuration file in a public code repository 30 minutes ago. The file holds the access key of an IAM user that a build job uses. Amazon GuardDuty shows that the key is already being used from an address the customer does not know. The customer's security lead has approved you to act in the account and has told you to contain the problem first. Rank these four actions in the order they should be done, first to last.

Rank from first/best to last/worst:

- A. Deactivate the exposed access key without deleting it, and block any temporary sessions created with it, for example with a deny policy on the IAM user.
- B. Review CloudTrail for what was done with the key, including new IAM users, keys, roles or functions, and any call that turns logging off.
- C. After saving evidence, remove the resources that the unauthorized user created.
- D. Delete the old access key after the unauthorized resources are removed and the investigation is closed.

## CL-0303 · Cloud Computing · Finding who deleted a resource · ranking · difficulty 3

You are a consultant at a customer. An application stopped working 10 days ago after someone deleted a security group in the production account, in the Frankfurt Region (eu-central-1). The team knows the Region and the ID of the deleted group, and looks in that Region. The operations manager wants to know which identity deleted it and at what time. The account has default settings and no extra logging, except that AWS Config has been recording resource changes in the account for a year. Rank these four ways to find the answer from best to worst, by how directly and reliably each one names the identity and the time. Count directness as the number of steps from the question to the answer.

Rank from first/best to last/worst:

- A. Look up the DeleteSecurityGroup event in CloudTrail event history.
- B. Open the security group's resource timeline in AWS Config, then follow its link to the matching CloudTrail event.
- C. Email each engineer on the operations team and ask who deleted a security group 10 days ago.
- D. Check the default CloudWatch metrics of the EC2 instances for a change at the time of the outage.

## CL-0304 · Technical Communication · Explaining an alarm state · rating · difficulty 2

You are a consultant. A server of the customer sent no measurements to the monitoring service from 02:10 to 03:00 last night. The monitoring alarm for that server showed INSUFFICIENT_DATA during that time. Marcus, the customer's operations director, is not technical and has asked in a message, "What does INSUFFICIENT_DATA mean on our alarm?" Priya, an engineer on your team, is checking the server now.

**Action:** Reply: "Hi Marcus, INSUFFICIENT_DATA means the monitoring tool has not received enough measurements from the server to say whether it is healthy. Last night the server stopped sending measurements at 02:10, so for that time we do not know its state. Priya, our engineer, is checking the server now."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0305 · Cloud Computing · Memory alarms on EC2 · single · difficulty 2

You are a consultant at a customer. The customer runs 12 EC2 web servers. Twice this month a server became very slow because its memory was full, and nobody was alerted. The team checked and found that the servers send only the metrics that EC2 sends by default, and none of them shows memory use. The team wants an alarm on memory use. What should they do?

Choose one:

- A. Install the CloudWatch agent on the servers, collect the memory metric mem_used_percent, and create an alarm on it.
- B. Create an alarm on the default CPUUtilization metric with a low threshold, because high memory use always raises CPU use.
- C. Create an alarm on a default network metric, because a slow server always moves less data than a healthy one.
- D. Add an AWS Config rule that marks a server noncompliant when its memory is full, and alarm on that result.

## CL-0306 · Workstyles · Declining extra work · rating · difficulty 2

You are a consultant on a customer project that is in week 6 of 10. The signed scope covers the migration of 4 applications. The contract says any change to scope needs a written change request that the customer's sponsor approves. Jonas, the customer's data lead, asks you in a message to also migrate a fifth application that is not in the scope. The plan has no spare time.

**Action:** Reply: "No. That is not in scope and we will not do it."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0307 · Cloud Computing · Scheduled patching · ranking · difficulty 2

You are a consultant at a customer. The customer has 60 Linux EC2 instances that are already managed by AWS Systems Manager. The instances carry the tag PatchGroup with the value web, and that patch group is already registered with the approved patch baseline. The customer wants Patch Manager to install approved patches every Sunday night on these instances, using a maintenance window. The customer has chosen maintenance windows and not a Quick Setup patch policy. Rank these four steps in the order they must be done, first to last.

Rank from first/best to last/worst:

- A. Create a maintenance window with the Sunday night schedule.
- B. Register the web servers as targets of the window by the PatchGroup tag.
- C. Register a task in the window that runs AWS-RunPatchBaseline and is set to scan and install patches.
- D. After the first Sunday run, review the patch result for each instance.

## CL-0308 · Information Security · Root user setup · single · difficulty 1

You are a consultant at a customer, a company of 40 people that has just created a new AWS account. The founder signed in with the root user and asks which setup is best for the root user. Nobody needs the root user for daily work. Which setup should you recommend?

Choose one:

- A. Add MFA with a second MFA device as backup, use a group email address, and create no root access keys.
- B. Add one MFA device, register the founder's work email address, and create a root access key for the deployment tool.
- C. Use the root user for daily work with a very long password, and keep that password in a shared team document.
- D. Register the founder's personal email address, use a long password, and skip MFA so the founder is never locked out.

## CL-0309 · Cloud Computing · Log retention and cost · rating · difficulty 2

You are a consultant at a customer. The customer's log groups in Amazon CloudWatch Logs still have the default retention setting, and the monthly cost of log storage keeps growing. The compliance owner has told you that the audit log group must keep its logs for 400 days. The application log groups need only 30 days. You may change settings in the account.

**Action:** Set the retention of every log group in the account to 400 days, so that nothing needed is deleted, and look at the cost again next quarter.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0310 · Cloud Computing · Organization-wide audit trail · ranking · difficulty 2

You are a consultant at a customer with 25 accounts in AWS Organizations. An auditor requires that events from every member account are recorded, the logs are kept in one S3 bucket, no administrator of a member account can turn the logging off or change it, and the logs can be checked later for changes. Rank these three setups from best fit to worst, with the setup that meets the most of the four requirements first.

Rank from first/best to last/worst:

- A. One organization trail created in the management account, delivering to one S3 bucket, with log file integrity validation turned on.
- B. A separate trail in each member account, created by each account's administrator, delivering to one S3 bucket, with validation turned on.
- C. No trail. The team relies on CloudTrail event history in each account.

## CL-0311 · Information Security · Console account takeover · rating · difficulty 2

You are a consultant at a customer. The customer's security team sees many failed and then successful console sign-ins to the IAM user ops-lee from countries where the customer has no staff, over the last 2 hours. The user has a password and no MFA. The attacker's session is probably still active. You are the approved incident responder and may change IAM settings.

**Action:** Send ops-lee an email asking them to change their password the next time they sign in, and review the CloudTrail events of that user next week.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0312 · Cloud Computing · Health alerts across accounts · single · difficulty 2

You are a consultant at a customer with 30 accounts in AWS Organizations. The operations team wants one place to receive an alert when AWS Health reports an event that affects any of the 30 accounts. The team created an EventBridge rule for AWS Health events in the central operations account. It alerts only about that one account. The team does not want to keep 30 separate rules, and wants the central operations account to be the one place that receives the alerts. What should the team do?

Choose one:

- A. Add more targets to the existing rule, one for each of the other 29 accounts, until it covers all 30 accounts.
- B. Turn on AWS Health in each of the other 29 accounts, because a rule in the central account needs Health turned on in every account.
- C. Copy the rule to the management account without turning on organizational view, because a rule there receives events from every account.
- D. Turn on AWS Health organizational view, delegate access to the central operations account, and create the rule in that account.

## CL-0313 · Technical Communication · Explaining RTO and RPO · short · difficulty 2

You are a consultant at a customer. Tom, the customer's head of sales, is not technical. He asks: "The recovery plan says RTO 4 hours and RPO 15 minutes for the order system. What does that mean for my team?" The customer's plan does not yet say what the sales team does while the system is down. Write a reply of two to four sentences to Tom. Do not use the words RTO, RPO, recovery, restore, failover or backup, or other technical terms.

Write your answer in your own words.

## CL-0314 · Cloud Computing · Shell access without open ports · ranking · difficulty 3

You are a consultant at a customer. Operations engineers must open a shell on 200 EC2 instances in private subnets. The security rules are: no inbound ports open on the instances, no shared SSH keys, and a record of who ran which commands. The instances are managed by AWS Systems Manager. Rank these four approaches from best fit to worst, using how many of the three rules each approach meets. If two approaches meet the same number of rules, put first the one that exposes the instances less.

Rank from first/best to last/worst:

- A. Use Session Manager, allow engineers by IAM policies, and turn on session logging.
- B. Run one bastion host that takes SSH on port 22 from the office network, with one SSH key for each engineer.
- C. Open port 22 on all instances to the office network and give the team one shared SSH key.
- D. Open port 22 on all instances to the whole internet and give the team one shared SSH key.

## CL-0315 · Information Security · Finding unused access keys · single · difficulty 2

You are a consultant at a customer. The customer's security team wants a list of all 300 IAM users in one account, with the date each user's access keys were last used, so it can deactivate keys that nobody has used for 90 days. The team wants the list in one step, without asking each user. Which approach fits?

Choose one:

- A. Ask every key owner by email whether the key is still needed, and collect the answers in a sheet.
- B. Search CloudTrail event history for each access key, one key at a time, and note the latest event.
- C. Generate the IAM credential report and read the last-used columns for access key 1 and access key 2 of each user.
- D. Delete every access key that was created more than 90 days ago, and recreate any key a user asks for.

## CL-0316 · Cloud Computing · Central compliance view · single · difficulty 3

You are a consultant at a customer with 40 accounts in AWS Organizations. AWS Config is turned on in every account in two Regions. The compliance team wants one view of configuration and compliance data from all accounts and both Regions, in one central account, which is the registered delegated administrator for AWS Config. The team does not want anyone to take action inside the 40 accounts. Which setup fits?

Choose one:

- A. Create an aggregator in the central account with the 40 accounts listed one by one, and ask each account to authorize it.
- B. Create an aggregator in the central account that uses the organization as its source and includes both Regions.
- C. Create the Config rules in the central account, which will then evaluate the resources in the other 39 accounts.
- D. Ask each account to copy its Config snapshot file to a bucket in the central account every week.

## CL-0317 · Workstyles · Adding databases to a fixed date · short · difficulty 2

You are a consultant on a customer project with a fixed go-live date of 30 April. The signed scope covers the move of 15 databases. In a meeting, Carla, the customer's chief technology officer, asks you to add 12 more databases to the same phase. You estimate that this adds three weeks of work, and the team has no spare capacity. The contract needs a written change request for any scope change, and the customer's sponsor approves it. Write a reply of two to four sentences to Carla, to send after the meeting.

Write your answer in your own words.

## CL-0318 · Cloud Computing · Automatic remediation setup · ranking · difficulty 1

You are a consultant at a customer. The customer wants AWS Config to find S3 buckets that allow public access, and to fix them automatically, with up to 3 retries if a fix fails. AWS Config is already recording S3 buckets in the account. Rank these four actions in the order they must be done, first to last.

Rank from first/best to last/worst:

- A. Add a Config rule that checks S3 buckets for public access.
- B. For that rule, choose automatic remediation, pick the remediation action, and enter 3 retries.
- C. Save the remediation settings.
- D. After a noncompliant bucket is found, check the status of the remediation run for that bucket.

## CL-0319 · Information Security · Pipeline credentials · ranking · difficulty 2

You are a consultant at a customer. A pipeline in a code-hosting service must deploy to the customer's AWS account. The customer's security lead wants the choice that lowers the risk of stolen credentials the most. Rank these three ways to give the pipeline access from most secure to least secure.

Rank from first/best to last/worst:

- A. An IAM role that the pipeline assumes through an OpenID Connect identity provider, with a trust policy limited to one repository and branch.
- B. An IAM user with an access key stored as an encrypted secret in the pipeline service and rotated every 90 days.
- C. An IAM user with an access key written in a configuration file inside the code repository.

## CL-0320 · Cloud Computing · Proving logs are unchanged · rating · difficulty 2

You are a consultant at a customer. An auditor asks for evidence that the CloudTrail log files of the coming 12 months are not changed or deleted after CloudTrail delivers them. The customer has a trail that delivers logs to an S3 bucket. Log file integrity validation is currently off. The customer's security lead has approved you to change the trail.

**Action:** Turn on log file integrity validation for the trail now, so that CloudTrail delivers hourly digest files to the trail's bucket. Before each audit, run the AWS CLI validation for the audit period and give the auditor the results.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0321 · Cloud Computing · Alarm when a job stops reporting · single · difficulty 2

You are a consultant at a customer. A data loading job runs all day and publishes the custom metric RowsLoaded every minute. An alarm must move to the ALARM state when RowsLoaded stays below 1 for three periods, and also when the job crashes and stops publishing data. The alarm uses the default setting for missing data. When the job crashed last week, the alarm went to INSUFFICIENT_DATA and nobody was paged, because the paging action is attached to the ALARM state. Which missing-data setting should the team choose?

Choose one:

- A. Treat missing data as notBreaching, so a stopped job leaves the alarm in the OK state.
- B. Treat missing data as breaching, so that missing data points count as bad and move the alarm to ALARM.
- C. Treat missing data as ignore, so that the alarm keeps its current state while data is missing.
- D. Keep the default and attach the paging action to the INSUFFICIENT_DATA state too, so that a crash pages the team.

## CL-0322 · Technical Communication · Explaining a compliance finding · short · difficulty 2

You are a consultant at a customer. Elena, the customer's chief executive, is not technical. An AWS Config rule reported that 3 S3 buckets are noncompliant, because public access is not blocked on them, so their files could be read by anyone on the internet. The files in all 3 buckets are internal sales reports. Your team has fixed 2 of the buckets. The third belongs to the marketing team, whose lead, Ahmed, must approve the change by Thursday because a campaign uses it. The access logs show no sign that anyone outside the company read the files, and Elena only needs to be informed. Write a message of two to four sentences to Elena that explains the situation. Do not use technical terms such as Config rule, S3, bucket or noncompliant.

Write your answer in your own words.

## CL-0323 · Cloud Computing · Reducing alarm noise · ranking · difficulty 3

You are a consultant at a customer. Four web servers each have a CloudWatch alarm for high CPU, named web1 to web4. A fifth alarm, DeploymentInProgress, is in the ALARM state while a release runs. Each CPU alarm now sends its own notification, so a busy period sends up to four messages. The on-call team wants three things: (1) one notification per situation, (2) a notification only when at least two of the four servers are in ALARM, and (3) no notification while DeploymentInProgress is in ALARM. In every design except D, the four CPU alarms keep no notification action of their own. Rank these four designs from best to worst, by how many of the three wishes each one meets.

Rank from first/best to last/worst:

- A. One composite alarm with the rule AT_LEAST(2, ALARM, (web1, web2, web3, web4)) AND NOT ALARM(DeploymentInProgress), which notifies the SNS topic.
- B. One composite alarm with the rule AT_LEAST(2, ALARM, (web1, web2, web3, web4)) only, which notifies the SNS topic.
- C. One composite alarm with the rule ALARM(web1) OR ALARM(web2) OR ALARM(web3) OR ALARM(web4), which notifies the SNS topic.
- D. Keep the four CPU alarms as they are, each one notifying the SNS topic.

## CL-0324 · Information Security · Long-lived keys on laptops · single · difficulty 2

You are a consultant at a customer. Fifteen engineers use IAM user access keys stored on their laptops to run the AWS CLI. The security team found that a lost laptop would give an attacker working keys that never expire. The customer wants the change that most reduces this risk for human users. Which change fits best?

Choose one:

- A. Ask engineers to rotate their access keys once a year, and record each rotation date in a shared sheet that the team reviews.
- B. Move the keys from the laptops to a file server that all engineers can read, so that no laptop holds a key any longer.
- C. Give each engineer a second access key, so that one key can be deactivated at once if a laptop is lost or stolen.
- D. Stop giving engineers long-term access keys, have them use temporary credentials for CLI sessions, and remove the old keys.

## CL-0325 · Workstyles · Saying no with options · rating · difficulty 2

You are a consultant on a customer project that is in week 5 of 8, with go-live on Friday 12 March. The signed scope covers the migration of 20 servers. The contract says a scope change needs a written change request that the customer's sponsor, Mei, approves. Ravi, the customer's product manager, asks in a message for a reporting dashboard that is not in the scope. You estimate the dashboard at 6 working days. The team has no spare time, so it would move go-live to Monday 22 March unless other work is dropped.

**Action:** Reply: "Hi Ravi, thanks for the idea. The dashboard is not in the signed scope. Building it would take about 6 working days and would move go-live from Friday 12 March to Monday 22 March, unless Mei chooses other work of the same size to drop. I can send you a one-page change request today with the effort and the date impact, for Mei to approve or decline. The 20-server migration stays on its current dates in the meantime."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

