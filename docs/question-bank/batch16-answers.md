# Question bank — batch 16 (CL-0376 to CL-0400): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0376 — C, D, A, B, E

AWS says that on a cache hit CloudFront returns the object, and on a cache miss it routes the request to the primary origin in the origin group. When the primary origin returns a status code that is configured for failover (here 503), CloudFront routes the request to the secondary origin. The viewer then receives the response from the secondary origin. The order follows from this AWS description.

Sources:
- Optimize high availability with CloudFront origin failover: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/high_availability_origin_failover.html

## CL-0377 — B

AWS says to use an S3 bucket policy that allows the CloudFront service principal (cloudfront.amazonaws.com), with a Condition so that access is allowed only when the request is on behalf of the distribution that contains the S3 origin. AWS says that when the objects use SSE-KMS, the distribution must also be allowed in the KMS key policy: a statement for the same service principal with kms:Decrypt, kms:Encrypt and kms:GenerateDataKey*, and an AWS:SourceArn condition for the distribution. AWS recommends origin access control (OAC) instead of origin access identity because OAC supports SSE-KMS and all Regions, and OAI does not support these or needs extra workarounds. Public buckets and shared-header tricks do not restrict access to the distribution; that point is reasoning, not an AWS statement.

Sources:
- Restrict access to an Amazon S3 origin (CloudFront): https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html

## CL-0378 — 2 (accepted: 1 to 3)

AWS says Origin Shield is an extra caching layer that combines requests for the same object so that as few as one request goes to the origin. AWS lists on-premises origins with capacity or bandwidth constraints as a use case. For an origin outside AWS, AWS says to enable Origin Shield in the Region with the lowest latency to the origin. Here that is Frankfurt (8 ms), not N. Virginia (95 ms). The location of the viewers does not decide the Region, because Origin Shield sits between the edge locations and the origin. The action still turns on the right feature, so it reduces the load on the origin, but the Region choice goes against AWS guidance and adds latency on every request that reaches the origin. It is a 2 for that reason. The rating of 2 is judgment based on this AWS guidance.

Sources:
- Use Amazon CloudFront Origin Shield: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html

## CL-0379 — E, D, A, B, C

AWS lists four steps. First, create a KMS key with no key material and an origin of EXTERNAL. Second, download a wrapping public key and an import token. Third, use the wrapping public key to encrypt the key material. Fourth, upload the encrypted key material and the import token. AWS says that when the import completes successfully, the key state changes from PendingImport to Enabled, so the check comes last.

Sources:
- Create a KMS key with imported key material: https://docs.aws.amazon.com/kms/latest/developerguide/importing-keys-conceptual.html

## CL-0380 — model reply below

Model reply: Hi Dana, I need to correct my email from yesterday. I counted the servers of the first wave twice, so the move finishes on 28 March, not 14 March. This is my error. That leaves only three days before the data center contract ends on 31 March, so I recommend that the customer asks the data center owner for an extension by 20 March, and I will send you the updated plan by noon on Friday.

A good reply includes:
- Says clearly that the earlier date was wrong and gives the correct date (28 March)
- Takes ownership of the error in one short statement, without blaming anyone and without long apologies
- States what it means for the customer: only three days before the contract ends on 31 March, a recommendation to ask for the extension, and the 20 March deadline
- Gives a next step with a time (the updated plan by a stated time) and uses plain words for a non-technical reader

A good correction names the wrong fact and the right fact, owns the mistake briefly, says what the customer must now decide and by when, and gives a dated next step. It uses plain words for a finance reader. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0381 — C, A, B

AWS says Global Accelerator gives each accelerator two static IPv4 addresses, that these addresses are fixed, and that it can detect an unhealthy endpoint and take it out of service in less than one minute. AWS also says that some client devices and internet resolvers cache DNS answers for long periods, and that Global Accelerator accelerates non-cacheable traffic such as APIs. So the accelerator meets all three needs. The Route 53 design can move traffic to the other Region, but the answers depend on resolvers that may keep old answers for long periods and the load balancer addresses can change, so it meets at most one need. A single Region meets none of the three needs. The order of the last two follows from these stated needs; that is judgment, not an AWS statement.

