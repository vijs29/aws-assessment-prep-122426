# Question bank — batch 7 (CL-0151 to CL-0175): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0151 · Cloud Computing · Phases of a large migration · ranking · difficulty 2

You are a consultant at a customer that plans to move about 600 servers to AWS over two years. The program sponsor asks you to lay out the work in the order that the AWS guidance for large migrations uses. Rank these four activities in the order they happen, first to last.

Rank from first/best to last/worst:

- A. Build the AWS landing zone and run a more thorough portfolio assessment.
- B. Review the landing zone design, check that it has enough bandwidth for the planned scale, and define the runbooks.
- C. Assess cloud readiness, take an initial look at the portfolio, and confirm that the key stakeholders agree.
- D. Migrate servers at scale in waves by following the runbooks.

## CL-0152 · Information Security · Central workforce access to many accounts · single · difficulty 2

You are a consultant at a customer with 2,000 employees and 45 AWS accounts in one AWS Organizations organization. Today each account has its own IAM users. The customer has a corporate identity provider that supports SAML 2.0 and SCIM. Requirements: employees sign in with their corporate identity, access is managed in one place, no long-term access keys for people, and job-function permissions are given to groups in selected accounts. Which design fits best?

Choose one:

- A. Create an IAM user for each employee in each of the 45 accounts, with a console password and an access key for command-line use.
- B. Enable an account instance of IAM Identity Center in one account, connect the identity provider, and add all 45 accounts to its permission sets.
- C. Enable an organization instance of IAM Identity Center, connect the identity provider with SAML 2.0 and SCIM, and assign groups with permission sets.
- D. Create one IAM user per employee in a central account, and let each person use a long-term access key to assume roles in the other 44 accounts.

## CL-0153 · Cloud Computing · Choosing the retire strategy · single · difficulty 2

You are a consultant at a customer reviewing a portfolio of 220 servers before a migration. One reporting application has used less than 5 percent of CPU and memory on average and has had no inbound connections for 90 days. Its business owner confirms that the department that used it has closed and that no one needs the application any more. The customer's records policy still requires the application's data to be kept, read-only, for seven years. Which AWS migration strategy fits this application?

Choose one:

- A. Retire the application: archive its data as the policy requires, then shut down its servers.
- B. Rehost the application with AWS Transform MGN so that its data stays available in a running system.
- C. Replatform the application onto a managed database so that its data stays available in a running system.
- D. Retain the application in the data center until the seven-year retention period has ended.

## CL-0154 · Technical Communication · Writing a clear escalation · short · difficulty 2

You are a consultant at a customer that is moving 60 servers to AWS. The cutover is set for Saturday the 19th. Before the cutover, the servers must copy their data to AWS for at least three days, and the copy cannot start until the customer's network team opens one firewall rule between the data center and AWS. You asked the network team on the 1st, the 8th and the 12th. It is now Tuesday the 15th and there is no answer. If the rule is open by Wednesday the 16th, the copy finishes in time; the cutover can move to Saturday the 26th at the cost of one more week of data center fees. Priya, the customer's program director, has the authority to direct the network team and is not a network specialist. Write a message of three to five sentences to Priya that escalates the issue.

Write your answer in your own words.

## CL-0155 · Cloud Computing · Refactoring before migrating · rating · difficulty 2

You are a consultant at a customer that must leave its data center in seven months. It has 300 servers that run 40 applications. Most are standard business applications with no known problems on the current platform. The customer's team lead proposes a plan for the whole portfolio.

**Action:** Re-architect all 40 applications into cloud-native services first, and only then move any of them, so that no application is moved twice.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0156 · Information Security · Setting up IAM Identity Center with an external identity provider · ranking · difficulty 3

You are a consultant at a customer that uses an external identity provider and has 20 AWS accounts in AWS Organizations. The customer wants its engineers to sign in to the AWS access portal and reach selected accounts through IAM Identity Center. No IAM Identity Center instance exists yet. The engineers' groups are already assigned to the IAM Identity Center application in the identity provider. Rank these five steps in the order they must be done, first to last.

Rank from first/best to last/worst:

- A. Enable IAM Identity Center as an organization instance.
- B. Connect the external identity provider to IAM Identity Center with SAML 2.0 for sign-in and SCIM for provisioning.
- C. Check that the needed users and groups from the identity provider now exist in IAM Identity Center.
- D. Assign the synced groups to the selected accounts, using permission sets.
- E. Send the engineers sign-in instructions for the AWS access portal.

## CL-0157 · Cloud Computing · Building waves from dependency data · ranking · difficulty 2

