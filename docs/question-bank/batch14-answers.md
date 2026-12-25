# Question bank — batch 14 (CL-0326 to CL-0350): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0326 — C, D, A, B

Firm part of the order: C comes first and B comes last. A between D and B follows from the customer's policy.

AWS says the CHANGE_SET_REPLACE mode creates the change set from the stack name and the template you submit, and the CHANGE_SET_EXECUTE mode executes it. AWS also says that creating a change set does not change the stack, and that you can view it to see which resources will be added, modified or deleted. A manual approval action stops the pipeline until someone approves; approval lets the run continue and rejection stops it. The template must exist before a change set can be made from it, so the source step is first. Putting the approval after the change set and before the execute step is required by the customer's policy in the stem (the reviewer must see the exact changes first). That placement is judgment, not an AWS statement.

Sources:
- CloudFormation: update stacks using change sets: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html
- CodePipeline: CloudFormation deploy action reference: https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-CloudFormation.html
- CodePipeline: manual approval action: https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals.html

## CL-0327 — B

AWS states that when CloudFormation detects drift on a stack, it does not detect drift on any nested stacks that belong to that stack. An IN_SYNC result for the parent therefore says nothing about the nested stacks. AWS also states that a resource has drifted if any actual property value differs from the expected value in the template. That each nested stack can be checked on its own is judgment: a nested stack is itself a stack. This is judgment, not an AWS statement.

Sources:
- CloudFormation: detect unmanaged configuration changes with drift detection: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html

## CL-0328 — D

AWS states that in compliance mode a protected object version cannot be overwritten or deleted by any user, including the root user, until the retention period ends. In governance mode, users who have the s3:BypassGovernanceRetention permission and send the bypass header can override the lock, and an administrator with all S3 permissions has that permission. A legal hold can be placed and removed freely by any user with s3:PutObjectLegalHold. Object Lock also needs versioning. A bucket policy that denies deletes is not an Object Lock setting, and an administrator can edit it (this part is judgment, not an AWS statement).

Sources:
- Amazon S3: locking objects with Object Lock: https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html

## CL-0329 — 5 (accepted: 4 to 5)

AWS states that once a stack policy is set, any update not explicitly allowed is denied, that a Deny statement overrides an Allow statement, and that Update:Replace covers updates that recreate a resource. AWS also describes a temporary override policy that is given with one update and does not change the stack policy. The plan uses all of these as AWS describes them, so it scores 5. AWS says a stack policy applies only during stack updates and is a fail-safe, not an access control. The plan only claims protection against replacement and removal of the database by a stack update, which is exactly the scope the stem sets; deleting the whole stack is stated to be handled separately.

Sources:
- CloudFormation: prevent updates to stack resources (stack policies): https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/protect-stack-resources.html

## CL-0330 — C, E, D, A, B

AWS describes these hooks for an in-place deployment: ApplicationStop runs before the new revision is downloaded and uses the scripts of the previous revision; BeforeInstall is for tasks such as creating a backup of the current version; AfterInstall is for tasks such as configuring the application or changing file permissions; ApplicationStart restarts the services stopped in ApplicationStop; ValidateService is the last event and verifies that the deployment worked. The hooks page lists them in this order.

Sources:
- CodeDeploy: AppSpec hooks section: https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file-structure-hooks.html

## CL-0331 — B, C, D, A

