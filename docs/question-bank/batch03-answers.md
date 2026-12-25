# Question bank — batch 3 (CL-0051 to CL-0075): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0051 — E, D, C, B, A

Firm part of the order: The order follows the access frequency that AWS gives for each class. Deep Archive is for data read less than once a year, Flexible Retrieval for about once a year, Instant Retrieval for about once a quarter, Standard-IA for about once a month, and Standard for more than once a month.

AWS describes S3 Glacier Deep Archive for long-lived archive data accessed less than once a year, and says its Standard retrieval typically restores an object within 12 hours (Bulk takes up to 48 hours, which the stem excludes). It describes Flexible Retrieval for archive data accessed about once a year (AWS also says one to two times a year), Instant Retrieval for data accessed once a quarter, Standard-IA for data accessed once a month, and Standard for data accessed more than once a month. The stated 24-hour wait is longer than the 12-hour Standard retrieval, so Deep Archive meets the need. Ranking the classes by how well each matches this access pattern is this answer's reasoning, which follows those AWS descriptions. This is judgment, not an AWS statement, where it says that a class designed for less frequent access is a better fit.

Sources:
- Understanding and managing Amazon S3 storage classes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html
- Understanding S3 Glacier storage classes for long-term data storage: https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html

## CL-0052 — C

The AWS lifecycle page lists the supported transitions: S3 Glacier Flexible Retrieval can transition only to S3 Glacier Deep Archive, so the third step is not supported. S3 Standard-IA can transition to S3 Glacier Flexible Retrieval, so the second step is allowed. The first step is allowed: S3 Standard to S3 Standard-IA is a supported transition, and the page lists no required number of days in S3 Standard (AWS removed the old 30-day minimum on 2026-07-16, so a transition can happen from day 0). A rule that moves to S3 Glacier Instant Retrieval at day 120 instead would keep milliseconds access and be a supported path, because S3 Standard-IA can transition to it. That fix is this answer's reasoning, from the same page.

Sources:
- Transitioning objects using Amazon S3 Lifecycle: https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html
- Amazon S3 removes 30-day minimum for transitions to S3 Standard-IA and S3 One Zone-IA (Jul 16, 2026): https://aws.amazon.com/about-aws/whats-new/2026/07/s3-removes-30-day-transitions-standard-ia-one-zone-ia/
- Understanding and managing Amazon S3 storage classes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html

## CL-0053 — B, A, C, D

Firm part of the order: B is clearly first. The order of C and D, and of A before them, is judgment, because none of A, C or D can meet 100,000 IOPS.

AWS states that io2 volumes support up to 256,000 IOPS on Nitro-based instances and are designed to deliver an average latency under 500 microseconds for 16 KiB I/O. The gp3 maximum is 80,000 IOPS, so it cannot meet 100,000 IOPS. AWS lists st1 for big data, data warehouses and log processing, and sc1 for infrequently accessed data and the lowest cost. This is judgment, not an AWS statement: gp3 is an SSD type and is closer to the need than the two HDD types, and st1 ranks above sc1 because it is meant for throughput-heavy work and sc1 for rarely used data.

Sources:
- Amazon EBS volume types: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html

## CL-0054 — D

AWS states that for cross-account use of a KMS key, neither the key policy nor the IAM policy alone is sufficient. The key policy in the key's account must allow the external account, and IAM policies in the external account must delegate those permissions to its users and roles. The key policy already allows account 2222, so the missing piece is an IAM policy in account 2222 that allows only kms:Decrypt on that key. Option A grants far more than needed and does not add the IAM policy. Moving the role is not needed, and replacing the key policy does not help account 2222.

Sources:
- Allowing users in other accounts to use a KMS key: https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html

## CL-0055 — 1 (accepted: 1 to 2)

AWS states that Multi-Attach is supported for io2 and io1 volumes and not for gp3, and that a Multi-Attach volume attaches only to instances in the same Availability Zone, so a volume in AZ-a cannot be attached to a server in AZ-b. AWS also states that standard file systems such as ext4 and XFS are not designed for access by several servers at once, so a clustered file system is needed. The plan fails on three points, so it earns the lowest score.