You are a consultant at a customer that has discovery data for 300 servers. The data shows one huge group of 280 servers, because almost every server talks to Active Directory, the backup system and the monitoring system. The customer needs migration waves. Rank these four steps in the order you should do them, first to last.

Rank from first/best to last/worst:

- A. Form dependency groups from the filtered data, and include non-technical dependencies.
- B. Collect the communication data between servers from the discovery tool.
- C. Assign the dependency groups to waves that are kept within 6 to 10 weeks.
- D. Filter out the traffic to shared services such as Active Directory, backup and monitoring.

## CL-0158 · Workstyles · Handling ambiguity · rating · difficulty 2

You are a consultant at a customer. The customer's operations manager gives you this task: "Make the reporting system faster before month-end." Month-end is in nine days. The reporting system keeps timing logs of every report each month. No one has said which reports are slow, how fast they must be, or what you may change. The manager is in meetings most of the week but answers short messages within a day.

**Action:** Send the manager a short message: "I will focus on the three slowest reports in last month's report timing logs and aim for under 30 seconds each, without changing report content. Please tell me if you want a different focus." Then start collecting timing measurements for all reports, which is needed under any plan.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0159 · Cloud Computing · Choosing the relocate strategy · single · difficulty 2

You are a consultant at a customer that runs a production Amazon RDS for MySQL instance in one AWS account. The customer is creating a new dedicated account for its data systems and wants this instance to be moved there, in the same Region, with the same engine and settings. The application code will not change. Which AWS migration strategy describes this move?

Choose one:

- A. Rehost, because the database is moved without any changes to it.
- B. Repurchase, because the customer ends up with a different database product in the new account.
- C. Replatform, because the database is moved to a different place and so is optimized.
- D. Relocate, because an existing instance is moved to a different AWS account.

## CL-0160 · Information Security · Trust policy for a CI/CD role · rating · difficulty 3

You are a consultant at a customer whose deployment pipeline runs in GitHub Actions. The customer has created an IAM OIDC identity provider for GitHub in its production AWS account. Only one repository, acme-corp/billing-deploy, on its main branch, is meant to deploy to production. The company has about 80 other repositories in the same GitHub organization, and many people create branches and workflows in them. A team member proposes the trust policy of the production deployment role.

