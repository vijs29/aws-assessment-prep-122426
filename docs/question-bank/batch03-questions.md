# Question bank — batch 3 (CL-0051 to CL-0075): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0051 · Cloud Computing · Archive storage class choice · ranking · difficulty 2

You are a consultant at a customer, a hospital group. The customer keeps 200 TB of medical imaging studies that are older than seven years. On average a study is read less than once a year, when a legal request arrives. The legal team accepts a wait of up to 24 hours before a study can be read, and no application reads these studies in real time. The team will always use the Standard retrieval option for a restore, and the customer wants the lowest storage cost that still meets the 24-hour wait. The customer wants the S3 storage class that AWS designs for data this old and this rarely read. Rank these five S3 storage classes from best fit to worst fit.

Rank from first/best to last/worst:

- A. S3 Standard
- B. S3 Standard-IA
- C. S3 Glacier Instant Retrieval
- D. S3 Glacier Flexible Retrieval
- E. S3 Glacier Deep Archive

## CL-0052 · Cloud Computing · Lifecycle transition rules · single · difficulty 2

You are a consultant at a customer, an online retailer. The customer stores application logs, all larger than 1 MB, in one S3 bucket. Its draft S3 Lifecycle rule moves objects in three steps: to S3 Standard-IA on day 7, to S3 Glacier Flexible Retrieval on day 120, and to S3 Glacier Instant Retrieval on day 400. The auditors need to read year-old logs in milliseconds, which is the reason for the last step. Which statement about this draft rule is correct?

Choose one:

- A. The first step is rejected, because objects must stay in S3 Standard for 90 days before a move to S3 Standard-IA.
- B. The third step is accepted, because a rule can move objects from S3 Glacier Flexible Retrieval to S3 Glacier Instant Retrieval.
- C. The third step is not supported, because a rule can move objects out of S3 Glacier Flexible Retrieval only to S3 Glacier Deep Archive.
- D. The second step is rejected, because objects can move to S3 Glacier Flexible Retrieval only straight from S3 Standard.

## CL-0053 · Cloud Computing · EBS volume type for a database · ranking · difficulty 2

You are a consultant at a customer, a payments company. The customer is moving a database to Amazon EC2, on an instance type built on the Nitro System. The data volume must deliver 100,000 IOPS and consistent sub-millisecond latency (average under 500 microseconds). The volume is not a boot volume. Rank these four EBS volume types from best fit to worst fit.

Rank from first/best to last/worst:

- A. General Purpose SSD (gp3)
- B. Provisioned IOPS SSD (io2)
- C. Throughput Optimized HDD (st1)
- D. Cold HDD (sc1)

## CL-0054 · Information Security · Cross-account KMS key use · single · difficulty 2

You are a consultant at a customer. The customer's data account, 1111, owns a customer managed KMS key. The key policy has a statement that allows the whole analytics account, 2222, to use kms:Decrypt and kms:GenerateDataKey with the key. An analytics engineer uses a role in account 2222 that has no KMS permissions in its IAM policies. The engineer gets an access denied error when calling kms:Decrypt with the key. Which change fixes the error and keeps permissions to a minimum?

Choose one:

- A. Add a statement to the key policy in account 1111 that names the engineer's role and allows kms:*.
- B. Move the engineer's role into account 1111, because a role cannot use a key that another account owns.
- C. Replace the key policy with the default key policy, so that IAM policies in account 1111 control the key.
- D. Attach an IAM policy to the role in account 2222 that allows kms:Decrypt on the key's ARN.

## CL-0055 · Cloud Computing · EBS Multi-Attach limits · rating · difficulty 2

You are a consultant at a customer, a manufacturer. The customer runs two application servers, one in Availability Zone AZ-a and one in AZ-b, so that one survives a zone failure. The team wants both servers to read and write the same block volume at the same time. A teammate proposes the plan below. Rate how effective the plan is.

**Action:** Create one gp3 volume in AZ-a and turn on Multi-Attach for it. Attach it to both servers, format it as ext4, and mount it on both servers.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0056 · Technical Communication · Status update on a late file migration · short · difficulty 2

You are a consultant at a customer. You are moving 12 department file shares from old Windows servers to a new file system on AWS. Eight shares are finished and people already use them. The other four shares were due to finish this Friday, but the first copy is slower than planned, because the office network link is shared with daily work. At the current speed the four shares will finish next Tuesday. Nothing has been lost, and the old servers still work. Priya, the customer's operations director, is not technical. Write a status update of three to five sentences that you send to Priya today.

Write your answer in your own words.

## CL-0057 · Cloud Computing · Encrypting an unencrypted EBS volume · ranking · difficulty 3

