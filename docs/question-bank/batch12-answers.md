# Question bank — batch 12 (CL-0276 to CL-0300): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0276 — C

AWS says the function timeout must be less than or equal to the queue's visibility timeout. Lambda checks this when the mapping is created or updated, but not when the function timeout is changed later. If the function timeout is raised above the visibility timeout, messages can become visible again while the function is still working on them, and they can be processed more than once. AWS also says to set the visibility timeout to at least six times the function timeout, so Lambda can retry if the function is throttled; with a batching window greater than 0 seconds, AWS adds the window to that figure. No batching window is set here, so the figure is 6 x 120 = 720 seconds. Lowering the function timeout to 15 seconds would break orders that need close to 120 seconds, a visibility timeout equal to the function timeout leaves no time for a retry after throttling, and a dead-letter queue after one receive would move orders away instead of fixing the cause.

Sources:
- Creating and configuring an Amazon SQS event source mapping: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html

## CL-0277 — C, A, D, B

Firm part of the order: C is first and B is last. A before D follows from the AWS summary table. The order of D and B follows from the scaling row of the table.

The AWS DDoS resiliency white paper has a summary table. It lists layer 3 and layer 4 attack mitigation, and layer 7 mitigation (with AWS WAF), for CloudFront and for Application Load Balancer. For EC2 with Auto Scaling it lists layer 3 mitigation and scaling to absorb application layer traffic, but not layer 4 or layer 7 mitigation. Of the services in these designs, only CloudFront gives geographic isolation and dispersion of excess traffic. So CloudFront with WAF in front of the load balancer covers the most. The load balancer with WAF covers layers 3, 4 and 7 but has no dispersion at the edge. Auto Scaling instances on Elastic IP addresses can scale to absorb traffic but have no layer 4 or 7 mitigation. One fixed instance has neither scaling nor mitigation. The ranking of the four designs is this question's reasoning built on that table.

Sources:
- AWS Best Practices for DDoS Resiliency: mitigation techniques: https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/mitigation-techniques.html

## CL-0278 — B, D, A, C

Firm part of the order: B is first and C is last. D before A follows from the stated rule that the first priority wins.

AWS says that by default, when the function fails on a batch, all messages in the batch become visible again, including the ones that were processed successfully, so the same message can be processed several times. With partial batch responses (ReportBatchItemFailures) only the failed messages become visible again. AWS says SQS can send a message that the function fails on several times to a dead-letter queue, and recommends a maxReceiveCount of at least 5 on the source queue's redrive policy. Option B meets both priorities. Option D meets the first priority only: the bad message returns to the queue again and again and is never kept for review. Option A meets the second priority only, and valid orders in a failed batch are processed again. Option C meets neither. Placing D above A follows from the statement in the question that the first priority wins; that is the question's rule, not an AWS statement.

Sources:
- Handling errors for an SQS event source in Lambda: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
- Creating and configuring an Amazon SQS event source mapping: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
- Using dead-letter queues in Amazon SQS: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html

## CL-0279 — 5 (accepted: 4 to 5)

AWS says reserved concurrency prevents a function from scaling beyond the limit, that it can be used to limit concurrency so that downstream resources such as database connections are not overwhelmed, and that it has no additional charge. A limit of 40 means at most 40 running copies, so at most 40 connections, which leaves 10 of the 50 connections for the other applications. AWS also says reserved concurrency reserves the capacity exclusively for the function, so it takes that capacity away from other functions; this is not a concern here because the account has far more unused concurrency than needed (reasoning from the stem). Callers that can retry make the rejected calls acceptable. This is judgment, not an AWS statement.

Sources:
- Configuring reserved concurrency for a function: https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html

## CL-0280 — 2 (accepted: 1 to 3)

AWS describes count mode as the way to test a protection before it can change traffic: a rule in count mode records matches in metrics, logs and sampled requests without changing how requests are handled, so the team can see what blocking would do. Adding the group with block actions at once skips that check. The claim that AWS maintenance means no real customer can be blocked is not an AWS statement. Reviewing logs after a week leaves the checkout page exposed to wrongly blocked customers during that week.

