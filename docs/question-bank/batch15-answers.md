# Question bank — batch 15 (CL-0351 to CL-0375): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0351 — D, B, C, A

AWS states that each hour's Savings Plan commitment cannot be carried over, and that a Savings Plan cannot be cancelled during the term. AWS Compute Optimizer defines an over-provisioned instance as one that can be sized down. From these statements and the stem, usage must shrink before the commitment is sized, so the plan is not larger than the remaining usage. Idle instances are stopped first because the stem says no effort should go to resizing instances that will be stopped. Resizing comes next, then the purchase, and the use of the commitment is checked after purchase. The order of the steps is reasoning from the stem, not an AWS statement.

Sources:
- Understanding how Savings Plans apply to your usage: https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html
- Compute Savings Plans and Reserved Instances: https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-ris.html
- Viewing EC2 instance recommendations - AWS Compute Optimizer: https://docs.aws.amazon.com/compute-optimizer/latest/ug/view-ec2-recommendations.html

## CL-0352 — B

AWS says customer managed monitors track up to 10 specific values, aggregated together, and that linked-account, tag and cost category monitors can only be created in the management account. AWS also says customer managed monitors do not support the AWS services dimension, and that AWS managed monitors track every value in a dimension, not a chosen set. Option B is the only one that follows all of these statements.

Sources:
- Getting started with AWS Cost Anomaly Detection: https://docs.aws.amazon.com/cost-management/latest/userguide/getting-started-ad.html

## CL-0353 — 1 (accepted: 1 to 2)

AWS says an EC2 Instance Savings Plan is a commitment to a specific instance family in a chosen Region, that the terms of a Savings Plan can't be changed after purchase, and that a Savings Plan can't be cancelled during the term. AWS says Compute Savings Plans are the type that apply across instance families and Regions. Because the customer's own plan moves the fleet away from the family and Region within six months, the commitment would pay for usage that no longer exists there for about two and a half of the three years. This is very ineffective.

Sources:
- Savings Plans types: https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html
- Compute Savings Plans and Reserved Instances: https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-ris.html

## CL-0354 — B, C, E, A, D

AWS's steps for third-party access are: get the vendor's account ID, external ID and needed permissions; create a role whose trust policy names the vendor account with an sts:ExternalId condition and whose permission policy allows only what is needed; give the role ARN to the vendor; the vendor then calls AssumeRole with the ARN and the external ID and receives temporary credentials. AWS lists IAM roles as a supported resource type for external access analysis, and says Access Analyzer analyzes the role's trust policy. The check comes after the role exists and before the ARN is sent because the customer's rule in the stem says so.

Sources:
- Access to AWS accounts owned by third parties: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html
- The confused deputy problem: https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html
- IAM Access Analyzer supported resource types for external and internal access: https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-resources.html

## CL-0355 — B, D, A, C

AWS lists these supported lifecycle transitions: S3 Standard to S3 Standard-IA or the Glacier classes, Standard-IA to S3 Glacier Flexible Retrieval or Deep Archive, and Glacier Flexible Retrieval to Deep Archive only, so the path runs in one direction. AWS says Standard-IA objects are available for millisecond access, that Glacier Flexible Retrieval standard retrieval typically takes 3 to 5 hours, and that Deep Archive standard retrieval typically takes within 12 hours and bulk retrieval within 48 hours. AWS gives minimum storage durations of 90 days for Flexible Retrieval and 180 days for Deep Archive, which the stem's periods meet. Matching each class to the access need in the stem gives the order Standard, Standard-IA, Glacier Flexible Retrieval, Deep Archive.

Sources:
- Transitioning objects using Amazon S3 Lifecycle: https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html
- Understanding S3 Glacier storage classes for long-term data storage: https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html
- Understanding and managing Amazon S3 storage classes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html

## CL-0356 — 5 (accepted: 4 to 5)

AWS recommends Spot Instances for stateless, fault-tolerant, flexible applications, and gives big data, containerized workloads, CI/CD, HPC and rendering as examples. AWS says to be flexible about instance types and Availability Zones, describes attribute-based instance type selection, says Auto Scaling groups launch and maintain a target capacity and replace disrupted instances, recommends the price-capacity-optimized strategy, and says the interruption notice is issued two minutes before EC2 interrupts a Spot Instance. The action follows each of these statements. The stem says tasks are safe to repeat and take about five minutes, so an interruption costs little work. That the job suits Spot is the reader's reasoning from the stem.