Sources:
- Amazon EBS volume types: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html
- Attach an EBS volume to multiple EC2 instances using Multi-Attach: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes-multi.html

## CL-0056 — model reply below

Model reply: Hi Priya, eight of the twelve shares are finished and people are using them. The last four shares are late: the copy is slower than planned because the office network link is shared with daily work, so they will finish next Tuesday instead of this Friday. No data is lost, and the old servers keep working until the new ones are checked. I will send you a short update on Monday by noon.

A good reply includes:
- Eight of twelve shares are done and in use
- The other four shares are late and the new finish day is next Tuesday
- The cause is stated in plain words (shared office network link) without technical jargon
- Nothing is lost and the old servers still work
- A time or day for the next update

This is judgment, not an AWS statement. The best update leads with what is done, then gives the delay with the old and new dates, the cause in plain words, the effect on the business (none on data or daily work), and a fixed time for the next update. It uses no blame and no technical terms, and it is short enough to read at once.

Sources: none (judgment question)

## CL-0057 — B, A, E, D, C

Firm part of the order: Under the runbook in the stem, every step depends on the one before it, except that deleting the old volume last is a safety judgment.

AWS states that you cannot directly encrypt an existing unencrypted volume or snapshot. To encrypt a volume, you create a snapshot of it and use the snapshot to create a new encrypted volume. To encrypt an unencrypted snapshot, you create an encrypted copy of it. The runbook in the stem uses the second route: snapshot, encrypted copy (with the customer managed key), new volume from the copy. Only then is the swap done, so the outage is short. This is judgment, not an AWS statement: deleting the old volume comes last so that a way back exists until the application is checked.

Sources:
- Amazon EBS encryption: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html

## CL-0058 — B

AWS states that fast snapshot restore is enabled for a snapshot and Availability Zone pair, and that a volume gets it only when it is created from an enabled snapshot in one of the enabled zones. Volumes provisioned up to 64,000 IOPS get the full benefit, so 16,000 IOPS qualifies. Each volume created this way uses one volume creation credit, and the credit bucket for a 100 GiB snapshot holds MAX(1, MIN(10, 1024 / 100)) = 10 credits, so 8 volumes created together all get the benefit. AWS bills for each minute that fast snapshot restore is enabled for a snapshot in a zone, so enabling it in just the two zones that are used is the lowest cost that works. Enabling it on volumes after creation is not how the feature works, and raising IOPS above 64,000 is the case where AWS advises to initialize the volume.

Sources:
- Amazon EBS fast snapshot restore: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-fast-snapshot-restore.html
- Amazon EBS fast snapshot restore volume creation credits: https://docs.aws.amazon.com/ebs/latest/userguide/volume-creation-credits.html

## CL-0059 — B, A, D, C

AWS documents four steps in a rotation function: createSecret creates a new version with the label AWSPENDING, setSecret changes the credentials in the service, testSecret tests the new version, and finishSecret moves the label AWSCURRENT to the new version and adds AWSPREVIOUS to the old one. The order in the answer is that order.

Sources:
- Lambda rotation functions - AWS Secrets Manager: https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_lambda-functions.html
- Managed rotation for AWS Secrets Manager secrets: https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_managed.html

## CL-0060 — A, B, C, D

Firm part of the order: A and B come before C and D, and C comes before D because C meets one stated need (zone failure) and D meets none. A before B is judgment: AWS maps FSx for Windows File Server to Microsoft Windows Server, while ONTAP is a broader service.

AWS lists FSx for Windows File Server with SMB, Active Directory and Multi-AZ availability, and maps Microsoft Windows Server to it. FSx for NetApp ONTAP also supports SMB, Active Directory and Multi-AZ, but AWS maps NetApp ONTAP and other NAS appliances to it, and it adds NFS and iSCSI that this customer does not need. FSx for OpenZFS supports NFS only and has no Active Directory support, but it has a Multi-AZ option, so it meets one need. FSx for Lustre uses a POSIX-compliant protocol, has no Active Directory support and is Single-AZ only, so it meets none of the stated needs. This is judgment, not an AWS statement, where it ranks A before B.

