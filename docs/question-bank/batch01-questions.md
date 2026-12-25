# Question bank — batch 1 (CL-0001 to CL-0025): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0001 · Cloud Computing · Migration order · ranking · difficulty 2

You are a consultant at a customer. The customer runs 40 application servers in its own data center. It must leave the data center within six months. The applications will not be changed. The target network is designed from the move groups, and the service's own replication and launch settings are already set up. The business accepts a short outage only during one planned weekend. The team will use AWS Transform MGN (formerly AWS Application Migration Service) to move the servers as they are. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Launch test instances from the replicated servers and test each application.
- B. Install the replication agent on the source servers and let continuous replication run.
- C. Set up network connectivity between the data center and the AWS account, and prepare the target network.
- D. Launch the cutover instances and redirect users to them during the planned weekend.
- E. Finish the list of servers and their dependencies, and group the servers into move groups.

## CL-0002 · Information Security · Compromised access key · rating · difficulty 2

You are a consultant at a customer. The customer's security team has given you access to their AWS account to help with an assessment. Amazon GuardDuty reports that the access key of an IAM user is being used from a country where the customer has no staff. The calls are made at night, and the key belongs to the customer's build job. You are the first person to see the finding. The customer's incident plan names you as an approved responder who may contain a compromised key.

**Action:** Deactivate the access key in IAM right away, without deleting it, and then review the CloudTrail events made with that key.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0003 · Technical Communication · Explaining a delay · rating · difficulty 1

You are a consultant. A customer is moving 40 servers to AWS. The weekend cutover of the payroll servers is postponed, because the AWS copy of one database server is several hours behind the live server and payroll entries made in those hours could be lost. The team will check the copy again on Friday morning. Dana, the customer's finance vice president, is not technical and has just asked, "Why is the payroll cutover postponed?"

**Action:** Reply: "Hi Dana, the cutover is postponed because the copy of one database server in AWS is several hours behind the live server. If we cut over now, payroll entries made in those hours could be lost. We will check the copy again on Friday morning. If it has caught up, we cut over next Saturday. The other servers keep their dates. I will send you an update by noon on Friday."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0004 · Cloud Computing · Database availability · ranking · difficulty 2

You are a consultant at a customer. The customer's order application runs in one AWS Region. The web servers are in an Auto Scaling group across two Availability Zones behind an Application Load Balancer. The database is one Amazon RDS instance in a single Availability Zone, AZ-a. Last month AZ-a had an outage and the application was down for 40 minutes. The requirement: if one Availability Zone fails again, no committed order may be lost and recovery should happen automatically. Rank these four changes from the best fit to the worst.

Rank from first/best to last/worst:

- A. Convert the RDS database to a Multi-AZ deployment.
- B. Create a read replica of the database in another AWS Region.
- C. Take a daily snapshot of the database and copy it to another Region.
- D. Move the database to a larger instance class.

## CL-0005 · Information Security · HTTP request flood · rating · difficulty 2

You are a consultant at a customer. The customer's on-call engineer is on a call with you and has approved you to make changes in their AWS account. The customer's public website runs on EC2 servers behind an Application Load Balancer. A sudden flood of HTTP requests, from many different IP addresses, each sending several hundred requests every five minutes, is making the site very slow for real customers. Normal traffic on this site has been steady for months, and no real customer sends more than about 100 requests per IP address in five minutes.

**Action:** Attach an AWS WAF web ACL with a rate-based rule to the load balancer. Set the limit at 300 requests per IP address in five minutes, which is above the highest normal rate, and set the rule to block.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0006 · Cloud Computing · Archive storage class · rating · difficulty 2

You are a consultant at a customer. The customer stores about 200 TB of log files in Amazon S3 Standard. After 90 days the files are read only a few times a year, but when auditors ask, the customer must open a file within minutes. The customer wants lower storage cost.

**Action:** Add an S3 lifecycle rule that moves objects to S3 Glacier Flexible Retrieval after 90 days. When auditors ask, use the default (Standard) retrieval option.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0007 · Cloud Computing · Database migration order · ranking · difficulty 2

