# Question bank — batch 17 (CL-0401 to CL-0425): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0401 · Cloud Computing · Reducing Athena scan volume · ranking · difficulty 2

You are a consultant at a retailer. The retailer keeps 365 days of click logs as uncompressed CSV files in Amazon S3, with 40 columns per record and no partitions. Analysts use Amazon Athena, which charges by the bytes it scans. Every query filters on one value of the day column and uses only 3 of the 40 columns. Assume that gzip and Parquet each shrink the data to about one quarter of its CSV size, and that partitions are registered in the table so that Athena can skip the others. Rank these four changes, each applied alone, by how much it lowers the bytes scanned by these queries, from the largest reduction to the smallest or no reduction.

Rank from first/best to last/worst:

- A. Compress each CSV file with gzip and keep one table with no partitions.
- B. Split each day's data into thousands of files of about 100 KB each.
- C. Rewrite the data as Parquet files, keeping one table with no partitions.
- D. Partition the table by day and register the partitions, so each day's files sit under their own S3 prefix.

## CL-0402 · Cloud Computing · Row and column access in a data lake · single · difficulty 2

You are a consultant at an insurance company. A claims table is stored in Amazon S3 and registered in the AWS Glue Data Catalog. Analysts query it with Amazon Athena. The security team requires that analysts in the Texas office see only rows where the state column is TX, and that no analyst sees the member_ssn column. The company wants one copy of the data and one place to manage the rules. Access is to be controlled in Lake Formation, and the analysts will hold only the Lake Formation SELECT permission on the table, with no other data access permission. A Lake Formation data filter is a setting that limits which rows and columns a person can read. Which approach meets the requirement?

Choose one:

- A. Create one copy of the table per office in separate S3 prefixes, and use IAM policies to allow each office only its own prefix, with a nightly job to refresh each copy.
- B. Create a Lake Formation data filter with row filter state = 'TX' that excludes member_ssn, and grant SELECT to the Texas analysts with it.
- C. Give the Texas analysts an IAM policy that allows s3:GetObject on the table's prefix and denies reads of the member_ssn column inside the objects.
- D. Create an Athena view that selects only Texas rows, and give the Texas analysts read access to the S3 prefix of the underlying table.

## CL-0403 · Information Security · Zero trust access for contractors · single · difficulty 2

You are a security consultant at a manufacturer. Forty outside contractors need access to three internal web applications that run in private subnets. The security team has set three rules: contractors must not be placed on the VPC network, each request must be checked against the user's identity from the company's identity provider, and each request must also be checked for a managed, compliant device. The company's endpoint security service, CrowdStrike, reports whether each device is managed and compliant. Which AWS design meets the rules?

Choose one:

- A. AWS Client VPN endpoint in the VPC, with security groups that allow the contractors to reach only the three application servers.
- B. A public Application Load Balancer in front of the applications, with an AWS WAF rule that allows only the IP address ranges of the contractor companies' offices.
- C. AWS Verified Access, with the identity provider and CrowdStrike as trust providers, and a group access policy for the applications.
- D. AWS Site-to-Site VPN between the VPC and each contractor company's office network, with route tables limited to the subnets of the three applications.

## CL-0404 · Cloud Computing · Kinesis capacity mode before a launch · rating · difficulty 2

You are a consultant at a game studio. The studio's Amazon Kinesis Data Streams stream runs in on-demand capacity mode. Over the last 30 days the highest write rate was 12 MB per second. The studio's marketing team expects the launch of a new game to push writes to about 100 MB per second within 10 minutes. The producers have no durable buffer, and the studio cannot accept lost or delayed launch events. The team lead proposes the plan below.

**Action:** Keep the stream in on-demand mode and make no other change. Add retry with backoff to the producers, because on-demand mode scales by itself.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0405 · Cloud Computing · Streaming JSON to Parquet in S3 · ranking · difficulty 2

You are a consultant at a utility company. Smart meters send JSON records. The company wants them stored in Amazon S3 as Parquet files and queried with Amazon Athena. The team will use Amazon Data Firehose with record format conversion. Meters currently send data to an older collector, and they must be switched only after the new path is shown to work. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Run an Athena query on the table to check that the sample records read correctly.
- B. Point the meters at the new Firehose stream.
- C. Send sample records to the stream and check that Parquet files appear in the S3 bucket.
- D. Create an AWS Glue Data Catalog table that defines the schema of the meter records.
- E. Create the Firehose stream with an S3 destination, record format conversion to Parquet using that table, and a buffer size of 128 MB.

## CL-0406 · Information Security · Encrypting Direct Connect traffic · ranking · difficulty 2

You are a security consultant at a bank. The bank's data center connects to a VPC over a 10 Gbps dedicated AWS Direct Connect connection. A new policy says that all traffic between the data center and the VPC must be encrypted in transit, from the data center router to the VPC, and not only on one network link. Rank these three designs from the best fit to the worst fit for the policy.