Sources:
- AWS Global Accelerator FAQs: https://aws.amazon.com/global-accelerator/faqs
- CloudFront and Global Accelerator comparison: https://aws.amazon.com/compare/cloudfront-and-global-accelerator/

## CL-0382 — D

AWS says Global Accelerator supports both TCP and UDP, gives each accelerator two static IPv4 addresses, checks endpoint health and sends traffic only to healthy endpoints. AWS says Global Accelerator accelerates non-cacheable traffic such as gaming, while CloudFront is the service that caches content. Route 53 latency routing is a DNS answer, not a fixed address, and Transfer Acceleration is a feature for transfers into S3 buckets.

Sources:
- AWS Global Accelerator FAQs: https://aws.amazon.com/global-accelerator/faqs
- CloudFront and Global Accelerator comparison: https://aws.amazon.com/compare/cloudfront-and-global-accelerator/
- Latency-based routing (Route 53): https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-latency.html
- Amazon S3 Transfer Acceleration: https://docs.aws.amazon.com/AmazonS3/latest/userguide/transfer-acceleration.html

## CL-0383 — A

AWS says storage data and metadata are encrypted in transit, but how depends on the source and destination locations. AWS says DataSync encrypts all network traffic between locations (the agent to service connection) with mutual TLS 1.3. For the read from the source and the write to the destination, AWS says DataSync uses the security features provided by the storage system's access protocol, for example the features of SMB. AWS lists TLS ciphers for public, VPC and FIPS endpoints, so encryption is not limited to FIPS endpoints.

Sources:
- AWS DataSync encryption in transit: https://docs.aws.amazon.com/datasync/latest/userguide/encryption-in-transit.html

## CL-0384 — C, D, B, A

Customers are being hurt now by the errors, and the director's answer depends on what is found, so the investigation comes first and the answer to the director comes next, before the noon deadline. The timesheet has a nearer deadline (Friday) than the wiki page (next month). This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0385 — C, B, A

AWS says that if you update files frequently, you should primarily use file versioning, and that versioning is less expensive because you do not pay for invalidating files. AWS also says the first 1,000 invalidation paths per month are free and you pay for each path over 1,000. Several releases a week of about 600 paths each go well past that allowance, so invalidation costs money every month, and the team must also run it after every release. Invalidation does remove the old file from edge caches so the next request fetches the new version, so it meets the goal, but with more cost and effort than versioning, which the build tool already does. Waiting 30 days does not meet the goal of viewers receiving the new version at release.

Sources:
- Invalidate files to remove content (CloudFront): https://docs.aws.amazon.com/dk_dk/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html
- Use file versioning to update or remove content (CloudFront): https://docs.aws.amazon.com/dk_dk/AmazonCloudFront/latest/DeveloperGuide/UpdatingExistingObjects.html
- Pay for file invalidation (CloudFront): https://docs.aws.amazon.com/dk_dk/AmazonCloudFront/latest/DeveloperGuide/PayingForInvalidation.html

## CL-0386 — A

AWS lists for Lambda@Edge: access to the request body is yes, and network access is yes to any destination. For CloudFront Functions AWS lists request body access as no, and network access as one call per invocation to an origin configured on the same distribution. A rate-based rule counts requests per address; it does not read the body or call external services. The last point is reasoning from how rate-based rules work, not from this page.

Sources:
- Differences between CloudFront Functions and Lambda@Edge: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html

## CL-0387 — 1 (accepted: 1 to 2)

AWS describes CloudFront as the service that reduces latency by caching content at edge locations. AWS describes Global Accelerator as a service that accelerates non-cacheable traffic such as APIs, gaming and VoIP, and does not describe it as caching. So the action would not reduce the repeated requests to the origin. CloudFront is the fitting service for this need.

Sources:
- CloudFront and Global Accelerator comparison: https://aws.amazon.com/compare/cloudfront-and-global-accelerator/
- AWS Global Accelerator FAQs: https://aws.amazon.com/global-accelerator/faqs

## CL-0388 — D, B, C, A

