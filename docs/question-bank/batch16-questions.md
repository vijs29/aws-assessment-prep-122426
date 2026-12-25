# Question bank — batch 16 (CL-0376 to CL-0400): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0376 · Cloud Computing · Origin failover request flow · ranking · difficulty 2

You are a consultant at a customer. The customer's website images are served by Amazon CloudFront. The distribution has an origin group: the primary origin is an S3 bucket in one Region and the secondary origin is an S3 bucket in another Region. The group is set to fail over on the status codes 500, 502, 503 and 504. A viewer sends a GET request for an image that is not in the cache of the nearest edge location. The primary origin returns HTTP 503. Rank these five events in the order they happen, first to last.

Rank from first/best to last/worst:

- A. The primary origin returns HTTP 503.
- B. CloudFront sends the same request to the secondary origin.
- C. The edge location finds no valid copy of the image in its cache.
- D. CloudFront sends the request to the primary origin.
- E. CloudFront returns the image from the secondary origin to the viewer.

## CL-0377 · Cloud Computing · Private S3 content behind CloudFront · single · difficulty 2

You are a consultant at a customer. The customer serves private contract PDFs from an S3 bucket through one Amazon CloudFront distribution. The files are encrypted with server-side encryption using AWS KMS keys (SSE-KMS). The files must be readable only through that distribution and not by direct S3 requests. Which approach follows current AWS guidance?

Choose one:

- A. Create an origin access identity for the S3 origin and allow it in the bucket policy and the KMS key policy, because AWS recommends it over newer methods for new distributions and for buckets that use SSE-KMS.
- B. Create an origin access control for the S3 origin, add a bucket policy that allows the CloudFront service principal for that distribution only, and add the same permission in the KMS key policy.
- C. Keep the bucket readable by everyone and rely on long, random file names, because CloudFront hides the bucket address from viewers and from search engines, so no key policy change is needed.
- D. Allow all principals in the bucket policy and in the KMS key policy, with a condition that the request carries a secret Referer header that CloudFront adds to each request.

## CL-0378 · Cloud Computing · Origin Shield for an on-premises origin · rating · difficulty 2

You are a consultant at a customer. The customer keeps its video library on servers in its own data center. The data center link has limited outbound bandwidth. Viewers around the world watch the videos through Amazon CloudFront, and most of them are in the United States. When a new popular video is released, many edge locations ask the origin for it at the same time, and the origin reaches its bandwidth limit. The origin is outside AWS. The customer measured the latency from the data center to two Regions where Origin Shield is offered: Europe (Frankfurt) 8 ms and US East (N. Virginia) 95 ms. The customer accepts the extra charge for the feature.

**Action:** Turn on CloudFront Origin Shield for the origin and choose the US East (N. Virginia) Region, because most viewers are in the United States.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0379 · Information Security · Importing key material into KMS · ranking · difficulty 2

You are a consultant at a customer. The customer is moving an application from its data center to AWS. For compliance, the customer must create its own 256-bit symmetric key material in its own key system and use it in AWS KMS. The customer will import the key material into a new KMS key. Rank these five steps in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Encrypt the customer's key material with the wrapping public key.
- B. Upload the encrypted key material and the import token to AWS KMS.
- C. Check that the key state of the KMS key has changed from PendingImport to Enabled.
- D. Download the wrapping public key and the import token for the KMS key.
- E. Create a KMS key whose key origin is EXTERNAL.

## CL-0380 · Technical Communication · Correcting a wrong date · short · difficulty 2

You are a consultant at a customer. In an email yesterday you told Dana, the customer's finance vice president, that the move of the last servers would finish on 14 March. Today you found that you had counted the servers of the first wave twice. The correct finish date is 28 March. The data center contract ends on 31 March, so only three days of margin are left, and an extension must be requested from the data center owner by 20 March. You recommend that the customer asks for the extension. Dana is not technical. Write a reply to Dana of two to four sentences that corrects your earlier email.

Write your answer in your own words.

## CL-0381 · Cloud Computing · Static IP addresses and fast Region failover · ranking · difficulty 2

You are a solutions architect at a customer. The customer runs a payment-status API on TCP in two AWS Regions, one in the US and one in Europe. A partner bank can allow only a short, fixed list of IP addresses in its firewall. The contract says that if one Region becomes unhealthy, traffic must move to the other Region within about one minute, and the partner must not have to change anything. The responses are different for every request and cannot be cached. The addresses of a load balancer can change, and some of the partner's DNS resolvers keep DNS answers for long periods. Rank these three designs from best fit to worst fit, by how many of the three needs each one meets: a short fixed list of IP addresses, failover within about one minute, and no change by the partner.

