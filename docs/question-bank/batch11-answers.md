# Question bank — batch 11 (CL-0251 to CL-0275): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0251 — A, B, C, D

Firm part of the order: A is first and D is last. B before C follows from the stated rule that breaking requirement (1) is worse than breaking requirement (3). D meets none of requirements (1), (2) and (4) as written.

AWS describes canary deployments as a shift of a small share of traffic, a bake time, and then the rest, with alarm-based rollback and quick rollback to the original version. Option A meets all four requirements: 10 percent first, alarms, 10 + 15 + 10 minutes is well under one hour, and the old version runs until the bake time ends. AWS says linear deployments move traffic in equal increments with a bake time between steps, so B limits exposure, but ten steps of 15 minutes is far more than one hour. AWS says blue/green keeps the blue revision running until the bake time expires, but the production shift in C goes from 0 to 100 percent, so it breaks the 10 percent limit. AWS says the circuit breaker acts on tasks that fail to reach RUNNING or fail health checks, so, with no deployment alarms configured as the option says, D does not give a 10 percent traffic share and does not react to error or latency alarms. The team's rule in the stem puts B above C: B breaks only the one-hour limit, while C breaks the 10 percent limit and D breaks three requirements. That ranking rule comes from the stem, not from an AWS statement.

Sources:
- Amazon ECS canary deployments: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/canary-deployment.html
- Amazon ECS linear deployments: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-linear.html
- Amazon ECS blue/green deployments: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-blue-green.html
- How the Amazon ECS deployment circuit breaker detects failures: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html

## CL-0252 — B

AWS says a task that does not reach RUNNING counts as a failure. The default threshold type is BOUNDED_PERCENT with a value of 50: ECS multiplies the value by the desired count (50 percent of 10 is 5) and limits the result to a minimum of 3 and a maximum of 200. When the failure count equals the threshold the deployment is marked FAILED, and with rollback on, ECS rolls back to the most recent COMPLETED deployment. Option A uses the minimum of 3, which applies only when 50 percent of the desired count is lower than 3. Option C ignores the 50 percent default. Option D is wrong because tasks that never reach RUNNING are counted.

Sources:
- How the Amazon ECS deployment circuit breaker detects failures: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html

## CL-0253 — 1 (accepted: 1 to 2)

AWS defines minimum healthy percent as the lower limit of healthy tasks (rounded up) and maximum percent as the upper limit of running tasks (rounded down), both as a percent of the desired count. With 4 tasks, 100 percent and 100 percent mean the scheduler may neither stop a task (it would drop below 4) nor start a task (it would go above 4). AWS says you should make sure the scheduler can stop or start at least one task when a deployment starts, and that a deployment stuck by an invalid configuration produces a service event message. So the releases would not progress. The requirements to keep 4 healthy tasks and to add no tasks cannot both be met by a rolling update.

Sources:
- Deploy Amazon ECS services by replacing tasks: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-ecs.html

## CL-0254 — D

AWS says that with tag immutability turned on, a push of an existing tag returns ImageTagAlreadyExistsException, and that it applies to all tags. AWS also describes an Immutable setting with an Immutable tag exclusion box: you enter tag names or wildcards there to enable tag updates for a few immutable tags, such as latest. AWS describes the opposite setting, Mutable with a Mutable tag exclusion box, as the way to disable updates for a few listed tags while all others can be overwritten. That fits the rule exactly. Option A is wrong because a lifecycle policy expires images by count or age and does not stop an overwrite. Option B breaks the rule that latest stays in this repository. Option C would protect only the tag names that were listed, and the names vary, so the team could not list them in advance.

Sources:
- Preventing image tags from being overwritten in Amazon ECR: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html

## CL-0255 — B, C, A, D, E

Firm part of the order: AWS lists the signing profile and the IAM permissions as what you must have before you configure managed signing, then the rule, then the push, then the status check.

AWS says managed signing signs images as they are pushed, using AWS Signer. Before you can configure managed signing, AWS says you must have a Signer signing profile (in the same Region as the registry) and IAM permissions for the pushing identity, including signer:SignPayload on the signing profile. Only then do you create the signing rule, which names the profile and optional repository filters. The image is signed when it is pushed to a matching repository, and the status check needs a pushed image. The stem adds that the permission names the profile, so the profile comes first.

Sources:
- Managed signing - Amazon ECR: https://docs.aws.amazon.com/AmazonECR/latest/userguide/managed-signing.html

## CL-0256 — A

