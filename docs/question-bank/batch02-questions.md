# Question bank — batch 2 (CL-0026 to CL-0050): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0026 · Cloud Computing · Nightly batch compute · ranking · difficulty 2

You are a consultant at a customer. Every night the customer's media team must convert 2,000 independent video clips. Each conversion runs from a container image, takes about 20 minutes on one whole instance, and can safely be run again from the start if it stops. All clips must be finished within 8 hours. The customer wants the lowest cost that still meets the deadline, and does not want to write its own job scheduler. Rank these four designs from the best fit to the worst.

Rank from first/best to last/worst:

- A. AWS Batch with a Spot Instances compute environment of at least ten compatible instance types, and a retry strategy of three attempts per job.
- B. AWS Batch with an On-Demand Instances compute environment of at least ten compatible instance types, and the same retry strategy of three attempts per job.
- C. A fixed fleet of 100 On-Demand EC2 instances that runs all day, each instance converting one clip at a time, with a job scheduler that the customer's team writes and maintains.
- D. One EC2 instance that converts all 2,000 clips, one clip at a time, one after another, with no parallel work.

## CL-0027 · Information Security · Explicit deny in an SCP · single · difficulty 2

You are a consultant at a customer. The customer's AWS account is a member account of an AWS Organization. A role in that account has an identity-based policy that allows ec2:TerminateInstances on all resources, and a permissions boundary that also allows it. A service control policy (SCP) attached to the account's organizational unit has a statement that explicitly denies ec2:TerminateInstances. The role tries to terminate an instance. What is the result, and why?

Choose one:

- A. The request is allowed, because the identity-based policy and the permissions boundary both allow it, and an SCP only sets limits.
- B. The request is denied, because an explicit deny in an SCP overrides the allows in the other policies.
- C. The request is allowed, because SCPs apply only to the root user of an account and not to IAM roles.
- D. The request is denied, but only if the instance also has a resource-based policy that denies the action.

## CL-0028 · Technical Communication · Explaining a cost rise · short · difficulty 1

You are a consultant at a customer. Maria, the customer's finance vice president, is not technical. She writes: "Our AWS compute bill in November was 30 percent higher than in October. Did something go wrong?" You know these facts. The web servers run in an Auto Scaling group, which adds servers when traffic grows and removes them when traffic falls. During the three-day Black Friday sale, traffic was four times normal, so the group grew from 6 to 24 servers and went back to 6 within a day after the sale. Sales on those three days were the highest of the year. Nothing is broken and no setting was changed. The team will send her a cost-by-day report on Monday. Write a reply to Maria of two to four sentences in plain words.

Write your answer in your own words.

## CL-0029 · Cloud Computing · Protecting a database from Lambda scale · single · difficulty 2

You are a consultant at a customer. A Lambda function processes order events and writes to an Amazon RDS database that allows about 200 connections at one time. Each running copy of the function holds one connection, and no other application uses the database. Orders reach the function through an Amazon SQS queue, and the customer accepts that orders wait in the queue during a sale, as long as none is lost. During sales the function scales out, the database runs out of connections, and orders fail. The customer wants the database to keep working without changing the function code. Which Lambda setting fits best?

Choose one:

- A. Provisioned concurrency set to 200, so that 200 execution environments are always initialized and kept ready for requests.
- B. A longer function timeout, so that each copy of the function waits longer for a free database connection.
- C. More memory for the function, so that each copy finishes its work faster and gives its connection back sooner.
- D. Reserved concurrency set to 150, so that the function cannot run more copies than the database can serve.

## CL-0030 · Workstyles · Initiative · ranking · difficulty 1

You are a consultant at a customer. While you work on an assigned task, you see in the customer's monitoring dashboard that the TLS certificate of the customer's production website expires in five days. Certificates are not part of your assignment, and you do not know who owns them. The customer's change process says that only the owning team may change production. Rank these four actions from best to worst.

Rank from first/best to last/worst:

- A. Today, send the customer's engineering lead a message with the certificate name, the expiry date and a screenshot of the dashboard. Ask who owns the certificate and offer to help with the renewal. If there is no reply today, ask the project manager.
- B. Post once in the general team chat that someone should look at the certificates, with no details and no name.
- C. Write the certificate in your own notes and add it to the agenda of the weekly meeting in three weeks, which is after the certificate has expired.
- D. Do nothing, because it is not part of your assignment and someone else has probably noticed.

## CL-0031 · Cloud Computing · Workloads that fit Spot · ranking · difficulty 3

You are a consultant at a customer. The customer wants to cut EC2 cost by moving some workloads to Spot Instances. EC2 can take Spot Instances back with a two-minute warning. Rank these four workloads from the best fit for Spot Instances to the worst.

