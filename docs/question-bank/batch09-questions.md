# Question bank — batch 9 (CL-0201 to CL-0225): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0201 · Cloud Computing · SCP and the management account · single · difficulty 2

You are a consultant at a customer. The customer has an AWS organization with all features enabled: one management account and 12 member accounts. The security lead attached an SCP to the organization root that denies launching EC2 instances outside two named Regions. A platform engineer then signed in to the management account with an administrator role and launched an instance in a third Region. The launch succeeded. The security lead asks you why the SCP did not stop it. Which explanation is correct?

Choose one:

- A. SCPs apply only to the root user of each account, so the administrator role in the management account was never limited.
- B. SCPs do not affect users or roles in the management account, because they limit only member accounts, so the launch was not blocked.
- C. An SCP on the root takes effect in an account only after the account owner accepts it, and the management account never accepted it.
- D. The administrator role has AdministratorAccess, and an Allow in an identity-based policy overrides a Deny in an SCP.

## CL-0202 · Information Security · Organization-wide Block Public Access · ranking · difficulty 2

You are a consultant at a customer. The customer has 40 AWS accounts in one organization with all features enabled. The security team requires that no S3 bucket in any account can ever be made public. The requirement covers buckets that will be created later and accounts that will join later. Administrators of member accounts hold the permission to change S3 settings in their own account, and the security team does not want them to be able to switch the protection off. Prevention counts for more than detection after the fact. Rank these four approaches from the strongest to the weakest way to meet the requirement.

Rank from first/best to last/worst:

- A. Run a script once that turns on all four account-level Block Public Access settings in each of the 40 accounts.
- B. Ask each account owner to review bucket permissions once a month and list any public bucket in a shared spreadsheet.
- C. Attach an Amazon S3 policy in AWS Organizations to the root that turns on Block Public Access for all accounts, so that account administrators cannot change the settings while the policy is attached.
- D. Run a script once that turns on all four bucket-level Block Public Access settings on every bucket that exists today.

## CL-0203 · Cloud Computing · Enrolling an existing account · ranking · difficulty 2

You are a consultant at a customer that already uses AWS Control Tower. The customer wants to bring one existing account under Control Tower governance. The account is in the same AWS organization, in an OU named Legacy that is not registered with AWS Control Tower, and it already has the AWSControlTowerExecution role with the required permissions and trust. The customer's change process says that an existing account is enrolled first into the registered OU named Enrollment, and is moved to the registered Production OU only after enrollment succeeds. The account has an AWS Config configuration recorder and a delivery channel from an older project. The customer chose to remove them, but the compliance owner has not yet agreed to that. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Get the compliance owner's agreement that the existing AWS Config configuration recorder and delivery channel can be removed.
- B. Remove the AWS Config configuration recorder and delivery channel from the account, for example with the AWS CLI.
- C. Start enrollment of the account in AWS Control Tower and select the registered Enrollment OU.
- D. After enrollment succeeds, move the account from the Enrollment OU to the registered Production OU, and then update the account in the AWS Control Tower console.

## CL-0204 · Technical Communication · Handover note completeness · rating · difficulty 2

You are a consultant finishing a landing zone project at a customer. You leave on Friday. The customer's operations team of four people has not used AWS Control Tower before and will run the landing zone from Monday. You write the handover note below and rate how effective it is for this team.

**Action:** Reply: "Hi team, the landing zone is finished. The accounts for Finance, Retail and Data were created and are under the OUs of the same names. To get a new account, send the form on the team wiki to Priya, and she approves it the same day. Controls are on. Drift can happen sometimes, so just fix it in the console. I am available by email for questions until 30 January. Thanks for a good project."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0205 · Cloud Computing · SCP allow at every level · single · difficulty 3

You are a consultant at a customer. In the customer's organization, the FullAWSAccess SCP is attached to the root and to every account. For the OU named Analytics, the customer detached FullAWSAccess and attached an SCP that allows only Amazon S3 and Amazon Athena actions. A developer in an account inside the Analytics OU uses an IAM role that has the AdministratorAccess managed policy. The developer tries to launch an EC2 instance and receives an access denied error. There is no Deny statement for EC2 in any SCP. Which explanation is correct?

