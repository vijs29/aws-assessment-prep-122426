# Question bank — batch 17 (CL-0401 to CL-0425): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0401 — D, C, A, B

AWS says that when you filter on partition key columns, only data from the matching partitions is read, so a one-day filter reads about 1 of 365 days, which is about 0.3 percent of the bytes. AWS says columnar formats such as Parquet load only the columns the query needs and compress well, so about 3 of 40 columns at one quarter of the size is about 1.9 percent of the bytes. AWS says querying compressed data is cheaper because you pay for the bytes scanned before decompression, so gzip leaves about one quarter of the bytes, about 25 percent, because every column of every day is still read. AWS says many small files give poor query performance and does not describe any reduction in scanned data from smaller files, so option B gives no reduction. The percentages are arithmetic on the numbers in the stem. This is judgment, not an AWS statement.

Sources:
- Athena: optimize data: https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html

## CL-0402 — B

AWS says a Lake Formation data filter restricts what a principal can read from a Data Catalog table, and you select it when you grant SELECT. A filter with specific columns and a row filter expression gives cell-level security, and it applies in integrated engines such as Athena. AWS says the filter takes effect when SELECT is the only data access permission the principal has on the table, which the stem states. Option A makes several copies, which the stem rules out. Option C cannot work because IAM object permissions do not apply to columns inside a file (this is judgment, not an AWS statement). Option D gives direct access to the underlying files, which would let analysts read all rows and columns (this is judgment, not an AWS statement).

Sources:
- Lake Formation: data filtering and cell-level security: https://docs.aws.amazon.com/lake-formation/latest/dg/data-filtering.html
- What is AWS Lake Formation?: https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html

## CL-0403 — C

AWS says Verified Access provides access to corporate applications without a VPN and evaluates each request in real time against policies, using trust data from identity and device management providers. AWS lists CrowdStrike, Jamf and JumpCloud as device trust providers that can be integrated with Verified Access; CrowdStrike is an endpoint security service, and the stem says it reports device status. AWS says you attach trust providers to an instance and set a group access policy that all endpoints in the group inherit, and that requests are denied until a policy is defined. Options A and D place contractor traffic on the VPC network, which the stem forbids. Option B checks only the network location of the request and not the user or the device. That last point is judgment, not an AWS statement.

Sources:
- What is AWS Verified Access?: https://docs.aws.amazon.com/verified-access/latest/ug/what-is-verified-access.html
- How Verified Access works: https://docs.aws.amazon.com/verified-access/latest/ug/how-it-works.html
- Trust providers for Verified Access: https://docs.aws.amazon.com/verified-access/latest/ug/trust-providers.html
- Device-based trust providers for Verified Access: https://docs.aws.amazon.com/verified-access/latest/ug/device-trust.html

## CL-0404 — 1 (accepted: 1 to 2)

AWS says an on-demand stream accommodates up to double the peak write throughput of the previous 30 days, which here is 24 MB per second. AWS says that if traffic exceeds double the previous peak within 15 minutes, writes can be throttled, you can see exceptions for about 15 minutes, and you need to retry the throttled requests. The expected 100 MB per second is more than four times that limit, the producers cannot hold events, and the studio cannot accept lost or delayed events, so retries alone would not protect the launch. Retry with backoff is a correct habit, which is why a score of 2 is within tolerance, but the plan adds no capacity before the launch. A better plan would raise capacity before the launch, for example by switching to provisioned mode with enough shards for the expected peak, or by using the warm throughput setting that the same AWS page describes for On-demand Advantage.

Sources:
- Kinesis Data Streams: choose the capacity mode: https://docs.aws.amazon.com/streams/latest/dev/how-do-i-size-a-stream.html

## CL-0405 — D, E, C, A, B

Firm part of the order: D before E, E before C, and B last are required. C before A is a natural order for testing.

AWS says record format conversion uses an AWS Glue table to specify the schema of the source records, so the table must exist before the stream is set up. AWS says Amazon S3 is the only destination when conversion is on, that the buffer size cannot be below 64 MB when conversion is on (the default becomes 128), and that the largest allowed buffer size (SizeInMBs) is 128 MB, so a buffer size of 128 MB in option E is valid. Sample records must reach the stream before anything can be checked, and the Athena query checks the result. The stem says the meters switch only after the new path is shown to work, so that is last. The position of the Athena check after the S3 file check is judgment, not an AWS statement.

Sources:
- Amazon Data Firehose: enable record format conversion: https://docs.aws.amazon.com/en_us/firehose/latest/dev/enable-record-format-conversion.html
- Amazon Data Firehose: BufferingHints: https://docs.aws.amazon.com/firehose/latest/APIReference/API_BufferingHints.html

## CL-0406 — B, C, A