AWS describes the modes this way. With none the connection is not encrypted. With require the connection is encrypted but no CA verification is made. With verify-ca the connection is encrypted and the server certificate is verified. With verify-full the connection is encrypted, the server certificate is verified, and the server host name is checked against the certificate. AWS lists all four modes as supported for PostgreSQL. Here the certificate chain and the matching host name are available, so verify-full can be used.

Sources:
- Using SSL with AWS Database Migration Service: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Security.SSL.html

## CL-0389 — model reply below

Model reply: Marcus, I need to correct my Monday message: the cache duration for product images is 1 hour, not 24 hours. This was my mistake, because I did not read the response headers before I wrote the number. More image requests will reach the origin than you planned for on Saturday. I will ask the origin team today to test a 24-hour cache duration and tell you the result by 16:00, so that you can decide about the number of origin servers.

A good reply includes:
- States that the Monday number was wrong and gives the correct value (1 hour, not 24 hours)
- Takes ownership briefly, and says how the mistake happened without blaming anyone
- States the effect on Marcus's decision: more image requests reach the origin on Saturday
- Gives a concrete next action with a time, so that Marcus can decide about the servers

A good correction gives the wrong and the right value, owns the mistake in plain words, links it to the decision that was based on it, and offers an action with a time. It does not hide the change inside other news. This is a judgment question with no AWS source. The cache policy page says the TTL settings work together with the Cache-Control and Expires headers from the origin, which is why the stem states the minimum cache duration.

Sources:
- Understand cache policies (CloudFront): https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cache-key-understand-cache-policy.html

## CL-0390 — D, B, C, A

AWS says that including fewer values in the cache key increases the likelihood of a cache hit, and that you should forward only the query string parameters for which the origin returns unique objects. AWS also says not to base caching on headers with many possible values such as User-Agent, and to forward only specified cookies. AWS lists CloudFront-Is-Mobile-Viewer as a header that makes CloudFront cache separate versions by device type. Setting D has the fewest values. Setting B adds the device header, which splits each image into separate cached copies that the origin does not need, so its hit ratio is lower than D. Setting C includes the tracking value, which is different on nine of ten requests, so only about one request in ten can match a cached copy. Setting A adds the User-Agent and the per-user cookie values, which differ on every request, so almost no request matches a cached copy and it is the worst. The order of B and C follows from the stated data: a two-way split loses about half of the hits, while a value that is unique on nine of ten requests loses about nine tenths.

Sources:
- Controlling the cache key (CloudFront): https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html
- Cache content based on request headers (CloudFront): https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/header-caching.html
- Add CloudFront request headers: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/adding-cloudfront-headers.html

## CL-0391 — C

AWS says DAX reduces response times of eventually consistent read workloads from single-digit milliseconds to microseconds. AWS lists applications that require strongly consistent reads as not benefiting from DAX, and lists read-heavy access to frequently read items as a good fit. So DAX fits the event descriptions only. More read capacity or a wait does not give microsecond strongly consistent reads; that point is reasoning from the AWS description.

Sources:
- In-memory acceleration with DynamoDB Accelerator (DAX): https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX

## CL-0392 — C

AWS says AWS Direct Connect does not encrypt traffic in transit by default, and that to encrypt it you must use the transit encryption options. AWS says you can combine Direct Connect dedicated connections with the AWS Site-to-Site VPN to get an IPsec-encrypted private connection. AWS also lists MAC Security (MACsec), which it supports on 10 Gbps, 100 Gbps and 400 Gbps dedicated connections at selected locations; the stem says the ordered port does not support it, so the VPN is the option left. Server-side encryption protects stored objects, and a second connection adds redundancy but not encryption; those two points are reasoning, not AWS statements.

Sources:
- Encryption in AWS Direct Connect: https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html
- MAC Security in Direct Connect: https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html

## CL-0393 — 1 (accepted: 1 to 2)

Willingness to help is good, but taking on work outside the assignment without telling the engagement lead hides a risk to the Friday deliverable and leaves the customer's priorities unclear. Working extra hours in secret is also not a lasting way to work. It is a 1 because it hides the risk from everyone who could decide. A better action says the Friday deadline, asks the engagement lead and the customer to decide which task comes first, and gives an answer the same day. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0394 — C, B, A

