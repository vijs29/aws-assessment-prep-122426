# Question bank — batch 15 (CL-0351 to CL-0375): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0351 · Cloud Computing · Order of cost actions before a commitment · ranking · difficulty 2

You are a consultant at a customer. The customer runs about 300 EC2 instances and wants to buy a one-year Compute Savings Plan. Its finance team has confirmed that a Savings Plan commitment is an hourly dollar amount, that it cannot be cancelled during the term, and that any part of it not used in an hour is lost. Some instances are idle, and AWS Compute Optimizer marks others as over-provisioned. Some of the instances that Compute Optimizer marks as over-provisioned are also idle. The customer does not want effort spent resizing instances that will be stopped. The customer wants to avoid paying for a commitment that is larger than the usage it will have after cleanup. Rank these four actions in the order they should be done, first to last.

Rank from first/best to last/worst:

- A. Review each month whether the whole hourly commitment is being used.
- B. Resize the instances that Compute Optimizer marks as over-provisioned.
- C. Buy the Savings Plan with an hourly amount sized to the steady usage that remains.
- D. Stop or delete the instances that are idle.

## CL-0352 · Cloud Computing · Cost Anomaly Detection monitor choice · single · difficulty 3

You are a consultant at a customer that uses AWS Organizations. The customer's finance lead wants AWS Cost Anomaly Detection to watch exactly six project values of the cost allocation tag named project, as one group, across the whole organization. The tag key is already activated. You are working from the organization's management account. Which setup meets this need?

Choose one:

- A. Create an AWS managed monitor on the AWS services dimension; it tracks every service, so the six projects are included.
- B. In the management account, create one customer managed monitor on the cost allocation tag dimension and choose the six project values.
- C. Create a customer managed monitor on the AWS services dimension and choose the six project names as the values to track.
- D. In one member account, create a monitor on the cost allocation tag dimension and choose the six project values for all accounts in the organization.

## CL-0353 · Cloud Computing · Savings Plan fit when plans will change · rating · difficulty 2

You are a consultant at a customer. The customer's EC2 fleet runs in one Region on one instance family and costs about the same every hour. The customer's own plan says that in six months it will move the whole fleet to a different instance family and to a second Region. The move is certain, and the part of the commitment that is not used cannot be moved to the new family or Region. A colleague proposes the action below. Rate how effective the action is for lowering cost over the next three years.

**Action:** Buy a three-year EC2 Instance Savings Plan that covers all of the fleet's current steady usage in the current Region and instance family.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0354 · Information Security · Granting a vendor access to an account · ranking · difficulty 2

You are a consultant at a customer. The customer wants a monitoring vendor to read configuration data in the customer's AWS account. The vendor has its own AWS account. The customer wants no long-term access keys shared and wants the setup to protect against the confused deputy problem. An external access analyzer is already active in the customer's account. The customer's rule is that the role ARN is sent to the vendor only after IAM Access Analyzer has confirmed who can use the role. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Send the role's Amazon Resource Name (ARN) to the vendor.
- B. Get the vendor's AWS account ID, the external ID the vendor generated, and the list of permissions the vendor needs.
- C. Create an IAM role whose trust policy names the vendor's account and requires that external ID, with a permission policy limited to what the vendor needs.
- D. The vendor calls AWS STS AssumeRole with the role ARN and the external ID, and receives temporary credentials.
- E. Use IAM Access Analyzer to confirm that the vendor's account is the only outside principal that can assume the new role.

## CL-0355 · Cloud Computing · S3 lifecycle path for logs · ranking · difficulty 2

You are a consultant at a customer that stores application log files in Amazon S3. Each file is about 5 MB, well above 128 KB. The files are read every day during the first 30 days. From day 31 to day 120 they are read about once a month, and each read must return in milliseconds. From day 121 to day 365 they are rarely read, and a wait of several hours is acceptable. After day 365 they are kept only for legal holds, and a wait of up to two days is acceptable. The customer will use one lifecycle rule. Rank these four storage classes in the order the rule should move the files through them, first to last.

Rank from first/best to last/worst:

- A. S3 Glacier Flexible Retrieval
- B. S3 Standard
- C. S3 Glacier Deep Archive
- D. S3 Standard-IA

## CL-0356 · Cloud Computing · Spot Instances for batch workers · rating · difficulty 2

