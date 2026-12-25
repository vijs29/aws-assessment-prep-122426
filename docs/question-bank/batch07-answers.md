# Question bank — batch 7 (CL-0151 to CL-0175): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0151 — C, A, B, D

AWS describes three phases. In the assess phase you assess readiness, take an initial look at the portfolio, and align stakeholders. In the mobilize phase you typically build the landing zone and run a more thorough portfolio assessment. In the migrate and modernize phase, the first stage (initialize) reviews the landing zone design and bandwidth and defines the runbooks. The second stage (implement) migrates servers at scale in waves with those runbooks. The order is stated by AWS.

Sources:
- Phases of a large migration - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/phases.html

## CL-0152 — C

AWS recommends that human users use federation and temporary credentials, and recommends IAM Identity Center for central access management. AWS says an organization instance supports all features of IAM Identity Center, that an account instance is for simpler single-account scenarios, and its comparison table shows no multi-account permissions and no access portal for AWS accounts for account instances. AWS also says an external identity provider connects through SAML 2.0 and SCIM. Account instances are meant for isolated deployments of selected AWS managed applications, so option B is wrong. Options A and D use long-term access keys for people, which AWS advises against.

Sources:
- What is IAM Identity Center?: https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- Manage an external identity provider - IAM Identity Center: https://docs.aws.amazon.com/singlesignon/latest/userguide/manage-your-identity-source-idp.html
- Organization and account instances of IAM Identity Center: https://docs.aws.amazon.com/singlesignon/latest/userguide/identity-center-instances.html

## CL-0153 — A

AWS says retire is for applications that you want to decommission or archive, so that you can shut down the servers in the stack. AWS lists zombie applications (average CPU and memory below 5 percent) and applications with no inbound connection for 90 days as typical candidates. Here nobody needs the application, and only its data must be kept, so the data can be archived and the servers shut down. Rehosting or replatforming would pay to migrate and run an unused application, and retaining it keeps the data center and servers running for seven years. That the data can be archived in a cheaper form is judgment, not an AWS statement; AWS says retire covers decommissioning or archiving.

Sources:
- Migration strategies (7 Rs) - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html

## CL-0154 — model reply below

Model reply: Hi Priya, I need your help with one decision. The Saturday cutover of the 60 servers is at risk, because the data copy to AWS needs three days and it cannot start until the network team opens one firewall rule; I asked them on the 1st, the 8th and the 12th and have no reply yet. Could you ask the network team to open the rule by Wednesday morning? If it is open by then, Saturday the 19th stays on; if not, I suggest we move the cutover to Saturday the 26th, which costs one more week of data center fees, and I will send you the new plan on Thursday morning.

A good reply includes:
- States the problem and the business impact in plain words (the Saturday cutover is at risk), without technical jargon
- Says what was already tried, with the dates of the requests
- Makes one specific request of Priya with a deadline of Wednesday the 16th at the latest (asking for today, Tuesday, is also good)
- Gives the fallback if the deadline is missed (move the cutover to the 26th) and when the next update comes
- Stays factual, with no blame on the network team

A good escalation goes to the person who can decide, gives the facts and the impact, shows what was tried, asks for one clear action with a date, states the fallback, and promises the next update. The latest useful date follows from the stem: a copy of three days must start by Wednesday to be ready for Saturday. It avoids blame and technical detail that a non-specialist does not need. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0155 — 1 (accepted: 1 to 2)

AWS describes refactoring as the most complex and costly strategy and says that for large migrations you should refactor only when the other strategies are not acceptable. AWS also recommends modernizing after migration rather than during it, and names rehost, replatform, relocate and retire as the common strategies for large migrations. Rewriting 40 applications before moving any of them is very unlikely to fit in seven months and puts the exit date at risk. That the deadline is unlikely to be met is judgment, not an AWS statement.

Sources:
- Migration strategies (7 Rs) - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html

## CL-0156 — A, B, C, D, E

AWS's getting started steps are: enable IAM Identity Center, connect the identity source, set up user access to accounts with permission sets (organization instance only), and give users sign-in instructions. For an external identity provider, AWS says you must provision all applicable users and groups into IAM Identity Center before you can make any assignments to AWS accounts, and SAML alone cannot query the provider for users and groups. So provisioning must be confirmed before assignments, and sign-in instructions come last.