Rank from first/best to last/worst:

- A. Stateless workers that take image-resizing jobs from a queue and put the job back in the queue if they are stopped.
- B. Stateless web servers in an Auto Scaling group behind a load balancer, with enough spare capacity that losing a few servers is not noticed by users. A request that a stopped server was handling fails, and the user must try again.
- C. A tightly coupled 8-node simulation that runs for 10 hours and starts again from the beginning if any one node stops.
- D. A single database server that keeps the only copy of its data on the instance store of the server.

## CL-0032 · Information Security · Lambda execution role scope · ranking · difficulty 2

You are a consultant at a customer. A Lambda function must read and write items in one Amazon DynamoDB table named orders-prod in the customer's account. Rank these four ways to give the function access from the most secure (best) to the least secure (worst).

Rank from first/best to last/worst:

- A. Give the function's execution role a policy that allows only the item read and write actions on the orders-prod table.
- B. Give the execution role a policy that allows all DynamoDB actions on all tables in the account.
- C. Give the execution role the AdministratorAccess managed policy.
- D. Create an IAM user with the AdministratorAccess managed policy and store its access key in an environment variable of the function.

## CL-0033 · Cloud Computing · Scaling for a daily pattern · single · difficulty 2

You are a consultant at a customer. The customer's web application runs in an Auto Scaling group behind a load balancer. The group has run for several weeks. Traffic repeats the same pattern every weekday: it rises sharply at 8 a.m. and falls after 6 p.m. Each new server needs about 10 minutes to start and warm up, so users see slow pages during the first minutes of each morning rise. The customer wants servers ready before the rise, without paying for peak capacity all day. Which configuration fits best?

Choose one:

- A. Use a predictive scaling policy, so that servers are launched ahead of the forecast morning rise.
- B. Use only a target tracking policy on average CPU utilization, so that servers are added when the load has risen.
- C. Set the minimum size of the group to the peak size for the whole day, so that peak capacity is always running.
- D. Replace the group with one server of the largest instance size, so that no new servers are needed.

## CL-0034 · Cloud Computing · Health checks for a stuck application · rating · difficulty 2

You are a consultant at a customer. A web application runs on servers in an Auto Scaling group behind an Application Load Balancer. The group was created with the AWS CLI and uses its default health check settings: it uses only the EC2 status checks, and its health check grace period is 0 seconds. The load balancer's target group is attached to the group. The load balancer's target group already has a health check on the application's status page, and that check fails when the application is stuck. Twice this month the application on a server stopped responding while the server itself stayed in the running state, and the group did not replace it. The application needs about 2 minutes to start on a new server. The customer's operations lead has approved changes to the group.

**Action:** Turn on Elastic Load Balancing health checks for the Auto Scaling group, and set the health check grace period to 300 seconds.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0035 · Information Security · SCP scope · rating · difficulty 3

You are a consultant at a customer. The customer uses AWS Organizations with 30 member accounts. Its security lead has ruled that no one may use AWS Regions other than two approved ones, including administrators who sign in to the organization's management account. The security lead has approved you to propose and attach the control.

**Action:** Attach a service control policy that denies actions in all other Regions to the organization root, with exceptions for global services, and tell the security lead that the rule now covers every account, including the management account.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0036 · Cloud Computing · Order of events at scale-in · ranking · difficulty 2

You are a consultant at a customer. The customer's Auto Scaling group sits behind an Application Load Balancer with connection draining turned on. The group has a lifecycle hook on instance termination. The hook starts a script that uploads the instance's log files to Amazon S3 and then completes the lifecycle action. The group has now decided to scale in and has selected one instance. Rank these five events in the order they happen, first to last.

Rank from first/best to last/worst:

- A. The instance begins terminating and is deregistered from the load balancer, and its existing connections finish draining.
- B. The instance enters the Terminating:Wait state.
- C. The log upload script finishes and completes the lifecycle action.
- D. The instance moves to the Terminating:Proceed state.
- E. The instance is terminated.

## CL-0037 · Technical Communication · Explaining a late report · rating · difficulty 2

You are a consultant at a customer. Tomas, the customer's chief operating officer, is not technical. He asks: "Why did the nightly report arrive three hours late yesterday, and will it happen again?" You know these facts. The nightly job runs on low-cost servers (Spot Instances) that EC2 can take back. Yesterday EC2 took back some of them in the middle of the run, so part of the work was done again. The customer chose these servers to lower its bill. The team has not yet decided whether to add servers that cannot be taken back, and no date for that decision is set.

**Action:** Reply: "Tomas, the report was late because the cloud provider took back some of the low-cost servers our job runs on, so part of the work had to be done again. It can happen again, because the low-cost servers are what keep our bill down. The team has not yet decided what to do about it."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0038 · Cloud Computing · Rolling out a new AMI · single · difficulty 2

