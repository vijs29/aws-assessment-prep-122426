# Question bank — batch 8 (CL-0176 to CL-0200): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0176 · Cloud Computing · What DMS does not convert · single · difficulty 2

You are a consultant at a customer. The customer will move a 2 TB Oracle database to Amazon Aurora PostgreSQL. The database holds about 300 stored procedures and many views that the application calls. The project lead says: "AWS DMS will move everything, so we only need a replication instance and a task." You must say what is wrong with this plan. Which statement is correct?

Choose one:

- A. Nothing is missing, because DMS creates the stored procedures and views on a PostgreSQL target during the full load, together with the tables.
- B. A DMS task moves table data and creates tables and primary keys. Procedures and views need a separate conversion step, such as DMS Schema Conversion.
- C. DMS Schema Conversion is not needed, because a DMS premigration assessment converts the stored procedures into PostgreSQL code before the task starts.
- D. Only the views are missing, because a DMS full load creates the stored procedures on the target but leaves the views for the application team to rewrite.

## CL-0177 · Cloud Computing · DMS migration order · ranking · difficulty 2

You are a consultant at a customer. The customer will move a 1.5 TB Oracle database from its data center to Amazon Aurora PostgreSQL with AWS DMS, using a task type of full load plus change data capture (CDC). The database is in use around the clock, and the business accepts only a short outage at the final switch. The customer's runbook says to create the replication instance and the endpoints only after the converted schema is on the target. Rank these five actions in the order they must be finished, first to last. The runbook order of the schema, the instance and the endpoints is the rule to follow.

Rank from first/best to last/worst:

- A. Stop application writes on the source, wait until the last changes are applied to the target, and point the application to Aurora.
- B. Create the replication instance and the source and target endpoints.
- C. Convert the source schema with DMS Schema Conversion and apply the converted schema to the target.
- D. Create and start the full load plus CDC task.
- E. While the application is still live, confirm that the full load is finished, that the CDC lag is close to zero, and that data validation reports no mismatches other than rows that are still changing.

## CL-0178 · Information Security · Evidence from a compromised instance · ranking · difficulty 3

You are a consultant at a customer. Amazon GuardDuty reports that one Amazon EC2 instance with one EBS volume is communicating with a known malicious address. The customer's incident plan allows you to act. It follows the order in the AWS Security Incident Response Guide for collecting evidence from an EC2 instance: instance protections and tags first, then the disk snapshot, then the memory image, and only then isolation. Analysis starts only after the instance is isolated. Rank these five actions in the order they should be done, first to last.

Rank from first/best to last/worst:

- A. Analyze only copies of the collected evidence, in an account set up for incident response.
- B. Isolate the instance so that current and future connections to and from it end.
- C. Capture an image of the instance's memory with a memory acquisition tool.
- D. Turn on termination protection and tag the instance as quarantined.
- E. Take an EBS snapshot of the attached volume.

## CL-0179 · Cloud Computing · MySQL source for CDC · single · difficulty 2

You are a consultant at a customer. The customer is moving a 400 GB self-managed MySQL 8.0 database to Amazon Aurora MySQL with AWS DMS. The source must stay online until the final switch, so the task type is full load plus CDC. Binary logging is on, but binlog_format is set to STATEMENT, and DMS cannot capture the changes reliably. Which change fixes the source?

Choose one:

- A. Set binlog_format to MIXED and binlog_row_image to FULL, and keep the binary logs for at least one day.
- B. Grant the DMS user the SUPER privilege, keep the binary logs for at least one day, and leave binlog_format as STATEMENT.
- C. Change the task to full load only, and copy the changes made after the load by hand before the final switch.
- D. Set binlog_format to ROW and binlog_row_image to FULL, and keep the binary logs for at least one day.

## CL-0180 · Technical Communication · Declining a date in writing · short · difficulty 2

You are a consultant at a customer. Today is Tuesday. Priya, the customer's operations director, writes: "Our board meets Monday. Please confirm in writing that the database cutover will happen this Friday night." Your team's data validation report shows row mismatches in 14 of 600 tables. The customer's own cutover rule says no cutover while mismatches are open. Your team lead agrees that you may decline the Friday date, and says your team can fix the tables and re-run validation by Thursday noon. Write a reply of two to four sentences to Priya. It must politely decline the Friday date, give the facts, and give a next step with an owner and a date. Do not promise a new cutover date.

Write your answer in your own words.

## CL-0181 · Cloud Computing · LOB mode setting · rating · difficulty 3

