# Question bank — batch 14 (CL-0326 to CL-0350): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0326 · Cloud Computing · Change set steps in a pipeline · ranking · difficulty 2

You are a consultant at a customer. The customer's AWS CodePipeline pipeline deploys an AWS CloudFormation stack to production. The customer's change policy says that a named release manager must see the exact resource changes and approve them before anything in production changes. The pipeline uses the CloudFormation deploy action in its change set modes and a manual approval action. Rank these four pipeline steps in the order they must run, first to last.

Rank from first/best to last/worst:

- A. Manual approval action: the release manager reviews the change set and approves it.
- B. Deploy action in CHANGE_SET_EXECUTE mode: CloudFormation executes the approved change set.
- C. Source step: the pipeline fetches the changed template from the repository.
- D. Deploy action in CHANGE_SET_REPLACE mode: CloudFormation creates a change set from the template.

## CL-0327 · Cloud Computing · Drift detection and nested stacks · single · difficulty 2

You are a consultant at a customer. The customer's production network is built from one CloudFormation parent stack that has three nested stacks. Engineers sometimes change security group rules by hand in the console. The customer runs drift detection on the parent stack and the result is IN_SYNC. The customer's manager asks whether this proves that the security groups in the nested stacks still match their templates. What is the correct answer?

Choose one:

- A. Yes. Drift detection on a parent stack checks every nested stack that belongs to it.
- B. No. The parent check does not cover its nested stacks, so each nested stack needs its own drift check.
- C. Yes. A parent stack reports IN_SYNC only after CloudFormation has reapplied all nested templates.
- D. No. Drift detection only compares stack-level tags, so rule changes need a separate tool.

## CL-0328 · Information Security · Object Lock mode for exports · single · difficulty 2

You are a consultant at a customer. The customer keeps monthly database exports in an Amazon S3 bucket that has versioning on. After a ransomware incident, its security officer requires that no user can delete or overwrite an export version for 12 months. This must hold even for an administrator who has every S3 permission and for the account's root user. Which S3 Object Lock setting meets the requirement?

Choose one:

- A. Governance mode with a 12-month retention period, and remove bypass permission from the roles in use today.
- B. A legal hold on every export version, kept in place for the 12 months.
- C. Versioning only, plus a bucket policy that denies version deletes to every principal.
- D. Compliance mode with a 12-month retention period applied to every export version.

## CL-0329 · Cloud Computing · Stack policy for a production database · rating · difficulty 2

You are a consultant at a customer. A CloudFormation stack holds a production relational database and its web servers. Last quarter a template edit made CloudFormation replace the database. The customer wants to stop a template edit from replacing or removing the database by accident. Protection against deleting the whole stack is handled separately and is not part of this plan. but the team must still be able to change the web servers freely through the same stack. The customer asks you to rate this plan.

**Action:** Attach a stack policy with two statements: Allow Update:* on all resources, then Deny Update:Replace and Update:Delete on the logical ID of the database. For an approved database change, pass a temporary override policy with that one update.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0330 · Cloud Computing · Task placement in CodeDeploy hooks · ranking · difficulty 2

You are a consultant at a customer. The customer deploys a web application to a fixed group of Amazon EC2 instances with AWS CodeDeploy. It uses an in-place deployment and no load balancer. The team is placing five tasks into lifecycle event hooks in the AppSpec file. Rank these five tasks in the order CodeDeploy runs them on each instance, first to last.

Rank from first/best to last/worst:

- A. Restart the application service that was stopped earlier.
- B. Check that the home page returns a successful HTTP response.
- C. Stop the running application so that its files can be replaced.
- D. Set file permissions and write the configuration file after the new files are in place.
- E. In the step that runs just before the install step, make a backup copy of the current version's files.

## CL-0331 · Information Security · Setting up cross-account backup copies · ranking · difficulty 2

You are a consultant at a customer. All of the customer's accounts are in one AWS Organizations organization, and the organization has not used cross-account backup before. A separate backup account will hold copies of production backups so that a compromise of the production account cannot reach them. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. In the production backup plan, add a copy rule that targets the destination vault in the backup account.
- B. In the organization's management account, turn on cross-account backup.
- C. In the backup account, create a destination vault that is not the default vault.
- D. In the backup account, attach an access policy to that vault that allows backup:CopyIntoBackupVault.

## CL-0332 · Technical Communication · Recommendation wording for a finance executive · short · difficulty 2

