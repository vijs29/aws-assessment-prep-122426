# Question bank — batch 2 (CL-0026 to CL-0050): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0026 — A, B, C, D

Firm part of the order: D is last because it cannot meet the deadline. A before B follows from the cost goal and from the clips being safe to run again. B before C is judgment, based on the wish not to write a scheduler.

AWS says AWS Batch plans, schedules and runs containerized batch workloads on Spot or On-Demand Instances and provisions compute in response to submitted jobs. For Spot, AWS Batch advises diversifying instance types and setting automated retries (at least 1 to 3 is recommended, up to 10 are allowed), and it advises keeping jobs short (30 minutes or less); 20-minute jobs fit that. AWS lists containerized and batch workloads as good fits for Spot. A is cheapest because every clip can be repeated. B has the same managed scheduling at On-Demand cost. C keeps 100 servers running all day and needs a scheduler the team must write and maintain; that ranking is judgment, not an AWS statement. D converts one clip at a time, so 2,000 clips of 20 minutes need about 667 hours, which cannot meet an 8-hour deadline (arithmetic from the stem). C can meet the deadline: 100 instances with 20 clips each need about 6.7 hours (arithmetic from the stem), but it pays for On-Demand servers all day.

Sources:
- What is AWS Batch?: https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html
- Use Amazon EC2 Spot best practices for AWS Batch: https://docs.aws.amazon.com/batch/latest/userguide/bestpractice6.html
- Automated job retries (AWS Batch): https://docs.aws.amazon.com/batch/latest/userguide/job_retries.html
- Best practices for Amazon EC2 Spot: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html

## CL-0027 — B

AWS states that an explicit deny in the identity-based policy, an SCP, or a resource control policy overrides the allow, and that the enforcement code returns a final Deny as soon as it finds one applicable explicit deny. SCPs apply to the IAM users and roles of member accounts. So the allows in the identity-based policy and the boundary do not matter here. A is wrong because allows never override an explicit deny. C is wrong because SCPs restrict IAM users and roles in member accounts, not only the root user. D is wrong because the SCP deny alone is enough.

Sources:
- Policy evaluation logic: https://docs.aws.amazon.com/IAM/latest/UserGuide/AccessPolicyLanguage_EvaluationLogic.html
- How AWS enforcement code logic evaluates requests to allow or deny access: https://docs.aws.amazon.com/jp_ja/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html
- Service control policies (SCPs): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

## CL-0028 — model reply below

Model reply: Hi Maria, nothing went wrong, and no setting was changed. The higher bill comes from the three-day Black Friday sale: traffic was four times normal, so our web servers grew automatically from 6 to 24 and went back to 6 within a day after the sale. That is what they are set up to do, so customers were served during our highest sales of the year, and we paid for the extra servers only while we needed them. I will send you a cost-by-day report on Monday so you can see it day by day.

A good reply includes:
- Answers the question first: nothing went wrong and no setting was changed
- Gives the cause in plain words: Black Friday traffic four times normal, servers grew from 6 to 24 and went back to 6
- Links the cost to a business benefit: highest sales of the year, extra servers paid for only while needed
- Names the next step with a day: the cost-by-day report on Monday
- Avoids technical terms that a finance reader would not know

This is a judgment question with no AWS source. The best reply answers the worry in the first sentence, gives the cause in everyday words with the numbers from the stem, ties the cost to something the vice president values (sales served, paying only when needed), and gives a dated next step. It does not use words such as scaling policy or instance, and it does not blame anyone.

Sources: none (judgment question)

## CL-0029 — D

AWS says reserved concurrency acts as both a lower and an upper bound, that it can be used to limit concurrency to prevent overwhelming downstream resources such as database connections, and that it has no additional charge. Provisioned concurrency instead keeps a set number of execution environments pre-initialized to reduce cold-start latency and does incur additional charges; AWS names reserved concurrency, not provisioned concurrency, as the setting to limit how high a function can scale. With the function reading from an SQS queue, AWS says that when an invocation fails because of throttling, Lambda backs off and keeps retrying the message, and a message that is not processed reappears in the queue after the visibility timeout, so orders wait instead of being lost. A longer timeout and more memory do not limit how many copies run at the same time. Choosing 150 is judgment: it leaves some connections free, and the exact value would be tuned.