Sources:
- Best practices for Amazon EC2 Spot: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html

## CL-0357 — D

AWS Budgets actions can apply an IAM policy or a service control policy, and can run automatically or after manual approval. AWS says that from the management account you can apply an SCP to another account but cannot target EC2 or RDS instances in another account. Email alerts and anomaly alerts only notify people, so they do not block launches by themselves. The point that email alerts and anomaly alerts only notify people is judgment, not an AWS statement.

Sources:
- Configuring budget actions - AWS Cost Management: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-controls.html
- Getting started with AWS Cost Anomaly Detection: https://docs.aws.amazon.com/cost-management/latest/userguide/getting-started-ad.html

## CL-0358 — D, B, E, A, C

Firm part of the order: B before E, E before A, and A before C are required. D first is a judgment.

AWS says it can take up to 24 hours after tags are applied for the tag keys to appear on the cost allocation tags page for activation, that tags must be activated to appear on billing reports, and that after activation Cost Explorer shows the change after its next data refresh, which can take up to 24 hours. AWS says the cost allocation tag API operations must be used from the management account of an organization or a standalone account. Agreeing on the keys before applying them is judgment, not an AWS statement.

Sources:
- Activating user-defined cost allocation tags: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html

## CL-0359 — 1 (accepted: 1 to 2)

AWS's steps call for a trust policy that names the third party's account with an sts:ExternalId condition, and a permission policy limited to the actions and resources the third party needs. AWS also says the third party can access any resource the policy specifies and that its use is billed to the customer. The trust policy here is correct, but read access to all buckets lets the vendor read customer records it must not read, which is the main risk in the stem. The correct trust policy does not repair that, so the action is very ineffective.

Sources:
- Access to AWS accounts owned by third parties: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html
- The confused deputy problem: https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html

## CL-0360 — A

AWS states that there is no data transfer cost for data moved between origins on AWS, such as Amazon S3, and CloudFront, and that a higher cache hit ratio means more requests are served from the edge locations. AWS says gateway endpoints for S3 give access from inside a VPC, so they do not apply to visitors on the internet. That storage classes change what storage costs and not the rate for data sent out to visitors is the reader's reasoning from the stem; it is not quoted from AWS.

Sources:
- Cost optimizing your AWS architectures by utilizing Amazon CloudFront features: https://aws.amazon.com/blogs/networking-and-content-delivery/cost-optimizing-your-aws-architectures-by-utilizing-amazon-cloudfront-features
- Gateway endpoints for Amazon S3: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html
- How S3 Intelligent-Tiering works: https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html

## CL-0361 — B, D, A, C

AWS states, for US East (N. Virginia), that gateway endpoints for S3 have no additional charge, that interface endpoints cost 0.01 dollars per GB processed in addition to an hourly charge, that NAT gateway data processing is 0.045 dollars per GB on top of any cross-Availability Zone charge, that a NAT gateway in a different Availability Zone from the compute adds 0.01 dollars per GB for the cross-zone step, and that cross-Availability Zone traffic to an interface endpoint is not charged. The gateway endpoint is lowest, then the interface endpoint, then the same-zone NAT gateway, then the cross-zone NAT gateway.

Sources:
- Best practices for reducing cross-AZ and NAT gateway charges in Amazon VPC: https://aws.amazon.com/blogs/publicsector/part-1-best-practices-for-reducing-cross-az-and-nat-gateway-charges-in-amazon-vpc/
- AWS PrivateLink pricing: https://aws.amazon.com/privatelink/pricing/
- Gateway endpoints for Amazon S3: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html

## CL-0362 — C

AWS says memory findings are based on the memory utilization metric and are analyzed only for resources with the unified CloudWatch agent installed. AWS describes enhanced infrastructure metrics as a longer look-back period, not as a source of memory data, and says recommendations refresh daily but need sufficient metric data.

Sources:
- Viewing EC2 instance recommendations - AWS Compute Optimizer: https://docs.aws.amazon.com/compute-optimizer/latest/ug/view-ec2-recommendations.html