**Action:** Trust policy: the principal is the GitHub OIDC provider, the action is sts:AssumeRoleWithWebIdentity, and the conditions require the audience to be sts.amazonaws.com and the subject (sub) to match, with the StringLike operator, the pattern repo:acme-corp/* . The role has the permissions needed to deploy to production.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0161 · Cloud Computing · Discovery service for a new customer · single · difficulty 3

You are a consultant at a customer that has 800 VMware virtual machines in its data center and has not used any AWS migration service before. It is December 2026. The customer asks which AWS service to use to discover the servers and plan migration waves with as little manual work as possible. A colleague suggests AWS Application Discovery Service because the customer runs VMware. Which advice is correct according to current AWS documentation?

Choose one:

- A. Use AWS Application Discovery Service, because its Agentless Collector is the AWS discovery tool for VMware and the service is open to all customers today.
- B. Use AWS Transform, which AWS names as the alternative to Application Discovery Service for new customers, with discovery and wave planning.
- C. Use Migration Evaluator, because it maps the dependencies between applications and servers and builds migration waves from them.
- D. Use the AWS Transform MGN console alone, because it discovers servers by itself and groups them into waves before replication.

## CL-0162 · Cloud Computing · AWS Transform workflow for VMware servers · ranking · difficulty 3

You are a consultant at a customer that uses the AWS Transform agentic workflow for VMware to move servers to Amazon EC2. The customer wants to know how the work flows from the first input to the final move. Rank these four stages of the workflow in the order the workflow performs them, first to last. The network migration work that AWS Transform also does is not part of this ranking.

Rank from first/best to last/worst:

- A. Wave plan: organize the move groups into sequential waves, respecting dependencies and business constraints.
- B. Server migration: migrate the servers wave by wave through replication, testing and cutover.
- C. Discovery: analyze the source data and create a validated inventory of the infrastructure.
- D. Move groups: from servers assigned to applications, bundle the applications that must migrate together.

## CL-0163 · Information Security · Cognito user pool and identity pool · single · difficulty 2

You are a consultant at a customer that builds a mobile app for 200,000 consumers. Users sign in with Google or with an email and password. The app must upload photos straight from the phone to one Amazon S3 bucket. No AWS access key may be stored in the app, and each upload must use credentials that are short-lived and limited by an IAM role. Which design fits best?

Choose one:

- A. Create one IAM user for each consumer and ship each user's access key in the app after sign-in.
- B. Use an Amazon Cognito user pool for sign-in, and let the app present the user pool tokens directly to Amazon S3 to authorize uploads.
- C. Create one IAM user with write access to the bucket and keep its access key encrypted inside the app.
- D. Use a Cognito user pool for sign-in and an identity pool that swaps the token for temporary credentials of an IAM role.

## CL-0164 · Cloud Computing · Splitting a giant dependency group · rating · difficulty 2

You are a consultant at a customer with 400 servers. Discovery data shows one dependency group of 380 servers, because nearly all servers connect to Active Directory, a backup system and a monitoring system. The customer's project manager asks you how to break the group into waves.

**Action:** Remove the traffic to Active Directory, backup and monitoring from the dependency data. Then look for single applications that connect otherwise separate clusters, and use them to split the data into smaller groups. Before assigning waves, ask application owners about non-technical dependencies, such as shared batch jobs or a shared release date.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0165 · Cloud Computing · Network rules for replication · single · difficulty 2

You are a consultant at a customer that will use AWS Transform MGN to replicate servers from its data center to AWS. The customer's firewall team allows only rules that are listed in advance, and asks which two rules from the source servers carry the replicated data and the continuous connection to the service. The team will create a staging area subnet in the target AWS account for the replication servers. Which two rules should you give the firewall team?

Choose one:

- A. From each source server, TCP port 22 to the replication servers and TCP port 3389 to the AWS Transform MGN API endpoint.
- B. From each source server, TCP port 1500 to the AWS Transform MGN API endpoint and TCP port 443 to the replication servers in the staging area subnet.
- C. From each source server, TCP 1500 to the replication servers in the staging area subnet and TCP 443 to the MGN API endpoint.
- D. From each source server, TCP port 443 only, to the replication servers and to the API endpoint, with no other rule.

## CL-0166 · Information Security · Credentials for an external pipeline · ranking · difficulty 2

You are a consultant at a customer whose deployment pipeline runs on GitHub, outside AWS. The pipeline must deploy to one AWS account. The customer asks you to compare four ways to give the pipeline access. Rank them from most secure to least secure, following AWS guidance on credentials for workloads outside AWS.

Rank from first/best to last/worst:

- A. An IAM role that trusts GitHub's OIDC provider, limited to the one repository and branch, with only the permissions the deployment needs.
- B. An IAM role that trusts GitHub's OIDC provider for every repository in the organization, with only the permissions the deployment needs.
- C. An IAM user with an access key stored as a pipeline secret, limited to the permissions the deployment needs, never rotated.
- D. An IAM user with an access key stored as a pipeline secret, with administrator permissions, never rotated.

## CL-0167 · Cloud Computing · Cutover steps in AWS Transform MGN · ranking · difficulty 3

You are a consultant at a customer that is cutting over 12 servers with AWS Transform MGN. Test instances were launched and the tests passed. The customer wants to keep the replicated data until the business owner confirms the applications work for users on AWS. Rank these five steps in the order of the AWS Transform MGN migration lifecycle and the customer's rule, first to last.

Rank from first/best to last/worst:

- A. Finalize the cutover for the servers.
- B. Mark the source servers as Ready for cutover.
- C. Mark the finalized source servers as archived.
- D. Launch the cutover instances.
- E. Get the business owner's confirmation that the applications work for users on the cutover instances.

## CL-0168 · Technical Communication · Choosing the best escalation message · ranking · difficulty 2

You are a consultant at a customer. The second migration wave must be cut over on Saturday. The change needs the customer's security team to approve one network change by Thursday. You asked the security team twice, on Monday and Tuesday, and have no reply. It is now Wednesday morning. You will send a message to Marcus, the customer's director of IT, who can ask the security team to act. Rank these three drafts from best to worst, by whether Marcus can act on the message and whether it avoids blame.

Rank from first/best to last/worst:

- A. "Marcus, the security team keeps ignoring me, and the project will fail because of them. This is not acceptable. I have asked them twice and nobody answers, and I cannot work like this when the cutover depends on their delay."
- B. "Marcus, the wave 2 cutover on Saturday needs the security team to approve one network change by Thursday. I asked them on Monday and Tuesday and have no reply. Can you ask them to decide by Thursday noon? If they cannot, I propose we move the cutover by one week and I will send you a new plan by Thursday evening."
- C. "Marcus, there is a long history to share. On Monday I sent the first request about the network change, with the ticket, then on Tuesday I sent a second request and copied the team, and the cutover plan has been updated twice since then. Please read the ticket and the plan and let me know how you would like to proceed."

## CL-0169 · Cloud Computing · Scope of Migration Evaluator · rating · difficulty 2

You are a consultant at a customer with 500 x86 VMware virtual machines, 30 IBM AIX servers and one mainframe. The customer's finance team wants a cost business case for all 531 servers that matches servers to Amazon EC2 based on actual utilization. The migration team also needs a map of how applications and servers connect, for wave planning. You are choosing how to use Migration Evaluator.

**Action:** Use Migration Evaluator to produce the business case for all 531 servers, including the AIX servers and the mainframe. Obtain the application dependency map from a different discovery source.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0170 · Information Security · SAML sign-in flow to the console · ranking · difficulty 2

You are a consultant at a customer that uses SAML 2.0 federation with IAM, started from the customer's own internal portal. The customer's security team asks you to explain what happens when an employee uses the portal to open the AWS Management Console. Rank these five events in the order they happen, first to last.

Rank from first/best to last/worst:

- A. The browser posts the SAML assertion to the AWS sign-in endpoint.
- B. The employee opens the internal portal and chooses to go to the AWS Management Console.
- C. The browser is redirected to the AWS Management Console.
- D. The portal checks the employee's identity and returns a SAML response to the browser.
- E. AWS requests temporary security credentials for the employee and builds a console sign-in URL.

## CL-0171 · Cloud Computing · Wave size · single · difficulty 2

You are a consultant at a customer that plans to migrate 400 servers. The project office proposes four waves of about 100 servers, each lasting 14 to 16 weeks, so that there are as few cutovers as possible. Each wave holds several dependency groups. The customer asks for your advice, based on AWS guidance on wave planning.

Choose one:

- A. Keep the four long waves, because fewer waves mean fewer cutovers and a lower risk of delay overall.
- B. Keep waves within 6 to 10 weeks, prefer smaller waves, and split waves that hold several dependency groups.
- C. Make one wave for each server, so that a delay on any single server never holds up another server in the plan.
- D. Keep the four waves but order them by which technical capabilities are ready, so that later waves can hold the hardest servers.

## CL-0172 · Workstyles · Handling ambiguity in a request · short · difficulty 2

You are a consultant at a customer. The customer's cloud lead, Sam, writes to you: "Make our dev environment cheaper by next sprint." Next sprint starts in eight days, and Sam wants the cost changes made before it starts. Sam did not say how much cheaper, which accounts count as dev, or what must not be touched. You can read the cost reports for the dev accounts. Write a reply of two to four sentences to Sam that deals with the missing information and keeps the work moving.

Write your answer in your own words.

## CL-0173 · Cloud Computing · Strategy fit for a deadline · ranking · difficulty 2

You are a consultant at a customer that must leave its data center in six months, and the customer says that missing that date is not acceptable. One standard Windows web application runs on four servers. The business wants no new features and no change in behavior. The team estimates the work as follows: rehost about one month, replatform about three months, and refactor about five months and a high cost. Retaining the application in the data center would mean it is not out by the deadline. Rank these four strategies from best fit to worst fit for this application.

Rank from first/best to last/worst:

- A. Refactor the application into cloud-native services.
- B. Retain the application in the data center.
- C. Rehost the application with AWS Transform MGN.
- D. Replatform the application onto managed AWS services.

## CL-0174 · Cloud Computing · Finalizing a cutover too early · rating · difficulty 2

You are a consultant at a customer. At 02:00 on Saturday, the team launched cutover instances for 12 servers with AWS Transform MGN. The customer's rollback plan says that the replicated data must be kept until the business owner confirms on Monday, after users have worked on the new instances, that the applications are correct. A team member proposes this action to save cost.

**Action:** Finalize the cutover for all 12 servers as soon as the cutover instances have started, so that replication stops and the replication resources are cleaned up.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0175 · Information Security · Permission sets by account type · rating · difficulty 2

You are a consultant at a customer with an organization instance of IAM Identity Center and 25 AWS accounts: 10 dev accounts and 15 production accounts. Six platform engineers are in the identity provider group PlatformEngineers, which is already provisioned into IAM Identity Center. They need to create and change resources freely in dev, but they do not need to manage IAM users, roles or policies there. In production they need only to look at resources and their settings. Production changes go through a separate pipeline.

**Action:** Create two permission sets. Attach the AdministratorAccess managed policy in one permission set and assign it to PlatformEngineers on the 10 dev accounts only. Attach the ReadOnlyAccess managed policy in the other permission set and assign it to PlatformEngineers on the 15 production accounts.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

