# Question bank — batch 8 (CL-0176 to CL-0200): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0176 — B

AWS says DMS supports basic schema migration, including creation of tables and primary keys, and that it does not propagate items such as stored procedures. AWS also says DMS Schema Conversion converts tables, views, stored procedures, functions and other objects, and lists Oracle to Aurora PostgreSQL as a supported pair. A premigration assessment only evaluates a task to find problems before it runs; it does not convert code. Options A and D wrongly say that DMS creates the stored procedures, and option C wrongly says that an assessment converts them.

Sources:
- DMS best practices: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_BestPractices.html
- Converting database schemas using DMS Schema Conversion: https://docs.aws.amazon.com/en_us/dms/latest/userguide/CHAP_SchemaConversion.html
- Specifying, starting, and viewing premigration assessment runs: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.PremigrationAssessmentRuns.html

## CL-0177 — C, B, D, E, A

Firm part of the order: C before B follows the runbook rule in the stem. B before D because AWS requires the endpoints and the replication instance before a task is created. D before E before A follows from the stem: the switch happens only after the data is shown to match.

AWS says to create a source endpoint, a target endpoint and a replication instance before you create a migration task. AWS says a full load plus CDC task migrates existing data and then applies the changes made on the source. AWS says validation begins after the full load of a table and compares incremental changes for a CDC-enabled task. DMS Schema Conversion runs in a migration project, which AWS says does not use a replication instance, so the order of schema conversion and instance creation is not fixed by AWS; the stem's runbook rule fixes it. That the check comes right before the switch is judgment, not an AWS statement.

Sources:
- Creating a task: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.Creating.html
- Creating tasks for ongoing replication using AWS DMS: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html
- AWS DMS data validation: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html
- Working with data providers, instance profiles, and migration projects in AWS DMS: https://docs.aws.amazon.com/dms/latest/userguide/migration-projects.html
- Converting database schemas using DMS Schema Conversion: https://docs.aws.amazon.com/en_us/dms/latest/userguide/CHAP_SchemaConversion.html

## CL-0178 — D, E, C, B, A

Firm part of the order: The stem states the plan's order for D, E, C and B, and says analysis (A) starts after isolation.

The AWS guide lists these steps for an EC2 instance: acquire metadata, enable instance protections such as termination protection and tags, acquire an EBS snapshot, acquire memory, optionally do live response, decommission, and isolate or contain the instance by ending and preventing current and future connections. AWS says it is essential to capture memory before live response, isolation or shutdown, to keep volatile data. AWS also says analysis should be done only on exact replicas of the collected artifacts, and that evidence should be copied to a central cloud account dedicated to response.

Sources:
- AWS Security Incident Response Guide: https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/aws-security-incident-response-guide.pdf

## CL-0179 — D

AWS says that for CDC the source needs binlog_format set to ROW. AWS says STATEMENT can cause inconsistency on the target, and that MIXED does the same because the database engine automatically switches to STATEMENT-based logging. AWS also says to set binlog_row_image to FULL and recommends keeping binary logs for 86400 seconds (one day) or longer on MySQL 8.0. SUPER is needed only for MySQL versions before 5.6.6, so it does not help. A full-load-only task would break the stated need to keep the source online until the switch.

Sources:
- Using a MySQL-compatible database as a source for AWS DMS: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.MySQL.html
- Creating tasks for ongoing replication using AWS DMS: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html

## CL-0180 — model reply below

Model reply: Hello Priya, I cannot confirm Friday night, and I want to explain why. Our validation report shows row mismatches in 14 of the 600 tables, and your own cutover rule says we do not switch while mismatches are open. My team will fix those tables and re-run validation by Thursday noon, and I will send you a written status that afternoon. For the board on Monday, you can say the cutover is on hold until the mismatches are closed, and that a new date will follow once validation is clean.

A good reply includes:
- Declines the Friday date plainly and politely, without a long apology
- States the facts: 14 of 600 tables with mismatches and the customer's own cutover rule
- Names an owner and a date for the next step (the team fixes and re-runs validation by Thursday noon; written status that afternoon)
- Does not promise a new cutover date, and gives Priya something she can tell the board
- No blame and no unexplained jargon

This is a judgment question, not an AWS statement. A good decline says no early, gives the facts in numbers, points to a rule the reader already accepts, names who does what and by when, and gives the reader a message for her own audience. It avoids blame and technical terms such as row-level comparison details.

Sources: none (judgment question)

## CL-0181 — 5 (accepted: 4 to 5)