You are a consultant at a customer. The customer is moving an on-premises Oracle database to Amazon Aurora PostgreSQL. The application can stop for only a short time during the final switch. Rank these five actions from first to last. Other preparation, such as setting up the source and the DMS endpoints, is already done. Secondary indexes, foreign keys and triggers are added later and are not part of this ranking.

Rank from first/best to last/worst:

- A. Convert the source schema with AWS DMS Schema Conversion (or AWS SCT) and review what could not be converted.
- B. Create the converted tables and primary keys in the Aurora PostgreSQL target.
- C. Start an AWS DMS task that does a full load and then keeps copying ongoing changes.
- D. Validate the data while ongoing replication keeps the target close to the source.
- E. Stop writes on the source and point the application to the target.

## CL-0008 · Cloud Computing · Spiky workloads · ranking · difficulty 1

You are a consultant at a customer. The customer's order system receives short spikes that are ten times its normal load. No order may be lost, and the customer does not want to pay for peak capacity all day. Rank these three designs from the best fit to the worst.

Rank from first/best to last/worst:

- A. Put an Amazon SQS queue between the web tier and the processing servers, and scale the processing servers on the queue backlog.
- B. Run enough processing servers for the peak load, all day.
- C. Replace the processing servers with one much larger server.

## CL-0009 · Cloud Computing · Interim connectivity · rating · difficulty 2

You are a consultant at a customer. The customer must start moving about 300 GB of data from its data center in two weeks. The customer has ordered an AWS Direct Connect connection, and the provider says it will be ready in eight weeks.

**Action:** Set up an AWS Site-to-Site VPN now and move the data over it. When Direct Connect is ready, move the traffic there and keep the VPN as a backup path.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0010 · Cloud Computing · Release method · ranking · difficulty 2

You are a consultant at a customer. The customer runs a web service on Amazon ECS. It needs zero downtime during releases, and a bad release must be reversible as fast as possible. Rank these three release methods from the best fit to the worst.

Rank from first/best to last/worst:

- A. Blue/green deployment: start the new version beside the old one, shift traffic to it, and keep the old version ready.
- B. Rolling update: replace the running tasks gradually in place.
- C. Stop all running tasks, deploy the new version, and start it again.

## CL-0011 · Cloud Computing · Kubernetes node placement · rating · difficulty 1

You are a consultant at a customer. The customer is moving a production application from EC2 to Amazon EKS.

**Action:** Place all EKS worker nodes in a single Availability Zone to lower data transfer cost.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0012 · Information Security · Public S3 buckets · rating · difficulty 2

You are a consultant at a customer. A review shows public buckets in three of the customer's AWS accounts. One bucket serves a public website directly, and the owners of the others are unknown. The customer's security team has approved changes.

**Action:** Turn on all four S3 Block Public Access settings at the account level in the three accounts right away, without first checking which buckets must stay public.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0013 · Information Security · Root user · rating · difficulty 1

You are a consultant at a customer. An audit of the customer's AWS account finds that the root user has an access key and has no multi-factor authentication (MFA).

**Action:** Turn on MFA for the root user. Then find the processes that use the root access key, move them to IAM roles, and delete the key.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0014 · Information Security · Encryption key control · rating · difficulty 2

You are a consultant at a customer. The customer's rule: it must control who can decrypt its S3 data, and it must be able to audit each use of the key.

**Action:** Keep the S3 default encryption (SSE-S3) and add a bucket policy that limits who can read the objects.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0015 · Technical Communication · Cost justification · rating · difficulty 1

You are a consultant. The customer's finance vice president is not technical and asks, "Why do you recommend Multi-AZ for the database? It costs more."

**Action:** Reply: "Because Multi-AZ gives a synchronous standby in another Availability Zone with automatic failover, so the RPO is zero. Single-AZ cannot offer that."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0016 · Technical Communication · Replying to a missed milestone · ranking · difficulty 1

You are a consultant. A customer director who is not technical writes, "Your team missed the milestone. What happened?" Rank these three replies from best to worst.

Rank from first/best to last/worst:

- A. "The milestone slipped by three days because the test environment was not ready. The test environment is ready now. The new date is Thursday, and I will confirm by Wednesday noon."
- B. "The milestone slipped because the CI runner pool lacked capacity. Runners were added and the new date is Thursday."
- C. "We are looking into it and will get back to you soon."