Rank from first/best to last/worst:

- A. Use a Route 53 failover policy with health checks that points to the load balancer in each Region.
- B. Keep the API in the US Region only and add larger instances to the existing load balancer targets.
- C. Use an AWS Global Accelerator accelerator with the load balancer in each Region as an endpoint.

## CL-0382 · Cloud Computing · Accelerating UDP game traffic · single · difficulty 2

You are a solutions architect at a customer. A game studio runs real-time match servers that use UDP in two AWS Regions. Players are spread across the world. The studio wants lower latency on the path to the servers, two fixed IP addresses that console makers can allow in their firewalls, and traffic sent only to healthy servers. The game traffic changes with every packet and cannot be cached. Which service fits best?

Choose one:

- A. An Amazon CloudFront distribution with an origin group, so that edge locations cache the match data close to the players.
- B. Amazon Route 53 latency records, so that the DNS answer always holds the same fixed addresses for every player.
- C. Amazon S3 Transfer Acceleration, so that the match traffic enters the AWS network at the nearest edge location.
- D. AWS Global Accelerator with a UDP listener and one endpoint group per Region.

## CL-0383 · Information Security · Encryption of DataSync transfers · single · difficulty 2

You are a consultant at a customer. The customer will copy 60 TB of files from an on-premises SMB file server to Amazon S3 with AWS DataSync, using a DataSync agent in its data center. The customer's security officer asks what protects the data in transit. Which statement is correct?

Choose one:

- A. DataSync encrypts agent-to-service traffic with mutual TLS 1.3. The SMB read uses the security features of SMB.
- B. DataSync does not encrypt any network traffic itself, so the customer must first build a VPN tunnel between the agent and AWS.
- C. DataSync encrypts the transfer only when the agent uses a FIPS endpoint, and public or VPC endpoints send the data unencrypted.
- D. DataSync wraps every connection, including the SMB read, in its own TLS 1.3 session, so SMB settings do not matter.

## CL-0384 · Workstyles · Prioritizing under pressure · ranking · difficulty 2

You are a consultant at a customer site. It is Tuesday, 9:00 a.m., and four things need you. The customer's production website has returned errors to shoppers since 8:45, and the customer has named you to help find the cause. The customer's director has asked you for a go or no-go answer by noon on whether the Thursday release can go ahead, and the answer depends on what you find about the website errors. You cannot send the answer until you know the cause of the errors. The director wants only that final answer at noon and does not want earlier updates. Your weekly timesheet is due on Friday and takes about five minutes. A wiki page for a feature that goes live next month is out of date. Rank these four items in the order you should work on them, first to last.

Rank from first/best to last/worst:

- A. Update the wiki page for the feature that goes live next month.
- B. Submit your weekly timesheet, which is due on Friday.
- C. Help find the cause of the production website errors.
- D. Send the director the go or no-go answer for the Thursday release.

## CL-0385 · Cloud Computing · Updating cached files · ranking · difficulty 2

You are a consultant at a customer. A news site serves CSS and JavaScript files through Amazon CloudFront with a cache duration of 30 days. The team releases new versions of these files several times a week, and each release changes about 600 files in many folders. The team's build tool can add a version to every file name and update the page automatically, and the page itself is cached for only five minutes. The team wants every viewer to receive the new version as soon as the release is finished, at the lowest cost and with the least ongoing effort. Rank these three approaches from best to worst. Assume that an invalidation would list each changed file as its own path.

Rank from first/best to last/worst:

- A. Keep the same file names and wait until the 30-day cache duration ends.
- B. Keep the same file names and create an invalidation for the changed files after every release.
- C. Put a version in every file name and change the page to use the new file name at each release.

## CL-0386 · Cloud Computing · CloudFront Functions or Lambda@Edge · single · difficulty 3

You are a consultant at a customer. For every POST request to the checkout path, the customer's security team needs code at the CloudFront edge that reads the request body and calls a third-party fraud-scoring service over the internet before the request goes on to the origin. Which choice meets this need?

Choose one:

- A. A Lambda@Edge function, because it can read the body of the request and can call any network destination.
- B. A CloudFront Functions function on the viewer request event, because it can read the request body and run with sub-millisecond duration.
- C. A CloudFront Functions function, because it can call any destination on the internet once for every invocation.
- D. An AWS WAF rate-based rule on the distribution, because it reads the request body and calls external services.

## CL-0387 · Cloud Computing · Caching with Global Accelerator · rating · difficulty 1

You are a consultant at a customer. The customer's online shop shows the same product images to all viewers. The images rarely change. The origin servers are overloaded by repeated image requests from around the world. The customer wants to reduce the load on the origin servers by keeping copies of the images close to viewers.

