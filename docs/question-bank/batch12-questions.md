# Question bank — batch 12 (CL-0276 to CL-0300): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0276 · Cloud Computing · Queue visibility timeout · single · difficulty 2

You are a consultant at a customer. An AWS Lambda function reads messages from an Amazon SQS standard queue through an event source mapping with no batching window. The function timeout is 120 seconds, and some orders take close to that long. The function is sometimes throttled during bursts. The queue's visibility timeout is 30 seconds. The team sees the same order processed two or more times, and the function logs show no errors. Which change fits AWS guidance best?

Choose one:

- A. Lower the function timeout to 15 seconds so that it is shorter than the queue's visibility timeout.
- B. Set the queue's visibility timeout to 120 seconds so that it equals the function timeout, which is enough for one run.
- C. Raise the queue's visibility timeout to at least 720 seconds, which is six times the function timeout.
- D. Add a dead-letter queue to the source queue and set its maximum receive count to 1, so repeated messages move away.

## CL-0277 · Information Security · Layered DDoS design · ranking · difficulty 2

You are a consultant at a customer. The customer is moving a public online shop to AWS. It expects floods at the network and transport layers (such as UDP reflection and SYN floods) and floods of HTTP requests. It also wants excess attack traffic to be absorbed and spread out away from its own resources. Rank these four designs from best to worst at reducing the effect of these attacks on the shop.

Rank from first/best to last/worst:

- A. An Application Load Balancer with AWS WAF facing the internet, with EC2 instances in an Auto Scaling group behind it.
- B. One large EC2 instance with a public Elastic IP address and a security group, with no other protection.
- C. Amazon CloudFront with AWS WAF in front of an Application Load Balancer, with EC2 instances in an Auto Scaling group behind it.
- D. EC2 instances in an Auto Scaling group, each with a public Elastic IP address, protected by security groups only.

## CL-0278 · Cloud Computing · Poison message in a batch · ranking · difficulty 3

You are a consultant at a customer. A Lambda function reads batches of 10 order messages from an Amazon SQS standard queue. Now and then one message has bad data and makes the function fail on that message, while the other nine are fine. The customer's first priority is that valid orders in a failed batch are not processed again because of the one bad message. Its second priority is that orders that cannot be processed are kept for review. If the two priorities conflict, the first one wins. Rank these four configurations from best to worst.

Rank from first/best to last/worst:

- A. Leave partial batch responses off and set a dead-letter queue on the source queue with a maximum receive count of 5.
- B. Turn on partial batch responses and set a dead-letter queue on the source queue with a maximum receive count of 5.
- C. Leave partial batch responses off and set no dead-letter queue.
- D. Turn on partial batch responses and set no dead-letter queue on the source queue.

## CL-0279 · Cloud Computing · Protecting a database with reserved concurrency · rating · difficulty 2

You are a consultant at a customer. An internal service calls a Lambda function directly. Each running copy of the function opens one connection to a relational database that allows at most 50 connections for applications, and closes it when the call ends. The database keeps extra connections for administrators beyond those 50. Other applications use at most 10 of the 50 connections. The callers can retry a call later if Lambda rejects it. The account has far more unused concurrency than this function needs. The customer has approved changes to the function's settings.

**Action:** Set the reserved concurrency of the function to 40, which leaves 10 of the database's 50 connections for the other applications. Ask the callers to retry rejected calls after a short wait.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0280 · Information Security · Testing new WAF rules · rating · difficulty 2

You are a consultant at a customer. The customer runs an online shop behind an Application Load Balancer, protected by an AWS WAF web ACL (called a protection pack in current AWS documentation). The checkout page earns money every hour. The security team has approved changes and wants to add an AWS managed rule group that it has not used before. The web ACL is already in production.

**Action:** Add the managed rule group to the production web ACL with its default block actions now. Tell the team that AWS maintains the rules, so real customers will not be blocked, and review the logs next week.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0281 · Cloud Computing · Workflow with a human approval · single · difficulty 2

You are a consultant at a customer. A purchasing workflow sends a request to a manager and must wait for the answer. Managers often take up to three days. After approval, the workflow charges a customer's card, and the charge must never run twice. The team wants to run the workflow with AWS Step Functions and keep a history of each run for audits. Which design fits best?

Choose one:

- A. A Standard workflow that pauses at a callback task and continues when the manager's answer returns the task token.
- B. An Express workflow that pauses at a callback task and continues when the manager's answer returns the task token.
- C. An Express workflow that calls a Lambda function every four minutes until the approval record appears.
- D. A Lambda function that keeps running and checks the approval record until the manager answers.

## CL-0282 · Cloud Computing · Sending one event to many applications · ranking · difficulty 2