## CL-0017 · Workstyles · Initiative · rating · difficulty 1

You are a consultant. While you work on a different task in a customer's account, you notice that automatic backups are turned off on a production database. Backups are not part of your assignment.

**Action:** Tell the customer's engineer the same day, with the evidence, and offer to turn the backups on if they approve.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0018 · Workstyles · Composure · rating · difficulty 1

You are a consultant. At 2 a.m. the customer's director writes an angry message: the application you migrated is down.

**Action:** Reply right away that the outage is not your team's fault, because the logs show that the customer's application team changed a setting yesterday.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0019 · Cloud Computing · Migration strategy · single · difficulty 1

You are a consultant at a customer. The customer runs hundreds of VMware virtual machines in its own data center. It wants to move them to AWS with no change to the virtual machines or to the tools its team already uses. Which migration strategy fits best?

Choose one:

- A. Relocate
- B. Refactor
- C. Repurchase
- D. Retire

## CL-0020 · Cloud Computing · Connecting many VPCs · single · difficulty 1

You are a consultant at a customer. The customer has 40 VPCs in one Region and an on-premises network. Today the VPCs are linked with peering connections, and adding a new VPC takes days of routing work. The customer wants simple, central routing between all of them. Which option fits best?

Choose one:

- A. Add more VPC peering connections until every VPC is linked to every other.
- B. Use AWS Transit Gateway as a central hub and attach each VPC and the on-premises link to it.
- C. Build a transit VPC with third-party VPN appliances.
- D. Give every VPC an internet gateway and use public IP addresses between them.

## CL-0021 · Cloud Computing · Private access to S3 · single · difficulty 1

You are a consultant at a customer. EC2 instances in a private subnet must read objects in an Amazon S3 bucket in the same Region. The subnet has no route to an internet gateway, and the customer wants no NAT gateway and no extra charge for the connection. Which option fits best?

Choose one:

- A. A NAT gateway in a public subnet.
- B. An internet gateway attached to the private subnet.
- C. An interface VPC endpoint for Amazon S3.
- D. A gateway VPC endpoint for Amazon S3.

## CL-0022 · Cloud Computing · Commitment discounts · single · difficulty 2

You are a consultant at a customer. The customer has steady compute spend. Over the next year it will move some workloads from EC2 to AWS Fargate and change instance families. It wants a commitment discount that keeps applying through those changes. Which option fits best?

Choose one:

- A. Standard Reserved Instances for the current instance family.
- B. An EC2 Instance Savings Plan for the current instance family.
- C. A Compute Savings Plan.
- D. Spot Instances for all workloads.

## CL-0023 · Cloud Computing · DNS failover · single · difficulty 1

You are a consultant at a customer. An application runs in two Regions: the primary Region serves all users, and the second Region stands by. The customer wants Amazon Route 53 to send users to the standby Region only when the primary fails its health check. Which routing policy fits best?

Choose one:

- A. Weighted routing, 50 percent to each Region.
- B. Geolocation routing by user country.
- C. Failover routing with a health check on the primary record.
- D. Simple routing with both addresses in one record.

## CL-0024 · Cloud Computing · DynamoDB capacity mode · single · difficulty 1

You are a consultant at a customer. A new mobile game backend uses Amazon DynamoDB. Its traffic is unknown and spikes without warning after promotions. The team wants as little capacity planning as possible. Which capacity mode fits best?

Choose one:

- A. Provisioned capacity, set to the expected average.
- B. On-demand capacity.
- C. Provisioned capacity, set to the expected maximum.
- D. Move the data to a single large database server.

## CL-0025 · Information Security · Cross-account access · single · difficulty 2

You are a consultant at a customer. A build system in account A must deploy resources into account B. A team member proposes creating an IAM user in account B and storing its access key in account A's build configuration. Which approach does AWS guidance favor?

Choose one:

- A. Do as proposed, and rotate the access key once a year.
- B. Create an IAM role in account B that trusts account A, and have the build system assume the role to get temporary credentials.
- C. Share the root user credentials of account B with the build system.
- D. Make the deployment target publicly accessible so no credentials are needed.