Sources:
- Preparing to test AWS WAF protections: https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing-prep.html

## CL-0281 — A

AWS lists a maximum duration of one year for Standard workflows and five minutes for Express workflows. Standard workflows follow an exactly-once model, are described as suited to non-idempotent actions such as processing payments, and support all service integration patterns. Express workflows do not support the callback (wait for task token) pattern. A Lambda function that waits for days is not a design AWS describes for this, and the charge could run twice if it is started again.

Sources:
- Choosing workflow type in Step Functions: https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html

## CL-0282 — C, A, B

AWS says that when an Amazon SQS queue is subscribed to an Amazon SNS topic, a message published to the topic is sent to the subscribed queue, and that the messages also persist in the queue for other applications to process later. With one queue per application subscribed to the topic, each application has its own copy, and it can be offline while its messages wait. A new application only needs its own queue subscribed to the topic, so the order service does not change; that is reasoning, not an AWS statement. Sending to three queues directly meets the copy and waiting needs, but the order service must change for each new application. That is also reasoning. One shared queue gives each event to only one reader, because a message that one reader deletes is gone for the others; that is reasoning too, and it fails the requirement that every application receives every event.

Sources:
- Fanout Amazon SNS notifications to Amazon SQS queues: https://docs.aws.amazon.com/sns/latest/dg/SendMessageToSQS.html

## CL-0283 — B, D, A, C

Firm part of the order: B is first and C is last. D before A follows from the AWS page.

The AWS DDoS white paper says that when CloudFront uses an origin inside a VPC, only your own distribution should be able to forward requests to it, and calls CloudFront VPC origins the newest and recommended solution; they keep the application in private subnets. The CloudFront guide describes the alternative for public load balancers: a secret custom header that CloudFront adds and a listener rule that checks it, and says this relies on keeping the header name and value secret. It also describes an optional security group that accepts only the AWS-managed CloudFront prefix list, which stops traffic that does not come from CloudFront from reaching the load balancer at layers 3 and 4. So D adds a network-level block to the header check of A. Hiding the DNS name does not limit access at all; that last point is reasoning, not an AWS statement.

Sources:
- AWS Best Practices for DDoS Resiliency: protecting your origin: https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/protecting-your-origin-bp1-bp5.html
- Restrict access to Application Load Balancers: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html
- Limit access to your origins using the AWS-managed prefix list for Amazon CloudFront: https://aws.amazon.com/blogs/networking-and-content-delivery/limit-access-to-your-origins-using-the-aws-managed-prefix-list-for-amazon-cloudfront

## CL-0284 — D

AWS lists API keys, per-client usage throttling, per-client rate limiting and AWS WAF as features of REST APIs that HTTP APIs do not have. HTTP APIs are built with minimal features to cost less, and AWS says to choose them when you do not need the REST API features. Here the partner keys, rate limits and WAF need a REST API. A JWT authorizer is available in both types but does not give API keys or per-client rate limits.

Sources:
- Choose between REST APIs and HTTP APIs: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html

## CL-0285 — 4 (accepted: 3 to 5)

AWS says that if the function returns an error, by default Lambda runs it two more times, with a one-minute wait and then a two-minute wait, and that an event that fails all attempts is discarded. A 15-minute outage is longer than those retries, so events would be lost. AWS says to configure a dead-letter queue to capture discarded events (and an on-failure destination to capture records of failed invocations). The dead-letter queue keeps the events, and sending them again when the partner is back meets the stated need. It is not a 5 because the reprocessing is manual and an on-failure destination, which also records error details, would be a reasonable choice.

Sources:
- How Lambda handles errors and retries with asynchronous invocation: https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html

## CL-0286 — model reply below

Model reply: Hi Elena, thank you for the call today. We agreed that the payroll database moves to AWS on Saturday, but only if the payroll software vendor confirms that it supports the new database version. The next steps are: you ask the vendor by Monday, I send you the test plan by Tuesday at the end of the day, and Marcus sends me the list of network access changes by Wednesday at noon. If the vendor says no, we will need to talk about moving the Saturday date. We meet again on Thursday at 10:00.