**Action:** Put AWS Global Accelerator in front of the origin servers, because it caches the product images at edge locations and answers repeat requests without going to the origin.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0388 · Information Security · DMS endpoint SSL mode · ranking · difficulty 2

You are a consultant at a customer. A team is using AWS Database Migration Service to copy a PostgreSQL database from its data center to AWS. The source server has a certificate signed by the customer's own certificate authority. The customer has the certificate chain, and the host name in the certificate matches the host name used in the endpoint. Rank these four SSL mode settings for the source endpoint from the most protection to the least protection.

Rank from first/best to last/worst:

- A. none
- B. verify-ca
- C. require
- D. verify-full

## CL-0389 · Technical Communication · Correcting a technical number · short · difficulty 2

You are a consultant at a customer. On Monday you wrote in the project chat that the cache duration for product images in Amazon CloudFront is 24 hours. Today you read the response headers and found that the origin sends a cache duration of 1 hour. Marcus, the customer's operations lead, used your number on Monday to decide how many origin servers to run for a big sale on Saturday. More image requests will now reach the origin than he planned for. The CloudFront cache policy has a minimum cache duration of 0, so the origin value of 1 hour applies, and the origin team can raise it to 24 hours if you ask. Write a reply to Marcus of two to four sentences that corrects your message.

Write your answer in your own words.

## CL-0390 · Cloud Computing · Cache key and hit ratio · ranking · difficulty 3

You are a consultant at a customer. A retail site serves product images through Amazon CloudFront from a custom web server origin. The origin returns a different image only for the query strings lang and size. It returns the same image to mobile and desktop viewers. Nine out of ten viewer requests also carry a tracking query string with a different value each time. Every request carries cookies with a different value for each user, and a User-Agent header that has thousands of different values. Rank these four cache policy settings from the one that gives the highest cache hit ratio to the one that gives the lowest.

Rank from first/best to last/worst:

- A. Include all query strings, the User-Agent header and all cookies in the cache key.
- B. Include the query strings lang and size, and the header CloudFront-Is-Mobile-Viewer (which CloudFront sets to true or false from the device type), in the cache key.
- C. Include all query strings in the cache key, with no headers and no cookies.
- D. Include only the query strings lang and size in the cache key.

## CL-0391 · Cloud Computing · DAX and consistent reads · single · difficulty 2

You are a consultant at a customer. A ticketing application reads items from an Amazon DynamoDB table. Seat availability is read with strongly consistent reads, because the page must never show a seat that is already sold. Event descriptions in the same table are read very often, rarely change, and can be a few seconds out of date. The customer wants microsecond read times and proposes Amazon DynamoDB Accelerator (DAX) for all reads. What is the best advice?

Choose one:

- A. Put DAX in front of the table for all reads, because a Multi-AZ DAX cluster serves strongly consistent reads from memory in microseconds.
- B. Do not use DAX, and raise the provisioned read capacity of the table, because more capacity reduces seat reads to microseconds.
- C. Use DAX for the event description reads and keep the seat reads on DynamoDB, because DAX does not speed up strongly consistent reads.
- D. Use DAX for all reads, and add a short wait before each seat read, because the wait makes the cached seat data strongly consistent.

## CL-0392 · Information Security · Direct Connect encryption · single · difficulty 2

You are a consultant at a customer. The customer is moving patient records from its data center to AWS during a three-month migration. It has just ordered an AWS Direct Connect dedicated connection. The ordered port speed does not support MAC Security (MACsec). The customer's policy says that all data in transit between the data center and AWS must be encrypted, even on private links. The port speed cannot be changed during the migration. What should you tell the customer?

Choose one:

- A. Direct Connect encrypts all traffic by default, so no further action is needed to meet the encryption policy.
- B. Encrypt the objects with S3 server-side encryption, which also encrypts the traffic while it crosses the private link.
- C. Direct Connect does not encrypt traffic by default. Add an AWS Site-to-Site VPN over the connection for IPsec encryption.
- D. Order a second Direct Connect connection, because two connections together encrypt the traffic that passes between them.

## CL-0393 · Workstyles · Handling an extra request · rating · difficulty 2

You are a consultant at a customer. Your assigned deliverable, a network design document, is due on Friday and needs most of your time this week. On Tuesday the customer's engineer asks you to also build a test environment, which would take about two days. This is outside your assignment, and your engagement lead is reachable by chat.

**Action:** Say yes right away, work extra hours on the test environment, and tell nobody, so that the Friday document is still delivered on time.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0394 · Cloud Computing · Choosing where to rewrite URLs · ranking · difficulty 2