You are a consultant at a customer, writing the recommendation paragraph of a proposal for Maria, the customer's finance vice president. Facts: today a software release needs four days of manual steps by three engineers, and releases are delayed about once a month. You propose to describe the infrastructure in templates and add an automated release pipeline. The work takes about ten weeks with two of your engineers. The goal is a release in under one day, but the result depends on the customer's teams agreeing on a change approval step in the first two weeks. Write a recommendation of two to four sentences for Maria. She is not technical. Use only these facts and do not state a price or a cost figure.

Write your answer in your own words.

## CL-0333 · Cloud Computing · Default behavior when a stack is deleted · single · difficulty 2

You are a consultant at a customer. A development team's CloudFormation stack contains an empty Amazon S3 bucket, a standalone Amazon RDS DB instance (it has no DBClusterIdentifier property), and an Amazon DynamoDB table. No resource in the template has a DeletionPolicy attribute. The team deletes the stack. Which result is correct?

Choose one:

- A. CloudFormation snapshots the DB instance and then deletes it. The bucket and the table are deleted with no snapshot.
- B. CloudFormation deletes all three resources with no snapshot, because Snapshot is never a default.
- C. CloudFormation retains all three resources, because Retain is the default when no policy is set.
- D. CloudFormation snapshots the DB instance and also creates a backup of the table before deleting each.

## CL-0334 · Cloud Computing · Forcing a rollback · rating · difficulty 3

You are a consultant at a customer. An update to a production CloudFormation stack failed, and the rollback also failed, so the stack is in UPDATE_ROLLBACK_FAILED. The stack events show that the rollback could not restore an Amazon RDS DB instance, because a database administrator deleted that instance by hand during the update. The next release is due in two hours. The customer's operations lead proposes the action below and asks you to rate it.

**Action:** Run continue-update-rollback with --force-rollback now so the stack returns to UPDATE_ROLLBACK_COMPLETE. Then deploy the next release with the same template, which still describes the deleted database, without restoring that database or changing the template first.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0335 · Information Security · Compliance-mode snapshot lock without a trial · rating · difficulty 3

You are a consultant at a customer. The customer's policy says daily Amazon EBS snapshots of a finance system must be kept for 90 days and protected from deletion, including by administrators. Nobody on the team has used Amazon EBS snapshot lock before. A junior administrator proposes the action below. Rate it.

**Action:** Lock every snapshot of the finance system in compliance mode with no cooling-off period and a lock duration of 100 years, so that nothing can ever be deleted.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0336 · Cloud Computing · Recovering from UPDATE_ROLLBACK_FAILED · ranking · difficulty 3

You are a consultant at a customer. A production CloudFormation stack is in UPDATE_ROLLBACK_FAILED. The events show that the rollback failed on one Amazon RDS DB instance that someone deleted outside CloudFormation. The customer wants the stack back in a state where it can be updated again, and wants to skip as few resources as possible. Rank these five actions in the order they should be done, first to last.

Rank from first/best to last/worst:

- A. Read the stack events to find the resource whose rollback failed and the reason.
- B. Fix the cause of the failure, for example by recreating the missing resource as the template expects.
- C. Run ContinueUpdateRollback on the stack.
- D. If the rollback still fails on a resource that cannot be fixed, continue again and skip only that resource.
- E. After the stack reaches UPDATE_ROLLBACK_COMPLETE, make the template and the real resources agree before the next update.

## CL-0337 · Workstyles · Teammate missed a deadline · ranking · difficulty 2

You are a cloud engineer on a team of five. Your teammate Ravi promised to finish a monitoring dashboard by Thursday so that you can show it in a customer demo on Friday morning. It is Thursday late afternoon. The dashboard is not finished and Ravi has said nothing. You are not the team lead. The team lead, Priya, is in the office today. Rank these four actions from best to worst.

Rank from first/best to last/worst:

- A. Message Ravi privately now. Ask what is blocking him and when it can be done, and offer to take one specific part.
- B. If Ravi cannot give a firm time, tell Priya the facts: what is not finished, that Friday's demo is at risk, and what you suggest.
- C. Say nothing until Friday morning and see whether the dashboard has appeared.
- D. Post in the team channel, without speaking to Ravi or Priya first: 'The dashboard for Friday is not ready. Can anyone help?'

## CL-0338 · Cloud Computing · Baseline stacks for new accounts · single · difficulty 2