Sources:
- Configuring reserved concurrency for a function: https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html
- Configuring provisioned concurrency for a function: https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html
- Handling errors for an SQS event source in Lambda: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html

## CL-0030 — A, B, C, D

Firm part of the order: A is first and D is last. B before C is judgment: B tells people the same day, and C tells them only after the expiry.

This is a judgment question with no AWS source. A is best: it reaches a named person today, gives the evidence, asks who owns the certificate, and offers help, and it leaves the change to the owner. B raises the issue the same day but gives no details and no named owner, so it may be ignored. C records the issue, but the meeting is three weeks away and the certificate expires in five days, so nobody who can act hears about it in time. D leaves a known deadline with no one told and nothing recorded. The order of B, C and D is judgment.

Sources: none (judgment question)

## CL-0031 — A, B, C, D

Firm part of the order: A and B come before C and D. A before B is judgment, because A has no effect on users while B can fail a request in progress. C before D is judgment, because C loses only compute time and D loses data.

AWS recommends Spot Instances for stateless, fault-tolerant, flexible applications and lists containerized workloads, CI/CD and stateless web servers among its examples. AWS says Spot is not suitable for inflexible, stateful, fault-intolerant, or tightly coupled workloads. A and B are stateless and fault-tolerant. A is first because no user sees an interruption, while a request in progress on a stopped web server fails and must be tried again (judgment). C is tightly coupled and restarts from the beginning, which wastes up to 10 hours of compute but loses no data. D is stateful and holds the only copy of its data on local storage, so one interruption loses the data for good. Placing C above D is judgment, not an AWS statement.

Sources:
- Best practices for Amazon EC2 Spot: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html

## CL-0032 — A, B, C, D

Firm part of the order: A is first and D is last. B before C follows from least privilege: B covers one service, C covers every service.

AWS recommends granting only the permissions required to perform a task, and recommends temporary credentials instead of long-term access keys; AWS also says there is no need to distribute long-lived IAM user credentials to workloads running on AWS. For Lambda, the execution role grants the function its permissions and Lambda assumes it automatically, and AWS advises narrowing the policy to only the required permissions before production. A is the narrowest. B covers every table but only one service. C gives access to every service. D gives the same administrator access as C and also adds a long-term key stored in a setting that others can read. Ranking C above D, and B above C, follows least privilege and temporary credentials.

Sources:
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/IAMBestPractices.html
- Lambda operator guide: grant least privilege to the execution role: https://docs.aws.amazon.com/lambda/latest/operatorguide/least-privilege-iam.html

## CL-0033 — A

AWS says predictive scaling is well suited to cyclical traffic, such as high use during business hours and low use in the evening, and to applications that take a long time to initialize. AWS says a workload fits when it has recurring load patterns specific to the day of the week or time of day, and that the metric needs at least 24 hours of data before forecasting starts (the group here has weeks). It analyzes historical load to forecast capacity and launches capacity in advance, while dynamic scaling alone is reactive. A target tracking policy alone reacts only after load has risen, so it still lags by the warm-up time. Running at peak size all day meets the need but pays for peak all day. One large server removes redundancy and does not follow the daily pattern.

Sources:
- Predictive scaling for Amazon EC2 Auto Scaling: https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html
- Target tracking scaling policies for Amazon EC2 Auto Scaling: https://docs.aws.amazon.com/en_us/autoscaling/ec2/userguide/as-scaling-target-tracking.html
- How predictive scaling works: https://docs.aws.amazon.com/autoscaling/ec2/userguide/predictive-scaling-policy-overview.html

## CL-0034 — 5 (accepted: 4 to 5)

AWS says the default Auto Scaling health check type is the EC2 check, which looks at whether the instance is running and at its status checks, and that Auto Scaling ignores Elastic Load Balancing health check results by default. After you turn ELB health checks on, an instance that the load balancer reports as unhealthy is marked unhealthy and replaced. AWS says the default grace period is 300 seconds in the console and 0 seconds when a group is created with the CLI or an SDK, so setting 300 seconds is a real change for this group. AWS describes the grace period as the time to keep a new instance in service before replacing it for failing checks, and warns that a value set too high reduces the effectiveness of the checks. A grace period of 300 seconds covers the 2-minute start with margin; choosing that value is judgment, not an AWS statement. It is not a lower score because both parts of the action fit the facts.