You are a consultant at a customer, a law firm. An EC2 instance has one unencrypted data volume that holds a reference library that never changes. The firm's policy now requires every volume to be encrypted with a customer managed KMS key. The firm's runbook makes the new volume from an encrypted copy of a snapshot, not straight from the unencrypted snapshot, and creates it in the same Availability Zone as the instance. The instance may be stopped only for the volume swap itself. Rank these five actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Create an encrypted copy of the snapshot that uses the customer managed KMS key.
- B. Create a snapshot of the unencrypted volume.
- C. After the application has been checked, delete the old unencrypted volume.
- D. Stop the instance, detach the old volume, attach the new volume, and start the instance.
- E. Create a new volume from the encrypted snapshot copy.

## CL-0058 · Cloud Computing · Fast snapshot restore · single · difficulty 2

You are a consultant at a customer, a media company. Every night the customer creates 8 EBS volumes from one 100 GiB snapshot within a few minutes for a render job, 4 in AZ-a and 4 in AZ-b. Each volume is provisioned with 16,000 IOPS. The first read of each block is slow. The customer wants every volume to deliver its full provisioned performance from the first read, and wants to pay for as little as possible among the designs that do this. Which change meets this?

Choose one:

- A. Enable fast snapshot restore for the snapshot in AZ-a only, because the setting then applies to the whole Region.
- B. Enable fast snapshot restore for the snapshot in both AZ-a and AZ-b before the nightly restore.
- C. Enable fast snapshot restore on each of the 30 volumes after the volumes are created from the snapshot.
- D. Raise the provisioned IOPS of each volume above 64,000, so that the volumes are fully initialized when created.

## CL-0059 · Information Security · Secrets Manager rotation steps · ranking · difficulty 2

You are a consultant at a customer, a software vendor. The customer keeps the API key for a partner service in AWS Secrets Manager. The partner service is not a type that Secrets Manager rotates by itself, so the team is writing its own Lambda rotation function. Rank these four steps in the order that Secrets Manager runs them in the rotation function.

Rank from first/best to last/worst:

- A. Change the key in the partner service so that it accepts the new value.
- B. Create a new version of the secret that holds the new value, with the label AWSPENDING.
- C. Move the label AWSCURRENT to the new version of the secret.
- D. Test the new version of the secret against the partner service.

## CL-0060 · Cloud Computing · Managed file system for Windows shares · ranking · difficulty 2

You are a consultant at a customer, an accounting firm. The firm's 300 Windows users reach their department shares over SMB, sign in with Microsoft Active Directory, and rely on Windows access control lists. The firm wants to replace its old file servers with a managed AWS file system with as few changes for users as possible. The file system must keep working if one Availability Zone fails. Rank these four options from best fit to worst fit, so that an option that meets more of the stated needs ranks higher.

Rank from first/best to last/worst:

- A. Amazon FSx for Windows File Server
- B. Amazon FSx for NetApp ONTAP
- C. Amazon FSx for OpenZFS
- D. Amazon FSx for Lustre

## CL-0061 · Workstyles · Finishing hard work under load · short · difficulty 2

You are a cloud engineer on a project team. It is Thursday at 4 pm. The team must finish a rehearsal of a storage migration and the final runbook by Friday at 9 am. Two of the five rehearsal scripts fail, and they block the runbook. Your teammate Sam is out sick, and Sam's part of the runbook is now on your list. Your normal workday ends at 5 pm, and working later is your choice if you tell your lead. Write a reply of two to four sentences to your delivery lead, Mara, that says what you will do and what you need from her.

Write your answer in your own words.

## CL-0062 · Cloud Computing · Shared file system across zones · ranking · difficulty 2

You are a consultant at a customer, a research company. About 200 Linux servers in three Availability Zones must share one file system over NFS. The application cannot be changed. The file system must keep working if one Availability Zone fails. The team has no storage administrators and wants the simplest service to run. It does not need SMB, iSCSI or NetApp features. Rank these four options from best fit to worst fit, so that an option that meets more of the stated needs ranks higher.

Rank from first/best to last/worst:

- A. Amazon EFS Regional file system
- B. Amazon FSx for NetApp ONTAP file system in a Multi-AZ deployment
- C. Amazon EFS One Zone file system
- D. One EBS io2 volume with Multi-Attach, attached to all servers

## CL-0063 · Cloud Computing · EFS lifecycle and throughput mode · rating · difficulty 3

You are a consultant at a customer. The customer's shared project files are on an Amazon EFS file system that uses Provisioned throughput. The customer wants lower storage cost. Most files are not read after 30 days, and the customer expects most of the saving to come from those files. The customer has said that it will not change the throughput mode. A teammate proposes the plan below. Rate how effective the plan is.

