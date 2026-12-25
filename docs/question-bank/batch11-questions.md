# Question bank — batch 11 (CL-0251 to CL-0275): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0251 · Cloud Computing · Choosing a deployment strategy · ranking · difficulty 3

You are a consultant at a customer. The customer runs an order-checkout service on Amazon ECS behind an Application Load Balancer. The next release changes how prices are calculated, so the team wants real users to meet it in a small share first. The requirements are: (1) at most 10 percent of production users may use the new version until the team has looked at the error and latency alarms; (2) CloudWatch alarms must be able to start an automatic rollback; (3) the whole release must finish within one hour; (4) the previous version must keep running until the checks end. The team treats requirement (1) as the rule it can least afford to break, because it protects users. When no option meets every requirement, the team prefers the one that breaks the fewest requirements, and a break of requirement (1) counts as worse than a break of requirement (3). The team lists four options. Rank them from best fit to worst fit.

Rank from first/best to last/worst:

- A. Built-in canary deployment: send 10 percent of production traffic to the new version for 15 minutes, then send the rest, then use a bake time of 10 minutes with both versions running.
- B. Built-in linear deployment: move another 10 percent of production traffic to the new version every 15 minutes until all traffic is moved, which takes ten steps and nine waits of 15 minutes, with a bake time of 10 minutes at the end.
- C. Built-in blue/green deployment: test the new version with test traffic, then move all production traffic at once, then use a bake time of 10 minutes with both versions running.
- D. Rolling update with the deployment circuit breaker and rollback turned on and no deployment alarms configured, replacing the old tasks in batches.

## CL-0252 · Cloud Computing · Deployment circuit breaker threshold · single · difficulty 2

You are a consultant at a customer. An Amazon ECS service uses the rolling update deployment controller. The deployment circuit breaker and rollback are turned on, and the threshold settings are the defaults. The desired count is 10 tasks. A new release contains an image that crashes at start, so every new task stops before it reaches the RUNNING state. The previous deployment is in the COMPLETED state. The team asks what Amazon ECS will do.

Choose one:

- A. It marks the deployment as failed after 3 failed tasks, because 3 is the lowest possible threshold, and then rolls back to the previous completed deployment.
- B. It marks the deployment as failed after 5 failed tasks, which is 50 percent of the desired count, and then rolls back to the previous completed deployment.
- C. It marks the deployment as failed after 10 failed tasks, one for each desired task, and then rolls back to the previous completed deployment.
- D. It keeps starting new tasks with no limit until an engineer stops the deployment, because the circuit breaker counts only failed health checks.

## CL-0253 · Cloud Computing · Rolling update percentages · rating · difficulty 2

You are a consultant at a customer. An Amazon ECS service has a desired count of 4 tasks and uses the rolling update deployment controller. The operations lead says the service must never run fewer than 4 healthy tasks during a release, and the customer does not want to pay for any extra tasks during releases. You must rate the following advice that a colleague wants to give the lead.

**Action:** Set the minimum healthy percent to 100 and the maximum percent to 100. This keeps all 4 tasks healthy during every release and needs no extra tasks, so releases will run safely and at no extra cost.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0254 · Cloud Computing · Image tag immutability with an exception · single · difficulty 2

You are a consultant at a customer. The customer's build pipeline pushes images to one Amazon ECR repository. Release images get tags such as a version number, a branch name or a date, and the tag names vary and new name patterns appear every week, so nobody can list them in advance. The pipeline also moves a tag named latest to each new build and must keep doing so in this repository. After an incident, the security lead requires that every tag except latest can never be overwritten by a later push. Which setting meets both rules?

Choose one:

- A. Keep the repository mutable and add a lifecycle policy that expires any image whose tag has been reused by a later push.
- B. Turn on tag immutability for the whole repository with no exceptions, and push the latest tag to a second repository.
- C. Keep the repository mutable and list the version patterns, such as 2.*, as mutable tag exclusions so that they cannot be updated.
- D. Turn on tag immutability for the repository and list latest in the immutable tag exclusion box, so that latest can still be overwritten and every other tag cannot.