AWS says Direct Connect does not encrypt traffic in transit by default, so option A does not meet the policy. AWS says that combining Direct Connect with Site-to-Site VPN gives an IPsec-encrypted private connection, and its connectivity guide describes this combination as end-to-end IPsec-encrypted connections between your networks and AWS over a private dedicated connection. AWS says MACsec provides point-to-point security on Ethernet links and does not provide end-to-end encryption across multiple network segments, so it covers one link only. Option C is therefore better than doing nothing and worse than the VPN for a policy that asks for encryption from the router to the VPC.

Sources:
- Encryption in AWS Direct Connect: https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html
- MAC Security in Direct Connect: https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html
- AWS Direct Connect + AWS Transit Gateway + AWS Site-to-Site VPN: https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-aws-transit-gateway-vpn.html

## CL-0407 — model reply below

Model reply: Hi Priya, 105 of the 120 servers are planned, and 30 September is realistic for them. For the other 15 servers we do not yet know which other systems they depend on, so I cannot promise their date until the application owners give us the answers by 15 July. If the answers come by then, 30 September holds, and each week of delay moves the date by about one week. Can you ask the owners to answer by 15 July, so that I can confirm the final date to you within three days after the answers arrive?

A good reply includes:
- States what is known: 105 of 120 servers are planned and 30 September is realistic for them
- States the unknown in plain words: 15 servers have unconfirmed dependencies, so the date cannot yet be promised
- Gives the condition and the effect of delay: answers by 15 July keep the date, each week of delay moves it about one week
- Names who must act and by when: the application owners, by 15 July, and asks the executive to help
- Says when she will hear the final date, for example within a few days after the answers arrive, in plain language without technical jargon

A non-technical executive needs a clear yes or no where one is possible, a plain statement of what is not known, the effect of the unknown on the date, who must act, and when she will hear the final answer. The reply does not promise a single date without conditions and does not blame anyone. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0408 — A

AWS says asynchronous inference is for queued requests with large payloads (up to 1 GB) and long processing times (up to one hour), and that the endpoint can scale down to 0 when there are no requests. AWS lists real-time inference as up to 25 MB and 60 seconds, and serverless inference as up to 4 MB and 60 seconds, so neither accepts a 600 MB file or a 15-minute run. AWS describes batch transform as suitable for offline processing when large amounts of data are available upfront, which does not fit single requests that arrive at random times and must be accepted at once (the last point is judgment, not an AWS statement).

Sources:
- Inference options in Amazon SageMaker AI: https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model-options.html

## CL-0409 — B, C, A

AWS says you can use AWS PrivateLink to create a private connection between your VPC and Amazon Bedrock through an interface endpoint, without an internet gateway, NAT device, VPN connection or Direct Connect connection, and that instances do not need public IP addresses. A NAT gateway keeps the servers unreachable from the internet but sends the calls to the public endpoint, which the stem counts as the public internet, so it meets one rule only. Public IP addresses with an internet gateway meet neither rule. That the NAT path uses the public endpoint is reasoning from the AWS statement that the interface endpoint is the private path, not a quotation from AWS.

Sources:
- Bedrock: protect your data using Amazon VPC and AWS PrivateLink: https://docs.aws.amazon.com/bedrock/latest/userguide/usingVPC.html
- Use interface VPC endpoints (AWS PrivateLink) to create a private connection between your VPC and Amazon Bedrock: https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html
- AWS PrivateLink: how does it work?: https://docs.aws.amazon.com/whitepapers/latest/aws-privatelink/how-does-aws-privatelink-work.html

## CL-0410 — 3 (accepted: 2 to 4)

AWS says Bedrock Guardrails sensitive information filters can mask information such as payment card numbers (the CREDIT_DEBIT_CARD_NUMBER type) in model requests and in model responses, and that input and output actions can be set separately. The plan meets the input half of the bank's rule, because card numbers are masked before the model sees them. It leaves the response half unmet, because the bank requires that card numbers do not appear in model responses and the plan leaves responses unchecked. A one-line change, to check responses as well, would fix it. That is why the plan is a 3: half of the rule is met and the fix is small. This weighting is judgment, not an AWS statement.

Sources:
- Amazon Bedrock Guardrails: https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html
- Remove PII from conversations by using sensitive information filters: https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-sensitive-filters.html

## CL-0411 — D

AWS describes the identity perimeter as ensuring that only trusted identities are allowed from the company's networks, and says VPC endpoint policies are used to constrain which principals are allowed. The identity perimeter uses the aws:PrincipalOrgID condition. A bucket policy with aws:SourceVpce protects the company's own buckets and does not stop an outside principal from using the endpoint to reach another bucket. A service control policy with aws:ResourceOrgID is the resource perimeter, which limits which buckets the company's own principals can reach, and does not limit an outside principal. A permissions boundary applies to roles in the company and does not apply to a role in an outside account. The last two comparisons are reasoning from the AWS perimeter definitions and are judgment, not AWS statements.