AWS says the task execution role grants the Amazon ECS container agent and the Fargate agent permission to make AWS API calls on your behalf. Referencing sensitive data from Secrets Manager secrets is one of its listed uses, and secretsmanager:GetSecretValue is the required permission. The Secrets Manager page for environment variables says the task definition must use a task execution role with the additional permissions for Secrets Manager. AWS also says these permissions are not directly accessible to the containers. The task role holds the permissions the application code needs, but here the agent fetches the secret before the container starts, so options B, C and D name the wrong identity.

Sources:
- Amazon ECS task execution IAM role: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html
- Pass Secrets Manager secrets through Amazon ECS environment variables: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html

## CL-0257 — model reply below

Model reply: Hi Priya, thank you for raising this, and I want to fix the right thing before the sale in three weeks. Which worry is closest to yours: the website being down during the sale, a faulty release reaching customers, or someone getting into customer data? Could we take 20 minutes tomorrow or Thursday so you can tell me what you have seen? After that I will send you a short list of the top two risks and what we will do about each by Friday.

A good reply includes:
- Thanks Priya and shows the three-week deadline is understood
- Asks a specific question and offers concrete example choices of what safer could mean
- Proposes a short, dated conversation instead of waiting
- States the next step and when she will receive it
- Uses plain words with no unexplained technical terms

A vague request needs a narrow question with examples, so the reader can answer quickly. The best reply names the deadline, offers choices in business words, proposes a short time to talk, and says what she will get and when. It does not guess, and it does not use terms such as deployment strategy or image scanning. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0258 — B, C, A, D

AWS defines minimum healthy percent as the lower limit of running and healthy tasks during a rolling deployment, as a percent of the desired count, rounded up. With 4 tasks the floors are: 100 percent gives 4 tasks (B), 75 percent gives 3 tasks (C), 50 percent gives 2 tasks (A), 25 percent gives 1 task (D). The maximum percent only sets the upper limit of tasks and does not change the guaranteed floor.

Sources:
- Deploy Amazon ECS services by replacing tasks: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-ecs.html

## CL-0259 — C

AWS says cluster control plane logs are not sent to CloudWatch Logs by default and each log type must be turned on separately, so A is wrong. AWS says Kubernetes audit logs provide a record of the individual users, administrators, or system components that have affected your cluster, which is the question here, so C is right. AWS describes CloudTrail log file integrity validation as a way to find out whether log files changed after delivery, not as a record of Kubernetes changes, so D is wrong. The audit type is the one AWS describes for this purpose, so B is not the best answer.

Sources:
- Send control plane logs to CloudWatch Logs - Amazon EKS: https://docs.aws.amazon.com/us_en/eks/latest/userguide/control-plane-logs.html
- Validating CloudTrail log file integrity: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html

## CL-0260 — model reply below

Model reply: Hi Marcus, thank you for being direct yesterday. I want the plan to match how production really runs, and I do not yet know which parts are wrong. Could we meet for 30 minutes tomorrow so you can walk me through the two or three points that worry you most? I will change what I can, and for anything I cannot change I will tell you plainly why, before Thursday's meeting.

A good reply includes:
- Thanks him for the feedback without defending or blaming
- Says the goal is a plan that fits real production
- Asks for his specific concerns
- Proposes a short private meeting before the next weekly meeting
- Promises to change what is possible and explain what is not

The best message stays calm, does not argue about tone, and turns a general complaint into specific points. It offers a short one-to-one talk before the next group meeting, so he is not asked to give in publicly. It also promises a clear answer on each point, which respects his knowledge of production. It does not escalate to his manager and does not repeat the plan. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0261 — B

AWS says a minor version has standard support for 14 months and then extended support for 12 months. The default upgrade policy for all new and existing clusters is EXTENDED, so the cluster enters extended support. AWS says there is an additional cost for clusters running in extended support, and that the automatic upgrade happens at the end of extended support (or at the end of standard support only if extended support is disabled). Four months is inside the 12-month extended period, so the cluster keeps running on its version and is not upgraded automatically.

Sources:
- Understand the Kubernetes version lifecycle on EKS: https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html

## CL-0262 — 4 (accepted: 3 to 5)

AWS says the aws-auth ConfigMap method is deprecated and replaced by the Cluster Access Management API, and recommends access entries and access policies for new clusters. AWS also says that you can scope an access policy to all resources on a cluster or to named namespaces. AWS also says this removes the need for cluster-admin permission for the creator identity, and that you can add it back for break-glass use. So the plan follows the AWS guidance on access entries, least privilege and the creator permission. It is not a 5 because it removes every emergency admin path, which is a risk if the platform team's role is misconfigured and nobody can fix access. The stem says role changes take about two days, so a broken platform role could leave the cluster without an administrator for that time. A planned break-glass role would be better. The last point is judgment, not an AWS statement.