A good reply includes:
- States the decision and its condition: the payroll database moves on Saturday only if the vendor confirms support for the new database version.
- Lists each action with its owner and a day or time: Elena asks the vendor by Monday, the consultant sends the test plan by Tuesday end of day, Marcus sends the list of network changes by Wednesday noon, with no invented dates.
- Says what the open vendor question could change (the Saturday date).
- Gives the next call: Thursday at 10:00.
- Uses plain words, no technical jargon and no bullet list.

A good follow-up gives the decision first with its condition, then each action with one owner and a day, then what is still open and what it could change, then the next meeting. The reader is not technical, so it avoids terms such as firewall rules or schema, and the model reply calls them network access changes. It names the date risk early, so nobody is surprised later. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0287 — B

AWS says that within a message group ID all messages are sent and received in strict order, that messages with different group IDs may be processed out of order relative to each other, and that FIFO queues allow parallel processing across different group IDs. AWS advises using multiple group IDs for independent workflows to maximize concurrency. Using the customer identifier as the group ID keeps each customer's updates in order and lets different customers run at the same time. One shared group ID would process everything one message after another, and a different ID for each message would remove the ordering. The deduplication ID is not what orders messages.

Sources:
- FIFO queue delivery logic in Amazon SQS: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html

## CL-0288 — D, B, E, A, C

Firm part of the order: D comes before B because the team wants every match recorded from the start. B comes before E, E before A, and A before C.

AWS lists enabling logging, metrics and sampling as the first step of preparing to test protections, then switching the protections to count mode. Here the team also wants every match recorded from the start, so logging comes before the rule. A rate-based rule applies its action to an aggregation instance, such as an IP address, when the limit is breached; the evaluation window can be 1, 2, 5 or 10 minutes (5 is the default) and the lowest limit allowed is 10. AWS describes count mode as the way to test a rule: it records matches in metrics, logs and sampled requests without changing how requests are handled, so you can verify the match criteria. Only after the matches show attacking IP addresses and no real customers does the action change to block, and watching the metrics afterward catches false blocks. Reading the matches before switching to block follows from the count-mode description; the exact position of that review is judgment, not an AWS statement.

Sources:
- Preparing to test AWS WAF protections: https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing-prep.html
- Rate-based rule high-level settings: https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-high-level-settings.html

## CL-0289 — C, A, D, B

Firm part of the order: C is first and B is last. A before D follows from the stated rule that a missed notification is not acceptable.

AWS says Retry and Catch both apply to Task, Parallel and Map states. Retriers can set IntervalSeconds, MaxAttempts and BackoffRate. When a state has both, Step Functions uses the retriers first and applies the matching catcher if the retries do not resolve the error. Retry with backoff covers a failure that clears within a minute, and a catcher that notifies the team and then fails the execution covers executions that still do not finish. Catch alone notifies the team for every short failure too, which the question accepts. Retry alone covers the short failures but the team is not told about unfinished executions, which the question does not accept. With neither, the state fails the execution without a notification. Ranking A above D follows from the stated rule; this is judgment.

Sources:
- Handling errors in Step Functions workflows: https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html

## CL-0290 — A, C, D, B

Firm part of the order: A is first and B is last. C before D is a judgment.

The best response gives the customer the facts the same day, as the vice president asked, and the choice between the options, with a recommendation, because the delay or the risk is the customer's decision. Fixing the script and reporting the result on Friday afternoon keeps quality and tells the customer, but later than the customer asked and without offering the choice. Shipping the known defect and listing it in the handover document puts speed above quality and tells the customer too late to decide. Saying nothing is the worst, because the defect and the missing disclosure both stay. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0291 — 2 (accepted: 1 to 3)