## CL-0363 — 2 (accepted: 1 to 3)

AWS says gp3 costs 20 percent less per GiB than gp2, and that gp3 includes a baseline of 3,000 IOPS and 125 MiB/s. AWS says gp2 volumes of 334 GiB and larger deliver 250 MiB/s, and that additional gp3 throughput can be provisioned for an additional cost. With default settings the volumes would drop from 250 to 125 MiB/s, which is below the database's need. The move saves money but is likely to slow the database unless throughput is provisioned. That the action is therefore weak but not worthless is judgment, not an AWS statement.

Sources:
- Amazon EBS General Purpose SSD volumes: https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html

## CL-0364 — A

AWS says S3 Intelligent-Tiering moves an object to the Infrequent Access tier after 30 consecutive days without access and to the Archive Instant Access tier after 90 consecutive days. AWS says the Archive Instant Access tier delivers millisecond access, and describes the other automatic tiers as low-latency. AWS says objects in the optional Archive Access and Deep Archive Access tiers must be restored first, which takes hours, and those tiers are only for data accessed asynchronously. The lifecycle options in the stem move objects on a fixed day after creation, as the options say, not by whether each object was read.

Sources:
- How S3 Intelligent-Tiering works: https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html
- Transitioning objects using Amazon S3 Lifecycle: https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html
- Understanding and managing Amazon S3 storage classes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html

## CL-0365 — C, D, A, B

AWS says the aws:PrincipalOrgID condition in a resource-based policy validates that the caller belongs to an account in the organization, and that the policy permissions apply to new accounts added to the organization without a policy update. AWS says a cross-account request is allowed only if both the requester's identity-based policy and the resource-based policy allow it. Listing 60 account IDs also meets the stated limits but needs a manual edit for every new account. Long-term shared keys break the rule on keys but stay inside the organization. A public bucket breaks the rule on public access and exposes regulated data to everyone, so it is worst. Ranking these two last is judgment from the stem, not an AWS statement.

Sources:
- Control access to AWS resources by using the AWS organization of IAM principals: https://aws.amazon.com/blogs/security/control-access-to-aws-resources-by-using-the-aws-organization-of-iam-principals/
- Cross-account policy evaluation logic: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html
- Access to AWS accounts owned by third parties: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_common-scenarios_third-party.html

## CL-0366 — B, D, A, C

AWS states that Savings Plans apply after EC2 Reserved Instances, that EC2 Instance Savings Plans apply before Compute Savings Plans because Compute Savings Plans apply more broadly, and that usage left after the commitment is used is charged at On-Demand rates.

Sources:
- Understanding how Savings Plans apply to your usage: https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html

## CL-0367 — C

AWS lists Database Savings Plans as covering Aurora, RDS and DynamoDB, including serverless, with flexibility across engine, instance family, size, Availability Zone and Region. AWS lists Compute Savings Plans as covering EC2, Fargate and Lambda, EC2 Instance Savings Plans as covering EC2 instances only, and SageMaker AI Savings Plans as covering SageMaker AI usage.

Sources:
- Savings Plans types: https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html

## CL-0368 — B

AWS says a cross-account request is allowed only if both the requester's identity-based policy and the resource-based policy in the other account allow it. The bucket policy already allows the role, so the missing allow is in account A. AWS says a permissions boundary sets the maximum permissions an identity-based policy can grant and does not provide permissions on its own, and that a resource control policy never grants permissions.

Sources:
- Cross-account policy evaluation logic: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html
- Resource control policies (RCPs): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html
- Permissions boundaries for IAM entities: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html

## CL-0369 — 2 (accepted: 1 to 3)

AWS says cross-account KMS access needs permission in the key policy and in an IAM policy in the external account, and that neither one alone is sufficient. The key policy statement is a needed first part, but without an IAM policy in the workload account that lets the role use the key, the role still cannot decrypt. The action is incomplete.

Sources:
- Allowing users in other accounts to use a KMS key: https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html

## CL-0370 — C, A, B

AWS says Compute Savings Plans apply regardless of instance family, size, Region, operating system and tenancy, which is all four changes. AWS says EC2 Instance Savings Plans apply regardless of size, operating system and tenancy within the specified family in a Region, which is two of the four. AWS's comparison table shows Standard Reserved Instances do not apply across instance families, Regions, or operating systems and tenancies, which is none of the four.