**Action:** Turn on lifecycle management so that files not read for 30 days move to EFS Infrequent Access and files not read for 90 days move to EFS Archive. Keep the Provisioned throughput mode.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0064 · Cloud Computing · High-speed file system for batch jobs · single · difficulty 2

You are a consultant at a customer, a genomics lab. Each night 400 Linux servers read 30 TB of input data from an S3 bucket, run for six hours, and write results. The servers need a shared POSIX file system with high throughput and sub-millisecond latency. The input data stays in S3, and the results must be kept after the job. If a job is interrupted, the team simply starts it again. Which design fits?

Choose one:

- A. Create an FSx for Lustre Scratch 2 file system linked to the S3 bucket, and keep the results only on the file system.
- B. Create an FSx for OpenZFS file system and rely on its automatic S3 import, because only OpenZFS imports S3 data on its own.
- C. Create an FSx for NetApp ONTAP file system and mount it on the 400 servers with the open-source Lustre client.
- D. Create an FSx for Lustre Scratch 2 file system linked to the S3 bucket, and write the results back to S3 before the job ends.

## CL-0065 · Cloud Computing · Intelligent-Tiering and small objects · single · difficulty 2

You are a consultant at a customer, a photo-sharing service. The customer stores 50 million objects in one S3 bucket and cannot predict how often each object is read. About 40 percent of the objects are thumbnails of 20 KB each. The rest are images of 3 MB or more. The customer plans to move everything to S3 Intelligent-Tiering to cut storage cost automatically, and asks what will happen to the thumbnails. What do you tell them?

Choose one:

- A. Objects under 128 KB are not monitored. They stay in the Frequent Access tier and never move to cheaper tiers.
- B. The thumbnails move to the Infrequent Access tier after 30 days without access, in the same way as the larger objects.
- C. The thumbnails move to the Archive Instant Access tier after 90 days without access, in the same way as the larger objects.
- D. The thumbnails are rejected by S3 Intelligent-Tiering, so the customer must keep them in S3 Standard and exclude them.

## CL-0066 · Technical Communication · Explaining why savings are delayed · short · difficulty 2

You are a consultant at a customer. The customer is moving 400 TB of old project records, in 30 record groups, from S3 Standard to S3 Glacier Deep Archive to cut storage cost. The move was due to start this week, and you have paused it. The customer's legal team is checking whether 2 of the 30 groups are under a legal hold, and the legal team will answer next Wednesday. Records in Deep Archive take hours to read, which could be too slow for a court request on those two groups. The other 28 groups are not affected, and you can start moving them tomorrow if Omar agrees. Omar, the customer's finance director, is not technical and asks: "Why have the savings not started?" Write a reply of two to four sentences to Omar.

Write your answer in your own words.

## CL-0067 · Cloud Computing · Storage class for recreatable data · ranking · difficulty 2

You are a consultant at a customer, an e-commerce company. The company keeps product thumbnails that its pipeline can recreate from the original photos at any time. Each thumbnail is about 300 KB and is kept for years. Each thumbnail is read about once every two months, and the website needs each read to return in milliseconds. The company wants the lowest storage cost that still meets this. Rank these four S3 storage classes from best fit to worst fit.

Rank from first/best to last/worst:

- A. S3 Standard
- B. S3 Standard-IA
- C. S3 Glacier Flexible Retrieval
- D. S3 One Zone-IA

## CL-0068 · Cloud Computing · Archive retrieval times · ranking · difficulty 2

You are a consultant at a customer, a bank. The customer's disaster-recovery runbook lists the ways to read archived data. The runbook author asks you to order them so that the option with the shortest typical time to read an object after the request is listed first. Rank these five options from the shortest to the longest typical time.

Rank from first/best to last/worst:

- A. Restore an object from S3 Glacier Flexible Retrieval with Standard retrieval
- B. Read an object stored in S3 Glacier Instant Retrieval
- C. Restore an object from S3 Glacier Deep Archive with Bulk retrieval
- D. Restore an object from S3 Glacier Flexible Retrieval with Expedited retrieval
- E. Restore an object from S3 Glacier Deep Archive with Standard retrieval

## CL-0069 · Cloud Computing · Backup Vault Lock · rating · difficulty 3

You are a consultant at a customer, an insurer. The customer's security lead, Hana, requires that backups in one AWS Backup vault cannot be deleted by anyone, including account administrators, for at least 35 days. The vault is new and holds no recovery points yet. Hana has approved compliance mode and knows that it becomes permanent. The vault's backup plans keep each recovery point for between 35 and 100 days. A teammate proposes the plan below. Rate how effective the plan is.