Sources:
- Building a data perimeter on AWS: perimeter implementation: https://docs.aws.amazon.com/whitepapers/latest/building-a-data-perimeter-on-aws/perimeter-implementation.html
- Gateway endpoints for Amazon S3: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html

## CL-0412 — C, D, E, B, A

AWS says that during preprocessing the data is converted to text and split into chunks, and the chunks are converted to embeddings and written to a vector index. AWS says that at runtime an embedding model converts the user's query to a vector, the vector index is queried for chunks that are semantically similar, and the prompt with the extra context is sent to the model to generate the response.

Sources:
- How Amazon Bedrock knowledge bases work: https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html

## CL-0413 — D

AWS says job bookmarks persist state from each run so Glue can track data already processed and avoid reprocessing it, and that S3 sources in Parquet are supported in Glue version 1.0 and later. Glue uses the last modified time of the objects to find which objects need processing. A crawler updates the catalog and does not control which files the job reads (judgment, not an AWS statement). More workers do not stop duplicates. Deleting source files breaks the stem's condition that the source files stay in place.

Sources:
- AWS Glue: tracking processed data using job bookmarks: https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html

## CL-0414 — model reply below

Model reply: Hi Marcus, the nightly backup of the test environment has failed for five nights in a row. The operations team and the development team each say the other team owns it, so nobody is working on it. Can you name one owner today? I have read-only access, so I will not change anything myself, but I can send the failure details to the owner and help check the next night's run.

A good reply includes:
- States the facts: the test environment backup has failed five nights in a row
- Says that ownership is unclear without blaming either team
- Asks the person who can decide to name one owner, and gives a date or time for the answer
- States what the consultant will and will not do within the role, such as read-only access and no changes
- Offers a concrete next help, such as sending failure details or checking the next run

Unclear ownership is solved by taking the problem to the person who can assign an owner, with clear facts and a request for one name by a given time. The consultant does not fix the system without permission and does not blame a team. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0415 — 5 (accepted: 4 to 5)

AWS says Glue Data Quality in ETL jobs lets you perform proactive checks to identify and filter out bad data before you load a data set into your data lake. AWS says rules are written in Data Quality Definition Language, and that Glue helps you identify the exact records that caused quality scores to drop and quarantine them. AWS says the IsComplete rule checks that all values in a column are non-null, which matches the missing customer_id values in the stem. The plan checks the two known problems before loading, keeps the failing records for review, and loads only good data.

Sources:
- AWS Glue Data Quality: https://docs.aws.amazon.com/glue/latest/dg/glue-data-quality
- IsComplete (DQDL rule type): https://docs.aws.amazon.com/glue/latest/dg/dqdl-rule-types-IsComplete.html

## CL-0416 — C, E, D, B, A

AWS says endpoint services require either a Network Load Balancer or a Gateway Load Balancer, so the load balancer comes first and the endpoint service second. AWS says that by default an endpoint service is not available to service consumers, and that the provider must add permissions that allow specific AWS principals to create an interface endpoint to connect to it, so the permission comes before the customer's endpoint. AWS says that when acceptance is required, the provider must accept the connection request manually, and the consumer cannot use the service until then, so the consumer's endpoint comes before the acceptance.

Sources:
- Create a service powered by AWS PrivateLink: https://docs.aws.amazon.com/vpc/latest/privatelink/create-endpoint-service.html
- Configure an endpoint service: https://docs.aws.amazon.com/vpc/latest/privatelink/configure-endpoint-service.html
- AWS PrivateLink: how does it work?: https://docs.aws.amazon.com/whitepapers/latest/aws-privatelink/how-does-aws-privatelink-work.html

## CL-0417 — C, A, D, B

AWS says Lake Formation uses AWS RAM to share a resource when you grant permissions to an external account. AWS says that if the grantee account is not in the same organization, RAM sends an invitation, and the data lake administrator in the grantee account must accept it before the shared resource is available. AWS says integrated services such as Athena need resource links to include shared resources in queries, so the link comes before the query.

Sources:
- Lake Formation: cross-account data sharing: https://docs.aws.amazon.com/lake-formation/latest/dg/cross-account-permissions.html

## CL-0418 — C

AWS says Amazon Managed Service for Apache Flink, renamed from Amazon Kinesis Data Analytics on 30 August 2023, is a fully managed and serverless service for building and running real-time streaming applications with Apache Flink, and its announcement refers to Flink for efficient stateful stream processing. The service does not appear in AWS's list of services in maintenance, so it is open to new customers. The other options calculate totals in batches of an hour or a day, which cannot flag a card within seconds. That last comparison is judgment, not an AWS statement.

