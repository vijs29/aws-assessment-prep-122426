# Question bank — batch 9 (CL-0201 to CL-0225): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0201 — B

AWS states that SCPs do not affect users or roles in the management account. They affect only member accounts, including the root user of a member account. So the launch in the management account was not blocked, and the SCP is working as designed. A is wrong because SCPs apply to IAM users, roles and the root user of member accounts. C is wrong because an SCP attached to the root applies to the member accounts below it without any acceptance step. D is wrong because an Allow in an identity-based policy cannot override an SCP in a member account. AWS also recommends keeping workloads out of the management account; that recommendation is the AWS page's wording, and moving this engineer's work to a member account is judgment.

Sources:
- Service control policies (SCPs): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html
- Delegated administrator for AWS services that work with Organizations: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_delegated_admin.html

## CL-0202 — C, A, D, B

Firm part of the order: The organization-level policy is first because it is the only one that account administrators cannot change and it covers new accounts. Account settings come before bucket settings because they cover future buckets. The monthly review is last because it blocks nothing.

AWS says an organization-level S3 policy turns on all four Block Public Access settings for chosen accounts, overrides account-level settings, cannot be changed directly in the account while it is active, and is inherited by accounts that join the organization. Account-level settings apply to all current and future buckets in that one account, but they are set per account and can be changed by someone who has the permission to change them. Bucket-level settings apply only to the buckets they are set on. A monthly manual review does not block anything. The order of account-level before bucket-level follows the AWS statements on scope. The point that member administrators can change account settings comes from the stem and from the S3 permission list on the AWS page. The stem says that prevention counts for more than detection, so the one-time bucket-level settings (which prevent public access on today's buckets) rank above the monthly review (which only reports after exposure).

Sources:
- Amazon S3 policies - AWS Organizations: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_s3.html
- Blocking public access to your Amazon S3 storage: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html
- Configuring block public access settings for your account: https://docs.aws.amazon.com/AmazonS3/latest/userguide/configuring-block-public-access-account.html

## CL-0203 — A, B, C, D

Firm part of the order: The agreement comes before the removal because the stem says it has not been given. The removal comes before enrollment because of the AWS prerequisite. The move comes last because the customer's process says to move the account only after enrollment succeeds.

AWS says the account to be enrolled must not have existing AWS Config resources, and that a configuration recorder and delivery channel must be deleted or modified through the AWS CLI before enrollment. AWS has a separate topic for keeping and modifying existing AWS Config resources; this question uses the removal path that the customer chose. AWS says eligible accounts exist in unregistered OUs that are part of the same organization, which is why the stem puts the account in an unregistered OU. AWS also says to enroll into a registered OU, and suggests an Enrollment OU that you enroll into first, then move the account to the desired OU after enrollment succeeds. AWS says the easiest way to update an enrolled account is the Update account option in the AWS Control Tower console, and that moving an account to another OU changes the controls that apply to it. Getting the compliance owner's agreement before the removal follows from the stem, which says it has not yet been given. That ordering is judgment, not an AWS statement.

Sources:
- Prerequisites for enrollment - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/userguide/enrollment-prerequisites.html
- Enroll an existing AWS account - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/userguide/enroll-account.html
- Enroll an existing account - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/userguide/quick-account-provisioning.html
- Update and move accounts - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/userguide/updating-account-factory-accounts.html

## CL-0204 — 2 (accepted: 1 to 3)

The note gives some useful facts: what exists, how a new account is requested, a named approver, and a date until which the writer can be reached. It is a 2 and not higher because its main instruction on drift, 'just fix it in the console', gives no steps to a team that has not used Control Tower before. The words 'Controls' and 'Drift' are also used without any explanation, and 'Controls are on' tells the team nothing they can check. It is not a 1 because the facts about accounts, requests and contact are clear. AWS documents a specific fix for each drift type, such as re-registering the OU or updating the landing zone, so a general instruction to fix drift in the console is not the documented path. That the note is vague for this reader is judgment, not an AWS statement.

Sources:
- Types of governance drift - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/userguide/governance-drift.html

## CL-0205 — D

AWS says that for a permission to be allowed in an account there must be an explicit Allow in an SCP at every level from the root through each OU in the path to the account. The Analytics OU SCP does not allow EC2 actions, so EC2 is denied by default at that level, even though the root and the account allow everything. The IAM policy cannot grant what the SCP does not allow. A is wrong because no Deny is needed for an implicit denial. B is wrong because the nearest policy does not win; the Allow must exist at every level. C is wrong because SCPs apply to IAM roles as well as users.

Sources:
- SCP evaluation: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html
- Service control policies (SCPs): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

## CL-0206 — C, B, D, A

The best plan learns from the primary source, tests the service hands-on in an account where it is allowed, and records open questions to ask before the meeting. Reading other people's summaries is second-hand and untested, but it is some preparation and it is honest with the manager, so it ranks above no preparation. Going unprepared and answering every question with 'I will get back to you' leaves the customer without help. Claiming knowledge you do not have is the worst, because wrong answers can lead to wrong security decisions and damage trust. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0207 — 1 (accepted: 1 to 2)

AWS states that FullAWSAccess is attached by default and allows all services and actions. If it is removed and not replaced, all actions from member accounts fail. AWS also says you cannot detach the last SCP from a root, so a replacement must be attached at the same time. A permission must be allowed by an SCP at every level, so a draft list that lacks services used by production blocks those services in all 12 production accounts as soon as FullAWSAccess is detached. AWS describes replacing FullAWSAccess with an SCP that allows only a set of services; that is the correct approach, but only after the replacement is complete and tested. The judgment that this action is ineffective follows from the stem, which says production uses services not yet on the list.

Sources:
- Strategies for using SCPs: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_strategies.html
- SCP evaluation: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html
- Detaching organization policies with AWS Organizations: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_policies_detach.html

## CL-0208 — A

IAM Access Analyzer creates a finding for each resource shared outside the zone of trust. When the zone of trust is the organization, access from accounts inside the organization is treated as trusted, and only outside access is reported. Access Analyzer supports S3 buckets, KMS keys, IAM roles and SQS queues, among other types. For external access it analyses only resources in the Region where it is enabled, so an analyzer is needed in each of the two Regions. B is wrong because an analyzer with an account zone of trust would report other accounts of the organization as external. C is wrong because Macie covers S3 only. D is wrong because Block Public Access limits public access and does not report cross-account sharing with a named account.

Sources:
- What is IAM Access Analyzer?: https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html
- What is Amazon Macie?: https://docs.aws.amazon.com/macie/latest/userguide/macie-what-is.html
- Blocking public access to your Amazon S3 storage: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html

## CL-0209 — C, B, D, A

AWS describes SCP Deny statements as affecting all accounts below the level where they are attached, so a wrong statement affects every account under it. The exceptions come from reviewing the actual calls first, then the SCP is written, then it is tried on the OU with the least risk, and only then attached to production OUs. AWS also recommends that you test an SCP in a separate organization or OU that represents production, and then deploy it to more specific OUs and slowly to broader OUs. The order of steps is judgment based on these AWS descriptions.

Sources:
- Strategies for using SCPs: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_strategies.html
- SCP evaluation: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html
- General SCP examples - AWS Organizations: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_examples_general.html

## CL-0210 — B, C, D, A

The best step names the trigger, says where to look, gives a decision for each drift type, says what to write down, and says whom to call and where to find the number. The second step is safe and tells the cloud lead that night, but gives the reader no fix. The third step passes the work on only in the morning, so no person who can fix the drift hears about it that night. The fourth step tells an untrained reader to change settings without instructions, so it is last. The order follows the three priorities given in the stem. AWS lists 'Unplanned update to managed SCP' as a drift type and says re-registering the OU is the fastest fix for an OU with up to 1,000 accounts. The runbook ranking itself is judgment, not an AWS statement.

Sources:
- Types of governance drift - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/userguide/governance-drift.html

## CL-0211 — A

AWS says proactive controls scan resources before they are provisioned, resources that are not compliant are not provisioned, and they are implemented with CloudFormation hooks that monitor resources deployed through CloudFormation templates. Preventive controls deny actions and are implemented with SCPs and RCPs. Detective controls detect noncompliance after the fact and are implemented with AWS Config rules. 'Mandatory' is a guidance category, not a control type.

Sources:
- How controls work - AWS Control Tower: https://docs.aws.amazon.com/en_en/controltower/latest/userguide/how-controls-work.html
- Control behavior and guidance - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/controlreference/control-behavior.html

## CL-0212 — 3 (accepted: 2 to 4)

AWS says that when a finding shows access that is intentional, you can archive it, that archived findings are not deleted, and that you can unarchive them at any time. Archiving is the right way to close this finding because the owner approved the sharing and the finding shows only read access for one partner account. The action is not a 4 or 5 because the customer's policy in the stem requires a written record of the partner account, the approver and the date, and the action says to do nothing else. The score of 3 is judgment based on the stem, not an AWS statement.

Sources:
- Archive IAM Access Analyzer findings: https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-findings-archive.html

## CL-0213 — D, B, C, A

AWS says an SCP attached at the root applies to all OUs and accounts beneath it, and AWS describes SCPs as limits on member accounts. An SCP on each of five OUs covers future accounts in those OUs but not accounts in a new OU. An SCP on each of the 60 accounts covers no future accounts and needs the most work. An IAM policy in each account can be edited by that account's administrators, so it does not meet the requirement. The statements about who can edit IAM policies and who can manage SCPs come from the stem. The point that an in-account IAM policy can be changed by that account's administrators is reasoning from the stem, not an AWS statement. B ranks above C because B also covers new accounts that join the five existing OUs, while C covers no future account.

Sources:
- Service control policies (SCPs): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html
- Strategies for using SCPs: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_strategies.html

## CL-0214 — 5 (accepted: 4 to 5)

The plan goes to the primary source, tests the service hands-on with safe fake data, lists what is still unknown, uses a named expert, who is known to be free, to answer those points before the workshop, and tells the team lead early when the plan will be ready. That gives the best chance of an accurate workshop and shows the team lead that the risk is managed. This is judgment about learning habits, not an AWS statement.

Sources: none (judgment question)

## CL-0215 — C

AWS says users in member accounts can see organization trails, but they do not have sufficient permissions to delete the trail, turn logging on or off, change what events are logged, or change it in any other way. The restriction does not depend on an SCP, so the administrator's broad permissions in the member account do not change the result. The organization trail keeps logging events for that account.

Sources:
- Creating a trail for an organization - AWS CloudTrail: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html

## CL-0216 — D, B, C, A

Firm part of the order: The two Macie options are better than the other two because only Macie inspects contents. The job comes before automated discovery because of the request to check every object. Access Analyzer before Block Public Access is a judgment.

AWS says Macie sensitive data discovery jobs give deeper, more targeted analysis, and you define which buckets to analyse and how deep to sample. AWS says the sampling depth is the percentage of eligible objects that a job analyses, so 100 percent means all of them. Automated sensitive data discovery continually evaluates the bucket inventory and uses sampling to pick representative objects, so it does not check every object. IAM Access Analyzer reports who outside the zone of trust can reach a resource and does not inspect contents. Block Public Access limits public access and inspects nothing. The order of Access Analyzer before Block Public Access follows the tie rule in the stem: Access Analyzer at least shows which of the five buckets are reachable from outside, which is audit evidence, while a setting gives none. That tie rule is judgment, not an AWS statement.

Sources:
- What is Amazon Macie?: https://docs.aws.amazon.com/macie/latest/userguide/macie-what-is.html
- Scope options for sensitive data discovery jobs - Amazon Macie: https://docs.aws.amazon.com/macie/latest/user/discovery-jobs-scope.html
- How automated sensitive data discovery works - Amazon Macie: https://docs.aws.amazon.com/macie/latest/user/discovery-asdd-how-it-works.html
- What is IAM Access Analyzer?: https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html
- Blocking public access to your Amazon S3 storage: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html

## CL-0217 — 5 (accepted: 4 to 5)

AWS lists an unplanned update to a managed SCP as a type of drift, and says the fix is to re-register the OU, which is the fastest option for an OU with up to 1,000 accounts, or to update the landing zone. The action matches that, the OU has 40 accounts, and no workload needs the exception, so removing it is safe. Telling the engineer to use Control Tower follows the customer's change policy in the stem. That last point is judgment, not an AWS statement.

Sources:
- Types of governance drift - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/userguide/governance-drift.html

## CL-0218 — model reply below

Model reply: Hi Tomas, from Monday you own the weekly drift check, which finds places where our landing zone no longer matches the setup that AWS Control Tower expects. Every Monday morning, open AWS Control Tower in the management account, open the page that shows drift, and read the status. If it says there is no drift, write 'no drift' in the team ticket. If there is any drift, do not fix it yourself: call Anita, our cloud lead, on the number on the team wiki. I cannot be reached after Friday, so please ask Anita if anything here is unclear.

A good reply includes:
- States that the check is Tomas's job, starting Monday, and how often (every Monday morning).
- Gives the exact place to look (AWS Control Tower in the management account, the drift page).
- Gives the action for each of the two outcomes (write 'no drift' in the ticket, or call Anita on the number on the team wiki), and says not to fix drift himself.
- Explains drift in a few plain words, uses short sentences and no other unexplained jargon.
- Says that the writer cannot be reached after Friday and that Anita is the contact.

The best handover message tells the reader what he owns, when he does it, where he looks, what to do in each case and who to call. It uses the same words the reader will see and avoids explaining AWS features he does not need. This is judgment about handover writing, not an AWS statement.

Sources: none (judgment question)

## CL-0219 — B, A, D, C

Firm part of the order: The management account is last because the SCP does not apply there, which fails the policy requirement. The audit account is below the sandbox account because the stem ranks sharing with the security team's tools as a worse problem than sharing with other teams' work.

AWS says it is not recommended to run any production workloads in the Control Tower management account, and to create a separate Control Tower account for workloads. SCPs do not affect the management account, so the policy in the stem cannot be enforced there; that fails the first requirement. The other three places are member accounts under the root, so the SCP applies to them. A new account in a workload OU shares nothing and is first. AWS describes the audit account as a restricted account designed for the security and compliance teams, so a workload there shares an account with the security team's tools, which the stem ranks as worse than sharing with other teams' experiments in the sandbox account. That last ordering follows the customer priorities in the stem and is judgment, not an AWS statement.

Sources:
- What are the shared accounts? - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/userguide/what-shared.html
- Service control policies (SCPs): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

## CL-0220 — C

AWS says BlockPublicPolicy makes S3 reject new calls to PutBucketPolicy that would allow public access, and that enabling it does not affect existing bucket policies. RestrictPublicBuckets is the setting that restricts access to a bucket with a public policy to AWS service principals and authorised users within the bucket owner's account. So the bucket is still public until the policy is removed or RestrictPublicBuckets is turned on. Options A, B and D each state something that the AWS page does not say or that it contradicts.

Sources:
- Blocking public access to your Amazon S3 storage: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html

## CL-0221 — B

AWS says RCPs are resource-centric controls that set the maximum permissions available for resources in member accounts, and that they can affect effective permissions of principals outside the organization who access those resources. SCPs apply to principals inside the organization and cannot restrict outside principals. S3 is a supported service for RCPs. A is wrong for that reason. C is wrong by reasoning, not an AWS statement: a permissions boundary applies only to the IAM role it is attached to, and outside principals are not roles of this organization. D is wrong because a report after the change does not block access.

Sources:
- Resource control policies (RCPs): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html
- Authorization policies in AWS Organizations: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_authorization_policies.html

## CL-0222 — model reply below

Model reply: Hi Elena, yes, I can take it, and you are right that I have not used Macie yet. I will read the AWS user guide today, run a discovery job on a sandbox bucket with made-up data on Tuesday, and write down what I cannot answer. I will send you that list on Wednesday noon so that you or Rahul can fill the gaps before Thursday.

A good reply includes:
- Says yes clearly and does not hide that Macie is new to the writer.
- Names a concrete plan: read the AWS documentation and try the service in the sandbox account.
- Gives a date or time when the writer will report back (before Thursday).
- Plans to bring unanswered questions to a named person early.

The best reply accepts the work, is honest about the starting point, gives a concrete learning plan, and sets a time to report open gaps so the team lead can help before the meeting. This is judgment about learning on the job, not an AWS statement.

Sources: none (judgment question)

## CL-0223 — 2 (accepted: 1 to 3)

AWS says the account to be enrolled must not have existing AWS Config resources, and that a configuration recorder and delivery channel must be deleted or modified through the AWS CLI before enrollment. AWS also has a separate topic for enrolling accounts that have existing AWS Config resources, which modifies them instead of deleting them. Deleting the recorder tonight without the compliance team's agreement ignores the stated audit need and the separate AWS topic. Meeting the prerequisite is allowed, so the action is not a 1. The conclusion that the team must agree first is judgment, not an AWS statement.

Sources:
- Prerequisites for enrollment - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/userguide/enrollment-prerequisites.html
- Enroll an existing AWS account - AWS Control Tower: https://docs.aws.amazon.com/controltower/latest/userguide/enroll-account.html

## CL-0224 — D

AWS says that with the Bucket owner enforced setting for Object Ownership, ACLs are disabled, no longer affect permissions to data in the bucket, and the bucket owner owns every object. Access is then controlled by policies. AWS recommends keeping ACLs disabled unless you must control access object by object. A is wrong because BlockPublicPolicy affects bucket policies, not ACLs. B and C keep ACLs active, and the Object writer setting lets the uploader grant access through ACLs.

Sources:
- Controlling ownership of objects and disabling ACLs for your bucket: https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html
- Blocking public access to your Amazon S3 storage: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html

## CL-0225 — model reply below

Model reply: Hi Sam, I would not give the analysts logins to the management account. AWS recommends using that account only for tasks that must be done there. For this service you can name one of your member accounts, for example a security account, as its delegated administrator, and your analysts then manage all 30 accounts from there. I can set that up with your cloud team this week.

A good reply includes:
- Advises against giving the analysts access to the management account, in plain words.
- States that AWS recommends using the management account only for tasks that must be performed there.
- Offers the alternative in plain words: name a member account as the delegated administrator for the service, so the analysts manage all 30 accounts from there.
- Offers a next step with an owner or a time.

AWS says that many services let you register member accounts as delegated administrators, which reduces use of the management account, and recommends using the management account and its users and roles only for tasks that must be done by that account. The reply gives the advice, the AWS reason, the alternative and a next step in plain words. The offer of a time for the next step is judgment, not an AWS statement.

Sources:
- Delegated administrator for AWS services that work with Organizations: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_delegated_admin.html