## CL-0255 · Information Security · Setting up managed image signing · ranking · difficulty 2

You are a security consultant at a customer. The customer wants every container image pushed to its Amazon ECR repositories whose names start with prod- to be signed automatically, using Amazon ECR managed signing with AWS Signer. Nothing is set up yet. The permission for the pushing role names the signing profile, so the profile must exist first. Rank these five actions in the order AWS requires them, first to last.

Rank from first/best to last/worst:

- A. Create a signing rule in the registry that links the signing profile to repository names that start with prod-.
- B. Create an AWS Signer signing profile in the same Region as the Amazon ECR registry.
- C. Give the role that pushes images the permission to call signer:SignPayload on the signing profile, in addition to its push permissions.
- D. Push a new image from the pipeline to a repository whose name starts with prod-.
- E. Check the signing status of the pushed image.

## CL-0256 · Cloud Computing · Task role or task execution role · single · difficulty 2

You are a consultant at a customer. A team runs a service on Amazon ECS with AWS Fargate. The task definition sets an environment variable for the container whose value comes from an AWS Secrets Manager secret. New tasks stop before the container starts, with an error that the secret value cannot be retrieved. The application code does not read the secret itself. Which role needs the permission secretsmanager:GetSecretValue?

Choose one:

- A. The task execution role named in the task definition, which the ECS and Fargate agents use for the task.
- B. The task role named in the task definition, which the application code in the container uses for its own AWS API calls.
- C. The IAM role of the engineer who deployed the service, which ECS uses to run the deployment on the engineer's behalf.
- D. The service-linked role for Amazon ECS in the account, which ECS uses to manage the service for the whole cluster.

## CL-0257 · Technical Communication · Clarifying a vague safety request · short · difficulty 2

You are a consultant at a customer. Priya, the customer's head of retail operations, sends you this message: "The new container platform feels risky. Can you make it safer before the holiday sale?" She does not say what feels risky or what safer means. The sale starts in three weeks. Write a reply of two to four sentences to Priya that gets what you need to start, in plain words she can follow without technical knowledge.

Write your answer in your own words.

## CL-0258 · Cloud Computing · Rolling update capacity during a release · ranking · difficulty 2

You are a consultant at a customer who is choosing release settings. One Amazon ECS service has a desired count of 4 tasks and uses the rolling update deployment controller. The customer has room for extra tasks during releases and wants to keep as much healthy capacity as possible while a release runs. The team compares four settings. Rank them from the setting that guarantees the most healthy tasks during the release to the setting that guarantees the fewest.

Rank from first/best to last/worst:

- A. Minimum healthy percent 50 and maximum percent 100.
- B. Minimum healthy percent 100 and maximum percent 200.
- C. Minimum healthy percent 75 and maximum percent 150.
- D. Minimum healthy percent 25 and maximum percent 100.

## CL-0259 · Information Security · Kubernetes audit records in EKS · single · difficulty 2

You are a security consultant at a customer. The customer runs a production Amazon EKS cluster. A Kubernetes deployment was deleted last night, and nobody knows which user or system component deleted it. The security team finds no log group for the cluster's Kubernetes control plane in Amazon CloudWatch Logs. The team asks what to change so that the next such event can be traced to a user or component. Which action fits?

Choose one:

- A. Wait for the next cluster change, because Amazon EKS sends control plane logs to CloudWatch Logs by default and the log group appears after the next change.
- B. Turn on the scheduler log type for the cluster, because it is the log type that records which users and components changed cluster objects.
- C. Turn on the audit control plane log type for the cluster, so that Kubernetes audit records go to CloudWatch Logs.
- D. Turn on log file integrity validation on the CloudTrail trail, because the digest files record which user changed Kubernetes objects.

