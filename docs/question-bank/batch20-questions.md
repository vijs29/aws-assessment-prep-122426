# Question bank — batch 20 (CL-0476 to CL-0500): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0476 · Cloud Computing · Reviewing a stack update before applying it · ranking · difficulty 2

You are a consultant at a customer. The customer manages its production environment with an AWS CloudFormation stack. A developer edited the template and changed a property of the production database resource. The customer's change policy says that the release manager must approve the exact list of resource changes before anything is applied to production, and that no stack update may start before that approval. After the update, the team must confirm that the stack and the application are healthy. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Create a change set from the edited template for the production stack.
- B. Review the change set to see which resources will be added, modified or deleted.
- C. Send the list of resource changes to the release manager and receive written approval.
- D. Execute the approved change set.
- E. Check that the stack update finished successfully and run the application's smoke tests.

## CL-0477 · Information Security · Moving instances to IMDSv2 without outages · ranking · difficulty 2

You are a consultant at a customer. The customer has 200 Amazon EC2 instances that accept both IMDSv1 and IMDSv2 requests to the instance metadata service. Some older applications may still call IMDSv1. The security team wants every instance to require IMDSv2 and does not accept an application outage. The customer has approved you to change instance settings and policies. The customer wants to finish the work on the existing instances before it changes anything for new launches. Some teams' launch settings do not set the metadata token option at all, and the customer does not accept failed launches from those teams. It accepts that a launch which explicitly asks for IMDSv1 fails. Treat all 200 existing instances as one group. Rank these five actions in the order they should be done, first to last.

Rank from first/best to last/worst:

- A. Find the instances that still allow IMDSv1 and track the IMDSv1 calls they receive, for example with the MetadataNoToken metric.
- B. Update the software that still calls IMDSv1 so that it uses IMDSv2.
- C. Set the metadata option HttpTokens to required on the existing instances.
- D. Set the account default so that new instances require IMDSv2.
- E. Turn on IMDSv2 enforcement for the account, so that an instance can launch only if it requires IMDSv2.

## CL-0478 · Cloud Computing · Delivering streaming logs to S3 · single · difficulty 2

You are a consultant at a customer. A media company's web servers send a steady flow of log events. The team wants the events written to Amazon S3 as batched files every few minutes, so that analysts can query them later. The team has no spare developers: it does not want to write or run consumer code, and it does not want to add or remove shards by hand. No other application needs to read the events in real time. Which option fits best?

Choose one:

- A. Amazon Kinesis Data Streams in provisioned mode, with a consumer application that writes the files to S3 and shards added as volume grows.
- B. Amazon Kinesis Data Streams in on-demand mode, with a consumer application on EC2 that batches the events and writes the files to S3.
- C. Amazon Data Firehose with an S3 destination, using a buffer size and a buffer interval to control when files are written.
- D. An AWS Lambda function that the web servers call for every event, and that writes each event to S3 as a separate object.

## CL-0479 · Technical Communication · Explaining a short outage and its prevention · short · difficulty 2

You are a consultant at a customer. Maria, the customer's operations director, is not technical. Yesterday the customer's website was unavailable for 12 minutes, from 14:03 to 14:15. The cause was a change to the production setup that contained a wrong value. Part of the update failed, and the system returned itself to its previous state at 14:15. No orders or data were lost. From next Monday, a second engineer will check the list of changes before every production update. Maria has written to you: "What happened with the site yesterday, and will it happen again?" Write a reply to Maria of two to four sentences. Use plain words and no technical terms. Be honest about what the new check can and cannot do.

Write your answer in your own words.

## CL-0480 · Cloud Computing · Setting up a Global Accelerator for game traffic · ranking · difficulty 2

You are a consultant at a customer. A game studio runs its game servers behind a Network Load Balancer in each of two AWS Regions. Players' game clients send UDP traffic, and the clients must connect to static IP addresses that the studio can publish to partners. The studio will use a standard accelerator in AWS Global Accelerator. The load balancers already exist. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Create a standard accelerator.
- B. Add a listener for the game's UDP port range.
- C. Add an endpoint group for each of the two Regions.
- D. Add each Network Load Balancer as an endpoint in the endpoint group of its Region.
- E. Test that game traffic sent to the accelerator's static IP addresses reaches the game servers.