Sources:
- Announcing Amazon Managed Service for Apache Flink, renamed from Amazon Kinesis Data Analytics: https://aws.amazon.com/blogs/aws/announcing-amazon-managed-service-for-apache-flink-renamed-from-amazon-kinesis-data-analytics
- AWS services in maintenance: https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html

## CL-0419 — 4 (accepted: 3 to 5)

The reply gives the date, says in plain words that the date depends on the open checks, gives the end date of the checks, and promises a confirmation after them. It is not a 5 because it does not say what happens if the checks find a problem: the finish could be one month later. Sam, a finance director, could plan on 30 June without knowing the size of the risk. It is not lower than 4 because the date is clearly conditional and not promised. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0420 — 1 (accepted: 1 to 2)

AWS says that you cannot set the buffer size below 64 MB when record format conversion is on, so a value of 8 MB cannot be set, and the plan cannot be carried out as written. AWS also says buffering values are hints with a size range of 1 to 128 MB and an interval range of 0 to 900 seconds. A workable plan would keep the size at 64 MB or more and use an interval up to 900 seconds, which meets the stated limit of 15 minutes.

Sources:
- Amazon Data Firehose: enable record format conversion: https://docs.aws.amazon.com/en_us/firehose/latest/dev/enable-record-format-conversion.html
- Amazon Data Firehose: BufferingHints: https://docs.aws.amazon.com/firehose/latest/APIReference/API_BufferingHints.html

## CL-0421 — B

AWS says gateway endpoints do not allow access from on-premises networks, and that resources on the other side of a VPN or Direct Connect connection cannot use a gateway endpoint. AWS says an interface endpoint works for these cases, with an extra charge. S3 does not run in a VPC the company can peer with (this is judgment, not an AWS statement), so peering is not an option.

Sources:
- Gateway endpoints for Amazon S3: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html

## CL-0422 — B, C, A

AWS says serverless inference suits intermittent or unpredictable traffic and you pay only for what you use and not for idle time, with payloads up to 4 MB and processing up to 60 seconds, which covers 2 MB and 10 seconds. AWS says real-time inference is a persistent endpoint, so it answers in the same call but the instance is paid for when idle. AWS says asynchronous inference is for queued requests with large payloads and long processing times, so it does not give the answer in the same call. Under the stem's rule that the same-call answer is mandatory, asynchronous inference ranks last, and between the other two, serverless avoids the idle cost. That ordering rule comes from the stem, and the reading of asynchronous inference as not answering in the same call is judgment, not an AWS statement.

Sources:
- Inference options in Amazon SageMaker AI: https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model-options.html

## CL-0423 — B, D, C, A

AWS says Session Manager lets you close inbound ports and stop managing SSH keys, bastion hosts and jump boxes, controls which users can start sessions through IAM policies, and can send session log data to Amazon S3 or CloudWatch Logs, so option B meets all three rules. AWS says EC2 Instance Connect Endpoint lets you connect without a bastion host or public IP address, controls use through IAM policies, and logs all connection attempts to CloudTrail, but also says the instance security group must allow inbound SSH from the endpoint, so option D meets the IAM rule and not the no-inbound-port rule. AWS's page on it does not say that it records session activity (the conclusion that it does not meet the logging rule is judgment, not an AWS statement). Option C uses shared network access and SSH keys, not IAM, keeps port 22 open on the instances, and has no session logging in the design. Option A also meets none of the rules and exposes the instances to all addresses, so it ranks last by the stem's tie rule. The tie rule and the weighing of C against A are judgment, not AWS statements.

Sources:
- AWS Systems Manager Session Manager: https://docs.aws.amazon.com/systems-manager/latest/userguide//session-manager.html
- Connect to your instances using a private IP address and EC2 Instance Connect Endpoint: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-with-ec2-instance-connect-endpoint.html
- Connect to an Amazon EC2 instance using EC2 Instance Connect Endpoint: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-using-eice.html

## CL-0424 — 2 (accepted: 1 to 3)

Raising the problem is slightly better than ignoring it, because both teams learn that the report is missing. The action is a 2 because it blames both teams, does not name the person who can assign an owner, does not ask for a decision by a date, does not offer any help, and leaves the consultant out of any follow-up. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0425 — C, B, A

AWS says a knowledge base converts documents to embeddings in a vector index and, at runtime, retrieves chunks that are similar to the question and adds them to the prompt, so answers use the content in the index. AWS says tuning creates a private copy of the model for the customer. A model tuned once a week does not contain changes made after the last tuning, which is judgment, not an AWS statement. A base model with no company documents has no policy content at all.

Sources:
- How Amazon Bedrock knowledge bases work: https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html
- Amazon Bedrock security and privacy: https://aws.amazon.com/bedrock/security-privacy-responsible-ai