You are a consultant at a customer. The customer runs a nightly video conversion job. Each worker takes a task from a queue, converts one file in about five minutes, and writes the result to Amazon S3. A task that is not finished is returned to the queue and can safely be run again. The job can finish at any time before morning. The customer wants the lowest compute cost. Rate how effective the proposed action is.

**Action:** Run the workers in an EC2 Auto Scaling group that uses Spot Instances. Let the group choose from many instance types with attribute-based selection, enable all Availability Zones, use the price-capacity-optimized allocation strategy, and have each worker return its task to the queue when the two-minute interruption notice arrives.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0357 · Cloud Computing · Budget action to stop new spend · single · difficulty 2

You are a consultant at a customer with 40 member accounts in AWS Organizations. One development account has overspent several times. The customer wants new EC2 launches in that account to be blocked automatically when its forecasted monthly cost reaches 90 percent of the budget. No person should need to approve or act. Instances that already run may keep running. You work in the management account. Which setup meets this need?

Choose one:

- A. Create a budget with an email alert at 90 percent of forecast, so the development team reads it and stops launching instances.
- B. Create a budget with an action at 90 percent of forecast that targets the EC2 instances in the development account and stops them.
- C. Create a Cost Anomaly Detection monitor for the development account with a 90 percent alert threshold and send alerts to the team.
- D. Create a budget with an action at 90 percent of forecast that applies a service control policy denying EC2 launches, set to run automatically.

## CL-0358 · Cloud Computing · Cost allocation tag setup order · ranking · difficulty 2

You are a consultant at a customer that uses AWS Organizations. The customer wants Cost Explorer to show cost by a new tag key named team. You work from the management account, and no resource has the tag yet. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Activate the team tag key in Billing and Cost Management.
- B. Apply the team tag key to the resources.
- C. Group Cost Explorer costs by the team tag once the activated tag shows there.
- D. Agree with the team leads on the tag key and the allowed values.
- E. Wait for the team tag key to appear on the cost allocation tags page.

## CL-0359 · Information Security · Scope of vendor permissions · rating · difficulty 2

You are a consultant at a customer. A reporting vendor has said it needs to read objects in one named S3 bucket and needs nothing else. The account's other buckets hold customer records that the vendor must not read. The vendor gave the customer its AWS account ID and an external ID it generated. A customer engineer proposes the action below. Rate how effective the action is for giving the vendor safe access.

**Action:** Create an IAM role whose trust policy names the vendor's account and requires the vendor's external ID, and attach a permission policy that allows reading objects in all S3 buckets in the account, so the vendor never needs another change.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0360 · Cloud Computing · Reducing internet data transfer cost · single · difficulty 2

You are a consultant at a customer. The customer's website serves about 30 TB of product images each month from an Amazon S3 bucket straight to visitors on the internet. The same images are requested many times. The team wants to lower data transfer cost and does not want to change the image files or the website code. The site already serves the images under its own domain name, so changing where that name points is allowed. Which action fits best?

Choose one:

- A. Put Amazon CloudFront in front of the bucket and cache the images; data moved from S3 to CloudFront has no data transfer charge.
- B. Create a gateway VPC endpoint for S3 so that visitors' requests reach the bucket through the endpoint instead of crossing the internet to reach it.
- C. Move the images to S3 One Zone-IA so that each gigabyte sent to visitors is billed at a lower storage-class rate.
- D. Turn on S3 Intelligent-Tiering so that data sent to visitors is billed at a lower rate when the images are rarely read.

## CL-0361 · Cloud Computing · Ranking S3 access paths by data cost · ranking · difficulty 2

You are a consultant at a customer. In the US East (N. Virginia) Region, a batch job on EC2 instances reads 10 TB from an S3 bucket in the same Region. Use only these per-gigabyte rates and ignore hourly charges. NAT gateway data processing costs 0.045 dollars per GB. A NAT gateway in a different Availability Zone from the instances adds 0.01 dollars per GB for the cross-zone step, on top of its data processing charge. An interface endpoint costs 0.01 dollars per GB processed, and traffic to an interface endpoint across Availability Zones is not charged. A gateway endpoint for S3 has no additional charge. Rank these four access paths from the lowest to the highest per-gigabyte charge.

Rank from first/best to last/worst:

- A. Through a NAT gateway in the same Availability Zone as the instances.
- B. Through a gateway endpoint for S3 that is in the instances' subnet route table.
- C. Through a NAT gateway in a different Availability Zone from the instances.
- D. Through an interface endpoint for S3.

## CL-0362 · Cloud Computing · Memory data for rightsizing · single · difficulty 2