Sources:
- Getting started with IAM Identity Center: https://docs.aws.amazon.com/singlesignon/latest/userguide/getting-started.html
- Manage an external identity provider - IAM Identity Center: https://docs.aws.amazon.com/singlesignon/latest/userguide/manage-your-identity-source-idp.html
- Provision users and groups from an external identity provider using SCIM: https://docs.aws.amazon.com/singlesignon/latest/userguide/provision-automatically.html

## CL-0157 — B, D, A, C

AWS guidance on wave planning says to filter the communication data and exclude shared services such as Active Directory, backup and monitoring, because technical shared services tend to glue the entire scope together. Dependency groups are then formed, and non-technical dependencies must be considered. A wave is the highest group level and contains dependency groups. AWS recommends keeping waves within 6 to 10 weeks. The data must exist before it can be filtered, so collecting comes first.

Sources:
- Wave planning - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/application-portfolio-assessment-guide/wave-planning.html

## CL-0158 — 4 (accepted: 3 to 5)

The action does not wait for perfect instructions: it states a clear assumption, a target and a limit, invites a correction, and starts work that is useful under any plan. It is not a 5 because it gives no date by which the manager should reply, and with nine days left a stated deadline for the correction (for example, tomorrow noon) would make the plan safer. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0159 — D

AWS says the relocate strategy can move instances or objects to a different VPC, AWS Region or AWS account, and gives moving an Amazon RDS DB instance to another VPC or AWS account as an example. AWS describes rehost as moving applications from a source environment to the AWS Cloud without changes, replatform as introducing some optimization, and repurchase as replacing the application with a different version or product. None of these three fits a move of an existing AWS-hosted instance between accounts.

Sources:
- Migration strategies (7 Rs) - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html

## CL-0160 — 2 (accepted: 1 to 3)