## CL-0481 · Information Security · Scaling access control across many projects · single · difficulty 2

You are a consultant at a customer. The customer has 40 project teams. Engineers on each team must read and write only the AWS resources that belong to their own project. New projects start every month, and teams create new resources every day. Today every project has its own IAM policy that lists resource ARNs, and an administrator edits the policy each time a resource is added. The customer wants fewer policies and no policy edits when resources or projects are added. The customer's security team can control who may change tags, but it cannot enforce how teams name resources. Which approach fits best?

Choose one:

- A. Keep one policy per project and have the administrator add each new resource ARN to the matching policy.
- B. Write one policy per team with wildcard ARNs for a naming prefix, and ask teams to put their prefix on every new resource name.
- C. Tag each role and resource with its project, and use one policy that allows access when the two tag values match.
- D. Put all engineers in one group that has access to every project's resources, and ask engineers to use only their own project's resources.

## CL-0482 · Cloud Computing · Rightsizing a month-end workload · rating · difficulty 3

You are a consultant at a customer. The customer's month-end reporting runs on 12 Amazon EC2 instances. CPU use is very high on the last three days of each month and close to zero for the rest of the month. The application also needs a lot of memory. AWS Compute Optimizer is turned on with its default settings, and it recommends much smaller instance types. The Amazon CloudWatch agent is not installed on the instances. The customer wants to keep all 12 instances available all month, because reports can be started at any time, and asks only about instance size. It has asked you for a plan to cut cost without risking the month-end run.

**Action:** Propose this plan: install the CloudWatch agent so that memory use is reported, change the Compute Optimizer lookback period to 32 days so that one month-end is included, wait for the new recommendations, and resize one instance first and watch it through the next month-end run before resizing the other 11.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0483 · Workstyles · Criticism in front of a group · rating · difficulty 1

You are a consultant presenting a design to a customer's team of ten people. Sam, a senior engineer at the customer, says in front of everyone, "This design is obviously wrong. Anyone could see that." You believe Sam missed page 6 of the design document, which explains the choice Sam is objecting to.

**Action:** Reply: "If you had read page 6, you would know this is already covered." Then move on to the next slide.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0484 · Cloud Computing · Keeping workloads inside a customer building · single · difficulty 2

You are a consultant at a customer. A regional hospital has a local rule that patient imaging data must stay inside the hospital's own building. Its imaging software must run next to the scanners with very low latency. The hospital wants to use the same AWS APIs and tools that it uses in the Region. The hospital will provide space, power and network connections, and it wants AWS to own, install and maintain the hardware. Which option fits best?

Choose one:

- A. AWS Local Zones in the nearest large city, which AWS runs in a metro area close to users.
- B. The imaging software in the AWS Region, reached from the hospital over a dedicated network connection.
- C. Servers that the hospital buys and installs next to the scanners, and that its own staff maintain.
- D. AWS Outposts racks installed in the hospital's building as an extension of the AWS Region.

## CL-0485 · Information Security · Replacing access keys with Roles Anywhere · ranking · difficulty 3

You are a consultant at a customer. A manufacturer has servers in its factory that write files to Amazon S3 using long-term IAM user access keys. The manufacturer runs its own certificate authority (CA) that already issues X.509 certificates to these servers. The customer has approved a change to IAM Roles Anywhere so that the servers use temporary credentials. An IAM role with the needed S3 permissions already exists. The customer's change policy says that a profile may be created only after the role already trusts the IAM Roles Anywhere service. Rank these five actions in the order they should be done, first to last.

Rank from first/best to last/worst:

- A. Create a trust anchor that refers to the manufacturer's CA certificate.
- B. Edit the role's trust policy so that the IAM Roles Anywhere service can assume it, limited to the trust anchor.
- C. Create a profile that names the role.
- D. Set up the servers to obtain temporary credentials by presenting their certificates, and test an S3 write.
- E. Deactivate and then delete the long-term access keys after the servers work with temporary credentials.

## CL-0486 · Cloud Computing · Moving a Kafka cluster to Amazon MSK · ranking · difficulty 3

You are a consultant at a customer. The customer runs a self-managed Apache Kafka cluster in its data center. The cluster can already be reached from the customer's VPC over a private network connection. It will be moved to Amazon MSK with MSK Replicator. The replicator will use SASL/SCRAM authentication on the source cluster, and its IAM execution role already exists. The customer's rule is that nothing is changed on the source cluster until the target cluster exists. For the cutover, the team stops the producers first. It moves the consumers only after the producers have been moved and the replicator has copied everything, and the consumers must continue from their committed positions. Rank these six actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Create a dedicated SASL/SCRAM user with the needed permissions on the source cluster and store its credentials in AWS Secrets Manager.
- B. Create the target Amazon MSK Provisioned cluster with IAM authentication.
- C. Create the replicator from the source cluster to the MSK cluster, with consumer group offsets synchronized.
- D. Stop the producers on the source cluster and start them against the MSK cluster.
- E. Watch the replicator's MessageLag metric until it reaches 0.
- F. Stop the consumers on the source cluster and start them against the MSK cluster.

## CL-0487 · Technical Communication · Explaining a higher cloud bill · rating · difficulty 1

You are a consultant at a customer. The November AWS bill is about 30 percent higher than October. You found the cause: 20 large test servers, created for a load test that ended on November 5, were not switched off and ran until November 22. They added about 9,000 dollars. You switched them off on November 22 with the customer's approval. Priya, the customer's finance director, is not technical and has asked, "Why is the November bill so much higher?"

**Action:** Reply: "Hi Priya, the November bill is higher because 20 test servers, set up for a load test that ended on November 5, were not switched off and ran until November 22. They added about 9,000 dollars. They are now switched off, so December should be back to normal. To stop this from happening again, we will make test servers shut down automatically and send an alert when spending rises unexpectedly."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0488 · Cloud Computing · Choosing an edge function type · single · difficulty 2

You are a consultant at a customer. A retailer serves its website through Amazon CloudFront. It must run a small piece of code on every viewer request to rewrite old URL paths to new paths and to add one HTTP header. The code uses only information in the request. It makes no network calls and does not read the request body. The customer wants the least added delay and the least effort to operate. Which option fits best?

Choose one:

- A. A Lambda@Edge function on the origin request event that rewrites the path before the request reaches the origin.
- B. A CloudFront Functions function on the viewer request event that rewrites the path and adds the header.
- C. A Lambda@Edge function on the viewer request event, so that the code can look up each rewrite in a database.
- D. An AWS Lambda function behind an Application Load Balancer origin that rewrites the path after CloudFront forwards the request.

## CL-0489 · Information Security · Investigating a GuardDuty finding over time · single · difficulty 2

You are a consultant at a customer. Amazon GuardDuty reported an unusual API-call finding for an IAM role on Tuesday. The customer's analyst needs one place to see how the role's activity changes over time, which IP addresses and resources it touched, and which findings are related. The analyst does not want to write queries, build a database, or load logs by hand. AWS CloudTrail and GuardDuty are already on, and the customer has approved turning on one more AWS service in the account for investigations. Which service fits best?

Choose one:

- A. Amazon Detective, which collects log data automatically and shows the role's activity over time next to the finding.
- B. Amazon Athena, with the team writing queries over the CloudTrail logs in Amazon S3 to build the role's activity history.
- C. Amazon Inspector, which scans EC2 instances, container images and Lambda functions for software vulnerabilities.
- D. AWS Security Hub CSPM, which checks resources against security standards and lists the controls that fail.

## CL-0490 · Cloud Computing · Setting up cost anomaly alerts · rating · difficulty 2