Sources:
- Health checks for instances in an Auto Scaling group: https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-checks-overview.html
- Set the health check grace period for an Auto Scaling group: https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-check-grace-period.html

## CL-0035 — 2 (accepted: 1 to 3)

AWS says SCPs do not grant permissions, that they affect only member accounts, and that they have no effect on users or roles in the management account. An SCP that denies other Regions, attached to the organization root, would therefore restrict the 30 member accounts but not the management account. The policy itself is sound for the 30 member accounts, so the score is not the lowest possible, but its claim that the rule covers every account, including the management account, is false. The customer would believe a rule is enforced that is not. A fix would need another control for the management account; that is judgment, not an AWS statement. The score is 2 because the security lead named administrators of the management account as the case to control, and the reply tells the lead the opposite of the truth for that case (judgment); a score of 1 or 3 is accepted.

Sources:
- Service control policies (SCPs): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

## CL-0036 — A, B, C, D, E

AWS lists this sequence as consecutive numbered steps for a scale-in with a termination lifecycle hook (steps 4 to 6 on the page); the page describes draining as part of the deregistration in step 4 and the wait state in step 5: the terminating instance is first deregistered from the load balancer, and with connection draining it waits for existing connections to drain. The hook then puts the instance into the Terminating:Wait state and a custom action runs. The instance stays in the wait state until the action is completed or the timeout ends (one hour by default). Then the instance moves to Terminating:Proceed and is terminated.

Sources:
- How lifecycle hooks work in Amazon EC2 Auto Scaling groups: https://docs.aws.amazon.com/autoscaling/ec2/userguide/lifecycle-hooks-overview.html

## CL-0037 — 3 (accepted: 2 to 4)

This is a judgment question with no AWS source. The reply is in plain words, it gives the true cause, and it is honest that the problem can happen again and that nothing is decided. It does not say how often it may happen or how large the risk is, it does not say what the team will do, it gives no date for a decision, and it does not tell Tomas what choice he has or what each choice costs. A COO needs those three things to decide, so a better reply would add the cost of the alternative and a date.

Sources: none (judgment question)

## CL-0038 — C

AWS says an instance refresh replaces the instances in an Auto Scaling group with new ones based on a new configuration, such as a launch template version with a new AMI. AWS also says that a minimum healthy percentage of 100 percent makes the refresh launch new instances before it terminates old ones, so the desired capacity is maintained at all times. AWS describes the maximum healthy percentage as the share of the desired capacity that the group can grow to while it replaces instances, with at most 100 points between minimum and maximum, so 110 percent is allowed and gives room to launch new servers first. Ending all servers at once removes the capacity. Patching by hand leaves the group on the old AMI and is not repeatable. Deleting the first group before checking the new servers gives up the ability to go back (judgment).

Sources:
- How an instance refresh works in an Auto Scaling group: https://docs.aws.amazon.com/en_en/autoscaling/ec2/userguide/instance-refresh-overview.html

## CL-0039 — A

AWS says a permissions boundary sets the maximum permissions that an identity-based policy can grant, that it does not grant permissions on its own, and that the effective permissions are the intersection of the two policy types. The only action family allowed by both policies is s3:*. The iam:* actions are outside the boundary, and the ec2:* actions are not granted by the identity-based policy.

Sources:
- Permissions boundaries for IAM entities: https://docs.aws.amazon.com/en_us/IAM/latest/UserGuide/access_policies_boundaries.html
- How AWS enforcement code logic evaluates requests to allow or deny access: https://docs.aws.amazon.com/jp_ja/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/IAMBestPractices.html

## CL-0040 — A, B, C

Firm part of the order: A is first because AWS patches the infrastructure. B before C is judgment: C has all the server work of B and adds custom container management.

AWS says that with Fargate the customer is not responsible for securing the compute infrastructure, and that Fargate provisions and patches the infrastructure that runs the containers; AWS also says you no longer provision, configure or scale clusters of virtual machines. On ECS with EC2 the customer is responsible for the instance AMI, including patching and hardening, and for the ECS agent. Option C needs the same instance work and also custom scripts instead of an AWS container service; that ranking is judgment, not an AWS statement.

Sources:
- Architect for AWS Fargate for Amazon ECS: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html
- AWS shared responsibility model for Amazon ECS: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-shared-model.html