Sources:
- Cluster access management - Amazon EKS best practices: https://docs.aws.amazon.com/eks/latest/best-practices/cluster-access-management.html
- Associate access policies with access entries - Amazon EKS: https://docs.aws.amazon.com/eks/latest/userguide/access-policies.html

## CL-0263 — 5 (accepted: 4 to 5)

AWS says log file integrity validation lets you determine whether a log file was modified, deleted or unchanged after delivery. CloudTrail delivers an hourly signed digest file that holds hashes of the log files, using SHA-256 and SHA-256 with RSA. The validate-logs command needs the trail ARN and a start time, reads the digest and log files from the original S3 location, and prints INVALID statuses for modified or missing files. With the verbose option it also lists valid files, so the auditor sees the complete result. The plan uses the correct tool with the S3 permissions that AWS lists. AWS also says the command is Region specific, and that an --account-id option is needed only for organization trails, which this trail is not.

Sources:
- Validating CloudTrail log file integrity: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html
- Validating CloudTrail log file integrity with the AWS CLI: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-cli.html

## CL-0264 — A, B, C, D

Firm part of the order: A and B come before C, and C comes before D. A before B follows from the stem: the cluster has no OIDC provider and the team wants the least extra setup.

AWS says both EKS Pod Identity and IAM roles for service accounts let you scope IAM permissions to a service account, so only pods that use that service account get them. AWS says Pod Identity is simpler than IAM roles for service accounts because it does not use OIDC identity providers, and it is supported here because the nodes are Linux EC2 instances. A ranks above B because the stem says there is no OIDC provider and the team wants the least extra setup; B would need one. That tie-break comes from the stem, not from an AWS statement. The node role in C gives the permission to every pod on those nodes, which breaks the stated rule. The public bucket in D gives access to everyone, which is the worst result.

Sources:
- EKS Pod Identity: https://docs.aws.amazon.com/en_us/eks/latest/userguide/pod-identities.html
- IAM roles for service accounts - Amazon EKS: https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html

## CL-0265 — 3 (accepted: 2 to 4)

The reply is polite and does ask for clarification, which is better than guessing. It is weak because the question is open, so Elena must work out what to say. It does not offer the three likely meanings, it does not mention the Friday release, and it gives no time for a call or a next update. A better reply would name the three options, ask which one hurts most, and propose a short call before the release. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0266 — A

AWS says only content pushed or restored after replication is configured is replicated, and that preexisting content is not replicated. To replicate preexisting images, AWS says to use replication backfill, which replicates images that you pushed before you configured replication. So B is wrong. Option C is wrong because AWS says repository policies and lifecycle policies are not replicated and have effect only on the repository they belong to. Option D is wrong because AWS describes tag immutability only as affecting replicated images that have the same tag as an existing image, not as blocking existing images.

Sources:
- Private image replication in Amazon ECR: https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication.html
- Replication backfill - Amazon ECR: https://docs.aws.amazon.com/AmazonECR/latest/userguide/replication-backfill.html

## CL-0267 — D

AWS says an organization trail logs events for the management account and all member accounts. You must sign in to the management account or a delegated administrator account to create it. Users in member accounts can see the trail but cannot delete it, turn logging on or off, or change what it logs. When an account joins the organization, the trail is added and logging starts automatically. Option A leaves control with each team. Option B logs only the management account. Option C is wrong because a member account cannot create an organization trail.

Sources:
- Creating a trail for an organization: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html

## CL-0268 — 4 (accepted: 3 to 5)

The plan takes ownership. It moves from a one-line rejection to a short private talk, prepares likely concerns with options, and asks which requirement is failed. This is the right way to work with a stakeholder who gives few reasons. It is not a 5 because the platform lead needs a decision by Friday and learns about the risk to the date only on Friday morning. A better plan would tell the platform lead on Tuesday or Wednesday that the date depends on the meeting. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0269 — A, B, C, D

Firm part of the order: A comes before B because the rule uses the secret. B comes before C because the pull needs the rule. C comes before D because the stem says the task definition changes only after the test pull works.

AWS says that for an upstream registry that needs authentication, such as Docker Hub, you store the credentials in a Secrets Manager secret whose name uses the ecr-pullthroughcache/ prefix, in the same account and Region as the rule. The rule then uses the secret. After a rule exists, you pull the image from the upstream registry by using your private registry URI, and Amazon ECR creates the repository (if the caller has ecr:CreateRepository) and caches the image (if the caller has ecr:BatchImportUpstreamImage). The stem says the permissions are in place and that the task definition changes only after the test pull works, so the test pull comes before the task definition change and deployment.