You are a consultant at a customer. An order service must send every new order event to three other applications: billing, inventory and analytics. Each application must receive its own copy of every event. Each application is sometimes offline for an hour, and events must wait for it. The order service team does not want to change its code when a fourth application is added later. Rank these three designs from best to worst.

Rank from first/best to last/worst:

- A. The order service sends each event to three separate Amazon SQS queues, one for each application.
- B. The order service sends each event to one Amazon SQS queue, and all three applications read from that queue.
- C. The order service publishes each event to an Amazon SNS topic, and each application has its own Amazon SQS queue subscribed to the topic.

## CL-0283 · Information Security · Locking down the origin · ranking · difficulty 3

You are a consultant at a customer. The customer's website is served through Amazon CloudFront from an internet-facing Application Load Balancer. Attackers found the load balancer's DNS name and send requests straight to it, around CloudFront and its AWS WAF rules. The customer wants only its own CloudFront distribution to reach the origin. The team may change the load balancer's subnets and listener rules, and the Region supports CloudFront VPC origins. Rank these four fixes from best to worst.

Rank from first/best to last/worst:

- A. Keep the load balancer public and add a listener rule that forwards only requests with a secret header added by CloudFront, with a 403 response for all others.
- B. Move the load balancer to private subnets and make it an origin of the distribution through a CloudFront VPC origin, so that it has no public address.
- C. Keep the load balancer public and remove its DNS name from public documents and DNS records, changing nothing else.
- D. Keep the load balancer public, allow only the AWS-managed CloudFront prefix list in its security group, and add the secret header listener rule.

## CL-0284 · Cloud Computing · Choosing an API type · single · difficulty 2

You are a consultant at a customer. The customer is building an API for 200 partner companies, with AWS Lambda functions behind Amazon API Gateway. Each partner must get its own API key and its own request-rate limit. The customer also wants to attach AWS WAF to the API. It wants the lowest cost that still meets these needs. Which API type fits best?

Choose one:

- A. An HTTP API with a JWT authorizer that identifies each partner and a per-route throttle.
- B. An HTTP API with AWS WAF attached and one API key shared by all partners.
- C. A Lambda function URL for each partner, with a separate rate limit in the function code.
- D. A REST API with API keys and usage plans, and AWS WAF attached to the stage.

## CL-0285 · Cloud Computing · Failed asynchronous events · rating · difficulty 2

You are a consultant at a customer. A Lambda function is invoked asynchronously by an internal application, and it writes each event to a partner's API. The partner's API accepts the same event twice without harm. It is sometimes down for 15 minutes or more. Every event must be processed in the end. The customer accepts that a person starts the reprocessing. The function uses the default error-handling settings.

**Action:** Configure a dead-letter queue on the function so that events that fail all attempts are kept. When the partner's API is back, send the queued events to the function again.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0286 · Technical Communication · Meeting follow-up email · short · difficulty 2

You are a consultant. You led a 45-minute call with Elena, the customer's operations director, who is not technical, and two of her engineers, including Marcus. They agreed on these points: the payroll database moves to AWS on Saturday, and Saturday goes ahead only if the payroll software vendor confirms support for the new database version; Marcus gives you the firewall change list by Wednesday at noon; you send the test plan by Tuesday at the end of the day; the vendor question is still open, and Elena will ask the vendor by Monday. The next call is Thursday at 10:00. Write the follow-up email to Elena, with Marcus in copy, in four to seven sentences, using words that a non-technical reader knows. Write in sentences, not a bullet list, and use the days named here without inventing dates.

Write your answer in your own words.

## CL-0287 · Cloud Computing · Ordered processing per customer · single · difficulty 2

You are a consultant at a customer. An application sends account update messages to an Amazon SQS FIFO queue. Updates for the same customer must be processed in the order they were sent. Updates for different customers can be processed at the same time, and the team wants as much parallel processing as the ordering rule allows. How should the producer set the message group ID?

Choose one:

- A. Use one fixed group ID for every message, so that all updates are strictly ordered.
- B. Use the customer identifier as the group ID, so that each customer's updates form their own ordered group.
- C. Use a new random group ID for every message, so that no message waits for another.
- D. Use the same group ID for all messages and set a different deduplication ID for each customer.

## CL-0288 · Information Security · Responding to an HTTP flood · ranking · difficulty 2

You are a consultant at a customer. The customer's website behind an Application Load Balancer is slow because of a flood of HTTP requests from many IP addresses. The site still works, and the business accepts 30 more minutes of slowness so that real customers are not blocked by mistake. Logging is not yet on for the AWS WAF web ACL (called a protection pack in current AWS documentation), and the team wants every match of the new rule to be recorded from the moment the rule starts counting. The security team has approved you to change the web ACL. Normal users send fewer than 100 requests per IP address in the rule's five-minute window. Rank these five actions in the order they should be finished, first to last.