AWS says limited LOB mode lets DMS pre-allocate memory and load LOB data in bulk, can be much faster than full LOB mode, and is recommended whenever possible. LOBs larger than Max LOB size are truncated, but the largest value here is 30 KB, so nothing is truncated. For an Oracle source, AWS says LOBs are treated as VARCHAR whenever possible and that a limited LOB size of less than 32 K is optimal, so 31 KB fits both needs: no truncation and the fastest load.

Sources:
- Setting LOB support for source databases in an AWS DMS task: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.LOBSupport.html

## CL-0182 — A

AWS states that AWS Snowball Edge is no longer available to new customers and that AWS no longer offers any Snow Family devices for new customers to order. AWS names AWS DataSync as an online option and suggests using it with a Direct Connect hosted connection to overcome bandwidth limits. AWS describes Data Transfer Terminal as a physical location where you bring your data storage devices, so option C is wrong: it needs travel and storage devices, which this customer does not have. The time fit is arithmetic from the stem, not an AWS statement: a fully used 10 Gbps link moves 600 TB in about six days, and even at one quarter of that rate the transfer takes about three weeks, within the roughly ten weeks left after the connection is ready.

Sources:
- AWS Snowball Edge availability change: https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html
- AWS Data Transfer Terminal FAQs: https://aws.amazon.com/data-transfer-terminal/faqs
- What is Data Transfer Terminal?: https://docs.aws.amazon.com/datatransferterminal/latest/userguide/what-is-dtt.html

## CL-0183 — 1 (accepted: 1 to 2)

This is a judgment question, not an AWS statement. The facts may be correct, but the email blames the customer's team in front of the director, refuses ownership, and offers no next step. Marcus is already under pressure, and the copy to his director makes it worse. A strong reply would state the cause as a fact without blame, offer a new window, and speak to Marcus first.

Sources: none (judgment question)

## CL-0184 — E, A, D, C, B

Firm part of the order: All five positions follow from dependencies: the NFS location needs an agent, a task needs its locations, a run needs a task, and the review needs a run.

AWS says DataSync needs an agent to access an NFS file server, and that you choose the agent when you create the NFS location. A task consists of a source location, a destination location and task options, and a task execution is one run of that task. AWS says a bandwidth limit can be set when creating, editing or starting a task. AWS says DataSync can verify data at the end of a transfer by comparing checksums of the source and the destination. That the customer reviews this result after the run and before the switch follows from the stem.

Sources:
- Configuring AWS DataSync transfers with an NFS file server: https://docs.aws.amazon.com/en_us/datasync/latest/userguide/create-nfs-location.html
- Creating a task for transferring your data: https://docs.aws.amazon.com/datasync/latest/userguide/create-task-how-to
- Setting bandwidth limits for your AWS DataSync task: https://docs.aws.amazon.com/datasync/latest/userguide/configure-bandwidth.html
- Configuring how AWS DataSync verifies data integrity: https://docs.aws.amazon.com/datasync/latest/userguide/configure-data-verification-options.html

## CL-0185 — D

AWS says log file integrity validation lets you determine whether a log file was modified, deleted or unchanged after CloudTrail delivered it. CloudTrail hashes each log file with SHA-256, delivers a signed digest file every hour, and signs with SHA-256 with RSA. AWS says enabling the feature delivers digest files but does not itself validate them, so a later validation run is needed. Encryption, access logs and alarms do not give signed proof that a file is unchanged; that comparison is judgment, not an AWS statement.

Sources:
- Validating CloudTrail log file integrity: https://docs.aws.amazon.com/en_us/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html

## CL-0186 — C

AWS says a public endpoint cannot have a static IP address attached and that the IP addresses AWS provides are subject to change. AWS says a VPC endpoint with internet-facing access is reachable over the internet and from VPC-connected environments, such as an on-premises data center over Direct Connect or VPN, and that Elastic IP addresses attached to it do not change. An internal VPC endpoint is reachable only from within the VPC and VPC-connected environments, so the partner could not use it over the internet. AWS says VPC_ENDPOINT is deprecated and cannot be used to create new servers.

Sources:
- Configuring an SFTP, FTPS, or FTP server endpoint: https://docs.aws.amazon.com/transfer/latest/userguide/sftp-for-transfer-family.html

## CL-0187 — C, A, E, D, B

Firm part of the order: C first, then A before E as AWS states, and D right before B as AWS states. D after E is judgment: the triggers should not fire on replicated changes.