Choose one:

- A. An SCP on an OU can only deny actions, so a hidden Deny statement for EC2 must exist in the SCP attached to the OU.
- B. The FullAWSAccess policy attached to the account is closer to the role than the OU policy, so the account-level policy wins.
- C. The AdministratorAccess managed policy applies only to IAM users and not to IAM roles, so the role had no EC2 permission.
- D. The OU SCP has no Allow for EC2 actions, and an action must be allowed at every level, so EC2 is denied despite the role's own permissions.

## CL-0206 · Workstyles · Learning a new service before a meeting · ranking · difficulty 2

You are a consultant on a project. On Monday your manager asks you to join a customer meeting on Thursday, where the customer's security team will ask about IAM Access Analyzer. You have never used the service. You have a sandbox AWS account that the project may use and about four hours a day of free time before Thursday. Your manager expects you to give the security team correct answers. Rank these four plans from best to worst.

Rank from first/best to last/worst:

- A. Tell your manager you already know the service well so that no one asks you to prepare.
- B. Read three blog posts by other consultants about the service, build your meeting notes from them, and tell your manager that you have not used the service yourself.
- C. Read the AWS user guide pages for the service, create an analyzer in the sandbox account with a test bucket shared to another account, and write down open questions to ask an experienced colleague before Thursday.
- D. Go to the meeting without preparing and tell the customer you will get back to them on every question.

## CL-0207 · Cloud Computing · Removing FullAWSAccess · rating · difficulty 2

You are a consultant at a customer. The customer's organization has 12 member accounts that run production workloads. The security lead wants to allow only an approved list of services in the future. The list is not final, and production workloads use some services that are not yet on it. The customer's administrators hold the permissions to edit SCPs, and the FullAWSAccess SCP is currently attached to the root, the OUs and the accounts. You are asked to prepare the first step and rate the following action.

**Action:** Detach the FullAWSAccess SCP from the organization root now, and attach an allow-list SCP that holds only the services on the draft list so far. Add the other services later, once the approved list is final.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0208 · Information Security · Detecting external access to shared resources · single · difficulty 2

You are a consultant at a customer. The customer uses one AWS organization with 30 accounts, and its workloads run in two Regions. Sharing resources between accounts of the organization is allowed. The security team wants to be alerted when any S3 bucket, KMS key, IAM role or SQS queue can be reached from an AWS account outside the organization. They want one service for all four resource types. You work in the organization's management account. Which design meets this need and raises no alerts for sharing between accounts inside the organization?

Choose one:

- A. Create an IAM Access Analyzer with the organization as the zone of trust in each of the two Regions.
- B. Create an IAM Access Analyzer with each account as its own zone of trust in each of the two Regions.
- C. Enable Amazon Macie in every account and use its S3 bucket policy findings for all four resource types.
- D. Turn on an organization-level S3 Block Public Access policy and use its reports for all four resource types.

## CL-0209 · Cloud Computing · Safe rollout of a Region-restriction SCP · ranking · difficulty 2

You are a consultant at a customer. The customer wants an SCP that denies actions outside two approved Regions in all 30 member accounts. The accounts are in four OUs: Test (two accounts), Dev, Staging and Production. Teams run live workloads, and nothing may break. The customer has already confirmed which global services must stay allowed. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Attach the SCP to the Dev, Staging and Production OUs one at a time, in that order, and watch for access denied errors after each.
- B. Write the SCP with a Deny statement for the Region condition, and with exceptions for the confirmed global services and for any other service that the review found.
- C. Review the CloudTrail logs of the last quarter to list the Regions and services that each account really uses.
- D. Attach the SCP to the Test OU and ask each team to run its deployment and its checks there.

## CL-0210 · Technical Communication · Writing a clear runbook step · ranking · difficulty 2