You are a consultant at a customer. The customer uses AWS Organizations. It wants one CloudFormation template (an audit role and a logging setup) deployed to every account in its Workloads organizational unit (OU), and also to every account created in or moved into that OU later, with no manual step per account. The customer does not want to create IAM roles in each member account. The template has no nested stacks and no macros. What should you recommend?

Choose one:

- A. A StackSet with self-managed permissions, with the roles created by hand in each new account before it is added.
- B. A StackSet with service-managed permissions, where each new account's ID is added to the target list as it is created.
- C. A StackSet with service-managed permissions that targets the Workloads OU, with automatic deployment turned on.
- D. A script in the management account that creates a separate stack in every account once a month.

## CL-0339 · Information Security · Vault type for recovery after account compromise · single · difficulty 3

You are a consultant at a customer. The security team's worst case is that an attacker gets administrator access to the production account, or that the account is closed on purpose. The team wants backups held in an AWS Backup vault that is always locked in compliance mode, that can be shared with a separate recovery account, and from which data can be restored in that recovery account. Which vault design should you recommend?

Choose one:

- A. A logically air-gapped vault, shared with the recovery account through AWS Resource Access Manager.
- B. A standard vault with Vault Lock in governance mode, with the lock-removal right kept by the security team.
- C. The default backup vault in each account, with copies sent from the production default vault.
- D. A standard vault in the recovery account with no lock, so that the attacker cannot find the backups.

## CL-0340 · Cloud Computing · Preparing accounts for CDK Pipelines · ranking · difficulty 2

You are a consultant at a customer. The customer will use CDK Pipelines to deploy an application into a production account from a separate pipeline account. The CDK app and the pipeline definition are already written. The team will prepare the pipeline account first and then the production account, and will finish all environment preparation before deploying anything. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Bootstrap the production environment, and set --trust to the pipeline account's ID.
- B. Commit a change that adds a new application stage, and let the pipeline update itself and deploy it.
- C. Deploy the pipeline stack once by hand from a workstation.
- D. Bootstrap the pipeline account's environment.

## CL-0341 · Cloud Computing · Bootstrapping a new Region · single · difficulty 1

You are a consultant at a customer. The customer's AWS CDK app deploys well to account 111111111111 in us-east-1, which was bootstrapped last year. The team adds a second environment to the app: the same account in eu-west-1. The first deploy there fails with an error that an SSM parameter for the bootstrap version was not found and asks whether the environment has been bootstrapped. What should the team do?

Choose one:

- A. Delete the bootstrap stack in us-east-1, create it again, and deploy to eu-west-1 once more.
- B. Add a stack policy to the app's stacks in eu-west-1 that allows the CDK to update them.
- C. Copy the bootstrap bucket and IAM roles from us-east-1 into eu-west-1 by hand.
- D. Run cdk bootstrap for the account in eu-west-1 and then deploy again.

## CL-0342 · Information Security · Proving restores work · rating · difficulty 2

You are a consultant at a customer. The customer's auditors ask for proof that its AWS Backup recovery points for an Amazon RDS database can be restored within the customer's four-hour target. The auditors have asked for restore times, not for checks of the data. Today the backup team only checks that backup jobs show Completed. You propose the action below. Rate it.

**Action:** Create an AWS Backup restore testing plan that restores the database from a recent recovery point every week. Each time, compare the restore job's duration with the four-hour target and keep the results for the auditors. Validation of the restored data is left for a later phase.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0343 · Cloud Computing · Traffic shifting speed for Lambda · ranking · difficulty 3

You are a consultant at a customer. The customer deploys an AWS Lambda function with AWS CodeDeploy. An Amazon CloudWatch alarm on the new version's error rate needs several minutes of data before it can show a problem. The customer wants the deployment configuration that keeps part of the traffic on the old version for the longest time before all traffic moves. Rank these five predefined configurations from the longest time until all traffic reaches the new version to the shortest.

Rank from first/best to last/worst:

- A. CodeDeployDefault.LambdaCanary10Percent30Minutes
- B. CodeDeployDefault.LambdaLinear10PercentEvery10Minutes
- C. CodeDeployDefault.LambdaLinear10PercentEvery1Minute
- D. CodeDeployDefault.LambdaCanary10Percent5Minutes
- E. CodeDeployDefault.LambdaAllAtOnce

## CL-0344 · Cloud Computing · Approval without notification · rating · difficulty 2