AWS recommends dropping or delaying secondary indexes, referential integrity constraints and triggers during a full load, because indexes add maintenance overhead. For a full load plus CDC task, AWS recommends adding secondary indexes before the CDC phase, and the AWS Knowledge Center says to add them after the full load completes but before the task applies cached changes. AWS says to enable triggers right before the cutover. That the triggers are enabled after the cached changes are applied is judgment, not an AWS statement.

Sources:
- DMS best practices: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_BestPractices.html
- When can I add secondary objects to a target database during AWS DMS migration?: https://aws.amazon.com/premiumsupport/knowledge-center/dms-secondary-objects-target/

## CL-0188 — 2 (accepted: 1 to 3)

AWS says it is essential to capture memory before live response, isolation or shutdown, to keep volatile data, and that shutting down a resource prevents volatile forensic data from being obtained. EBS snapshots hold only data written to the volume, so the snapshot does not replace a memory image. The action does contain the instance and keeps the disk, so it is not a 1. A better action is to capture memory first and then isolate the instance with a security group.

Sources:
- AWS Security Incident Response Guide: https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/aws-security-incident-response-guide.pdf

## CL-0189 — E, B, D, A, C

Firm part of the order: E before B follows the runbook rule in the stem. B before D because the user is added to a server. D before A because the test needs the user, and C last because the stem says production starts only after the test.

The AWS getting-started page says that, as part of setup, you create an Amazon S3 bucket and an IAM role. It then lists creating an SFTP server with a service-managed identity provider and an endpoint type, adding a service-managed user, and transferring a file with a client. Adding the user needs the IAM role, a home directory in the bucket and the user's SSH public key. Production uploads come last because the stem says they start only after the test.

Sources:
- Getting started with AWS Transfer Family server endpoints: https://docs.aws.amazon.com/transfer/latest/userguide/getting-started.html

## CL-0190 — model reply below

Model reply: Elena and Tom, I do not want to pick a side, because you each hold a real concern: the security review is Elena's call and the contract date is Tom's. Elena, could you tell us today which review items must be finished before any partner can use the service, and could a limited start with one partner be safe if they are done? Tom, could you send me the contract clause by tomorrow so we can see what the penalty needs? I will prepare a one-page summary of both points for Grace on Thursday, in case the two of you need a joint decision.

A good reply includes:
- Does not take either side and says that each concern is real
- Respects who decides what: the review is Elena's, the contract is Tom's
- Asks a concrete question or proposes a concrete option, such as a limited start
- Gives an owner and a date for the next step
- Offers to prepare the facts and to bring in the shared sponsor, Grace, if no agreement is reached

This is a judgment question, not an AWS statement. The best reply stays neutral, names each person's concern in their own terms, and keeps decisions with the people who own them. It moves the issue forward with a concrete option and a dated next step, and it offers escalation to a shared sponsor without using it as a threat.

Sources: none (judgment question)

## CL-0191 — B

AWS says data validation requires that the table has a primary key or unique index. AWS also says DMS does not support data validation of views. Instance size and LOB mode are not the cause: the LOB page says only that a partial LOB size must match the limited LOB size when LOBs are validated. Adding a key is the change that meets the stated audit need.

Sources:
- AWS DMS data validation: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html
- Setting LOB support for source databases in an AWS DMS task: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.LOBSupport.html

## CL-0192 — E, C, B, D, A

Firm part of the order: E, C, B and D follow the AWS recovery text. A last follows the AWS statement that lessons are captured once resources are recovered.

AWS describes recovery as restoring systems to a known safe state, validating that backups are safe or unaffected by the incident prior to restoration, and testing to verify that the systems work properly after restoration. AWS says to use backups from before the first event timestamp identified in the root cause analysis, and to monitor restored systems to make sure the threat does not return. AWS says that once the resources have been recovered, lessons learned should be captured to update incident response policies, procedures and guides.

Sources:
- AWS Security Incident Response Guide: https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/aws-security-incident-response-guide.pdf

## CL-0193 — 2 (accepted: 1 to 3)

AWS says DMS Serverless provisions capacity between the minimum and maximum DCUs that you set, and that MySQL-compatible databases are supported sources. AWS also says serverless replications cannot autoscale down while a full load is in progress. So the promise to Dana is wrong, and finance would plan on a false saving. The setup itself is reasonable, so the action is not a 1.

Sources:
- AWS DMS Serverless components: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Serverless.Components.html

## CL-0194 — model reply below

Model reply: Hello Sam, thank you for trusting us with the reporting screens; they matter for your users. We cannot add that work to the current plan at no charge, because it is outside the contract and my team is fully used until the cutover. What I can do is send you a short change request by Friday that sets out the effort, cost and a possible start date after the cutover. My manager will review it and give you an answer within three working days of receiving your approval to proceed.