## CL-0260 · Workstyles · Disagreement in public meetings · short · difficulty 2

You are a consultant on a container migration at a customer. Marcus, the customer's operations director, disagrees with the cutover dates in every weekly meeting. Yesterday he said in front of the team that your plan "ignores how production really works", and he gave no details. The next weekly meeting is in two days, and you still need his agreement to the Saturday cutover. Write a message of two to four sentences to Marcus that you send today.

Write your answer in your own words.

## CL-0261 · Cloud Computing · EKS version support and cost · single · difficulty 2

You are a consultant at a customer. The customer's Amazon EKS cluster uses the default cluster upgrade policy. Its Kubernetes version reached the end of standard support last week. The team cannot finish its upgrade tests for another four months. Dana, the customer's finance vice president, asks what happens to the cluster and to the bill in the meantime.

Choose one:

- A. Amazon EKS upgrades the control plane to the next version at the end of standard support, and the bill does not change.
- B. The cluster keeps running in extended support, which costs extra, and is not upgraded automatically until extended support ends.
- C. Amazon EKS stops the cluster at the end of standard support until the team upgrades it, so there is no cost in the meantime.
- D. The cluster keeps running on its version in extended support with no additional cost, and it is upgraded automatically after four months.

## CL-0262 · Cloud Computing · EKS cluster access design · rating · difficulty 2

You are a consultant at a customer. The customer is creating a new Amazon EKS cluster. Three groups need Kubernetes access: the platform team (full control of the cluster), developers (change objects only in their own team namespace), and auditors (read only). The customer's identity team already maps these three groups to three IAM roles. The current runbook gives access by editing the aws-auth ConfigMap by hand. The identity team needs about two days to change any of the three role mappings, and the platform team role is the only role with full control. You must rate the plan below.

**Action:** Create one access entry for each of the three IAM roles, with one access policy per group scoped as described (full control, own namespace, read only). Stop editing the aws-auth ConfigMap. Remove the cluster creator's cluster-admin permission, and do not create any other emergency admin path.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0263 · Information Security · Proving CloudTrail logs are unchanged · rating · difficulty 2

You are a security consultant at a customer. The customer's auditor asks for proof that the AWS CloudTrail log files for last quarter were not changed or deleted after CloudTrail delivered them. The trail delivers logs to an Amazon S3 bucket. Log file integrity validation was turned on when the trail was created, and the digest files and log files are still in their original S3 location. The trail is a single-account trail, and you will run the command in the trail's Region. A role with the S3 permissions that the command needs (ListObjects, GetObject and GetBucketLocation on that bucket) is available to you.

**Action:** Run the AWS CLI command cloudtrail validate-logs with the trail ARN and the start and end time of last quarter, with the verbose option, using that role. Give the auditor the full output, which lists each valid file and any invalid ones.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0264 · Cloud Computing · Pod access to one S3 bucket · ranking · difficulty 3

You are a consultant at a customer. A payments application runs in pods on Amazon EKS, and the worker nodes are Linux Amazon EC2 instances. Only the pods that use the service account reports in the finance namespace may read one Amazon S3 bucket. Other pods on the same nodes must not get this access. The EKS Pod Identity Agent is installed in the cluster. The cluster has no IAM OIDC provider, and the team wants the access with the least extra setup. No pod in the cluster uses IAM roles for service accounts today. Both A and B are allowed. Rank these four ways to give the access from best to worst.

Rank from first/best to last/worst:

- A. Create an IAM role for the bucket and link it to the reports service account in the finance namespace with an EKS Pod Identity association.
- B. Create an IAM role for the bucket and use IAM roles for service accounts, with the cluster's OIDC provider in the role's trust policy limited to that service account.
- C. Add the S3 permission to the IAM role of the worker nodes.
- D. Make the bucket publicly readable so that the pods need no credentials.