You are a consultant at a customer. The team of a retail website has built a new Amazon Machine Image (AMI) with the latest operating system patches and has created a new launch template version that uses it. The website's web servers run in an Auto Scaling group behind a load balancer, and they still use the old AMI. The group must keep its full desired capacity in service the whole time. Which approach fits best?

Choose one:

- A. Terminate all running servers at once, so that the group launches new servers from the new launch template version.
- B. Log in to each running server in turn and apply the patches by hand while it keeps serving traffic.
- C. Start an instance refresh that uses the new launch template version, with the minimum healthy percentage set to 100 percent and the maximum healthy percentage set to 110 percent.
- D. Create a second Auto Scaling group with the new version and delete the first group right away, before checking the new servers.

## CL-0039 · Information Security · Boundary and identity policy together · single · difficulty 2

You are a consultant at a customer. A developer's IAM role has an identity-based policy that allows s3:* and iam:*. The role also has a permissions boundary that allows s3:* and ec2:*. No other policies apply, and no policy has an explicit deny. Which actions can the role actually use?

Choose one:

- A. Only the S3 actions, because the effective permissions are the overlap of the two policies.
- B. The S3, IAM and EC2 actions, because the boundary adds its permissions to those of the identity-based policy.
- C. Only the EC2 actions, because the boundary replaces the identity-based policy and the S3 actions are then dropped.
- D. Only the IAM actions, because the identity-based policy takes priority over the boundary for the same role.

## CL-0040 · Cloud Computing · Least server management for containers · ranking · difficulty 1

You are a consultant at a customer. The customer is moving a containerized web API to AWS. The customer's small team wants as little work as possible to patch and manage servers. Rank these three options from the best fit to the worst.

Rank from first/best to last/worst:

- A. Amazon ECS with AWS Fargate, where AWS provisions and patches the infrastructure that runs the containers.
- B. Amazon ECS on EC2 instances that the customer owns, where the customer patches the instance image and the ECS agent.
- C. Docker installed by hand on EC2 instances, with custom scripts to start, stop and replace the containers.

## CL-0041 · Workstyles · Initiative without ownership · rating · difficulty 1

You are a consultant at a customer. While you work on an assigned task in the customer's shared test account, you see 12 large EC2 instances with no tags. They have been running for three weeks, and you do not know who owns them. The customer's rule says that only the owner of a resource may stop or delete it. Your console access allows you to stop any instance in the account.

**Action:** Stop all 12 instances today to save money, and mention it to the customer in your weekly status report.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0042 · Cloud Computing · Metric for target tracking · single · difficulty 2

You are a consultant at a customer. A web application runs on EC2 servers in an Auto Scaling group behind an Application Load Balancer. The customer knows how many requests one server handles well. The customer wants a target tracking policy that adds servers when each server gets too many requests and removes servers when the load falls. Which metric fits best?

Choose one:

- A. The total number of requests that the load balancer receives, with a target set to the load of the whole group.
- B. The number of messages that are visible in an Amazon SQS queue, with a target set to a low number.
- C. The Application Load Balancer request count per target, with the target set to what one server handles well.
- D. The number of HTTP 5xx errors returned by the servers, with the target value set to zero.

## CL-0043 · Information Security · Narrowing an administrator role · ranking · difficulty 3

You are a consultant at a customer. An application role in the customer's production account has the AdministratorAccess policy, because the team never had time to narrow it. The customer wants least-privilege permissions without breaking production. The application has run normally for the last 60 days. The account records its activity in its own CloudTrail trail, which is not a trail created by AWS Control Tower. The customer requires every permission change to be tested in a non-production account before it is made in production, and a non-production copy of the application and its role exists. Rank these five steps in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Confirm that an AWS CloudTrail trail has logged the role's activity for the last 60 days.
- B. Run IAM Access Analyzer policy generation for the role over a 60-day period.
- C. Review the generated policy, add what CloudTrail cannot show (such as iam:PassRole and any S3 data actions the application needs), and remove actions that are not needed.
- D. Attach the reviewed policy to a copy of the role in a non-production account and run the application's tests there.
- E. Attach the reviewed policy to the production role, confirm that the application works, and then detach AdministratorAccess.

## CL-0044 · Cloud Computing · Lambda or a batch service · short · difficulty 2

You are a consultant at a customer. Priya, the customer's head of engineering, proposes to run the nightly conversion of 200 large video files in AWS Lambda, with one function for each file. Each file takes about 3 hours to convert, and the conversion already runs from a container image that the team has. AWS documents a maximum Lambda function timeout of 1,800 seconds (30 minutes). Write a reply to Priya of two to four sentences. Recommend a better fit, say why, and say what you will do next.