You are a solutions architect at a customer. A shop moved its pages from the path /old-shop/ to /shop/. On every viewer request the path must be rewritten before CloudFront looks in its cache, so that old and new addresses share one cached copy. The rewrite needs no network call and does not read the request body. Traffic can reach millions of requests per second during sales, and the customer wants the lowest latency and the least operating effort. Rank these three approaches from best fit to worst fit.

Rank from first/best to last/worst:

- A. Change the origin web servers so that they rewrite the path after every cache miss.
- B. Run a Lambda@Edge function on the viewer request event.
- C. Run a CloudFront Functions function on the viewer request event.

## CL-0395 · Cloud Computing · Transfer Acceleration bucket name · single · difficulty 2

You are a consultant at a customer. Field teams on four continents upload large video files to one S3 general purpose bucket in Europe (Ireland), eu-west-1. Uploads from far away use only a small part of the available bandwidth. The customer wants to use Amazon S3 Transfer Acceleration, but the bucket is named uploads.media.example.com. What should you recommend?

Choose one:

- A. Enable Transfer Acceleration on the existing bucket and keep the periods in the name, because the bucket name does not matter for this feature.
- B. Create a new bucket with a name that has no periods, enable Transfer Acceleration on it, and have the teams use its accelerate endpoint.
- C. Enable Transfer Acceleration on the existing bucket, and let the teams keep using the regular bucket endpoint to get faster uploads from far away.
- D. Move the bucket to a Region outside the supported list, because Transfer Acceleration works best in Regions where it is not offered.

## CL-0396 · Information Security · Self-signed certificate on a source database · rating · difficulty 2

You are a consultant at a customer. The customer is using AWS Database Migration Service to copy a PostgreSQL database from its data center over a private line. The source database server uses a self-signed certificate. The customer's database administrator cannot replace the certificate or export the certificate file for the migration team before the migration starts in two days, so the server certificate cannot be verified. Security policy says the connection must be encrypted, and the customer accepts that the server certificate is not verified for this one migration.

**Action:** Set the SSL mode of the source endpoint to require so that the connection is encrypted. Record in the migration plan that the certificate is not verified, and have the administrator install a certificate from the customer's certificate authority before the next migration.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0397 · Technical Communication · Quality of a correction message · rating · difficulty 2

You are a consultant at a customer. On Tuesday you wrote to Priya, the customer's project director, that the database failover test had passed. Today you learned that only the web tier test passed and the database failover test has not been run. Priya plans to confirm the Friday go-live to her management today, and she must be able to decide today what to tell them. A colleague asks you to review the message you plan to send. The database test can be run on Wednesday at 10:00.

**Action:** Reply: "Hi Priya, I need to correct my message from Tuesday. The database failover test has not been run. Only the web tier test passed. I am sorry for the mistake. I will run the database test on Wednesday at 10:00 and send you the result by noon."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0398 · Cloud Computing · Latency-based routing behavior · single · difficulty 2

You are a consultant at a customer. The customer runs an application in US West (Oregon) and Asia Pacific (Singapore) with Amazon Route 53 latency records. Elena, the customer's operations manager, tests from her office twice, one week apart. The first week she reaches the Oregon Region, and the next week she reaches the Singapore Region. She asks whether latency routing is broken. What is the most accurate answer?

Choose one:

- A. It is broken, because latency routing uses the physical location of the user, so the same user must always reach the same Region.
- B. It is broken, because latency routing uses a fixed table by country, and the table was not applied to her office address.
- C. It is working as designed only if a health check failed, because latency routing changes Regions only when a health check fails.
- D. It can be expected, because the latency data between users and Regions changes as routing changes.

## CL-0399 · Information Security · Expiring imported key material · rating · difficulty 3

You are a consultant at a customer. The customer imported its own key material into an AWS KMS key with an expiry date. The key encrypts 40 TB of archived records in S3. The customer's key vault still holds the original key material. The expiry date is five days away. The customer wants the key to remain usable and wants to set a later expiry date.

**Action:** Before the expiry date, reimport the same key material from the key vault. Download a new wrapping public key and import token for this import, and set the later expiry date during the reimport.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0400 · Workstyles · Handling a colleague's complaint · short · difficulty 2

You are a consultant on a customer project. You corrected a command in your colleague Ravi's section of the shared runbook without telling him. The old command named the wrong server and would have restarted the customer's production server instead of the test server. The runbook is used in a live maintenance window tomorrow evening. Ravi writes in the team chat: "Why did you change my section without telling me?" Write a reply to Ravi of two to four sentences.

Write your answer in your own words.