Sources:
- Sync an upstream registry with an Amazon ECR private registry: https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html
- IAM permissions required to sync an upstream registry with an Amazon ECR private registry: https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache-iam.html

## CL-0270 — A, B, C, D

Firm part of the order: A is first and D is last. B before C is judgment: B covers the language libraries at push time and C covers only the operating system. C before D is judgment: both fail the policy, but C needs no manual scan and D does.

AWS says enhanced scanning is powered by Amazon Inspector, scans for operating system and programming language package vulnerabilities, and offers scan on push and continuous scanning. AWS says that when enhanced scanning is first turned on, Inspector recognizes images pushed in the last 14 days, and that continuous scanning keeps monitoring them until they are deleted by default, with results updated as new vulnerabilities appear and an event sent to EventBridge. AWS says basic scanning checks operating system vulnerabilities only and offers manual scans and scan on push. Only A meets the policy for images already stored. B and C scan when an image is pushed, so they miss vulnerabilities published later, and D depends on a quarterly manual action, which the policy forbids. B before C and C before D are judgment, not AWS statements.

Sources:
- Scan images for software vulnerabilities in Amazon ECR: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html

## CL-0271 — 2 (accepted: 1 to 3)

AWS says Runtime Monitoring provides threat detection coverage for Amazon EKS, Amazon ECS on AWS Fargate, and Amazon EC2 resources, and that it observes operating system, networking and file events. So the advice is correct for the ECS services. AWS also says GuardDuty does not support Amazon EKS clusters running on AWS Fargate. The customer's EKS pods all run on Fargate, so the claim that all containers on both platforms are watched is wrong, and the lead would believe a gap is covered. The advice needs a correction and a plan for the EKS pods.

Sources:
- GuardDuty Runtime Monitoring: https://docs.aws.amazon.com/guardduty/latest/ug/runtime-monitoring.html

## CL-0272 — A, B, C, D

Firm part of the order: A is first and D is last. B before C is judgment: ignoring the comment leaves the concern open but does not escalate, while C answers in public by pointing to his director.

Option A stays calm, shows respect, asks for one specific point, and keeps the review on time. It also offers a place for the other concerns. Option D makes the disagreement personal, stops the work, and sets a condition the customer will not accept, so it is the least effective. Ignoring the comment (B) leaves the concern unanswered, but it does not escalate. Pointing to his director in front of the team (C) deflects the concern, can read as a threat, and invites a public conflict, so it is worse than B. The order of B and C is judgment. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0273 — C

AWS says you cannot use EKS Pod Identity with pods that run anywhere except Linux Amazon EC2 instances, and that Linux and Windows pods on Fargate and pods on Windows EC2 instances are not supported. AWS says the instance metadata service is not available to pods on Fargate, and that Fargate pods that need IAM credentials should use IAM roles for service accounts. IAM roles for service accounts scope permissions to a service account, so only pods that use it get the access. So C is correct, and A, B and D are wrong.

Sources:
- EKS Pod Identity: https://docs.aws.amazon.com/en_us/eks/latest/userguide/pod-identities.html
- AWS Fargate for Amazon EKS: https://docs.aws.amazon.com/eks/latest/userguide/fargate.html
- IAM roles for service accounts - Amazon EKS: https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html

## CL-0274 — model reply below

Model reply: Hi Sam, thank you, I want to make sure we build the right thing for the audit in six weeks. Could you send me the name of the audit or standard, the list of systems it covers, and how long it says logs must be kept? If you do not have these yet, tell me who does and I will ask them. Once I have the answers, I will send you a one-page plan of what we will log and who can see it by the end of next Tuesday.

A good reply includes:
- Thanks Sam and links the request to the six-week audit
- Asks which audit or standard applies
- Asks which systems are in scope and how long logs must be kept
- Offers to ask someone else if he does not have the answers
- Gives a next step with a date and uses plain words

The reply asks for the three facts that decide the design: the audit, the systems in scope, and the retention period. It lets Sam name another owner if he does not know. It promises a short plan with a date and uses no technical terms. It does not start work on guesses. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0275 — A, B, C, D, E

AWS lists the stages of a blue/green deployment in this order: the green revision scales up and launches tasks without serving traffic, test traffic shifts to green while blue keeps all production traffic, production traffic shifts to green, the bake time runs with both revisions running, and the clean-up stage scales the blue revision down to zero tasks.

Sources:
- Amazon ECS blue/green service deployments workflow: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/blue-green-deployment-how-it-works.html
- Amazon ECS blue/green deployments: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-blue-green.html