Sources:
- Choosing an Amazon FSx file system: https://aws.amazon.com/fsx/when-to-choose-fsx/
- Amazon FSx for Windows File Server features: https://aws.amazon.com/fsx/windows/features/
- What is Amazon FSx for Lustre?: https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html
- What is Amazon FSx for OpenZFS?: https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/what-is-fsx.html

## CL-0061 — model reply below

Model reply: Mara, I will work tonight until the two failing scripts are fixed, because they block both the rehearsal and the runbook. I will send you a status note at 8 pm, and if anything is still at risk for the 9 am deadline I will tell you then, not in the morning. Please decide who can review Sam's part of the runbook tomorrow morning.

A good reply includes:
- The engineer commits to finish the hard work and starts with the two failing scripts that block everything
- A fixed time for a status note
- Any risk to the 9 am deadline is raised early, not at the deadline
- A clear request to the lead for something only she can decide (for example, who reviews Sam's part)

This is judgment, not an AWS statement. Industriousness here means taking on the hard, blocking work first and staying with it until it is done, without being asked. The best reply also keeps the lead informed with a fixed time and names the one decision the engineer needs, instead of staying silent or promising more than can be done.

Sources: none (judgment question)

## CL-0062 — A, B, C, D

Firm part of the order: A and B before C, and C before D, because C meets more of the stated needs than D. A before B is judgment, based on the stated wish for the simplest service.

AWS states that Regional EFS file systems store data across multiple Availability Zones, and that One Zone file systems are not resilient to the loss of the Availability Zone. AWS lists FSx for NetApp ONTAP with NFS and Multi-AZ availability, so it also meets the need. A Multi-Attach volume works only for instances in the same Availability Zone, up to 16 Nitro-based instances, so it cannot serve 200 servers in three zones. This is judgment, not an AWS statement, where it ranks A before B because ONTAP carries features the team does not need.

Sources:
- Features of Amazon EFS: https://docs.aws.amazon.com/efs/latest/ug/features.html
- Choosing an Amazon FSx file system: https://aws.amazon.com/fsx/when-to-choose-fsx/
- Attach an EBS volume to multiple EC2 instances using Multi-Attach: https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes-multi.html

## CL-0063 — 3 (accepted: 2 to 4)

AWS states that by default lifecycle management moves files not accessed in Standard for 30 days to Infrequent Access and files not accessed for 90 days to Archive. AWS also states that the EFS Archive storage class is supported on file systems with Elastic throughput, and that a file system with a lifecycle policy that moves data to Archive cannot be changed to Provisioned throughput. So the Archive part cannot be used with the throughput mode the customer keeps. The Infrequent Access part still works and gives much of the expected saving, so the plan is partly effective. It is not higher because the plan as written cannot be applied in full.

Sources:
- Managing storage lifecycle - Amazon EFS: https://docs.aws.amazon.com/en_us/efs/latest/ug/lifecycle-management-efs.html
- Features of Amazon EFS: https://docs.aws.amazon.com/efs/latest/ug/features.html

## CL-0064 — D

AWS states that FSx for Lustre is POSIX-compliant, provides sub-millisecond latencies, and, when linked to an S3 bucket, presents S3 objects as files and can write file system data back to S3. AWS states that scratch file systems are for temporary storage and shorter-term processing, and that data on them is not replicated and does not persist if a file server fails. Data repository associations are not available on Scratch 1, so the design uses Scratch 2. Because a rerun is acceptable, scratch fits, but the results must be written back to S3 to be kept. AWS lists NFS, SMB and iSCSI, not the Lustre client, for ONTAP. FSx for Lustre also imports S3 listings, so the claim that only OpenZFS imports S3 data is wrong.

Sources:
- What is Amazon FSx for Lustre?: https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html
- Choosing an Amazon FSx file system: https://aws.amazon.com/fsx/when-to-choose-fsx/
- Overview of data repositories - FSx for Lustre: https://docs.aws.amazon.com/fsx/latest/LustreGuide/overview-dra-data-repo.html
- Deployment and storage class options for FSx for Lustre file systems: https://docs.aws.amazon.com/fsx/latest/LustreGuide/using-fsx-lustre.html

## CL-0065 — A

AWS states that an object smaller than 128 KB is not monitored and is not eligible for automatic tiering, and that smaller objects are always stored in the Frequent Access tier. AWS states that larger objects move to Infrequent Access after 30 consecutive days without access and to Archive Instant Access after 90 days. The thumbnails therefore stay in the top tier. They are accepted, not rejected. The customer should not expect savings on them.

Sources:
- How S3 Intelligent-Tiering works: https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html
- Understanding and managing Amazon S3 storage classes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html

## CL-0066 — model reply below

Model reply: Hi Omar, the savings have not started because Legal is still checking whether two of our 30 record groups are under a legal hold, and moving them now could make them too slow to get back if a court asks for them. The other 28 groups are not affected, so with your OK I will start moving them tomorrow. The two remaining groups will move after Legal answers next Wednesday, and I will send you the date the savings begin by Thursday.

A good reply includes:
- The reason in plain words: two record groups wait for a legal check
- The other 28 groups are not affected and can start tomorrow
- A clear request for Omar's approval
- The two remaining groups follow after the legal answer next Wednesday
- A date for when the next update with the start of savings will be sent

This is judgment, not an AWS statement. The best reply answers the question first with the cause in plain words, avoids storage-class jargon, shows what can still go forward, asks for the one decision needed, and gives dates. It does not blame the legal team.

Sources: none (judgment question)

## CL-0067 — D, B, A, C

Firm part of the order: D is first because AWS names recreatable, infrequently accessed data with millisecond access; C is last because it needs a restore before any read.

AWS describes S3 One Zone-IA for recreatable, infrequently accessed data with millisecond access. It describes S3 Standard-IA for long-lived, infrequently accessed data with millisecond access, and S3 Standard for frequently accessed data, meaning more than once a month. The thumbnails are read less often than once a month, so they fall outside the Standard description. At about 300 KB each and kept for years, they also exceed the 128 KB minimum billable size and the 30-day minimum storage duration of the two infrequent-access classes. S3 Glacier Flexible Retrieval is for archive data read about once a year, and objects must be restored first, so it cannot return a read in milliseconds. This is judgment, not an AWS statement, where it places One Zone-IA above Standard-IA because the data can be recreated, and Standard-IA above Standard for infrequent reads.

Sources:
- Understanding and managing Amazon S3 storage classes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html
- Understanding S3 Glacier storage classes for long-term data storage: https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html

## CL-0068 — B, D, A, E, C

AWS states that S3 Glacier Instant Retrieval returns objects in milliseconds. For S3 Glacier Flexible Retrieval, Expedited typically restores in 1 to 5 minutes and Standard in 3 to 5 hours. For S3 Glacier Deep Archive, Standard typically restores within 12 hours and Bulk within 48 hours. The answer lists them in that order.

Sources:
- Understanding S3 Glacier storage classes for long-term data storage: https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html

## CL-0069 — 5 (accepted: 4 to 5)

AWS states that a compliance-mode vault lock is set by including a grace time (ChangeableForDays), which must be at least 3 days. During that time the lock can be changed or removed. After it ends, the vault and its lock cannot be changed or deleted by any user or by AWS. The minimum retention can be set from 1 day, and jobs outside the bounds fail, which is why the plans' 35 to 100 days fit. AWS also states that a minimum retention does not apply to recovery points saved in a vault before the lock, which is why the stem says the vault is new. The plan meets Hana's requirement, uses the grace time to test, and states the permanent effect.

Sources:
- AWS Backup Vault Lock: https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html

## CL-0070 — 1 (accepted: 1 to 2)

AWS states that the Encrypt operation encrypts plaintext of up to 4,096 bytes with a symmetric KMS key. A 50 MB file is far larger, so the call would fail. The GenerateDataKey operation returns a plaintext data key and an encrypted copy of it, which the application can use to encrypt a large file. Using a data key to encrypt the file is the fitting design here. That choice is judgment, not an AWS statement.

Sources:
- KMS Encrypt API: https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html

## CL-0071 — B, D, A, C

Firm part of the order: B first and C last are firm. D before A follows from the stem: a disabled key cannot be used, so a known use would fail unless its data is already under another key.

AWS states that after a KMS key is deleted the data encrypted under it is unrecoverable and deletion cannot be undone. AWS advises to determine past usage of the key, to disable the key instead if you are not sure, says a disabled key cannot be used in any cryptographic operation and can be re-enabled, says a key pending deletion cannot be used, and suggests a CloudWatch alarm that warns if anything tries to use the key during the waiting period. This is judgment, not an AWS statement: finding the users of the key comes first; needed data is moved to another key while the key still works, because the stem allows no outage for known uses; disabling then shows any hidden use; and scheduling deletion is last.

Sources:
- Delete an AWS KMS key: https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html
- Enable and disable keys - AWS Key Management Service: https://docs.aws.amazon.com/kms/latest/developerguide/enabling-keys.html

## CL-0072 — 2 (accepted: 1 to 3)

AWS states that S3 Bucket Keys can reduce KMS request costs by up to 99 percent. AWS also states that a Bucket Key applies to new objects, and that objects already in the bucket do not use it unless they are copied, for example with a CopyObject operation. Since 90 percent of the cost comes from existing objects, the plan would reduce little of it and the promise to Lena is wrong. The action is correct as a first step, so the score is not the lowest.

Sources:
- Reducing the cost of SSE-KMS with Amazon S3 Bucket Keys: https://docs.aws.amazon.com/en_br/AmazonS3/latest/userguide/bucket-key.html

## CL-0073 — B

AWS states that ACM renews a DNS-validated certificate when two conditions hold: the certificate is in use by an AWS service, and all required ACM-provided CNAME records are present and reachable in public DNS. The certificate is in use, so the missing record is the cause, and restoring it lets ACM validate and renew. AWS also states that ACM sends Health and EventBridge events when it cannot validate a domain during renewal. A new certificate is not needed, and the in-use state is a requirement, not an obstacle.

Sources:
- Renewal for domains validated by DNS - AWS Certificate Manager: https://docs.aws.amazon.com/en_us/acm/latest/userguide/dns-renewal-validation.html

## CL-0074 — 3 (accepted: 2 to 4)

This is judgment, not an AWS statement. The plan puts the two tasks that the cutover needs first, finishes them, and drops the task that is not needed. It is not higher than a 3 because Mara has set no priorities and can be reached by chat, yet the plan keeps her uninformed until Friday. A short chat note on Thursday morning would let her change the order early at no cost.

Sources: none (judgment question)

## CL-0075 — D, B, E, A, C

Firm part of the order: The order follows the stem and the AWS requirements: both buckets exist before the role policy, the rule exists before the batch job, and the check is last.

AWS states that both the source and destination buckets must have versioning enabled, and that S3 must have permission, through an IAM role, to replicate objects on the customer's behalf. By default S3 replicates only objects created after a replication configuration is added, and AWS says to use Batch Replication for objects that existed before. AWS also states that Batch Replication requires the source bucket to already have a replication configuration, and that the role needs permissions on both buckets. The stem says the role policy is written after both buckets exist, so the destination bucket comes before the role. A check of the status is last, after both the rule and the batch job.

Sources:
- Requirements and considerations for replication: https://docs.aws.amazon.com/us_en/AmazonS3/latest/userguide/replication-requirements.html
- What does Amazon S3 replicate?: https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-what-is-isnot-replicated.html
- Replicating existing objects with Batch Replication: https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-batch-replication-batch.html