You are a consultant at a customer. AWS Compute Optimizer marks a fleet of in-memory cache servers as over-provisioned. Its findings mention CPU and network only. The cache team will not shrink the instances because they fear the instances will run out of memory. No agent is installed on the instances. Which action lets Compute Optimizer include memory in its findings?

Choose one:

- A. Turn on enhanced infrastructure metrics so that Compute Optimizer uses a longer look-back period and then adds memory findings for every instance.
- B. Wait for the next daily refresh; Compute Optimizer adds memory findings by itself once it has enough days of data.
- C. Install the unified CloudWatch agent on the instances so that memory utilization is published, then review the new recommendations.
- D. Resize the instances by hand, because Compute Optimizer cannot use memory utilization in any of its findings.

## CL-0363 · Cloud Computing · Moving gp2 volumes to gp3 · rating · difficulty 3

You are a consultant at a customer. The customer has several 500 GiB EBS gp2 volumes under a database. The database needs about 1,500 IOPS and about 250 MiB/s of throughput all day. The database becomes slow if its throughput falls below 250 MiB/s. The customer wants a lower storage bill and says gp3 costs less per GiB. An engineer proposes the action below. Rate how effective the action is.

**Action:** Change all the volumes to gp3 and keep the default settings, without provisioning any extra throughput.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0364 · Cloud Computing · Storage tiering with unknown access · single · difficulty 2

You are a consultant at a customer that stores about 2 PB of 5 MB research files in S3 Standard. Which files will be read again is not predictable. Every file must still be served in milliseconds when someone asks for it. The team wants each file's storage cost to fall after that specific file stops being read, not on a fixed calendar day. Which option fits best?

Choose one:

- A. Use S3 Intelligent-Tiering, which moves each object to the Infrequent Access tier after 30 days and the Archive Instant Access tier after 90 days without access.
- B. Add a lifecycle rule that moves every object to S3 Glacier Flexible Retrieval 30 days after it is created, so all objects reach a lower price.
- C. Add a lifecycle rule that moves every object to S3 Glacier Deep Archive 30 days after it is created, which gives the lowest storage price.
- D. Add a lifecycle rule that moves every object to S3 Standard-IA on a fixed day, such as 30 days after creation, whatever its use.

## CL-0365 · Information Security · Organization-wide bucket access · ranking · difficulty 2

You are a consultant at a customer with about 60 accounts in one AWS organization. New accounts are added every month. A central S3 bucket must be readable by workload roles in every account of the organization and by no one outside it. The bucket holds regulated customer data, so exposure to anyone outside the organization is the outcome the customer must avoid most. The customer allows no public access and no long-term access keys. Rank these four approaches from best to worst for these requirements.

Rank from first/best to last/worst:

- A. Share one IAM user's long-term access keys with each account's team and rotate them by hand each year.
- B. Make the bucket readable by everyone and rely on keeping the bucket name private.
- C. Add a bucket policy that allows the read actions to principals whose aws:PrincipalOrgID equals the organization ID, and let each account's roles allow the same actions.
- D. Add a bucket policy that lists the account ID of each of the 60 accounts, and edit it each time an account is added.

## CL-0366 · Cloud Computing · Order of Savings Plans and Reserved Instance coverage · ranking · difficulty 2

You are a consultant at a customer that owns EC2 Reserved Instances, an EC2 Instance Savings Plan, and a Compute Savings Plan. All of them could apply to the same EC2 usage in one hour, and some usage is left after the commitments are used up. The finance team asks how AWS applies them. Rank these four in the order AWS applies them to the usage, first to last.

Rank from first/best to last/worst:

- A. The Compute Savings Plan
- B. EC2 Reserved Instances
- C. Charges at On-Demand rates for the usage that is left
- D. The EC2 Instance Savings Plan

## CL-0367 · Cloud Computing · Commitment for database services · single · difficulty 2

You are a consultant at a customer. The customer runs Amazon Aurora (some of it serverless), Amazon RDS for MySQL, and Amazon DynamoDB. It may change engines and move some databases to another Region within the next year. It wants one hourly dollar commitment that lowers cost across these services. Which commitment type fits best?

Choose one:

- A. Compute Savings Plans, which cover usage across Regions and database engines.
- B. Compute Savings Plans together with EC2 Instance Savings Plans bought for the instances that host the databases.
- C. Database Savings Plans, which cover these database services across engines and Regions.
- D. SageMaker AI Savings Plans, which cover managed data services such as the customer's databases.