Rank from first/best to last/worst:

- A. Change the rule action from count to block.
- B. Add a rate-based rule in count mode, with a limit above the normal rate per IP address.
- C. Watch the metrics and logs after blocking starts, and adjust the limit if real customers are blocked.
- D. Turn on logging for the web ACL so that matched requests can be seen.
- E. Read the logged and sampled requests, and confirm that only attacking IP addresses match the rule.

## CL-0289 · Cloud Computing · Error handling in a workflow · ranking · difficulty 2

You are a consultant at a customer. An AWS Step Functions workflow calls a Lambda function that depends on a partner service. The partner service fails for a short time a few times a day, and usually works again within one minute. No other monitoring or alerting is set up. The on-call team must be notified of every execution that does not finish successfully; a missed notification is not acceptable, but extra notifications for short failures are acceptable. Rank these four configurations of the task state from best to worst.

Rank from first/best to last/worst:

- A. A Catch that sends a notification at the first error and then ends the execution as failed, with no Retry.
- B. No Retry and no Catch.
- C. A Retry with a wait that grows after each attempt, and a Catch that sends a notification and then ends the execution as failed if the retries fail.
- D. A Retry with a wait that grows after each attempt, and no Catch.

## CL-0290 · Workstyles · Quality versus speed · ranking · difficulty 2

You are a consultant at a customer. The customer's cutover of a database to AWS is planned for Saturday, and its vice president wants no delay but has asked to hear about any risk to the date as soon as it is known. On Thursday afternoon, your own check of the copied data shows that about 2 percent of rows differ from the source. You think the cause is a conversion rule in a script you wrote. Fixing it and checking again will take about one working day. Rank these four responses from best to worst.

Rank from first/best to last/worst:

- A. Tell the vice president today: the facts, the cause, the one-day fix, and the choice between a one-day delay and going ahead with written acceptance of the risk. Recommend the delay.
- B. Say nothing, because the sample rows you looked at seem fine, and keep to Saturday so that the vice president is not given a worry before the move.
- C. Start fixing the script now, check the data again on Friday, and tell the vice president on Friday afternoon what you found and what you did.
- D. Keep to Saturday and list the 2 percent mismatch as a known issue in the handover document, to be fixed after the move.

## CL-0291 · Cloud Computing · Per-partner API limits · rating · difficulty 2

You are a consultant at a customer. The customer runs a REST API in Amazon API Gateway for 200 partners. One partner's heavy traffic recently slowed the API for the others. The team wants each partner limited to 50 requests per second with a burst of 100. The customer's director says it must be certain that no partner can ever go above its limit.

**Action:** Create a usage plan with a rate of 50 requests per second and a burst of 100, give each partner its own API key in that plan, and tell the director that this guarantees no partner can ever go above 50 requests per second.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0292 · Information Security · Shield Advanced cost protection · single · difficulty 2

You are a consultant at a customer. The customer runs a public website on Amazon CloudFront and an Application Load Balancer. The finance team worries that a large DDoS attack would make the website scale out and produce a very high bill. The customer is ready to protect the resources with a paid AWS DDoS service and to meet any conditions AWS sets for a credit. Which AWS feature addresses this worry directly?

Choose one:

- A. AWS Shield Standard, which is on by default for every AWS account.
- B. A rate-based rule in AWS WAF with a low request limit.
- C. AWS Shield Advanced cost protection for the protected resources.
- D. A higher maximum size for the Auto Scaling group behind the load balancer.

## CL-0293 · Cloud Computing · Limiting an SQS-triggered function · ranking · difficulty 3

You are a consultant at a customer. A Lambda function reads from one Amazon SQS queue and writes to a database that can take at most 10 writers at the same time. The database limit must never be exceeded. The queue sometimes holds a large backlog. The function has no other event source. Rank these three configurations from best to worst, first at keeping the database within its limit and second at avoiding throttled messages.

Rank from first/best to last/worst:

- A. Set no concurrency settings and let the function scale with the queue backlog.
- B. Set a maximum concurrency of 10 on the event source mapping, and a reserved concurrency of 10 on the function.
- C. Set only a reserved concurrency of 10 on the function, with no maximum concurrency on the mapping.

## CL-0294 · Cloud Computing · Undelivered EventBridge events · single · difficulty 2

You are a consultant at a customer. An Amazon EventBridge rule sends payment events to a Lambda function. The function was unavailable for 30 hours last month, so EventBridge could not deliver the events sent in that time, and they were never processed. The customer wants only the events that could not be delivered kept for review, and wants to avoid keeping every event. The rule uses the default retry settings. Which change fits best?