AWS describes CloudFront Functions as ideal for lightweight, short-running functions such as URL redirects or rewrites and cache key normalization, with sub-millisecond run time and scale up to millions of requests per second. Lambda@Edge also runs on viewer requests, but AWS positions it for functions that take several milliseconds or more, or need network calls, the request body, or third-party libraries, and lists a scale of up to 10,000 requests per second per Region. Rewriting at the origin happens after the cache lookup, so old and new addresses would be cached separately; that last point is reasoning from the stem, not an AWS statement.

Sources:
- Differences between CloudFront Functions and Lambda@Edge: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html

## CL-0395 — B

AWS says Transfer Acceleration is designed for uploads from across the world into S3 general purpose buckets over long distances. AWS lists these requirements: the bucket name must be DNS-compliant and must not contain periods, the feature must be enabled on the bucket, and the bucket is accessed through the endpoint bucket-name.s3-accelerate.amazonaws.com; the regular endpoint continues to give standard transfer. Europe (Ireland) is on the list of supported Regions. Moving data to the new bucket is reasoning, not an AWS statement.

Sources:
- Amazon S3 Transfer Acceleration: https://docs.aws.amazon.com/AmazonS3/latest/userguide/transfer-acceleration.html

## CL-0396 — 4 (accepted: 3 to 5)

AWS says that if you use self-signed certificates on your server, you should choose require as the SSL mode. AWS says require encrypts the connection with SSL (TLS) but makes no CA verification. This meets the encryption policy and the stated acceptance. It is not a 5 because verify-ca or verify-full would also check the server identity, which the self-signed certificate does not allow, so a replacement certificate remains the better long-term answer. That last point is judgment, not an AWS statement.

Sources:
- Using SSL with AWS Database Migration Service: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Security.SSL.html

## CL-0397 — 3 (accepted: 2 to 4)

The message names the wrong statement, gives the right fact, owns the mistake, and gives a time for the test and for the result, which is good. It leaves out what Priya needs for her decision today: that the Friday go-live depends on the database test, so she should not confirm the date to her management before the result is known. Because of that gap it is a 3 and not a 4 or 5. A better message would add that point. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0398 — D

AWS says latency between hosts on the internet can change over time as network connections and routing change, that latency-based routing uses data taken over a period of time, and that a request routed to Oregon this week might go to Singapore next week. AWS also says the data is based on traffic between users and AWS data centers. The other answers describe location-based or health-based behavior that this AWS page does not describe for latency routing.

Sources:
- Latency-based routing (Route 53): https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy-latency.html

## CL-0399 — 5 (accepted: 4 to 5)

AWS says that after import you cannot change the expiration date of the current import, and that to change it you must reimport the same key material. AWS says each import needs a new wrapping key and import token, and that the wrapping does not change the content of the key material. AWS says that when the material expires KMS deletes it, the key becomes unusable, and data encrypted under the key is inaccessible until the original material is reimported. Acting before expiry with the same material avoids all of this.

Sources:
- Step 4: Import the key material (AWS KMS): https://docs.aws.amazon.com/kms/latest/developerguide/importing-keys-import-key-material.html
- Create a KMS key with imported key material: https://docs.aws.amazon.com/kms/latest/developerguide/importing-keys-conceptual.html

## CL-0400 — model reply below

Model reply: Ravi, you are right, I should have told you before I changed your section. The command in step 4 named the production server instead of the test server, and I wanted to fix it before anyone ran it. Please check the change, and I will undo it if you disagree. From now on I will message you first when I find a problem in your part.

A good reply includes:
- Acknowledges that he should have been told, without a long apology
- States simply what was changed and why (the command named the wrong server)
- Invites him to review the change and offers to undo it
- Commits to a way of working for next time (tell him first) and does not blame him for the original error

A good reply stays calm, accepts the fair point about the missing heads-up, gives the reason in one plain sentence, leaves the decision about the change with the owner of the section, and says what will change next time. This is a judgment question with no AWS source.

Sources: none (judgment question)