You are a consultant writing a runbook for a customer's night-shift operations team. The team did not build the landing zone and does not know AWS Control Tower well. One step covers what to do when an alert about drift arrives. For this step, drift of the type 'Unplanned update to managed SCP' is fixed by re-registering the OU named in the alert, and any other drift type needs the cloud lead. The customer judges each version in this order of importance: first, the reader knows exactly what to do; second, a person who can fix the drift hears about it that night; third, an untrained reader does not change settings without instructions. Rank these four versions of the step from best to worst for the night-shift reader.

Rank from first/best to last/worst:

- A. Drift is a security risk, so fix any drift you see as fast as you can and be careful.
- B. When an alert about drift arrives, open AWS Control Tower in the management account and read the drift type. If the type is 'Unplanned update to managed SCP', re-register the OU named in the alert and write the time in the ticket. For any other type, stop and call the cloud lead on the number in section 2.
- C. When an alert about drift arrives, open AWS Control Tower in the management account and read the drift type. Write the type in the ticket and call the cloud lead at once on the number in section 2. Do not change anything.
- D. Drift alerts are looked after by the platform team, so check with them in the morning if you see one.

## CL-0211 · Cloud Computing · Choosing a Control Tower control type · single · difficulty 2

You are a consultant at a retail customer. All infrastructure at the customer is deployed with AWS CloudFormation templates. The compliance team wants a check of each template's resources against policy before anything is created, so that a non-compliant resource is never provisioned. They do not want a rule that denies API calls in the account, and they do not want to find problems after the resources exist. Which AWS Control Tower control type fits?

Choose one:

- A. A proactive control, which is implemented with CloudFormation hooks and checks resources before they are provisioned.
- B. A detective control, which is implemented with AWS Config rules and checks resources before they are provisioned.
- C. A preventive control, which is implemented with service control policies and checks template resources before they are provisioned.
- D. A mandatory control, which is a control type that Control Tower applies to templates before resources are provisioned.

## CL-0212 · Information Security · Archiving an approved sharing finding · rating · difficulty 2

You are a consultant at a customer. IAM Access Analyzer reports an external access finding for the S3 bucket named partner-exports, which is shared with the AWS account of a logistics partner. Maria, the customer's data owner for this bucket, has confirmed in writing that this sharing is approved and that the bucket holds only shipping schedules. The security team has asked you to close the finding. The finding shows read access only, for that one partner account. The customer's policy says that every archived finding needs a written record of the partner account, the approver and the date. You may archive findings in this account. You propose the action below and rate it.

**Action:** Archive the finding in IAM Access Analyzer, and do nothing else.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0213 · Cloud Computing · Applying a restriction at scale · ranking · difficulty 2

You are a consultant at a customer. The customer's organization has 60 member accounts in five OUs. The security team wants to deny the action iam:CreateUser in every member account. The restriction must also cover accounts that will be created later, including those in OUs that do not exist yet, and administrators in member accounts must not be able to remove it. Only administrators of the management account can manage SCPs. Administrators in member accounts can edit IAM policies in their own accounts. Rank these four approaches from best to worst, by how much of the requirement each one meets. Where two meet it equally, the one that needs less work ranks higher.

Rank from first/best to last/worst:

- A. Add the Deny statement as an IAM policy in each of the 60 accounts with a script.
- B. Attach the same SCP to each of the five existing OUs.
- C. Attach the same SCP to each of the 60 existing member accounts.
- D. Attach one SCP with the Deny statement to the organization root.

## CL-0214 · Workstyles · Learning a service for a workshop · rating · difficulty 2

You are a consultant at a customer site. On Tuesday your team lead asks you to run a 45-minute workshop on Amazon Macie for the customer's data team on Friday. You have not used Macie. You have a sandbox AWS account that the project may use. Rahul, a colleague who has used Macie, has told you that he can answer questions on Thursday morning. You write down your plan and rate it.

**Action:** Reply to the team lead: "Yes, I can do it. I have not used Macie, so I will read the AWS user guide on Tuesday, run a discovery job on a bucket in the sandbox account that holds only made-up customer records on Wednesday, and list the questions I cannot answer. I will ask Rahul, who has used Macie, to answer them on Thursday morning. I will send you the outline by Thursday noon so that you can check it."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0215 · Cloud Computing · Organization trail and member accounts · single · difficulty 2