You are a consultant at a customer. A CodePipeline pipeline deploys to production. The customer's rule is that its release manager must approve every production release, and releases happen at any time of day. The customer's own target is that an approval takes less than one working day. Last month the longest wait was six hours. The team proposes the action below. Rate it.

**Action:** Add a manual approval action before the production deploy action, with no Amazon SNS topic. The release manager will open the pipeline in the console from time to time to see whether a release is waiting.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0345 · Information Security · Rolling out a compliance-mode snapshot lock · ranking · difficulty 3

You are a consultant at a customer. The customer must make its monthly Amazon EBS snapshot of a finance system impossible to delete for 400 days, even by administrators. Nobody on the team has used snapshot lock before, and the customer wants to be able to fix a wrong setting before the lock becomes permanent. The customer requires a trial on a test snapshot before the finance snapshot is touched. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Lock the finance snapshot in compliance mode with a 24-hour cooling-off period and a 400-day lock duration.
- B. While the cooling-off period is running, check that the lock state, mode and duration are as intended, and correct them if not.
- C. Let the cooling-off period end so that the snapshot's lock becomes permanent for the 400 days.
- D. Try the same settings on a test snapshot first, using a short lock and cooling-off period.

## CL-0346 · Technical Communication · Rating a recommendation sentence · rating · difficulty 2

You are a consultant at a customer. You are writing the summary of a recommendation for Chen, the customer's head of operations, who is not technical. The recommendation is to move the nightly billing job from three servers that the team maintains to a managed batch service. The team is paged about twice a month for this job, and the move would take three weeks of one engineer's time. A colleague drafts the sentence below for Chen and asks you to rate it.

**Action:** We recommend refactoring the billing workload onto a serverless, event-driven architecture with idempotent retries and ephemeral compute, so that the platform will be maximally resilient and cost-optimal.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0347 · Cloud Computing · Smoke test before Lambda traffic shift · single · difficulty 2

You are a consultant at a customer. The customer uses AWS CodeDeploy to release new versions of an AWS Lambda function and shifts traffic to the new version in steps. It wants an automated smoke test to run against the new version before any production traffic goes to it, and wants the deployment to stop if the test fails. Which design fits?

Choose one:

- A. An AfterAllowTraffic hook that names a Lambda validation function, which reports Succeeded or Failed.
- B. A BeforeAllowTraffic hook that names a Lambda validation function, which reports Succeeded or Failed.
- C. A ValidateService script in the AppSpec file that runs on the instances and reports Succeeded or Failed.
- D. An ApplicationStop hook that names a script to run before the new function version is created.

## CL-0348 · Information Security · Several approvers for backup recovery · single · difficulty 3

You are a consultant at a customer. The customer uses a logically air-gapped vault in AWS Backup. Its security team fears that someone who steals one administrator's credentials in the production account could reach the backups. If the production account is suspected to be compromised, the team wants access to the vault from a separate recovery account to need the agreement of several trusted people. Which AWS capability should you add?

Choose one:

- A. Vault Lock in governance mode on the vault, with the lock-removal right held by a small group in the security team.
- B. A backup plan rule that copies every recovery point to a second Region each night, under a separate key.
- C. Multi-party approval for the vault, with an approval team and a threshold set when the team is created.
- D. A restore testing plan that restores recovery points every week and checks the results of each restore.

## CL-0349 · Workstyles · Speaking to a teammate after a missed deadline · short · difficulty 2

You are a team lead of a cloud team. Your teammate Mei missed the Wednesday deadline for the production runbook. This is the second late item in two months. You have learned that she took on an urgent task for another team without telling you, and this is why the runbook slipped. The runbook is needed by the on-call group for the start of the next month, which is three weeks away. You want a coaching conversation, not a formal warning, and the pattern of two late items is for that conversation, not for this message. Write the private message you send to Mei, in two to four sentences.

Write your answer in your own words.

## CL-0350 · Cloud Computing · Importing hand-made resources · ranking · difficulty 2

You are a consultant at a customer. The customer created an Amazon S3 bucket and a security group by hand. It wants an existing CloudFormation stack to manage both, without recreating them. The team will finish the template first and then look up the identifiers. Rank these five actions in the order they should be finished, first to last.

Rank from first/best to last/worst:

- A. Add the two resources to the template with their properties and a DeletionPolicy attribute on each.
- B. Collect the identifier for each resource, such as the bucket name and the security group ID.
- C. Create a change set of the import type from the new template and the identifiers, and review it.
- D. Execute the import change set.
- E. Run drift detection on the imported resources before any further stack operation.