Sources:
- Compute Savings Plans and Reserved Instances: https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-ris.html
- Savings Plans types: https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html

## CL-0371 — B, D, A, C

AWS says an external access finding is generated for a resource-based policy that grants access to a resource within the zone of trust to a principal that is not within it. The order follows the stem: you need the bucket, the outside account and the statement before the owner can answer, you may edit the policy only after the owner confirms, and the report comes last. That order is judgment, not an AWS statement.

Sources:
- IAM Access Analyzer findings: https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-findings.html

## CL-0372 — model reply below

Model reply: Dana, the plan cannot be cancelled or changed after we buy it, and any part of the hourly amount we do not use in an hour is lost. If the project ends in nine months, about a third of the amount would then pay for usage that no longer exists, for the remaining two years and three months. I recommend that we buy the plan only for the usage that will stay, and add more later if the project continues. I can send you the sizing for both choices by Thursday.

A good reply includes:
- Says the plan cannot be cancelled or changed after purchase
- Says unused hourly commitment is lost
- Ties the risk to the project that may end in nine months
- Recommends a smaller commitment or a staged purchase, not approval as sized
- Uses plain words and gives a named next step with a date

The AWS facts are that a Savings Plan cannot be cancelled during the term and that unused hourly commitment is not carried forward. The reply is best when it gives the risk first in plain words, links it to the project in the stem, avoids terms Dana does not need, offers a clear choice, and names who will do what and by when. This is judgment, not an AWS statement.

Sources:
- Understanding how Savings Plans apply to your usage: https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html
- Compute Savings Plans and Reserved Instances: https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-ris.html

## CL-0373 — model reply below

Model reply: Marcus, the estimate you have does not include data transfer cost, because we have not yet measured how much data the servers send out. Data sent out of AWS and between sites is charged per gigabyte, so the real total could be higher than the figure in the estimate. I will collect the network data from the servers this week and send you an updated total by Wednesday. Please tell the board on Friday that this item is still open.

A good reply includes:
- Says plainly that data transfer cost is not in the estimate
- Gives the reason: it has not been measured
- Says the real total could be higher, without inventing a number
- Names a specific action, who does it, and a date before Friday
- Asks Marcus to present the item as open, not hide it

AWS bills data transfer per gigabyte on several paths, such as NAT gateway processing and traffic across Availability Zones, so leaving it out can understate the total. The reply is best when it states the gap early, gives the cause without blame, says the direction of the risk without inventing a figure, and gives an owner and a date before the meeting. This is judgment, not an AWS statement.

Sources:
- Best practices for reducing cross-AZ and NAT gateway charges in Amazon VPC: https://aws.amazon.com/blogs/publicsector/part-1-best-practices-for-reducing-cross-az-and-nat-gateway-charges-in-amazon-vpc/
- Pricing for NAT gateways: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html

## CL-0374 — model reply below

Model reply: Priya, I need to tell you that we skipped the post-move check list on four applications over the last three weeks, and I take responsibility for it as the lead. Nothing has failed so far, but we cannot know that without the checks. I will run the full checks on those four applications by Friday and report the results to you. The team is tired after fourteen months, so I would like to talk about a short break in the schedule so the checks do not slip again.

A good reply includes:
- States plainly that the check list was skipped on four applications
- Takes ownership without blaming teammates
- Says nothing has failed but does not claim the applications are safe
- Commits to a specific action and date for the four applications
- Raises the team's tiredness and proposes an adjustment

This is a judgment question. The best message reports the problem before anyone else finds it, owns it, avoids blame and excuses, and gives a fix with a date. It also names the cause, long-running fatigue, so the manager can act on the cause and not only on the symptom.

Sources: none (judgment question)

## CL-0375 — 4 (accepted: 3 to 5)

This is a judgment question. The action raises the problem early, backs it with facts, uses buffer that already exists, gives real relief, and keeps risky work on time. It is not a 5 because it does not say when the team will check whether the change worked, so the problem could continue without anyone noticing. That one gap costs one point.

Sources: none (judgment question)