You are a consultant at a customer. The customer's management account created a CloudTrail organization trail that logs events for all 30 member accounts into a central bucket. An administrator in one member account, who has the AdministratorAccess managed policy in that account, wants to stop logging for that account and tries to delete the trail. The customer has no SCP that mentions CloudTrail. What happens?

Choose one:

- A. The trail is deleted in that account only, and the central bucket keeps the earlier events from that account.
- B. The administrator can stop logging in that account, but the management account's copy of the trail keeps logging.
- C. The administrator can see the trail but cannot delete it or turn logging off, so logging for the account continues.
- D. The deletion fails only if the customer also attaches an SCP that denies the CloudTrail delete action to the member accounts.

## CL-0216 · Information Security · Choosing a Macie discovery option · ranking · difficulty 2

You are a consultant at a customer. An external audit starts in two weeks. The auditors ask the customer to show whether five named S3 buckets, out of about 300 buckets in the organization, contain payment card numbers. The five buckets are in one account. The customer wants every object that Macie can analyse in those five buckets checked, and the auditors do not accept a sample. The customer has Amazon Macie available in all accounts, and IAM Access Analyzer and S3 Block Public Access are also in use. Rank these four options from the best to the weakest fit for finding card numbers in those five buckets. Where two options give no evidence about card numbers, the one that gives other useful audit evidence about these five buckets ranks higher.

Rank from first/best to last/worst:

- A. Turn on S3 Block Public Access settings for the five buckets and report that they are protected.
- B. Rely on Macie automated sensitive data discovery, which samples representative objects across all buckets.
- C. Use IAM Access Analyzer external access findings to see which of the five buckets can be reached from outside.
- D. Run a Macie sensitive data discovery job on the five buckets with the sampling depth set to 100 percent.

## CL-0217 · Cloud Computing · Resolving drift after a manual SCP change · rating · difficulty 2

You are a consultant at a customer that uses AWS Control Tower. Control Tower reports drift on the OU named Retail-Prod, which holds 40 accounts. The cause is that an engineer edited a Control Tower managed SCP in the AWS Organizations console and added an exception. No workload needs this exception, and the engineer confirms that no account used it, and the customer's change policy says that control changes must be made through Control Tower. You are allowed to act in the management account, and the customer's change window for Retail-Prod is open now. You propose the action below and rate it.

**Action:** Re-register the Retail-Prod OU in AWS Control Tower to bring the managed SCP back to its expected state. Then tell the engineer that control changes must be made through Control Tower and not in the Organizations console.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0218 · Technical Communication · Handover message for an on-call engineer · short · difficulty 2

You are a consultant leaving a customer on Friday. Tomas is an on-call engineer at the customer who did not attend the project meetings and is not an AWS Control Tower expert. He will do a weekly check of drift in the landing zone from Monday. The check is: open AWS Control Tower in the management account every Monday morning, open the page that shows drift, and read the status. If there is no drift, he writes 'no drift' in the team ticket. If there is drift, he calls the cloud lead, Anita, on the number on the team wiki, and does not try to fix it. You cannot be reached after Friday. Write a handover message of three to five sentences to Tomas.

Write your answer in your own words.

## CL-0219 · Cloud Computing · Where to place a new workload · ranking · difficulty 2

You are a consultant at a customer that uses AWS Control Tower. The customer is starting a new production payments batch job. The security policy requires that an SCP denying iam:CreateUser applies to the account that runs it. That SCP is attached to the organization root. The policy requirement comes first. After that, the customer's priority is that the job must not share an account with the security team's tools, and then that it should not share an account with other teams' work. The options for where to run it are listed below. Rank these four places from best to worst.

Rank from first/best to last/worst:

- A. An existing account in the Sandbox OU that three other teams use for experiments.
- B. A new account in a workload OU, created with AWS Control Tower Account Factory.
- C. The management account of the organization, because it already has billing and governance set up.
- D. The Control Tower audit account, which is a member account used by the security team.