AWS says per-client throttling limits apply to clients that use API keys associated with a usage plan, and that a usage plan has a throttling rate and a throttling burst. This is the right feature for the need, and the setup in the action is sound. AWS also says throttles and quotas are applied on a best-effort basis and should be thought of as targets, not guaranteed ceilings. So the promise to the director that no partner can ever go above the limit is not correct, and it gives the director false certainty on the one point the director cares about most. The score is low for that reason, and not 1 because the configuration itself is right and useful.

Sources:
- Throttle requests to your REST APIs: https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html
- Choose between REST APIs and HTTP APIs: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html

## CL-0292 — C

The AWS DDoS white paper says AWS Shield Advanced includes cost protection, which lets you request a limited refund of scaling-related costs that result from a DDoS attack. AWS lists the conditions for a credit: the resources must have Shield Advanced protection before the attack; for CloudFront and Application Load Balancer, an AWS WAF web ACL with a rate-based rule in Block mode must be associated; AWS DDoS best practices must be followed; and the request must be made within 15 days after the billing month of the attack. AWS Shield Standard is on by default but does not offer this. A rate-based rule in AWS WAF can reduce flood traffic but is not a refund, and a larger Auto Scaling maximum would increase the bill.

Sources:
- AWS Best Practices for DDoS Resiliency: mitigation techniques: https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/mitigation-techniques.html
- Requesting a credit in AWS Shield Advanced: https://docs.aws.amazon.com/waf/latest/developerguide/ddos-request-service-credit.html

## CL-0293 — B, C, A

Firm part of the order: B is first and A is last. C before A follows from the stated rule that the database limit must never be exceeded.

AWS says the maximum concurrency setting limits the number of concurrent instances of the function that an SQS event source can invoke, and that the function's reserved concurrency should be at least the total maximum concurrency of its SQS event sources, otherwise Lambda might throttle the messages. AWS also says reserved concurrency prevents a function from scaling beyond its limit. Option B keeps the mapping at the database limit, and the reserved concurrency of 10 equals it, so messages are not throttled. Option C also keeps the function at 10 copies, but the event source still tries to invoke more copies, and those extra invocations are throttled. With no limit, the function can scale past the database's 10 writers. Putting C above A follows from the stated rule that the limit must never be exceeded; that is the question's rule, not an AWS statement.

Sources:
- Configuring scaling behavior for SQS event source mappings: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
- Configuring reserved concurrency for a function: https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html

## CL-0294 — A

AWS says EventBridge by default retries sending an event for 24 hours and up to 185 times, for example when the target resource is unavailable, and that if the event is not delivered after all retries it is dropped. AWS says to configure a dead-letter queue to receive all failed events so they are not lost. An archive stores the events that match an event pattern you give, not only the ones that failed to be delivered. A larger memory size does not change how long EventBridge retries, and a second rule would send the same events to the same unavailable function.

Sources:
- How EventBridge retries delivering events: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rule-retry-policy.html
- Archiving and replaying events in Amazon EventBridge: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-archive.html

## CL-0295 — D, A, C, B

Firm part of the order: D is first and B is last. A before C is a judgment.

AWS lists AWS WAF as a feature of REST APIs in API Gateway, and the AWS DDoS white paper lists layer 7 attack mitigation as available with AWS WAF. A rate-based rule applies its action to requests from an aggregation instance, such as an IP address, that goes above its limit, so it can block the attackers and not the real clients. API Gateway throttling is applied per API, stage and method, and AWS says it is applied on a best-effort basis; when requests exceed the limits, clients can receive a 429 response, including real ones. Lowering the throttle limit therefore still serves some real clients, which is better than doing nothing while the flood continues, and turning the API off stops all real clients. Ranking throttling above doing nothing follows from the stated aim; that is judgment, not an AWS statement.

Sources:
- Choose between REST APIs and HTTP APIs: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html
- Throttle requests to your REST APIs: https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html
- Rate-based rule high-level settings: https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-high-level-settings.html
- AWS Best Practices for DDoS Resiliency: mitigation techniques: https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/mitigation-techniques.html

## CL-0296 — 2 (accepted: 1 to 3)