AWS states that before an organization can start with cross-account backups, cross-account backup must be enabled, and that this can only be done with the management account credentials; so B is first. In the destination account you create a backup vault that is not the default vault (the default vault's key cannot be shared) and give it a resource-based access policy that allows backup:CopyIntoBackupVault, or copy attempts are denied. A policy can only be attached to a vault that already exists, so C comes before D, and a copy rule names the destination vault, so the copy rule (A) comes last.

Sources:
- AWS Backup: creating backup copies across AWS accounts: https://docs.aws.amazon.com/aws-backup/latest/devguide/create-cross-account-backup.html

## CL-0332 — model reply below

Model reply: We recommend that you approve a ten-week project, with two of our engineers, to automate your software releases. Today a release takes four days of manual work by three engineers and slips about once a month; our goal is a release in under one day. The goal holds only if your teams agree on a change approval step in the first two weeks, so please name an owner for that decision by the end of this month. If you approve, we will report progress to you every two weeks.

A good reply includes:
- States the recommendation first and plainly (approve the ten-week project)
- Gives the business benefit with the stated numbers (four days now, under one day as the goal)
- States the effort and time (ten weeks, two engineers)
- Says what Maria must decide or do, with a date or owner
- Names the dependency honestly (approval step agreed in the first two weeks) and avoids technical jargon

This is a judgment question. A good reply puts the recommendation first, uses the numbers from the facts, says what the reader must decide, and states the one condition that the goal depends on, without claiming a guaranteed result. It uses plain words such as 'automate your software releases' and avoids terms like 'pipeline' or 'infrastructure as code' that a finance reader may not know. Using the fact that releases are delayed about once a month is optional.

Sources: none (judgment question)

## CL-0333 — A

AWS states that a resource without a DeletionPolicy is deleted by default, and that the default is Snapshot for an AWS::RDS::DBInstance that does not specify DBClusterIdentifier. The page lists the resource types that support Snapshot, and DynamoDB tables and S3 buckets are not on the list. So the DB instance is snapshotted and then deleted, and the bucket (which is empty, so the delete succeeds) and the table are deleted with no snapshot. AWS also says snapshots made this way keep existing and can cost money until you delete them.

Sources:
- CloudFormation: DeletionPolicy attribute: https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html

## CL-0334 — 2 (accepted: 1 to 3)

AWS states that in most cases you must fix the error that makes the rollback fail before you continue the rollback, and that --force-rollback skips each resource that fails to roll back. AWS warns that after the rollback the skipped resources no longer match the template, and that you must make the stack and the resources consistent before another update, or later updates might fail and the stack can become unrecoverable. The action does the forced rollback, which is a documented step, but it skips the fix and ignores the warning, and it deploys again at once. It is not a 1 because the force option does return the stack to a state that can be updated.

Sources:
- CloudFormation: continue rolling back an update: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-continueupdaterollback.html

## CL-0335 — 1 (accepted: 1 to 2)

AWS states that a snapshot locked in compliance mode with no cooling-off period is locked at once, and that nobody can then unlock it, change the mode, or shorten the lock duration; the duration can only be increased. The only way to delete such a snapshot before the lock ends is to close the AWS account. The lock duration can be up to 36,500 days (100 years). The action locks every snapshot for about 100 years, far beyond the 90 days required, with no cooling-off period in which a mistake could be fixed. That cannot be corrected later, so it scores 1.

Sources:
- Amazon EBS snapshot lock concepts: https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-lock-concepts.html

## CL-0336 — A, B, C, D, E

AWS states that in most cases you must fix the error that causes the rollback to fail before you continue it, and that you then run ContinueUpdateRollback. If a resource still cannot roll back, you can continue again and skip only the resources whose rollback failed, and AWS says to specify the minimum number of resources. After the stack reaches UPDATE_ROLLBACK_COMPLETE, skipped resources no longer match the template, and AWS says you must make the stack and resources consistent before the next update. Reading the events first to find the failing resource is judgment, not an AWS statement.

Sources:
- CloudFormation: continue rolling back an update: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-continueupdaterollback.html

## CL-0337 — A, B, D, C

Firm part of the order: A is best and C is worst. B before D is judgment.

This is a judgment question. Asking Ravi privately first is best: he may have a reason, you offer help with a specific part, and you get a date in time to act. If he cannot give a firm time, telling Priya the facts (what is not done, what is at risk, what you suggest) lets the person responsible decide how to protect the demo. Posting a neutral request for help in the team channel at least warns people and may find help, but it skips Ravi and Priya, who should hear it first, so it ranks below B. Saying nothing until Friday morning leaves no time to react and the customer sees the gap, so it is last.

Sources: none (judgment question)

## CL-0338 — C

AWS states that a StackSet with service-managed permissions can target an OU, that CloudFormation creates the needed IAM roles so you do not create them in each account, and that trusted access with Organizations is required. With automatic deployment on, CloudFormation deploys the StackSet's stacks to accounts added to the target OU later. AWS also says that service-managed StackSets do not support nested stacks or macros, which the stem rules out. Self-managed permissions need the roles in every account, and adding account IDs by hand is the manual step the customer wants to avoid.

Sources:
- CloudFormation StackSets with service-managed permissions: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/account-level-targets.html
- CloudFormation StackSets: manage automatic deployments: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacksets-orgs-manage-auto-deployment.html

## CL-0339 — A

AWS describes a logically air-gapped vault as a vault with extra security features that is always locked with Vault Lock in compliance mode, that can be shared with other accounts through AWS Resource Access Manager, and that allows a restore from the owning account or from any account it is shared with. A governance-mode lock can be removed by users with enough IAM permissions, which an attacker with administrator access would have. AWS states that the default vault cannot be the destination of a cross-account copy. An unlocked vault gives no protection against deletion.

Sources:
- AWS Backup: logically air-gapped vault: https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html
- AWS Backup Vault Lock: https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html
- AWS Backup: creating backup copies across AWS accounts: https://docs.aws.amazon.com/aws-backup/latest/devguide/create-cross-account-backup.html

## CL-0340 — D, A, C, B

Firm part of the order: D before A follows from the team's plan. A before C follows from the team's rule. C before B follows from AWS.

AWS states that before you deploy a CDK stack into an environment, the environment must be bootstrapped, and that CDK Pipelines needs the environments it deploys from and to to be bootstrapped. For a cross-account target, AWS says the --trust option of the bootstrap command names the pipeline account that is allowed to deploy into that environment. AWS also states that you must deploy a pipeline manually once, and after that the pipeline keeps itself up to date from the source repository. So a change that adds a stage comes last. The order of the two bootstrap actions, and bootstrapping before the manual deployment, comes from the team's plan in the stem.

Sources:
- AWS CDK: continuous integration and delivery using CDK Pipelines: https://docs.aws.amazon.com/cdk/v2/guide/cdk-pipeline.html
- AWS CDK bootstrapping: https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html

## CL-0341 — D

AWS states that an environment is the AWS account and Region a stack is deployed to, and that each environment must be bootstrapped before you deploy into it. The error in the stem is the one AWS shows for an environment that has not been bootstrapped. The command takes an account and Region, for example cdk bootstrap aws://123456789012/us-east-1. AWS says it is fine to bootstrap more than once, and it says not to delete and recreate an existing bootstrap stack.

Sources:
- AWS CDK: bootstrap your environment: https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping-env.html
- AWS CDK: environments: https://docs.aws.amazon.com/cdk/v2/guide/environments.html
- AWS CDK bootstrapping: https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html

## CL-0342 — 4 (accepted: 3 to 5)

AWS states that restore testing gives automated, periodic evaluation of restore viability and lets you monitor restore job duration, that tests use the same recovery points as an on-demand restore, and that Amazon RDS is a supported resource. This action tests restores on a schedule and compares the duration with the four-hour target, which answers the auditors' timing question. It leaves out the optional restore testing validation, which confirms the restore test results; the stem says the auditors asked only for restore times, so this is a small gap and not a failure. AWS also says restore tests have a cost. It scores 4 because the plan is strong but misses a data check.

Sources:
- AWS Backup: restore testing: https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html

## CL-0343 — B, A, C, D, E

Firm part of the order: The order follows from the shift schedule each configuration states.

AWS describes these configurations: Linear10PercentEvery10Minutes shifts 10 percent every 10 minutes until all traffic is shifted, which takes about 90 to 100 minutes; Canary10Percent30Minutes shifts 10 percent first and the rest 30 minutes later; Linear10PercentEvery1Minute shifts 10 percent every minute, about 9 to 10 minutes in all; Canary10Percent5Minutes shifts the rest five minutes after the first 10 percent; AllAtOnce shifts all traffic at once. The totals for the two linear options are arithmetic from AWS's description, and they stay in the same order whether the first step is counted at minute zero or not.

Sources:
- CodeDeploy: deployment configurations: https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html

## CL-0344 — 3 (accepted: 2 to 4)

AWS states that a manual approval action stops the pipeline until someone approves or rejects, that an approval lets it continue, and that if nobody responds within seven days the action fails and the execution does not continue. AWS also states that notification through an Amazon SNS topic is optional. The action enforces the rule, because production cannot be reached without approval, so it is not a 1 or 2. It gives the release manager no notice, so a release waits until someone happens to look at the console. The stem gives a target of one working day and a longest wait of six hours so far, so the rule and the target are met today, but nothing makes this reliable and an unanswered request fails after seven days. Whether that risk is acceptable is judgment, not an AWS statement, and so the score is 3.

Sources:
- CodePipeline: manual approval action: https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals.html
- What is AWS CodePipeline?: https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html

## CL-0345 — D, A, B, C

Firm part of the order: D is first by the customer's requirement. A before B before C follows from AWS.

AWS states that a compliance-mode lock can have a cooling-off period of 1 to 72 hours. During it, users with permission can unlock the snapshot or change the mode and duration, and the snapshot cannot be deleted. After the cooling-off period nobody can unlock it or shorten the lock, whatever their permissions. A lock duration can be as long as 36,500 days, so 400 days is allowed. So the lock must be applied first, checked while the cooling-off period is still running, and left to expire only after the check. The trial first is the customer's requirement in the stem.

Sources:
- Amazon EBS snapshot lock concepts: https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-lock-concepts.html

## CL-0346 — 2 (accepted: 1 to 3)

This is a judgment question. The sentence is jargon-heavy ('serverless', 'event-driven', 'idempotent retries', 'ephemeral compute') for a non-technical reader. It gives no number from the facts (paged about twice a month, three weeks, one engineer), it does not say what Chen must decide, and it promises 'maximally resilient and cost-optimal' with no basis. It does recommend a direction, so it is not a 1.

Sources: none (judgment question)

## CL-0347 — B

AWS states that a Lambda deployment has two hooks: BeforeAllowTraffic runs tasks before traffic is shifted to the new function version, and AfterAllowTraffic runs after all traffic has shifted. Each hook names a Lambda validation function that reports Succeeded or Failed back to CodeDeploy, and the deployment fails if CodeDeploy is not told within one hour. The ApplicationStop and ValidateService hooks belong to EC2 and on-premises deployments, not to Lambda.

Sources:
- CodeDeploy: AppSpec hooks section: https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file-structure-hooks.html
- What is CodeDeploy?: https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html

## CL-0348 — C

AWS states that multi-party approval, a capability from AWS Organizations, can be added to logically air-gapped vaults. A group of trusted approvers can approve access to the vault from a separate recovery account when malicious activity is suspected, and approval is granted once the minimum threshold set when the team is created is reached. A governance-mode lock can be removed by users with enough IAM permissions, so it does not need several people to agree. A copy to a second Region and a restore test do not control who gets access.

Sources:
- AWS Backup: multi-party approval for logically air-gapped vaults: https://docs.aws.amazon.com/aws-backup/latest/devguide/multipartyapproval.html
- AWS Backup: logically air-gapped vault: https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html
- AWS Backup Vault Lock: https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html

## CL-0349 — model reply below

Model reply: Mei, the runbook was due on Wednesday and it is not finished. I heard you took on an urgent task for another team, and I would like to understand it, because the on-call group needs the runbook in three weeks. Can we meet tomorrow for 20 minutes to look at your workload and agree on a new date? In future, please tell me when a new task will move something you promised, so we can decide together what comes first.

A good reply includes:
- States the specific missed deadline and the date, without blame or labels
- Shows interest in her reason and asks for her view
- Proposes a concrete next step with a time (a short meeting and a new date)
- Gives the reason it matters (the on-call group needs it in three weeks)
- Asks that she raises conflicts early, as a request for the future and not as a punishment

This is a judgment question. A good message from a lead names the fact (the date missed), shows that the lead wants to understand, sets a specific next step, and explains why the date matters. It asks for early notice in future instead of listing past faults, and it does not call the two late items a pattern in a harsh way. It is private, short and written in plain words.

Sources: none (judgment question)

## CL-0350 — A, B, C, D, E

Firm part of the order: C after A and B, D after C, and E last follow from AWS. A before B follows from the team's plan.

AWS states that an import needs a template that describes the whole stack, including the resources to import, each with a DeletionPolicy attribute, and an identifier for each resource to import. During the import you create a change set that imports the resources, and AWS says an import operation does not allow new resources, deletions or property changes. AWS lists both AWS::S3::Bucket and AWS::EC2::SecurityGroup as supporting import. AWS recommends running drift detection on the imported resources after the import and before later stack operations. The order of A and B comes from the team's plan in the stem.

Sources:
- CloudFormation: import AWS resources into a stack manually: https://docs.aws.amazon.com/us_en/AWSCloudFormation/latest/UserGuide/import-resources-manually.html
- CloudFormation: detect unmanaged configuration changes with drift detection: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-stack-drift.html
- CloudFormation: resource type support for import: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/resource-import-supported-resources.html