## CL-0265 · Technical Communication · Asking what faster means · rating · difficulty 2

You are a consultant at a customer. Elena, the customer's product manager, writes: "Please make the container deployments faster." You do not know whether she means the time from code commit to production, the time a new version takes to begin serving users, or the time the service takes to add capacity in traffic peaks. Her team has a release on Friday, and today is Monday. You must rate the reply below.

**Action:** Reply: "Hi Elena, could you tell me more about what you mean by faster? I will wait for your answer before I start on anything."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0266 · Cloud Computing · ECR replication of existing images · single · difficulty 2

You are a consultant at a customer. The customer runs production on Amazon ECS in one Region and keeps a standby environment in a second Region. Its images are in a private Amazon ECR repository in the first Region. The repository already holds 300 images, including every image that is deployed in production today. The customer turns on cross-Region private image replication to the second Region today. The standby environment must be able to pull every image that is deployed in production today. What must the customer also do?

Choose one:

- A. Use replication backfill to copy the images that were pushed before replication was turned on.
- B. Nothing more, because replication copies all existing images in the repository as soon as the replication setting is saved.
- C. Copy the repository policy to the second Region, because that makes the existing images visible there.
- D. Turn off tag immutability on the repository, because replication of existing images is blocked while tags are immutable.

## CL-0267 · Information Security · Organization-wide CloudTrail · single · difficulty 2

You are a security consultant at a customer. The customer has 60 AWS accounts in AWS Organizations. Each account team manages its own CloudTrail trail today. The central security team wants one set of logs for all current and future accounts. Account teams must not be able to turn the logging off or change it, and logging must start automatically in every new account. Which approach meets this?

Choose one:

- A. Ask each account team to create its own trail with log file integrity validation and to send the logs to a shared S3 bucket.
- B. Create a trail in the management account only, without applying it to the organization, and ask each account team to forward its events.
- C. Create an organization trail from a member account that has been given CloudTrail administrator permissions by the account team.
- D. Create an organization trail from the management account or a delegated administrator account, so that it logs events for all member accounts.

## CL-0268 · Workstyles · Blocked by a stakeholder who gives no reasons · rating · difficulty 2

You are a consultant at a customer. Tom, the customer's security manager, rejects most design changes you propose and often replies with one line, such as "No, not acceptable." Today he rejected your plan to pull base images through a private registry cache, with no reason. The platform lead needs a decision by Friday to hold the migration date. Today is Tuesday, and you have not yet spoken to Tom alone. You must rate the plan below.

**Action:** Ask Tom for a 20-minute meeting on Wednesday. Before it, write down what you think his concerns are and bring one option for each. At the meeting, ask him which requirement the plan fails. Report the result to the platform lead on Friday morning.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0269 · Cloud Computing · Pull through cache for Docker Hub · ranking · difficulty 2

You are a consultant at a customer. The customer's Amazon ECS tasks on AWS Fargate pull a base image from Docker Hub today. The customer wants the tasks to pull it through an Amazon ECR pull through cache instead, using the customer's own Docker Hub account. The task execution role and the engineer who runs the test already have the Amazon ECR permissions that a pull through cache needs. The team will change the task definition only after a test pull proves that the rule works. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Store the Docker Hub credentials in an AWS Secrets Manager secret whose name starts with ecr-pullthroughcache/, in the same account and Region as the rule.
- B. Create the pull through cache rule for Docker Hub that uses that secret.
- C. Pull the base image once through the Amazon ECR private registry URI, to confirm that the rule works and that Amazon ECR created the cache repository.
- D. Change the task definition so that the image uses that private registry URI, and deploy a new service revision.

## CL-0270 · Information Security · Image vulnerability scanning options · ranking · difficulty 2