Rank from first/best to last/worst:

- A. Keep the connection as it is, with no added encryption.
- B. Run an AWS Site-to-Site VPN with IPsec over the Direct Connect connection, between the bank's router and the VPC.
- C. Turn on MACsec on the dedicated connection between the bank's edge device and the Direct Connect edge device.

## CL-0407 · Technical Communication · Committing to a migration date · short · difficulty 2

You are a delivery consultant on a migration of 120 servers to AWS. Priya, the customer's chief operating officer, is not technical. She has asked you to confirm that all servers will be live on AWS by 30 September. Facts you have today: 105 servers are mapped and planned. For 15 servers, nobody has confirmed which other systems they depend on; the customer's application owners must answer by 15 July so the team can plan them. If the 15 servers are mapped by 15 July, 30 September is realistic. If the answers come later, the date moves by about one week for each week of delay. Priya can ask the customer's application owners to answer. Write a reply to Priya of two to four sentences that sets the right expectation.

Write your answer in your own words.

## CL-0408 · Cloud Computing · Choosing a SageMaker inference option · single · difficulty 2

You are a consultant at a document-processing company. A model reads scanned contracts. Each request carries a file of up to 600 MB, and one inference takes 15 to 20 minutes. Requests arrive from a web application at unpredictable times, with no requests for many hours at night. Callers do not need the answer in the same call, and results can be written to Amazon S3. Several users can upload files within the same few minutes, and each upload must be accepted at once, with its result delivered when ready. The company wants to avoid paying for instances at night. Which Amazon SageMaker AI inference option fits best?

Choose one:

- A. Asynchronous inference, with queued requests and an endpoint that scales down to zero when idle.
- B. Real-time inference on a persistent endpoint, with the instance count set high enough to handle the busiest hour of the day.
- C. Serverless inference, with the memory size set to the maximum value so that the large files can be processed in memory.
- D. Batch transform, started by the web application each time a new request arrives from a user, with results written to S3.

## CL-0409 · Cloud Computing · Private access to Amazon Bedrock · ranking · difficulty 2

You are a consultant at a health insurer. An application on EC2 servers in private subnets will call Amazon Bedrock. The security policy has two rules: prompts must not travel over the public internet, and the servers must not be reachable from the internet. The security team counts any call to the public Bedrock endpoint as travelling over the public internet, whether it leaves through an internet gateway or a NAT gateway. Rank these three designs from the best fit to the worst fit for the two rules.

Rank from first/best to last/worst:

- A. Give the servers public IP addresses in public subnets with an internet gateway, and call the public Bedrock endpoint.
- B. Create an interface VPC endpoint (AWS PrivateLink) for Amazon Bedrock in the VPC, and call Bedrock through it from the private subnets.
- C. Add a NAT gateway for the private subnets, and call the public Bedrock endpoint through it.

## CL-0410 · Cloud Computing · Masking card numbers in a chatbot · rating · difficulty 2

You are a consultant at a retail bank. The bank is building a customer-support chatbot on Amazon Bedrock. The bank's rule is that payment card numbers must not appear in model responses and must be masked in what users type before the model sees it. The bank's security lead has approved changes to the Bedrock configuration. The project lead proposes the plan below.

**Action:** Create an Amazon Bedrock guardrail with a sensitive information filter that masks payment card numbers, and attach it to the chatbot's model calls. Set the filter to check user inputs only, and leave model responses unchecked.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0411 · Information Security · Identity perimeter on a VPC endpoint · single · difficulty 3

You are a security consultant at a company that uses AWS Organizations. Workloads in several VPCs reach Amazon S3 through gateway endpoints. A review found that a person who steals the access keys of an IAM role in an outside AWS account could use that role from inside the company's VPCs, through the same endpoints, to copy company data to a bucket in the outside account. The company wants only principals from its own organization to be able to use these endpoints. Which change fits this requirement?

Choose one:

- A. Add a bucket policy to every company bucket that denies requests whose aws:SourceVpce is not the ID of the gateway endpoint in the VPC.
- B. Add a service control policy that denies access to S3 buckets whose aws:ResourceOrgID is not the ID of the company's organization.
- C. Attach an IAM permissions boundary to every IAM role in the organization that limits what the roles can do to S3 read actions only.
- D. Attach an endpoint policy to each gateway endpoint that allows access only when aws:PrincipalOrgID matches the organization ID.

## CL-0412 · Cloud Computing · How a knowledge base answers a question · ranking · difficulty 1

You are a consultant at a software company. The company is building an assistant on Amazon Bedrock Knowledge Bases that answers questions from its product manuals. A new engineer asks you how the steps fit together. Rank these five steps in the order they happen, from the first step to the last, including the steps done when the manuals are loaded and the steps done when a user asks a question.