Write your answer in your own words.

## CL-0045 · Cloud Computing · Availability Zone failure · ranking · difficulty 3

You are a consultant at a customer. The customer's web application needs 4 servers to serve peak traffic. It runs in an Auto Scaling group behind an Application Load Balancer with cross-zone load balancing on. In every design below the group size is fixed (minimum, maximum and desired size are equal) and the group keeps its servers equally spread over the Availability Zones that it uses. Rank these four designs from the best fit to the worst. Apply two rules in this order. First, how much capacity is left when one Availability Zone fails. Second, whether the design can serve peak traffic when no zone fails. For the single-zone designs, assume that the one zone they use fails.

Rank from first/best to last/worst:

- A. 6 servers, with 2 servers in each of three Availability Zones.
- B. 4 servers, with 2 servers in each of two Availability Zones.
- C. 4 servers, all in one Availability Zone.
- D. 1 server in one Availability Zone.

## CL-0046 · Information Security · Temporary elevated access · ranking · difficulty 2

You are a consultant at a customer. During a production incident at night, a developer needs to change settings on several AWS services for a few hours. The developer normally has read-only access, and the developer's user may be allowed to assume a role created for this incident. The customer's security lead has approved extra access for this incident only. Rank these four ways to give the access from the best to the worst.

Rank from first/best to last/worst:

- A. Let the developer assume an IAM role that the team creates for this incident, that allows only the needed actions on the needed services, with a session limited to a few hours, so that the access ends by itself.
- B. Attach the AdministratorAccess policy to the developer's IAM user, and remove it after the incident.
- C. Create a new IAM user with administrator permissions and send its access key to the developer in a chat message.
- D. Post an administrator access key on the team wiki so that anyone on call can use it during incidents.

## CL-0047 · Technical Communication · Explaining Spot risk · short · difficulty 2

You are a consultant at a customer. Elena, the customer's chief operating officer, is not technical. The customer plans to move its nightly data-processing job to low-cost EC2 servers called Spot Instances. EC2 can take these servers back at any time with a two-minute warning. The job saves its progress and restarts the lost part on another server. In 20 nights of tests, this cut the monthly cost of the job by about 60 percent. Servers were taken back on 4 of the 20 nights, and on those nights the run took about 10 minutes longer. The job normally finishes at about 3 a.m., and the report must be ready by 6 a.m. Elena asks: "Is it safe to move to these cheaper servers?" The job is set to use regular servers instead if no cheap server is available. Write a reply to Elena of two to four sentences in plain words, without technical terms.

Write your answer in your own words.

## CL-0048 · Cloud Computing · What scale-in protection covers · single · difficulty 2

You are a consultant at a customer. The customer's workers in an Auto Scaling group each run jobs of up to 2 hours. The team turns on instance scale-in protection for a worker while it runs a job. During scale-in events, no busy worker was stopped. Last week a busy worker still lost its job, because its instance failed its health check and the group replaced it. Which statement explains this?

Choose one:

- A. Scale-in protection is active only during the business hours of the Region, and the replacement took place at night, outside those hours.
- B. Scale-in protection ends by itself after one hour, and the job on that worker had already been running for more than an hour.
- C. Scale-in protection blocks replacement of an instance only when the load balancer, and not the instance status check, reports it as unhealthy.
- D. Scale-in protection only limits which instances a scale-in can end. It does not stop a replacement after a failed health check.

## CL-0049 · Workstyles · Raising an issue outside the assignment · short · difficulty 2

You are a consultant at a customer. While you work on an assigned task, you read the customer's nightly backup report and see that the backup of the customer's payroll database failed on each of the last two nights. Backups are not part of your assignment, and the report goes to the operations team, who may already know. The newest restore point of the payroll database is now two days old. Write a message of two to four sentences to Sam, the customer's operations lead, that raises the issue.

Write your answer in your own words.

## CL-0050 · Cloud Computing · Cold starts on a Lambda API · single · difficulty 2

You are a consultant at a customer. A customer-facing API runs on AWS Lambda behind Amazon API Gateway. During the day it handles steady traffic with fast responses. After idle periods, the first requests are slow because new execution environments must start. The customer wants those first requests to be fast, and accepts an extra charge. Which setting fits best?

Choose one:

- A. Reserved concurrency, so that capacity is set aside for the function and no other function can use it.
- B. Provisioned concurrency, so that a set number of execution environments are initialized in advance.
- C. A longer function timeout, so that slow first requests are not cut off before they finish.
- D. An Amazon SQS queue between the API and the function, so that slow first requests wait in line.