AWS says the sub condition key for a GitHub OIDC role must be limited to a specific organization or repository, otherwise GitHub Actions from outside your control could assume the role, and it shows an example limited to one repository and branch. The pattern repo:acme-corp/* is allowed by AWS and is limited to the organization, but it lets any workflow in any of the 80 repositories assume the production role, while only one repository on one branch needs it. AWS notes that a more specific value is better. It is not a 1 because it uses short-lived federated credentials, checks the audience, and does not leave the role open to the world.

Sources:
- Create a role for OpenID Connect federation (console): https://docs.aws.amazon.com/en_en/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

## CL-0161 — B

As of December 2026, AWS documentation says AWS Application Discovery Service is no longer open to new customers (it closed to new customers starting November 7, 2025) and says to use AWS Transform, which provides similar capabilities. AWS describes AWS Transform as covering discovery and planning of migration waves through network migration and server rehost. The Migration Evaluator FAQ says it does not do application dependency mapping, which AWS says is done elsewhere. AWS Transform MGN is the replication and cutover service; AWS says the AWS Transform agent uses MGN for data replication, so the MGN console alone is not the discovery and wave planning tool. That last point is a reading of AWS statements.

Sources:
- What is AWS Application Discovery Service?: https://docs.aws.amazon.com/application-discovery/latest/userguide/what-is-appdiscovery.html
- Migration Evaluator FAQs: https://aws.amazon.com/migration-evaluator/faqs
- AWS Application Migration Service is now AWS Transform MGN (Jun 8, 2026): https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-mgn-rebrand/
- AWS Application Discovery Service availability change: https://docs.aws.amazon.com/application-discovery/latest/userguide/application-discovery-service-availability-change.html
- VMware migration - AWS Transform: https://docs.aws.amazon.com/transform/latest/userguide/transform-app-vmware.html

## CL-0162 — C, D, A, B

AWS describes the workflow as: discovery that creates a validated infrastructure inventory, then application grouping and move groups (related applications that must migrate together), then a wave plan that sequences move groups into waves, and then server migration that rehosts the servers. Each stage needs the output of the one before it. AWS also says the migration agent uses AWS Application Migration Service (now AWS Transform MGN) to handle data replication.

Sources:
- AWS Migration and Modernization Blog: accelerating VMware migration with AWS Transform: https://aws.amazon.com/blogs/migration-and-modernization/accelerating-vmware-migration-aws-transforms-new-experience
- VMware migration - AWS Transform: https://docs.aws.amazon.com/transform/latest/userguide/transform-app-vmware.html

## CL-0163 — D

AWS says a user pool is a user directory that authenticates users, supports social and SAML or OIDC sign-in, and issues JSON web tokens to your app. AWS says an identity pool exchanges a trusted token (from a user pool, a social provider, or a SAML or OIDC provider) for temporary, limited-privilege AWS credentials so the app can call services such as Amazon S3. Tokens from a user pool are not AWS credentials, so option B does not work for S3 access. Options A and C use long-term access keys, which AWS advises avoiding.

Sources:
- What is Amazon Cognito?: https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

## CL-0164 — 5 (accepted: 4 to 5)

AWS guidance says to filter the communication data and exclude shared services such as Active Directory, backup and monitoring, because they tend to glue the entire scope together. It also says to look for single applications that bridge large clusters, because these single points of connection can help break the data into smaller groups, and that non-technical dependencies must be considered. The action follows all three statements.

Sources:
- Wave planning - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/application-portfolio-assessment-guide/wave-planning.html

## CL-0165 — C

AWS says each source server with the AWS Replication Agent communicates with the replication servers in the staging area subnet over TCP port 1500, which carries the replicated data, and must continuously communicate with the AWS Transform MGN API endpoint over TCP port 443. The endpoint has the form mgn.region.amazonaws.com, which the firewall team needs for its list. The other options swap or replace these ports. The agent installer also needs access to Amazon S3 locations that AWS lists on the same page; that is a separate rule and is not one of the two rules asked for.

Sources:
- Network requirements - AWS Transform MGN: https://docs.aws.amazon.com/en_us/mgn/latest/ug/preparing-environments.html
- AWS Application Migration Service is now AWS Transform MGN (Jun 8, 2026): https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-mgn-rebrand/

## CL-0166 — A, B, C, D

AWS recommends temporary credentials for workloads outside AWS, including managed CI/CD platforms, and lists AssumeRoleWithWebIdentity with a token from an identity provider as a way to get them. AWS also says to limit the sub condition of a GitHub trust policy to a specific organization or repository (and recommends a more specific value than the whole organization) and says to grant only the permissions required. Both OIDC options avoid stored long-term keys, and A is narrower than B. Long-term access keys are what AWS advises against where temporary credentials can be used; C at least limits permissions, while D has administrator permissions. The order of B and C follows AWS's preference for temporary credentials; weighing them against each other is judgment, not an AWS statement.

Sources:
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- Create a role for OpenID Connect federation (console): https://docs.aws.amazon.com/en_en/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html

## CL-0167 — B, D, E, A, C

AWS says marking servers as Ready for cutover shows that testing is complete and the servers are ready for cutover, and the next step after it is launching the cutover instance. The lifecycle page says a server stays in Ready for cutover until you launch a cutover instance. AWS says that finalizing a cutover is for when you are completely done and the cutover was successful, and that it stops data replication, discards all replicated data and terminates the replication resources. So the owner's confirmation has to come before finalizing. After finalizing, the next step shown is to mark the servers as archived. That the confirmation comes before finalizing follows from the customer's stated rule and from these AWS statements.

Sources:
- Marking as Ready for cutover - AWS Transform MGN: https://docs.aws.amazon.com/mgn/latest/ug/finalizing-test.html
- Finalizing a cutover - AWS Transform MGN: https://docs.aws.amazon.com/mgn/latest/ug/finalizing-cutover-2.html
- Migration lifecycle - AWS Transform MGN: https://docs.aws.amazon.com/mgn/latest/ug/lifecycle.html

## CL-0168 — B, C, A

Draft B gives the impact, the date, what was tried, one clear request with a deadline, a fallback and the time of the next update, and it does not blame anyone. Draft C has the facts and no blame, but buries them, gives no date and no specific request, so Marcus has to work out what to do. Draft A blames people, gives no facts about what is needed, no ask, no date and no fallback, and it is likely to cause conflict. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0169 — 2 (accepted: 1 to 3)

AWS says Migration Evaluator supports servers on x86 architecture with their attached block storage and does not support modelling of Solaris, AIX or other non-x86 devices, and is not designed for reporting on mainframes. AWS also says it does not do application dependency mapping, so taking the dependency map from a different source is correct. The action is partly right: the split of the dependency work is correct, but it assumes Migration Evaluator can build the business case for the AIX servers and the mainframe, which it cannot, so the finance team's requirement for all 531 servers is not met. That a score of 2 fits this is judgment, not an AWS statement.

Sources:
- Migration Evaluator FAQs: https://aws.amazon.com/migration-evaluator/faqs

## CL-0170 — B, D, A, E, C

AWS describes the flow as follows. The user browses to the organization's portal and chooses the console. The portal verifies the identity and sends a SAML authentication response to the browser. The browser posts the assertion to the AWS sign-in endpoint. The endpoint requests temporary security credentials for the user and creates a console sign-in URL, and the browser is then redirected to the console. The user never supplies AWS credentials.

Sources:
- Enabling SAML 2.0 federated principals to access the AWS Management Console: https://docs.aws.amazon.com/en_en/IAM/latest/UserGuide/id_roles_providers_enable-console-saml.html

## CL-0171 — B

AWS recommends keeping migration waves within 6 to 10 weeks and says that smaller waves are preferable, where possible, because they reduce the impact of delays and migration blockers. AWS also says that waves that contain more than one dependency group can be decomposed into smaller waves. A wave per server ignores dependency groups, which must move together, and AWS notes that ordering waves by technical capability creates pockets of complexity in later waves.

Sources:
- Wave planning - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/application-portfolio-assessment-guide/wave-planning.html

## CL-0172 — model reply below

Model reply: Hi Sam, to make sure I aim at the right target, I will start by listing the dev costs by service from the cost reports, and I will send that to you on Thursday. Two questions will change the plan: what saving do you need (for example, 20 percent or a fixed amount), and is anything in dev off limits, such as the shared test database? Until I hear from you I will assume that all accounts tagged dev are in scope and that nothing is switched off without your approval.

A good reply includes:
- Says what you will do now without waiting (for example, list dev costs by service from the cost reports)
- Asks the one or two questions that most change the plan (target saving, what is off limits or which accounts count)
- States a clear assumption you will work on until Sam answers
- Gives a date when Sam will get the next result
- Keeps a polite, short, plain tone

A good reply to an unclear request does not stop work and does not guess silently. It starts with a useful step, asks only the few questions that change the plan, states the assumption so Sam can correct it, and gives a date. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0173 — C, D, A, B

AWS describes rehost as moving an application without any change, replatform as moving it with some optimization, and refactor as the most complex and costly strategy, to be used for large migrations only when the others are not acceptable. Retain keeps the application in the source environment, which misses the exit deadline. Rehost needs the least change and the least time, replatform adds some work, refactor meets the date only barely and at high cost, and retain fails the requirement. The estimates in the question are given facts.

Sources:
- Migration strategies (7 Rs) - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html

## CL-0174 — 1 (accepted: 1 to 2)

AWS says finalizing a cutover is for when you are completely done and the cutover was successful. It stops data replication, discards all replicated data and terminates the AWS resources used for replication. The customer's own rollback plan needs the replicated data until Monday, so finalizing on Saturday morning breaks the plan and removes the data the rollback depends on.

Sources:
- Finalizing a cutover - AWS Transform MGN: https://docs.aws.amazon.com/mgn/latest/ug/finalizing-cutover-2.html

## CL-0175 — 3 (accepted: 2 to 4)

AWS says permission sets are used to create permissions for common job functions, provision them across accounts and assign them to users and groups, and that this is available for organization instances. AWS also says to grant only the permissions required (least privilege). The action uses a group, separates dev from production, and gives production read-only access. AWS describes AdministratorAccess as granting all actions for all services and resources, and describes PowerUserAccess as allowing all actions except IAM, AWS Organizations and Account Management. Because the engineers do not need to manage IAM in dev, AdministratorAccess is wider than needed, so the action is not a 5; a narrower policy such as PowerUserAccess would fit better. That weighing is judgment, not an AWS statement.

Sources:
- What is IAM Identity Center?: https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- AWS managed policies for job functions: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_job-functions.html