You are a security consultant at a customer. The customer stores images for Amazon ECS services in Amazon ECR. The images were all pushed in the last 14 days and contain operating system packages and Python and Java libraries. The security policy says the customer must learn when a newly published vulnerability affects an image that is already in a repository, including vulnerabilities in the language libraries, without staff starting scans by hand and without pushing the images again. Rank these four scanning setups from best fit to worst fit for this policy.

Rank from first/best to last/worst:

- A. Enhanced scanning with Amazon Inspector, using continuous scanning.
- B. Enhanced scanning with Amazon Inspector, using scan on push only.
- C. Basic scanning, using scan on push.
- D. Basic scanning, with the platform team starting a manual scan each quarter.

## CL-0271 · Information Security · Runtime threat detection coverage · rating · difficulty 3

You are a security consultant at a customer. The customer runs two container platforms: Amazon ECS services on AWS Fargate, and an Amazon EKS cluster in which all pods run on AWS Fargate. The security lead wants threat detection inside the running containers, covering process, file and network behavior. A colleague wants to give the lead the statement below, and you must rate it.

**Action:** Reply: "Turn on GuardDuty Runtime Monitoring. It will watch all containers on both platforms, because Runtime Monitoring covers Amazon ECS on Fargate and Amazon EKS clusters."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0272 · Workstyles · Public challenge in a design review · ranking · difficulty 2

You are a consultant at a customer. During a review of a container platform design, Raj, the customer's engineering manager, interrupts and says loudly that the design is "wrong from the start". Four other people are in the room, and the review has 20 minutes left. You have asked him for specifics, and he has not given any. Rank these four responses from the most effective to the least effective.

Rank from first/best to last/worst:

- A. Say you take his concern seriously, ask him to name the one part he thinks is wrong so that you can look at it now, and offer to note his other points for a short meeting after the review.
- B. Continue the review as planned and do not respond to his comment.
- C. Reply that the design was reviewed and approved by his own director, so his objection belongs with her and not in this meeting.
- D. End the review and tell the team you will not continue until Raj apologizes.

## CL-0273 · Cloud Computing · Pod IAM credentials on Fargate · single · difficulty 3

You are a consultant at a customer. A team runs a batch service as pods on Amazon EKS, and the pods run on AWS Fargate. Each pod must read one Amazon DynamoDB table with an IAM role of its own, and other pods in the cluster must not get that access. The team plans to use EKS Pod Identity. Which advice is correct?

Choose one:

- A. Use EKS Pod Identity. The Pod Identity Agent runs on each Fargate node and gives the pods their credentials.
- B. Let the pods read the node's IAM role through the instance metadata service, and add the DynamoDB permission to that role.
- C. Use IAM roles for service accounts, because EKS Pod Identity does not support pods that run on Fargate.
- D. Move the pods to Windows Amazon EC2 nodes, where EKS Pod Identity is supported for each pod.

## CL-0274 · Technical Communication · Clarifying an audit logging request · short · difficulty 2

You are a consultant at a customer. Sam, the customer's compliance manager, writes: "We need logging for the containers to be audit ready." It is not clear which systems, which kinds of events, how long logs must be kept, or which audit he means. The audit is in six weeks. Write a reply of two to four sentences to Sam that asks for what you need, in plain words, and says what happens next.

Write your answer in your own words.

## CL-0275 · Cloud Computing · Order of an ECS blue/green deployment · ranking · difficulty 2

You are a consultant at a customer. The customer uses the built-in Amazon ECS blue/green deployment for a service behind an Application Load Balancer. A new service revision (green) replaces the running revision (blue). The team wants to know how a deployment proceeds. Rank these five events in the order they happen during the deployment, first to last.

Rank from first/best to last/worst:

- A. The green revision starts its tasks and serves no traffic yet.
- B. Test traffic moves to the green revision while the blue revision still handles all production traffic.
- C. Production traffic moves from the blue revision to the green revision.
- D. Both revisions run together during the bake time.
- E. The blue revision is scaled down to zero tasks.