You are a consultant at a customer. The customer is moving a 3 TB Oracle database to Amazon Aurora PostgreSQL with a DMS full load. One table has 400 million rows, has a primary key, and has a CLOB column. A query on the source shows that the largest CLOB value is 30 KB, measured in bytes, and the data does not change during the load. The customer wants the full load to finish as fast as possible and cannot accept truncated data. A colleague proposes the action below. Rate it from 1 (very ineffective) to 5 (very effective).

**Action:** Use limited LOB mode for the task and set Max LOB size to 31 KB, because every value is smaller than that and AWS says a limit under 32 KB is best when Oracle is the source.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0182 · Cloud Computing · Large transfer without Snow devices · single · difficulty 2

You are a consultant at a customer. The customer has never used AWS Snow Family devices. It must move 600 TB of archive files from disk arrays in its data center to Amazon S3 within four months. It has no portable storage devices. It can order a 10 Gbps dedicated private network connection to AWS (AWS Direct Connect) that will be ready in six weeks. A team member suggests ordering AWS Snowball Edge devices. Which recommendation is best today?

Choose one:

- A. Use AWS DataSync over the private connection once it is ready, because AWS no longer offers Snowball Edge devices to new customers.
- B. Order Snowball Edge devices now, because they remain the standard way to move more than 100 TB to Amazon S3 for any customer.
- C. Book a time at an AWS Data Transfer Terminal, because it moves data from a data center to Amazon S3 without travel or storage devices.
- D. Write a custom copy script that runs over the public internet, because managed online transfer services are meant for much smaller data sets.

## CL-0183 · Workstyles · Customer focus under conflict · rating · difficulty 2

You are a consultant at a customer. Marcus, the customer's IT manager, is angry. A data transfer job missed its Sunday window, and his director asked him why. The cause is that the customer's own network team changed a firewall rule on Saturday without telling anyone. You have the facts and the change record. You are about to send Marcus an email. Rate the proposed email from 1 (very ineffective) to 5 (very effective).

**Action:** Reply to Marcus and copy his director: "The delay was caused by your network team's unannounced firewall change on Saturday. We followed the plan, so this is not our problem."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0184 · Cloud Computing · DataSync transfer steps · ranking · difficulty 2

You are a consultant at a customer. The customer will copy 80 TB from an on-premises NFS file server to Amazon S3 with AWS DataSync. It will check the result of the copy before it switches the application to S3. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Create the NFS source location, using the agent, and the S3 destination location.
- B. Review the verification result of the task run before the application is switched to S3.
- C. Start the task execution.
- D. Create a task that uses the two locations and sets a bandwidth limit.
- E. Deploy a DataSync agent that can reach the NFS server, and activate it.

## CL-0185 · Information Security · Proving logs are unchanged · single · difficulty 2

You are a consultant at a customer. The customer's legal team may have to show an outside reviewer, a year from now, that CloudTrail log files were not changed or deleted after AWS delivered them. The trail already delivers logs to an Amazon S3 bucket. The customer wants to prepare now for logs delivered from today on. Which action gives that proof?

Choose one:

- A. Turn on S3 server access logging for the log bucket and keep those access logs for a year.
- B. Turn on AWS KMS encryption for the log files, so that only key users can read the files.
- C. Create a metric filter and an alarm that report each time an object is deleted from the log bucket.
- D. Turn on CloudTrail log file integrity validation, so that CloudTrail delivers signed digest files.

## CL-0186 · Cloud Computing · Transfer Family endpoint type · single · difficulty 2

You are a consultant at a customer. A logistics company will replace its on-premises SFTP server with AWS Transfer Family and store the files in Amazon S3. A partner sends files over the internet, and the partner's firewall allows connections only to a fixed list of IP addresses that must not change. The company's own staff connect from the data center over AWS Direct Connect. Which endpoint type fits?

Choose one:

- A. A publicly accessible endpoint, because AWS keeps its IP addresses fixed.
- B. A VPC endpoint of the internal type, because staff and partner can both reach it through Direct Connect.
- C. A VPC endpoint of the internet-facing type, with Elastic IP addresses attached.
- D. The VPC_ENDPOINT type, because it is the current type for new servers in a VPC.

## CL-0187 · Cloud Computing · Target indexes and triggers during migration · ranking · difficulty 3

You are a consultant at a customer. The customer moves a 2 TB MySQL database to Amazon Aurora MySQL with a DMS full load plus CDC task. It follows AWS guidance for the target database, and the business switches to the target as soon as the target has caught up with the source. Rank these five events in the order they happen, first to last.

Rank from first/best to last/worst:

- A. Create the secondary indexes on the target tables after the full load finishes and before the cached changes are applied.
- B. Switch the application to the target database.
- C. The full load runs while the target tables have no secondary indexes, no referential integrity constraints and no triggers.
- D. After the target has caught up with the source, enable the triggers on the target.
- E. DMS applies the cached changes, which are the source changes collected during the full load.

## CL-0188 · Information Security · Memory before shutdown · rating · difficulty 2

You are a consultant at a customer. GuardDuty reports that one EC2 instance communicates with a known malicious address. The customer's incident plan follows the AWS Security Incident Response Guide. It says to capture a memory image before the instance is isolated or shut down, because the malware may exist only in memory. The plan allows you to act, and no memory image has been taken yet. You are about to apply the action below. Rate it from 1 (very ineffective) to 5 (very effective).

**Action:** Stop the instance right away to end the attacker's access, and then take an EBS snapshot of its volume.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0189 · Cloud Computing · Transfer Family setup order · ranking · difficulty 2

You are a consultant at a customer. The customer will let one partner upload files by SFTP to Amazon S3 with AWS Transfer Family and a service-managed identity provider. Its runbook says storage and permissions are created before any server. The partner will start production uploads only after one test file has worked. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Ask the partner to upload one test file to the server endpoint with its private key.
- B. Create the SFTP server with a service-managed identity provider and an endpoint type.
- C. Tell the partner to start the production uploads.
- D. Add a service-managed user with the IAM role, a home directory in the bucket, and the partner's SSH public key.
- E. Create the S3 bucket and an IAM role that Transfer Family can assume to reach the bucket.

## CL-0190 · Workstyles · Customer focus under conflict · short · difficulty 2

You are a consultant at a customer. Two customer managers disagree about a go-live date, and both have asked you to side with them in the same chat. Elena, the security manager, wants a new file transfer service kept off until her team finishes a review that needs five more working days. Tom, the business manager, says a contract penalty starts in three working days. The review is Elena's decision and the contract is Tom's concern. Both managers report to the same sponsor, Grace, the programme director, and the chat has only the three of you. Write a reply of two to four sentences to both of them that keeps both relationships and moves the issue forward.

Write your answer in your own words.

## CL-0191 · Cloud Computing · Validation needs a key · single · difficulty 2

You are a consultant at a customer. A DMS full load plus CDC task moves a PostgreSQL database to Amazon Aurora PostgreSQL, and data validation is on. After the full load, validation does not cover one table, a log table that has no primary key and no unique index. The customer's auditor requires proof that rows match for every migrated table. The customer owns the database and agrees to change that table. What should you do?

Choose one:

- A. Raise the replication instance size and restart the task, because validation skips tables when the instance memory is short.
- B. Add a primary key or a unique index to that table on the source and the target, then let validation run on it.
- C. Replace the table with a view on the source and the target, because DMS validates views as well as tables.
- D. Set the task to limited LOB mode and reload the table, because validation runs only on tables in that LOB mode.

## CL-0192 · Information Security · Recovery after ransomware · ranking · difficulty 2

You are a consultant at a customer. Ransomware encrypted the files on 12 Amazon EC2 file servers. The servers are contained and the evidence is collected. The customer's plan follows the recovery guidance in the AWS Security Incident Response Guide whitepaper. Rank these five actions in the order they must be done, first to last.

Rank from first/best to last/worst:

- A. Hold a lessons-learned review and update the incident response plan.
- B. Restore the servers from the chosen backup.
- C. Confirm that the chosen backup is safe and not affected by the incident.
- D. Test that the restored servers work properly, and monitor them.
- E. Find the time of the first malicious event in the root cause analysis, and choose a backup from before that time.

## CL-0193 · Cloud Computing · DMS Serverless cost during full load · rating · difficulty 3

You are a consultant at a customer. The customer will move a 5 TB MySQL database to Amazon Aurora MySQL with AWS DMS Serverless. The full load will take about 20 hours. Dana, the customer's finance vice president, asked you to say what happens to cost during the load. A colleague proposes the action below. Rate it from 1 (very ineffective) to 5 (very effective).

**Action:** Set the replication to a minimum of 1 DCU and a maximum of 16 DCU, and tell Dana that cost will fall during the 20-hour full load because the replication scales down while it runs.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0194 · Technical Communication · Declining extra work in writing · short · difficulty 2

You are a consultant at a customer. Your contract covers moving 20 databases with AWS DMS. Sam, the customer's project manager, writes: "Please also rewrite the application's reporting screens this month, at no extra charge, with the same team." Rewriting screens is outside the contract, your team has no free capacity before the cutover, and your manager has said any extra work needs a written change request that she approves. Write a reply of two to four sentences to Sam. It must decline doing the work for free in the current plan and offer a clear next step.