Choose one:

- A. Add an Amazon SQS dead-letter queue to the rule's target so that undelivered events are kept.
- B. Create an archive of the event bus with a long retention period and replay events when needed.
- C. Increase the memory size of the Lambda function so that it recovers faster after an outage.
- D. Add a second rule on the same bus that sends every payment event to the same function again.

## CL-0295 · Information Security · Protecting an API from floods · ranking · difficulty 2

You are a consultant at a customer. The customer's public API runs in Amazon API Gateway as a REST API with Lambda functions behind it. A flood of requests from many IP addresses is so heavy that the API is nearly unusable for everyone. Real clients each send far fewer requests than the attackers. The aim is to keep as many real clients served as possible. The team has approved changes. Rank these four responses from best to worst.

Rank from first/best to last/worst:

- A. Lower the throttle limit for the stage, and accept that real clients can receive 429 responses.
- B. Turn off the API until the flood ends.
- C. Do nothing and rely on the automatic protection that comes with AWS Shield Standard.
- D. Attach an AWS WAF web ACL with a rate-based rule to the stage, and keep the stage throttle as a limit for the whole API.

## CL-0296 · Workstyles · Quality versus speed · rating · difficulty 2

You are a consultant at a customer. You must deliver a cutover runbook by Wednesday, and your team's rule is that a second engineer reviews every runbook before it goes to the customer. The reviewer is out until Thursday. Your team lead is at work today and can approve an exception or name another reviewer. Your own checks found no errors. You have not yet asked the lead for an exception or another reviewer.

**Action:** Send the runbook on Wednesday without the second review, and write in the cover note that it has not been peer reviewed yet and that the review will be done on Thursday.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0297 · Cloud Computing · Cold starts for a daily peak · ranking · difficulty 3

You are a consultant at a customer. A customer-facing API uses a Lambda function that is invoked through an alias named LIVE. Every weekday, the traffic rises sharply at 08:55 and falls after 18:00. At the start of the rise, users see slow first responses from new execution environments. The customer wants fast responses at the daily peak and does not want to pay for more than it needs. Rank these four configurations from best to worst by how well they meet both wishes; a configuration that AWS does not allow ranks last.

Rank from first/best to last/worst:

- A. Set provisioned concurrency on the LIVE alias to the peak level all day, every day.
- B. Set provisioned concurrency on the $LATEST version, as a scheduled setting for weekday mornings.
- C. Use Application Auto Scaling to raise provisioned concurrency on the LIVE alias before 08:55 and lower it after 18:00 on weekdays.
- D. Set reserved concurrency on the function to the peak level.

## CL-0298 · Information Security · Expecting help from the Shield Response Team · rating · difficulty 2

You are a consultant at a customer. The customer wants the AWS Shield Response Team to help it by phone during a large attack on its Application Load Balancer. The customer has no Business or Enterprise support plan and does not plan to buy one. The customer has approved changes to its protection setup.

**Action:** Subscribe the customer to AWS Shield Advanced for the load balancer and tell the customer that the Shield Response Team will now help it during an attack, with no change to its support plan.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0299 · Cloud Computing · Workflow type for high-volume events · single · difficulty 2

You are a consultant at a customer. A workflow in AWS Step Functions processes about 100,000 sensor readings per minute. Each run finishes in under ten seconds and writes an upsert to Amazon DynamoDB, so running a step twice gives the same result. The team accepts at-least-once execution, will send run logs to Amazon CloudWatch Logs, and wants the lowest cost that meets these needs. Which workflow type fits best?

Choose one:

- A. A Standard workflow, because it keeps the full execution history for 90 days.
- B. An Express workflow, because runs are short, repeatable and high in volume.
- C. A Standard workflow with one run for each batch of 10,000 readings.
- D. An Express workflow that uses the wait-for-task-token pattern to hold each reading.

## CL-0300 · Technical Communication · Recording a decision and open items · short · difficulty 2

You are a consultant. In a meeting, Dana, the customer's finance vice president, said she will approve moving the reporting database to AWS this weekend only if the monthly cost estimate is below her budget. You will send the estimate by Wednesday at noon. The estimate depends on the database size, which Tomas, the customer's engineer, has not yet confirmed; he will confirm it by Tuesday evening. The team needs Dana's answer by Thursday at noon to book the weekend; without it, the move waits for the next weekend. Write a message to Dana, with Tomas in copy, in three to five sentences, that records what was agreed, what is still open, who does what by when, and what she must decide by Thursday. Dana is not technical. You do not know her budget figure, so the message must not state one.

Write your answer in your own words.