## CL-0368 · Information Security · Cross-account access denied · single · difficulty 2

You are a consultant at a customer with two accounts in one AWS organization. A role named ReportReader in account A calls GetObject on a bucket in account B and gets an access denied error. The bucket policy in account B names the ReportReader role and allows s3:GetObject on the bucket's objects. Neither account has an explicit deny. The only permission policy on ReportReader allows read actions on DynamoDB. Which change fixes the error?

Choose one:

- A. Add a second statement to the bucket policy in account B that names the root of account A.
- B. Add an identity-based policy to ReportReader in account A that allows s3:GetObject on the bucket's objects.
- C. Attach a permissions boundary to ReportReader that allows s3:GetObject on the bucket's objects.
- D. Create a resource control policy for the organization that allows ReportReader to read the objects in the bucket in account B.

## CL-0369 · Information Security · Sharing a KMS key with another account · rating · difficulty 2

You are a consultant at a customer. A central security account owns a KMS key. A workload account's role must call kms:Decrypt with that key. An administrator proposes the action below and plans to tell the workload team that the work is finished. Rate how effective the action is for giving the role this access.

**Action:** Add one statement to the key policy that allows the workload account's root principal to use kms:Decrypt, and make no change in the workload account.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0370 · Cloud Computing · Flexibility of commitment options · ranking · difficulty 1

You are a consultant at a customer that runs EC2 instances. The customer asks which commitment lets it change its usage most freely. Rank these three commitments from most flexible to least flexible, by how many of these four changes each allows while the usage still receives the discount: a different instance family, a different Region, a different operating system, and a different tenancy.

Rank from first/best to last/worst:

- A. EC2 Instance Savings Plan
- B. Standard Reserved Instance
- C. Compute Savings Plan

## CL-0371 · Information Security · Handling an external access finding · ranking · difficulty 2

You are a consultant at a customer. The customer's security team has asked you to handle an IAM Access Analyzer external access finding. The finding says a production S3 bucket policy grants access to an AWS account outside the customer's organization. The bucket owner is expected to say that this sharing was never approved. The security team has authorized you to edit the bucket policy after the owner confirms. The bucket owner can answer only when you can name the bucket, the outside account and the policy statement. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Remove the statement that grants the outside account access from the bucket policy.
- B. Open the finding and note the bucket, the outside principal and the policy statement that grants access.
- C. Report to the security team what you found, what you changed, and the date.
- D. Ask the bucket owner whether the sharing was approved.

## CL-0372 · Technical Communication · Disclosing commitment risk · short · difficulty 2

You are a consultant at a customer. Dana, the customer's finance vice president, asks you to approve a three-year Compute Savings Plan that your team recommends. The hourly amount is sized to all of today's usage. About a third of that usage comes from a project that may end in nine months. Write a reply of two to four sentences to Dana. State the main risk in plain words, and say what you recommend.

Write your answer in your own words.

## CL-0373 · Technical Communication · Disclosing an estimate gap · short · difficulty 2

You are a consultant at a customer. Marcus, the customer's project sponsor, has your cost estimate for moving 120 servers to AWS and will review it with his board on Friday. The estimate does not include data transfer cost, because nobody has measured how much data the servers send to users or between sites. Write a note of two to four sentences to Marcus. Tell him about the gap, what it could mean for the total, and what you will do and by when.

Write your answer in your own words.

## CL-0374 · Workstyles · Long migration fatigue and skipped checks · short · difficulty 2

You are a lead engineer on a customer migration that is now in its fourteenth month. The team has moved 180 of 260 applications. In the last three weeks you and two teammates skipped the post-move check list on four applications to save time. Nothing has failed so far. Priya, the delivery manager, expects a status update today. Write a message of two to four sentences to Priya.

Write your answer in your own words.

## CL-0375 · Workstyles · Pacing a long migration · rating · difficulty 2

You are a lead engineer on a customer migration that is in its fourteenth month. Two teammates tell you they are exhausted, and errors in the post-move check lists have risen over the last month. The plan has two weeks of schedule buffer. The two lowest-risk applications make up about a quarter of the remaining work, so moving them would give the team real relief. Your delivery manager, Priya, meets you tomorrow. Rate how effective the proposed action is.

**Action:** Tell Priya that the team is tired and that errors are rising, show her the error counts, and propose moving the two lowest-risk applications to the end of the plan for two weeks so the team has lighter work, using the existing buffer. Do not yet set a date to review whether it worked.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