## CL-0220 · Information Security · Block Public Access on an existing public policy · single · difficulty 2

You are a consultant at a customer. An S3 bucket in the customer's account has a bucket policy from last year that grants s3:GetObject to every principal. An administrator turned on only the BlockPublicPolicy setting for the whole account and reports that the bucket is now private. You are asked whether this is correct. Which answer is right?

Choose one:

- A. It is correct, because BlockPublicPolicy removes public statements from policies that already exist.
- B. It is correct, because account-level settings delete public grants from every bucket in the account.
- C. It is not correct, because BlockPublicPolicy rejects only new public policies, and RestrictPublicBuckets is the setting that limits access under an existing public policy.
- D. It is not correct, because account-level settings never apply to a bucket that has its own bucket policy.

## CL-0221 · Cloud Computing · Choosing between SCP and RCP · single · difficulty 3

You are a consultant at a customer. The customer's organization has 50 member accounts with S3 buckets. The security team requires that principals outside the organization can never read objects from any bucket in the member accounts, even when a team writes a bucket policy by mistake that grants access to an outside account. The customer has no buckets in the management account. Ignore access by AWS services that act on the customer's behalf. Which policy type meets the requirement with one policy at the organization root?

Choose one:

- A. An SCP at the root that denies s3:GetObject for principals that do not belong to the organization.
- B. An RCP at the root that limits access to the S3 buckets in member accounts to principals of the organization.
- C. A permissions boundary that is attached to every IAM role in the organization and denies outside access.
- D. A detective control that reports bucket policies which grant access to outside accounts after they are changed.

## CL-0222 · Workstyles · Replying to a request to learn quickly · short · difficulty 2

You are a consultant on a project. Elena, your team lead, writes: 'The customer's data team has questions about Amazon Macie on Thursday. Can you take it? I know you have not used it.' It is Monday morning. The data team wants a short overview of what Macie does and how it would work on their buckets. Rahul, a colleague, has used Macie. You can use a sandbox AWS account and you have about three hours a day free. Write a reply of two to four sentences to Elena.

Write your answer in your own words.

## CL-0223 · Cloud Computing · Config recorder removal before enrollment · rating · difficulty 2

You are a consultant at a customer. The customer wants to enroll an existing account in AWS Control Tower. The account has an AWS Config configuration recorder and delivery channel. The compliance team told you that it needs the configuration history of this account for an audit that starts next month, and it has not yet said whether it can lose the recorder. You have administrator access to the account. You propose the action below and rate it.

**Action:** Delete the AWS Config configuration recorder and delivery channel in the account tonight so that the enrollment can start tomorrow morning.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0224 · Information Security · Disabling ACLs on an S3 bucket · single · difficulty 2

You are a consultant at a customer. A partner uploads files to a customer's S3 bucket, and some uploads have used a public-read ACL by mistake. The customer wants ACLs to have no effect on access to this bucket, so that ACLs on objects cannot make any object public. No application of the customer relies on ACLs. Access is controlled by bucket policies. Which change meets the requirement?

Choose one:

- A. Turn on only the BlockPublicPolicy setting for the bucket, which stops public ACLs on the partner's uploads.
- B. Set Object Ownership to Object writer so that the partner's account owns each object that it uploads.
- C. Set Object Ownership to Bucket owner preferred so that ACLs still work and the bucket owner owns new objects uploaded with the bucket-owner-full-control ACL.
- D. Set Object Ownership to Bucket owner enforced so that ACLs are disabled and no longer affect access.

## CL-0225 · Cloud Computing · Giving a security team organization-wide access · short · difficulty 2

You are a consultant at a customer. Sam, the customer's security director, is not technical. He writes: 'My team needs to manage a security service for all 30 of our AWS accounts. I plan to give each analyst a login to the management account so they can do it. Is that fine?' The service supports delegated administrators in AWS Organizations. Write a reply of two to four sentences to Sam in plain words.

Write your answer in your own words.