Rank from first/best to last/worst:

- A. The prompt, together with the retrieved chunks, is sent to the model to generate a response.
- B. The vector index is searched for chunks that are similar to the query vector.
- C. The manuals are converted to text and split into chunks.
- D. The chunks are converted to embeddings and written to a vector index.
- E. The user's question is converted to a vector by an embedding model.

## CL-0413 · Cloud Computing · Avoiding reprocessing in a Glue job · single · difficulty 2

You are a consultant at a logistics company. A nightly AWS Glue ETL job reads Parquet files from an Amazon S3 prefix, where new files arrive all day, and writes to a curated location. The job reads every file in the prefix each night, so the curated data contains duplicate records and the job runs longer each week. The team wants each file processed once and does not want to move or delete the source files. What should the team do?

Choose one:

- A. Run an AWS Glue crawler on the prefix before each job run so that the job sees only new files.
- B. Move the job to more workers so that the full read finishes faster, and remove duplicates in the next step.
- C. Delete each source file after the job reads it, and keep a copy of the raw files in another bucket.
- D. Enable job bookmarks for the job, so that Glue tracks data processed in earlier runs.

## CL-0414 · Workstyles · Unowned failing backup · short · difficulty 2

You are a consultant on a customer's AWS project. You have read-only access to the customer's test environment. While you check the environment, you see that its nightly backup job has failed five nights in a row. In the project channel, the operations team says test environments belong to the development team, and the development team says backups belong to operations. Nobody has been named as the owner. Marcus, the customer's project lead, can assign owners. Write a message to Marcus of two to four sentences. It must report the facts, avoid blame, and make sure the problem gets an owner.

Write your answer in your own words.

## CL-0415 · Cloud Computing · Checking data quality before loading · rating · difficulty 2

You are a consultant at an online retailer. A nightly AWS Glue ETL job loads order data into the company's data lake in Amazon S3. Last week, records with a missing (null) customer_id and negative order totals were loaded and led to wrong reports. The data lake owner has approved changes to the job. The data engineer proposes the plan below.

**Action:** Add an AWS Glue Data Quality evaluation step to the ETL job with rules that check that customer_id is complete and that order_total is not negative. Load only the records that pass, and write the records that fail to a separate S3 prefix for review.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0416 · Information Security · Offering a service over PrivateLink · ranking · difficulty 2

You are a consultant at a software vendor. The vendor runs an API in its own VPC and wants a customer in another AWS account to call it privately, without the internet, using AWS PrivateLink. The vendor wants to approve each customer, so it will require acceptance of connection requests on its endpoint service. An endpoint service can be used only by AWS accounts that its owner has allowed. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. The vendor accepts the connection request from the customer's endpoint.
- B. The customer creates an interface endpoint in its VPC for the vendor's service.
- C. The vendor puts the API behind a Network Load Balancer.
- D. The vendor allows the customer's AWS account to connect to the endpoint service.
- E. The vendor creates an endpoint service that uses the load balancer, with acceptance of connection requests required.

## CL-0417 · Cloud Computing · Sharing a data lake table across accounts · ranking · difficulty 2

You are a consultant at a research institute. The institute's data account holds a table in the AWS Glue Data Catalog that is managed by AWS Lake Formation. A partner organization has its own AWS account, which is not in the institute's AWS organization. Partner analysts will query the table with Amazon Athena. The partner's data lake administrator will grant the analysts the permissions they need on the link and the table as soon as the link exists, and that step is not in the list. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. A data lake administrator in the partner account accepts the AWS Resource Access Manager invitation.
- B. Partner analysts run the Athena query through the resource link.
- C. A data lake administrator in the institute's account grants Lake Formation permissions on the table to the partner account.
- D. The partner account creates a resource link to the shared table in its own Data Catalog.

## CL-0418 · Cloud Computing · Stateful stream processing · single · difficulty 2

You are a consultant at a payments company. Card transactions arrive on an Amazon Kinesis data stream. The fraud team needs, for each card, the count and total amount of transactions in the last five minutes, updated continuously, so that a rule can flag a card within seconds. The engineering team already writes Java applications with Apache Flink. The company wants a managed service and does not want to run its own cluster. Which service fits?

Choose one:

- A. Amazon Data Firehose, delivering the stream to Amazon S3 every 60 seconds, with an hourly Amazon Athena query for the totals.
- B. An AWS Glue crawler that reads the stream, with a scheduled AWS Glue job that calculates totals every hour.
- C. Amazon Managed Service for Apache Flink, running a Flink application that keeps windowed totals per card.
- D. An Amazon SageMaker AI batch transform job that reads the day's transactions each night and returns the totals.

## CL-0419 · Technical Communication · Giving a date before checks finish · rating · difficulty 2