The action keeps the date by skipping the team's quality check, and it does tell the customer about the skipped review, which is honest. But the team lead is available, so the choice between the date and the review should be discussed with the lead, and with the customer if needed, before the deadline, and not settled by a note afterward. A better action asks the lead for an exception or another reviewer, or asks the customer whether Thursday is acceptable, and states the risk. The score is low because quality is given up for speed without agreement, and not 1 because nothing is hidden. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0297 — C, A, D, B

Firm part of the order: C is first and B is last because AWS does not allow provisioned concurrency on $LATEST. A before D follows from the stated wish for fast responses at the peak.

AWS says provisioned concurrency is a number of pre-initialized execution environments, that a function using it does not show cold start behavior, that it must be applied to a version or alias and cannot be used with $LATEST, and that it has additional charges. AWS says to use Application Auto Scaling scheduled scaling when traffic follows a predictable pattern. So raising provisioned concurrency on the alias before 08:55 and lowering it after 18:00 meets both the speed and the cost need. A fixed value all day also works but pays for it during the quiet hours. Reserved concurrency is described by AWS as a limit and a reservation of capacity, and only provisioned concurrency is described as pre-initialized environments, so reserved concurrency leaves the cold starts in place; that reading is reasoning from the AWS descriptions. Provisioned concurrency on $LATEST is not allowed, so it ranks last by the rule in the question.

Sources:
- Configuring provisioned concurrency for a function: https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html
- Configuring reserved concurrency for a function: https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html

## CL-0298 — 1 (accepted: 1 to 2)

The AWS WAF documentation says that to use the services of the Shield Response Team you must be subscribed to the Business Support plan or the Enterprise Support plan. The AWS DDoS white paper says the same about 24x7 access to the team (it writes Business Support+ or Enterprise Support). Without such a plan, subscribing to Shield Advanced does not give the customer the help it wants, so the action does not meet the need and the promise made to the customer would be wrong.

Sources:
- Managed DDoS event response with Shield Response Team (SRT) support: https://docs.aws.amazon.com/waf/latest/developerguide/ddos-srt-support.html
- AWS Best Practices for DDoS Resiliency: mitigation techniques: https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/mitigation-techniques.html

## CL-0299 — B

AWS describes Express workflows as ideal for high-volume event-processing workloads such as IoT data ingestion, with a five-minute maximum duration and an at-least-once model for asynchronous runs, better suited to idempotent actions such as writing to DynamoDB with a PUT. Express workflows do not capture execution history in Step Functions; logging goes to CloudWatch Logs, which the team has accepted. Standard workflows are described as ideal for long-running, durable and auditable work and for non-idempotent actions. AWS bills Standard by state transitions and Express by executions, duration and memory; that Express is the lower-cost choice for many short, repeatable runs is judgment based on these descriptions, not an AWS statement. Express does not support the wait-for-task-token pattern, so option D cannot work.

Sources:
- Choosing workflow type in Step Functions: https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html

## CL-0300 — model reply below

Model reply: Hi Dana, thank you for the meeting. We agreed that you will approve the weekend move of the reporting database only if the monthly cost is below your budget. Tomas will confirm the size of the database by Tuesday evening, and I will send you the cost estimate by Wednesday at noon. The estimate may change if the size turns out larger than we think. Please tell me by Thursday at noon whether we go ahead, so that the team can book the weekend; without your answer, the move waits for the next weekend.

A good reply includes:
- Records the agreement: approval only if the monthly cost is below her budget.
- Gives each action with an owner and a time: Tomas confirms the size by Tuesday evening, the consultant sends the estimate by Wednesday at noon.
- Says what is still open and why: the estimate depends on the size, which is not yet confirmed.
- Asks for her decision (go ahead or not) by Thursday at noon, says why the date matters (booking the weekend) and what happens without an answer (the move waits for the next weekend).
- Uses plain words and no technical jargon.

A good message records the agreement in one sentence, names one owner and one time for each action, says what is still uncertain and how it affects the estimate, and asks for the decision with its date and the reason. The message is short and has no technical terms because the reader is a finance leader. This is a judgment question with no AWS source.

Sources: none (judgment question)