## CL-0041 — 1 (accepted: 1 to 2)

This is a judgment question with no AWS source. Noticing the cost is good initiative, but stopping resources that belong to someone else breaks the customer's own rule, and you do not know what the instances do or whether stopping them loses data. Telling the customer afterwards in a weekly report is too late to undo harm. A better action is to send the account administrator the list with the estimated cost and ask who owns the instances, and to follow up on a set day.

Sources: none (judgment question)

## CL-0042 — C

AWS lists ALBRequestCountPerTarget as a predefined metric for target tracking (average request count per target of the group). AWS says the metric value must increase or decrease in proportion to the number of instances in the group, and that the number of requests received by the load balancer does not change with the utilization of the group, so the total request count is not suitable. A count of 5xx errors does not fall in proportion when servers are added, and an SQS queue is not part of this application (judgment).

Sources:
- Target tracking scaling policies for Amazon EC2 Auto Scaling: https://docs.aws.amazon.com/en_us/autoscaling/ec2/userguide/as-scaling-target-tracking.html

## CL-0043 — A, B, C, D, E

Firm part of the order: A before B, B before C, and C before E are required. D before E follows from the requirement not to break production.

AWS says IAM Access Analyzer policy generation reviews CloudTrail logs for a period of up to 90 days and creates a policy template of what the entity used, and that you need a CloudTrail trail that logs events for the account. AWS says to review the generated policy and customize it, and notes limits: iam:PassRole is not tracked by CloudTrail and is not included, and action-level activity for data events such as S3 data events is not identified. AWS also says policy generation does not support trails that AWS Control Tower creates, which is why the stem names the account's own trail. So the trail comes first, then generation, then review. The customer's requirement not to break production puts the test before the change in production, and the broad policy is detached only after the narrow one works (judgment on the last two steps).

Sources:
- IAM Access Analyzer policy generation: https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-generation.html
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/IAMBestPractices.html
- Lambda operator guide: grant least privilege to the execution role: https://docs.aws.amazon.com/lambda/latest/operatorguide/least-privilege-iam.html

## CL-0044 — model reply below

Model reply: Hi Priya, a 3-hour conversion cannot run in one Lambda function, because Lambda stops a function after at most 30 minutes. I recommend AWS Batch instead: it can run your existing container image, queue the 200 jobs, and start the compute they need, which can be EC2 (including Spot) or Fargate. I will set up a small Batch test with five of your real files this week and send you the run time and cost.

A good reply includes:
- States the limit: Lambda stops a function after at most 30 minutes, and a conversion takes about 3 hours
- Recommends AWS Batch or another container-based service and says what it does (queues the jobs and provisions compute)
- Notes that the existing container image can be reused
- Gives a concrete next step with a time, such as a Batch test with real files this week
- Is polite and does not blame the proposal

AWS documents a maximum Lambda timeout of 1,800 seconds (30 minutes), so a 3-hour conversion cannot finish in one function. AWS says AWS Batch runs containerized batch workloads, provisions compute in response to submitted jobs, and can scale compute on EC2 instances and Fargate. The best reply states the limit with the numbers, recommends one alternative with a plain reason, notes that the container image is reused, and gives a dated next step. Splitting each file into pieces of under 30 minutes is another possible design, but it needs code changes the stem does not mention (judgment).

Sources:
- Configure Lambda function timeout: https://docs.aws.amazon.com/en_us/lambda/latest/dg/configuration-timeout.html
- What is AWS Batch?: https://docs.aws.amazon.com/batch/latest/userguide/what-is-batch.html

## CL-0045 — A, B, C, D

Firm part of the order: A first and D last are firm. B before C follows from the first rule: B still has 2 servers after the failure and C has none. C before D follows from the second rule: C and D both have no capacity after the failure, and only C can serve peak traffic when no zone fails.

AWS recommends spanning an Auto Scaling group across multiple Availability Zones, and says that when an Availability Zone becomes unhealthy the group launches new instances in the other enabled zones. In A, losing a zone leaves 4 of 6 servers, which is still the peak capacity needed. In B, losing a zone leaves 2 of 4 servers, so half the peak capacity is available at once, and the group then launches replacements in the other zone. In C, all 4 servers are in the failed zone and there is no other enabled zone to launch in. D has only 1 server, so it cannot serve peak traffic even without a failure, and it is also lost with its zone. C and D both have zero capacity after the failure, so the second rule in the stem separates them: C can serve peak traffic when no zone fails and D cannot (arithmetic from the stem).