A good reply includes:
- Declines the free work plainly and politely
- Gives the reasons: outside the contract, and no free capacity before the cutover
- Offers the next step: a written change request, with an owner and a date
- Acknowledges the value of the request and keeps goodwill
- No blame, no unexplained jargon, two to four sentences

This is a judgment question, not an AWS statement. A good decline acknowledges the request, gives the real reasons in plain words, and does not leave the reader with only a no. The change request is the route the manager has set, so the reply names it with an owner and a date.

Sources: none (judgment question)

## CL-0195 — B, D, A, C

Firm part of the order: B has no manual actions. D's highest level is simple, A's is medium-complexity and C's is complex. The customer's rule in the stem makes a high count of simple objects (D) rank below a few medium ones (A).

AWS says the assessment report classifies every database object as automatically converted or as needing simple, medium-complexity or complex actions, and that an object is classified by the highest complexity among its action items. The ranking rule (highest level first, then count at that level) is the customer's rule in the stem, not an AWS statement. Under that rule the order is DB-1, DB-2, DB-3, DB-4, even though DB-2 has more objects to touch than DB-3 or DB-4.

Sources:
- Understanding conversion assessment report metrics: https://docs.aws.amazon.com/dms/latest/userguide/assessment-reports-understanding.html
- Creating database migration assessment reports with DMS Schema Conversion: https://docs.aws.amazon.com/dms/latest/userguide/assessment-reports.html

## CL-0196 — A

AWS says that in compliance mode a protected object version cannot be overwritten or deleted by any user, including the root user, and that its retention mode cannot be changed and its retention period cannot be shortened. In governance mode, users with the s3:BypassGovernanceRetention permission can override the lock. A legal hold has no expiry and can be placed and removed by any user with the s3:PutObjectLegalHold permission. A bucket policy is not an Object Lock setting and an administrator can change it; that comparison is judgment, not an AWS statement.

Sources:
- Locking objects with S3 Object Lock: https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html

## CL-0197 — C

AWS says DMS uses Oracle LogMiner by default and that you should use LogMiner unless you need to run several migration tasks on the source, the volume of changes or redo logs is high, or you use Oracle ASM. In those cases Binary Reader is the other option, set with extra connection attributes. AWS says DMS needs minimal supplemental logging on the source to capture ongoing changes, so turning it off breaks CDC. Running tasks one after another would not match the stated need for four tasks at the same time.

Sources:
- Using an Oracle database as a source for AWS DMS: https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.Oracle.html

## CL-0198 — D, B, E, A, C

Firm part of the order: D before B and B before the rest follow from the AWS definition of a project. E before A follows from the stem. C last follows from the stem.

AWS says a migration project describes the instance profile, the source and target data providers, and the secrets from AWS Secrets Manager, and that you create data providers and the instance profile before the project. AWS says the assessment report shows what converts automatically and what needs manual action, and the stem asks for that before conversion. AWS says that after conversion and review you either apply the converted code to the target or export it as SQL scripts, so applying comes after conversion.

Sources:
- Converting database schemas using DMS Schema Conversion: https://docs.aws.amazon.com/en_us/dms/latest/userguide/CHAP_SchemaConversion.html
- Working with data providers, instance profiles, and migration projects in AWS DMS: https://docs.aws.amazon.com/dms/latest/userguide/migration-projects.html
- Creating database migration assessment reports with DMS Schema Conversion: https://docs.aws.amazon.com/dms/latest/userguide/assessment-reports.html

## CL-0199 — 5 (accepted: 4 to 5)

AWS says that when you update the role's policy, the change affects all temporary credentials associated with the role, including those issued before the change, though it can take a few minutes. AWS says that after a policy update, revoking sessions immediately revokes all permissions of the role's issued credentials; the console attaches a deny policy to sessions issued before the revoke time. Sessions started after the revoke are not affected by that deny, which is why the permissions are removed first. Keeping CloudTrail logs unchanged preserves evidence; that is judgment, consistent with the AWS incident response guide.

Sources:
- Disabling permissions for temporary security credentials: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_control-access_disable-perms.html
- Revoke IAM role temporary security credentials: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html

## CL-0200 — 3 (accepted: 2 to 4)

This is a judgment question, not an AWS statement. The reply apologizes, takes ownership and starts work, which is good. It gives no time for the next update and no help for the board meeting tomorrow, so Rosa cannot plan. A stronger reply would give a time for the next update and say what she can send to her board if the corrected report is late.

Sources: none (judgment question)