You are a delivery consultant at a customer. The customer is moving 60 servers to AWS. Three database servers still need dependency checks, which end on 14 March. If the checks find nothing unexpected, the move finishes on 30 June. If they find a problem, the finish could be one month later. Sam, the customer's finance director, is not technical and has asked, "When will the migration finish?" You are about to send the reply below.

**Action:** Reply: "Hi Sam, 30 June is the finish date if the dependency checks on three database servers, which end on 14 March, find nothing unexpected. I will confirm the date to you after 14 March."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0420 · Cloud Computing · Firehose buffer size with Parquet conversion · rating · difficulty 2

You are a consultant at an advertising company. An Amazon Data Firehose stream delivers JSON events to Amazon S3, and record format conversion to Parquet is turned on. The business accepts data that is up to 15 minutes old. The Firehose setting for buffer size does not accept a value below 64 MB when record format conversion is on. An engineer proposes the plan below.

**Action:** Set the buffer size to 8 MB and the buffer interval to 60 seconds, so that new Parquet files reach S3 every minute.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0421 · Information Security · Private S3 access from on premises · single · difficulty 2

You are a security consultant at a media company. Servers in the company's data center must upload files to an Amazon S3 bucket in us-east-1 without using the public internet. The data center connects to a VPC in us-east-1 through AWS Direct Connect. The company also wants the uploads to use private IP addresses in its VPC. A colleague proposes a gateway endpoint for S3 in that VPC, because gateway endpoints for S3 have no extra charge. Which statement is correct?

Choose one:

- A. The gateway endpoint works, if the data center router adds a route to the endpoint's prefix list over the Direct Connect connection and the endpoint policy allows it.
- B. The gateway endpoint cannot be used from the data center, so the company should use an interface endpoint for S3 reached over Direct Connect.
- C. The gateway endpoint works, if the bucket policy allows requests where aws:SourceVpce matches the ID of the gateway endpoint.
- D. The gateway endpoint cannot be used from the data center, so the company should peer the VPC with the VPC where the S3 service runs.

## CL-0422 · Cloud Computing · Matching a model endpoint to a workload · ranking · difficulty 2

You are a consultant at a small insurance broker. An internal tool calls a model about 20 times a day at random times. Each request carries 2 MB, the model answers in under 10 seconds, and the user waits for the answer in the same call. The endpoint is idle for most of the day, and the company wants to avoid paying for idle time. Returning the answer in the same call is mandatory, so an option that cannot do so ranks below any option that can. Rank these three Amazon SageMaker AI inference options from the best fit to the worst fit.

Rank from first/best to last/worst:

- A. Asynchronous inference, with requests queued and results written to S3.
- B. Serverless inference.
- C. Real-time inference on one persistent instance.

## CL-0423 · Information Security · Ranking designs for administrator shell access · ranking · difficulty 2

You are a security consultant at a software company. Administrators need shell access to Linux EC2 instances in private subnets. The security team has set three rules: access for each named person must be allowed or denied through IAM, no inbound port may be open on the instances, and the activity inside each session must be logged. If two designs meet the same number of rules, the one that exposes less to the internet ranks higher. Rank these four designs from the best fit to the worst fit.

Rank from first/best to last/worst:

- A. Open port 22 to all addresses on the instances and give all administrators one shared SSH key.
- B. AWS Systems Manager Session Manager, with IAM policies that allow named administrators to start sessions, and session logging turned on to Amazon S3 or CloudWatch Logs.
- C. A bastion host in a public subnet that accepts port 22 only from the office IP range, with one SSH key for each administrator.
- D. EC2 Instance Connect Endpoint, with IAM policies that allow named administrators to connect, and no public IP addresses on the instances.

## CL-0424 · Workstyles · Raising an unowned issue · rating · difficulty 2

You are a consultant on a customer's AWS project. You notice that the customer's weekly report on unused cloud resources has not been sent for three weeks. The finance team says IT sends it. IT says finance asked for it, so finance should send it. Nobody is named as the owner, and the project lead, Lena, can assign owners. You decide to act as below.

**Action:** Send one email to both the finance lead and the IT lead that says, "This is your problem, and someone should have sent it already," and then go back to your own tasks.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0425 · Cloud Computing · Knowledge base or fine-tuning for changing documents · ranking · difficulty 2

You are a consultant at a manufacturer. The company wants an assistant on Amazon Bedrock that answers staff questions from 2,000 internal policy documents. The documents change several times a week, and answers must reflect the current text. Rank these three approaches from the best fit to the worst fit, by how much of the current policy text each approach can use when it answers.

Rank from first/best to last/worst:

- A. Use the base model with no company documents.
- B. Tune the model on the documents once a week.
- C. Use Amazon Bedrock Knowledge Bases to retrieve current chunks from the documents at question time.