You are a consultant at a customer. The customer's finance director wants an email on the same day that spending on any AWS service rises in an unusual way. Only anomalies with a total cost impact above 500 dollars matter, so that small changes do not flood the inbox. A daily summary email that is sent after the day ends is too late for the finance director. The finance director accepts the delay that the service itself needs to detect an anomaly. The customer has one AWS Organizations organization. You are signed in to its management account, and the customer has approved you to set up AWS Cost Anomaly Detection.

**Action:** Create an AWS managed cost monitor for AWS services, and create one alert subscription with an absolute threshold of 500 dollars, a daily summary frequency, and the finance director's email address as the recipient.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0491 · Cloud Computing · Making an S3 origin private behind CloudFront · ranking · difficulty 2

You are a consultant at a customer. The customer serves product images from a regular Amazon S3 bucket, not a static website endpoint, through an existing Amazon CloudFront distribution. Today the bucket allows public reads. The customer wants the bucket to be private and the images to be reachable only through CloudFront, and customers must not see failed image requests during the change. The bucket's Object Ownership is set to bucket owner enforced, and the images use no customer-managed encryption key. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Add a bucket policy that allows the CloudFront service principal to read objects, limited to this distribution by its ARN.
- B. Create an origin access control for the S3 origin type with request signing turned on.
- C. Attach the origin access control to the bucket's origin in the distribution and save the change.
- D. When the distribution update has finished deploying, remove public read access from the bucket.
- E. Check that the images load through CloudFront and that a direct request to the bucket is refused.

## CL-0492 · Workstyles · Owning a mistake in your own script · short · difficulty 2

You are a consultant on a customer project. Last week you wrote a script, with the customer's approval, that stops test servers at night to save money. Today you find a bug: it also stops servers tagged "keep", and last night it stopped the customer's demo server. Nobody has noticed yet. Chen, the customer's team lead, will give a demo on that server tomorrow at 10:00. You own the script and you are allowed to start the server and to switch the script off right now. You do not yet know whether other servers tagged "keep" were stopped. Write a message to Chen of two to four sentences.

Write your answer in your own words.

## CL-0493 · Cloud Computing · Keeping the old database after a replacement update · single · difficulty 2

You are a consultant at a customer. A CloudFormation template defines an Amazon RDS DB instance. The team plans to change a property whose update behavior is listed as replacement, so CloudFormation will create a new instance and then remove the old one. The customer wants the old instance to stay available as an RDS instance after the update, so that the team can compare data, and wants it removed from the stack's control. The stack will not be deleted. Which attribute setting on the DB instance resource meets this need?

Choose one:

- A. DeletionPolicy set to Retain, with no UpdateReplacePolicy.
- B. UpdateReplacePolicy set to Snapshot.
- C. UpdateReplacePolicy set to Delete.
- D. UpdateReplacePolicy set to Retain.

## CL-0494 · Information Security · Giving a vendor cross-account access safely · ranking · difficulty 2

You are a consultant at a customer. The customer hires a software vendor that monitors costs. The vendor serves many customers from its own AWS account and needs read-only access to the customer's account through a cross-account IAM role. The customer wants protection against the confused deputy problem. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. The vendor creates a unique external ID for the customer and gives it to the customer with the vendor's AWS account ID.
- B. The customer creates a role with a read-only permission policy and a trust policy that names the vendor's account and requires that external ID.
- C. The customer gives the role's ARN to the vendor.
- D. The vendor calls sts:AssumeRole with the role's ARN and the external ID.

## CL-0495 · Cloud Computing · Using a new tag in cost reports · single · difficulty 2

You are a consultant at a customer. The customer's finance team wants to see AWS costs split by team. Three hours ago an engineer added a user-defined tag key named team to the customer's EC2 and RDS resources. In the Billing and Cost Management console, the finance team cannot find the tag key on the cost allocation tags page and cannot group Cost Explorer results by it. The customer uses a standalone AWS account. What is the right next step?

Choose one:

- A. Wait up to 24 hours for the tag key to appear on the cost allocation tags page, activate it, then allow another day for reports.
- B. Activate an AWS-generated tag instead, because user-defined tag keys cannot be used to group costs in billing reports.
- C. Add the tag to the resources again every hour until the tag key is listed on the cost allocation tags page.
- D. Open a support case, because AWS Support must approve each new tag key before it can be used in billing.

## CL-0496 · Technical Communication · Declining added scope in a cutover · short · difficulty 2

You are a consultant at a customer. The customer's chief technology officer, Raj, is not an engineer. The migration team has an eight-hour cutover window on Saturday 9 January 2027. All eight hours are planned for the three applications already included. Raj has asked you to add the billing application to the same window. The billing application's testing is not finished and will finish on Wednesday 20 January. If billing is added now, the other three cutovers are at risk of running past the window. The team can cut billing over safely on Saturday 23 January. Raj needs to confirm that date by Tuesday 5 January. Write a reply to Raj of two to four sentences. Use plain words.

Write your answer in your own words.

## CL-0497 · Cloud Computing · Setting up an S3 File Gateway · ranking · difficulty 2

You are a consultant at a customer. A film studio's data center has workstations that must save project files to Amazon S3 through file shares, with fast reads of recently used files. The studio will use Amazon S3 File Gateway deployed as a virtual machine on its VMware hosts. The network team has already confirmed that the required network access is open. The VMware team has already added a virtual disk of 200 GiB for the cache to the virtual machine template. The studio's procedure is to deploy the virtual machine by following the setup instructions that the console shows for the chosen platform. Rank these six actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Start creating the gateway in the console: name it, choose the gateway type Amazon S3 File Gateway, and choose the VMware host platform.
- B. Deploy the gateway virtual machine on the VMware host by following the platform's setup instructions.
- C. Choose how the gateway is identified to AWS and its service endpoint, review the details, and activate the gateway.
- D. In the console, allocate the virtual disk as cache storage and finish configuring the gateway.
- E. Create a file share on the gateway that points to the S3 bucket.
- F. Mount the file share on the workstations and test saving a file.

## CL-0498 · Information Security · Sharing a sensitive report with a presigned URL · rating · difficulty 2

You are a consultant at a customer. The customer's web application runs on Amazon EC2 and uses its instance role to read objects from a private S3 bucket. The customer needs a partner employee to download one sensitive report. The customer's rule is that a link to a sensitive report must stop working within one hour, and that the report must not be shared with people outside the partner. A developer has proposed a plan and asks for your review.

**Action:** Have the application use its instance role to create a presigned URL for the report, set the expiration to 7 days so that the partner does not need to ask again, and email the URL to the partner.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0499 · Cloud Computing · Managing very many Athena partitions · single · difficulty 3

You are a consultant at a customer. An energy company stores meter files in Amazon S3 in Hive-style folders such as region=north/date=2026-12-24/. There are six regions, and a new date folder appears every day, so the table has tens of thousands of partitions. Analysts query the table in Amazon Athena. Today a scheduled job runs MSCK REPAIR TABLE before the analysts start, and it takes a long time. The folder structure is fixed and known in advance. The team wants to stop managing partitions by hand and to keep queries fast. Which change fits best?

Choose one:

- A. Run MSCK REPAIR TABLE more often, for example every hour, so that new partitions are always loaded.
- B. Turn on partition projection by setting table properties that describe the region values, the date range and the folder pattern.
- C. Remove the partitions from the table and let every query scan all files, so that no partitions need to be loaded.
- D. Create one table for each region and load the date folders of each region into its table by hand.

## CL-0500 · Workstyles · Raising a problem outside your assignment · rating · difficulty 2

You are a consultant on a customer project. While working on your own assigned task, you see that the nightly backup alarm for the customer's orders database has been red since Monday. The database belongs to Ana's team, and fixing it is not part of your assignment. You do not know whether Ana's team has already seen the alarm. It is now Wednesday afternoon.

**Action:** Post this in the general project chat: "The nightly backup alarm for the orders database has been red since Monday. Does anyone own this?" Then go back to your own task.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