Sources:
- Resilience in Amazon EC2 Auto Scaling: https://docs.aws.amazon.com/autoscaling/ec2/userguide/disaster-recovery-resiliency.html

## CL-0046 — A, B, C, D

Firm part of the order: A is first and D is last. B before C is judgment: B uses the developer's existing identity and can be removed, while C creates a new long-term key and sends it through chat.

AWS recommends relying on temporary credentials instead of long-term access keys, and recommends granting only the permissions required to perform a task. A does both: the role has only the needed actions and its session ends by itself. B gives far more than needed, and relies on someone remembering to remove it. C creates a new administrator identity with a long-term key and shares the key in a chat message. D publishes a long-term administrator key to anyone who can read the wiki. The order of B, C and D is judgment, not an AWS statement.

Sources:
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/IAMBestPractices.html

## CL-0047 — model reply below

Model reply: Hi Elena, yes, for this job it is safe, with one honest limit: the cheaper servers can be taken back at any time, but our job saves its progress and restarts only the lost part on another server. In 20 nights of tests, servers were taken back on 4 nights and the job finished about 10 minutes later, so the report was still ready well before 6 a.m., and the monthly cost of the job falls by about 60 percent. I will send you a short report after the first month to confirm that it works as expected.

A good reply includes:
- Answers the question first: yes, it is safe for this job
- Explains the risk in plain words: the servers can be taken back and the lost part is repeated
- Gives the effect in business terms from the tests: about 10 minutes later, report still ready before 6 a.m.
- States the benefit: monthly cost about 60 percent lower
- Says that the figures come from tests and does not promise that servers will never be taken back
- Gives a dated or timed next step, such as a report after the first month

This is a judgment question with no AWS source. The best reply gives the answer first, explains the one risk in everyday words, ties it to the deadline the executive cares about (6 a.m.), states the saving, says that the figures come from 20 nights of tests, and promises a follow-up. It does not use terms such as Spot, interruption, or checkpoint, and it does not promise that servers will never be taken back.

Sources: none (judgment question)

## CL-0048 — D

AWS says instance scale-in protection controls which instances Auto Scaling can terminate during a scale-in, and that it does not protect instances from health check replacement, Spot Instance interruptions, or manual termination. The statements about business hours and a one-hour expiry in the other options are not in the AWS page. The statement about the load balancer is wrong because AWS lists health check replacement as not covered at all.

Sources:
- Use instance scale-in protection to control instance termination: https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-instance-protection.html
- Health checks for instances in an Auto Scaling group: https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-checks-overview.html

## CL-0049 — model reply below

Model reply: Hi Sam, while working on my task I read the nightly backup report, and the payroll database backup failed on each of the last two nights, so the newest restore point is two days old. You may already be working on this. Could you confirm who owns it and when it will be fixed? I can look at the failure logs with your team today if that helps, and I will check with you again tomorrow at 10 a.m.

A good reply includes:
- States what you saw, with the evidence: payroll database backup failed on each of the last two nights, in the nightly report
- States the risk: the newest restore point is two days old
- Acknowledges that the team may already know, and does not blame anyone
- Asks who owns it and when it will be fixed, and offers help without changing anything
- Sets a time to follow up

This is a judgment question with no AWS source. Initiative here means raising an issue that is not in your assignment, with evidence and its risk, to the person who can decide, and offering help while leaving the fix to the owner. A good message is short, factual and without blame, asks for an owner and a date, and names a follow-up time.

Sources: none (judgment question)

## CL-0050 — B

AWS says provisioned concurrency keeps a set number of execution environments pre-initialized so they respond immediately, that it is useful for reducing cold-start latency, and that it incurs additional charges. Reserved concurrency sets capacity aside for a function and acts as a limit, but AWS does not describe it as pre-initializing environments, and it has no additional charge. A longer timeout does not make a request faster. Placing a queue between the API and the function would make the API wait for a response and does not remove the start-up time (judgment).

Sources:
- Configuring provisioned concurrency for a function: https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html
- Configuring reserved concurrency for a function: https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html