Write your answer in your own words.

## CL-0195 · Cloud Computing · Ordering by conversion effort · ranking · difficulty 2

You are a consultant at a customer. The customer has four Oracle databases to move to Amazon Aurora PostgreSQL. DMS Schema Conversion assessment reports show these results, counted in database objects. DB-1: all objects convert automatically. DB-2: 40 objects need simple actions, and none need medium or complex actions. DB-3: 5 objects need simple actions and 3 need medium-complexity actions, and none need complex actions. DB-4: 1 object needs complex actions, and all others convert automatically. The customer ranks conversion effort by the highest complexity level found in a database. If two databases share that level, the one with more objects at that level is harder. The customer will migrate from the lowest expected conversion effort to the highest. Rank the four databases in that order.

Rank from first/best to last/worst:

- A. DB-3: 5 objects with simple actions, 3 with medium-complexity actions, none complex
- B. DB-1: all objects convert automatically
- C. DB-4: 1 object with complex actions, all others automatic
- D. DB-2: 40 objects with simple actions, none medium or complex

## CL-0196 · Information Security · Evidence retention lock · single · difficulty 2

You are a consultant at a customer. The customer will keep disk images collected during security incidents in an Amazon S3 bucket. Its policy says each image must be kept for seven years from the day of upload, and that no user, including administrators and the account root user, may delete an image or shorten its retention during that time. S3 Versioning is on for the bucket. Which setting meets the policy?

Choose one:

- A. S3 Object Lock in compliance mode with a seven-year retention period
- B. S3 Object Lock in governance mode with a seven-year retention period, and a rule that only the security team may bypass it
- C. S3 Object Lock legal hold on every object, removed only by the security team after seven years
- D. A bucket policy that denies the delete action to every principal except the security team's role, for seven years

## CL-0197 · Cloud Computing · Oracle change reader choice · single · difficulty 3

You are a consultant at a customer. The customer will move an Oracle database to Amazon Aurora PostgreSQL with AWS DMS using CDC. The source stores its redo logs on Oracle ASM, creates a high volume of redo log data, and must feed four DMS tasks at the same time. DMS reads changes with Oracle LogMiner by default. Which choice does AWS guidance support?

Choose one:

- A. Keep LogMiner, because it is the only reader that supports ongoing changes for Oracle.
- B. Keep LogMiner and run the four tasks one after another to lower the load.
- C. Use Binary Reader, because several tasks, a high redo volume and ASM are cases it fits.
- D. Turn off supplemental logging, so that the source writes less redo data for DMS to read.

## CL-0198 · Cloud Computing · Schema Conversion project order · ranking · difficulty 2

You are a consultant at a customer. The customer will convert an Oracle schema to Amazon Aurora PostgreSQL with DMS Schema Conversion. It wants to know the amount of manual work before any converted code is created, and it will apply converted code to the target only after review. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Convert the source schema and edit the converted code.
- B. Create the migration project that brings together the two data providers and the instance profile.
- C. Apply the converted code to the target database.
- D. Create the instance profile, and the source and target data providers with their secrets in AWS Secrets Manager.
- E. Generate the assessment report and read its action items.

## CL-0199 · Information Security · Revoking role credentials · rating · difficulty 2

You are a consultant at a customer. CloudTrail shows that temporary credentials issued to an IAM role used by a retired batch job are being used from an unknown IP address to list S3 buckets. The batch job no longer runs, so removing the role's permissions affects no business process. The role's trust policy allows only the batch service to assume it. The customer's incident plan lets you contain this role, and finding how the credentials leaked is a separate task. The security team wants the CloudTrail logs kept. Rate the proposed action from 1 (very ineffective) to 5 (very effective).

**Action:** Update the role's permissions policy to remove all permissions, then revoke the role's temporary security credentials, and keep the CloudTrail logs unchanged for the investigation.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0200 · Workstyles · Customer focus under conflict · rating · difficulty 2

You are a consultant at a customer. Rosa, the customer's finance lead, writes angrily that the monthly cloud cost report is wrong again, and that she must send it to her board tomorrow. She has said she needs to know by noon today what she can send to her board. You do not yet know the cause. Your manager has asked you to own this issue. You propose the reply below. Rate it from 1 (very ineffective) to 5 (very effective).

**Action:** Reply: "I am sorry about this, Rosa. I own this issue and I am looking into the cause now. I will update you as soon as I know more."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