**Action:** Set the vault lock in compliance mode with a minimum retention of 35 days and a grace time of 3 days. Use the three days to run one backup and one restore test. Then tell Hana that after day 3 nobody, including AWS, can remove the lock.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0070 · Information Security · KMS Encrypt size limit · rating · difficulty 2

You are a consultant at a customer, a logistics company. Developers must encrypt report files of about 50 MB each before an application they wrote stores them in S3. The customer wants the key kept in AWS KMS. A developer proposes the plan below. Rate how effective the plan is.

**Action:** Call the KMS Encrypt operation with the customer managed key once for each whole 50 MB file, and store the ciphertext that it returns.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0071 · Information Security · Retiring a KMS key safely · ranking · difficulty 3

You are a consultant at a customer, a utility company. A customer managed KMS key named archive-key is believed to be unused, but it may still protect some S3 objects and EBS snapshots. Data encrypted under a deleted key can never be read again. The customer wants to remove the key with as little risk as possible. It will accept no outage for any use that the first review finds, and its change rules require a disable-and-watch period before deletion is scheduled. Rank these four actions in the order they must be done, first to last.

Rank from first/best to last/worst:

- A. Disable the key to expose uses that the review missed, and watch for errors for an agreed period.
- B. Find which resources and applications use the key, for example from CloudTrail records and resource settings.
- C. Schedule deletion with a waiting period, and set a CloudWatch alarm that warns if anything tries to use the key.
- D. Re-encrypt or copy every data set that the review showed is still needed, so that it is under another key.

## CL-0072 · Information Security · S3 Bucket Keys and existing objects · rating · difficulty 2

You are a consultant at a customer, a streaming company. The customer's S3 bucket uses SSE-KMS and holds 300 million existing objects. The monthly AWS KMS request cost is high, and about 90 percent of it comes from reads of the existing objects. New objects are written at a low rate and cause only a small part of the requests. Lena, the customer's finance manager, asks what can be done. A teammate proposes the plan below. Rate how effective the plan is.

**Action:** Turn on S3 Bucket Keys for the bucket today, take no action on the existing objects, and tell Lena that the KMS cost will fall by up to 99 percent next month.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0073 · Information Security · ACM renewal and DNS validation · single · difficulty 2

You are a consultant at a customer, a travel booking site. The customer's public ACM certificate for www.example.com is attached to an Application Load Balancer and was issued with DNS validation. A DNS cleanup removed the ACM validation CNAME record from the public DNS zone. The certificate expires in 40 days and ACM has not renewed it. The customer asks what to do. Which action is correct?

Choose one:

- A. Request a new certificate for the same name and attach it, because ACM cannot renew a certificate whose validation record was removed.
- B. Add the same ACM validation CNAME record back to the public DNS zone, so that ACM can validate the domain and renew the certificate.
- C. Export the certificate and install it on the load balancer by hand, because ACM does not renew a certificate that is in use.
- D. Remove the certificate from the load balancer, because ACM renews a certificate only while no AWS service uses it.

## CL-0074 · Workstyles · Finishing hard work under load · rating · difficulty 2

You are a cloud engineer on a migration team. The cutover weekend starts on Saturday. On Thursday morning you own three tasks: a data check of the copied files (four hours, and it blocks the cutover), a rollback checklist (two hours, and the customer's change board requires it), and a clean-up of old test folders (one hour, not needed for the cutover). Your lead, Mara, is in meetings until Friday and has not set a priority order, but she answers chat messages within the hour. You consider the plan below. Rate how effective the plan is.

**Action:** Finish the data check first, then the rollback checklist, and leave the clean-up until after the weekend. Tell Mara on Friday, when she is out of her meetings, that the two required tasks are done.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0075 · Cloud Computing · Cross-Region replication of existing data · ranking · difficulty 3

You are a consultant at a customer, a software company. The customer has a production S3 bucket in one Region. It has versioning turned on and holds 40 TB of existing objects. For disaster recovery, all existing objects and all new objects must also be stored in a new bucket in another Region in the same account. The team writes the replication role's policy only after both buckets exist, and it copies the existing objects with a separate job after the replication rule is saved. Rank these five actions in the order they must be done, first to last.

Rank from first/best to last/worst:

- A. Run an S3 Batch Replication job for the objects that existed before the rule.
- B. Create the IAM role that S3 uses to replicate objects on the customer's behalf.
- C. Check the replication status of a sample of old and new objects.
- D. Create the destination bucket in the other Region with versioning turned on.
- E. Create a replication rule on the source bucket that sends objects to the destination bucket.

