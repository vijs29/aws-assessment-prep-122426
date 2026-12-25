# Question bank — batch 18 (CL-0426 to CL-0450): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0426 — C, D, E, A, B

AWS describes the pattern in this sequence: first add a proxy layer that at the start routes all traffic to the monolith; then build new features as microservices and route calls by URL; then add an anti-corruption layer so that calls from the monolith to migrated features reach the new services; then synchronize data, for example with an agent that updates the monolith database from events of the new service; and at the end, when all services have moved out, remove the anti-corruption layer and decommission the monolith. The stem states that the monolith needs the new service's data only after its calls to the migrated feature are routed, which is why the anti-corruption layer comes before the synchronizing agent; this matches the order on the AWS page.

Sources:
- Strangler fig pattern - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html

## CL-0427 — C

AWS states that the AWS Mainframe Modernization self-managed experience is no longer open to new customers, and that the Managed Runtime Environment experience has stopped accepting new customers. AWS also states that AWS Migration Hub Refactor Spaces is no longer open to new customers as of November 7, 2025 and points to AWS Transform; in addition, Refactor Spaces provides routing and networking for incremental refactoring and does not analyze or refactor code. AWS Transform for mainframe supports z/OS COBOL and PL/I with JCL, CICS, Db2 and VSAM, and it performs analysis, documentation, business logic extraction, decomposition and refactoring to Java, and asks for human input when approval is needed.

Sources:
- AWS Mainframe Modernization availability change: https://docs.aws.amazon.com/m2/latest/userguide/mainframe-modernization-availability-change.html
- Modernization of mainframe applications - AWS Transform: https://docs.aws.amazon.com/transform/latest/userguide/transform-app-mainframe.html
- What is AWS Migration Hub Refactor Spaces?: https://docs.aws.amazon.com/migrationhub-refactor-spaces/latest/userguide/what-is-mhub-refactor-spaces.html

## CL-0428 — D

AWS says it strongly discourages storing sensitive values, especially access key IDs, in CodeBuild environment variables, because they can be shown in plain text in the console and CLI; it recommends storing sensitive values in Systems Manager Parameter Store and retrieving them from the buildspec. The Security Hub control CodeBuild.2 checks for these two variables and its remediation is to remove them. CodeBuild uses its service role for operations on your behalf, and AWS says the role must grant least privilege. That the deployment should then use the service role instead of a key is the reasoning from these statements. Encrypting logs, hiding the project or moving the values into the buildspec file do not remove the plain-text key.

Sources:
- Environment variables in build environments - AWS CodeBuild: https://docs.aws.amazon.com/us_en/codebuild/latest/userguide/build-env-ref-env-vars.html
- Security Hub controls for CodeBuild: https://docs.aws.amazon.com/securityhub/latest/userguide/codebuild-controls.html
- Allow CodeBuild to interact with other AWS services: https://docs.aws.amazon.com/codebuild/latest/userguide/setting-up-service-role.html

## CL-0429 — model reply below

Model reply: Priya and Marcus, you both want invoices that are correct and a mainframe contract that ends on March 31. Priya needs the cutover on March 1 to keep the three-week fallback before March 31, and Marcus found that 3 percent of invoices differ between the two systems. I suggest that Marcus's team lists the causes of the differences by Wednesday and marks each one as "must fix before cutover" or "can fix after cutover". On Thursday we meet for 30 minutes and decide the cutover date from that list. Please confirm by Wednesday noon that you can both attend.

A good reply includes:
- States the shared goal of correct invoices and ending the contract on time.
- Repeats both positions and the key facts fairly: the March 1 date, the three-week fallback, and the 3 percent of invoices that differ.
- Proposes a concrete way to decide, such as a list of causes sorted by importance and a decision meeting with a date.
- Names who does what and by when, and asks both to confirm.
- Uses plain words and does not blame either person.

The best reply shows both leaders that the goal is shared, puts the facts in front of both, and replaces the argument over two dates with a short, dated process that produces one decision. It gives each person a task and a date. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0430 — 2 (accepted: 1 to 3)

AWS describes the strangler fig pattern as a way to migrate a monolith to microservices incrementally, with reduced transformation risk and business disruption, and says that large monoliths benefit the most from it. The proposed plan stops feature work for 18 months and moves all users in one weekend, so all of the risk arrives at one time and the business has no way to learn from partial results. It is not a 1 because microservices are a reasonable goal, and testing in a separate environment before the switch is better than no testing. The rating of the plan itself is judgment, not an AWS statement.

Sources:
- Strangler fig pattern - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html

## CL-0431 — B

AWS states that Windows Server does not have License Mobility rights in the Microsoft Product Terms, even with Software Assurance, so bringing these licenses requires dedicated infrastructure. AWS also states that Windows Server BYOL must be licensed by physical core and therefore requires dedicated host tenancy, and that the Microsoft Flexible Virtualization Program is not available on AWS. The eligibility rules (perpetual licenses bought before October 1, 2019, version 2019 or earlier) are met in the stem, so the only open point is tenancy. A customer's own media is needed for BYOL, but own media does not remove the need for dedicated infrastructure. The customer can use license-included instances on shared tenancy instead.

Sources:
- Microsoft licensing on AWS - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-microsoft-workloads-aws/licensing-microsoft-workloads.html

## CL-0432 — B, C, D, A

Firm part of the order: B first and A last are certain. C above D is judgment: both are weaker than B, and a key in a repository file is the weakest.

AWS recommends limiting the GitHub OIDC condition on the sub claim to specific repositories or branches. If the sub condition is not limited to an organization or repository, GitHub Actions from outside your control can assume the role. A role gives temporary credentials. AWS also says to use temporary credentials with IAM roles for workloads and to use long-term access keys only where roles cannot be used. A role limited to one repository and branch is therefore best, and an organization-wide role is next. Between the two access keys, a key stored as an encrypted secret is safer than a key written in a file in the repository, because everyone who can read the repository can read the file. That last comparison is judgment, not an AWS statement.

Sources:
- Create a role for OpenID Connect federation - IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html
- Security best practices in IAM: https://docs.aws.amazon.com/IAM/latest/UserGuide/IAMBestPractices.html

## CL-0433 — D, B, A, C

First confirm that the service is still healthy now and that nobody is still affected, because nobody has looked at it since Friday and current customer harm comes before paperwork. Then send the report by the date you promised, Tuesday, so that the promise is kept; this comes before the prevention step because the engineers can meet only from Wednesday. Then agree with the customer's engineers on a change that prevents a repeat, with an owner and a date. Last, check weeks later that the change is really followed and tell the director the result, because that can only be done after the change has been in use. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0434 — A, C, D, E, F, B

Firm part of the order: Assess comes before selecting functions, selecting comes before generating requirements, approval comes before the build, and the build is last. Option A is one combined item, so no order between its parts is asked.

The AWS page lists preparing the project inputs (source code, data files and configuration files) in an S3 bucket as the prerequisite. It then says to create a job, which needs a connector to the bucket for the first job in a workspace. The assess step decomposes the code into business functions, and then the user selects the functions to reimagine. Reimagine extracts business logic and then generates requirements. AWS says that when the architects are satisfied with the requirements and the coverage report, they approve the requirements, and after that you can start a build of the modernized application.

Sources:
- Transformation of mainframe applications workflow - AWS Transform: https://docs.aws.amazon.com/transform/latest/userguide/transform-app-mainframe-workflow.html
- Modernization of mainframe applications - AWS Transform: https://docs.aws.amazon.com/transform/latest/userguide/transform-app-mainframe.html

## CL-0435 — D

The License Manager pages state that instances originally launched from an Amazon-provided AMI are not eligible for conversion to BYOL, and that the original instance must have been launched from your own virtual machine image. The conversion table marks the move from an AWS-provided Windows Server image to BYOL as not possible, so you must deploy a new instance with an alternate configuration. Stopping the instance, using a Dedicated Host or installing your own media later does not change how the instance was originally launched.

Sources:
- Eligible license types for Windows and SQL Server in License Manager: https://docs.aws.amazon.com/license-manager/latest/userguide/conversion-types-windows.html
- Prerequisites for license type conversion - AWS License Manager: https://docs.aws.amazon.com/license-manager/latest/userguide/conversion-prerequisites.html

## CL-0436 — 3 (accepted: 2 to 4)

The first part is sound. A secretsmanager dynamic reference keeps the password out of the template, and AWS says you need permission to call GetSecretValue for the secret, so scoping it to that one secret is good least privilege. The plan to change the password has a planted fault: AWS says CloudFormation retrieves the secret only during resource creation or updates that modify the resource containing the reference, and that updating only the secret value does not make CloudFormation fetch the new value. AWS says to modify the database resource in the template and run a stack update, or to use automatic rotation with Secrets Manager. So the next stack update would leave the old password on the database. Because the plan removes the plain-text password but has a wrong expectation for changing it, it is average, and a rating from 2 to 4 is accepted. The old password also remains in the Git history and should be changed; this last point is judgment.

Sources:
- Get a secret or secret value from Secrets Manager - AWS CloudFormation: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/dynamic-references-secretsmanager.html

## CL-0437 — A

The License Manager page states that Windows Server as BYOL with SQL Server as license included is an unsupported configuration, and its conversion table marks every such target as unsupported. This holds for any SQL Server edition, so the edition in option C and the separate billing in option B do not change it. AWS states that Windows Server has no License Mobility rights, so asking Microsoft for it in option D does not help. The supported pairings are Windows Server BYOL with SQL Server BYOL, and Windows Server license included with SQL Server license included. Windows Server BYOL needs dedicated infrastructure according to AWS. The license-included pairing gives up Windows BYOL, and the SQL Server BYOL pairing means the customer needs SQL Server licenses; which one to take is the customer's decision.

Sources:
- Eligible license types for Windows and SQL Server in License Manager: https://docs.aws.amazon.com/license-manager/latest/userguide/conversion-types-windows.html
- Microsoft licensing on AWS - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-microsoft-workloads-aws/licensing-microsoft-workloads.html

## CL-0438 — 4 (accepted: 3 to 5)

The message names the decision, gives the reason in plain words, gives the dates, and says what each person gets. It is not a 5 because it does not ask for a specific confirmation from a named person by a stated date, so the plan could stay unconfirmed. It is not lower because the facts, dates and tone are clear and it does not blame anyone. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0439 — B, D, C, A

With the team's stated policy, the order follows the number of dependencies: image resizing has the fewest, email notifications next, customer profiles after that, and order processing and payments has the most and shares writes and transactions with many modules. AWS says to look for natural divisions between service classes when identifying microservices, and that data shared between the monolith and a new service needs synchronization and brings eventual consistency, so the parts with the most shared data are the hardest. The ranking itself comes from the stated policy and is judgment, not an AWS statement.

Sources:
- Strangler fig pattern - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html

## CL-0440 — B

AWS describes this as a dependency substitution attack and says CodeArtifact package origin controls prevent it by making sure that versions cannot be both published directly to your repository and ingested from public sources. The origin control settings are publish ALLOW or BLOCK and upstream ALLOW or BLOCK. For internal packages, allowing publish and blocking upstream means that only your own publishes count. Removing the external connection would stop all public packages that the builds need, and a policy of fetching the highest version number is what the attacker relies on.

Sources:
- Dependency substitution attacks - CodeArtifact: https://docs.aws.amazon.com/codeartifact/latest/ug/dependency-substitution-attacks.html
- Editing package origin controls - CodeArtifact: https://docs.aws.amazon.com/codeartifact/latest/ug/package-origin-controls.html

## CL-0441 — 5 (accepted: 4 to 5)

AWS says that when the architects are satisfied with the requirements and the report, they approve the requirements, and you can start a build; AWS Transform has no separate approval step. AWS also says the business function is the unit that you select to reimagine and to build. The plan reads the report, approves only what is satisfactory and holds the rest until the open questions are answered, so the build rests on requirements that the architects have accepted. The stem states that the customer's process allows approval per business function. Building from the two clean functions first also shows early progress. That last point is judgment, not an AWS statement.

Sources:
- Transformation of mainframe applications workflow - AWS Transform: https://docs.aws.amazon.com/transform/latest/userguide/transform-app-mainframe-workflow.html

## CL-0442 — model reply below

Model reply: Hi Sam, as I promised, I checked the last 12 changes: 10 had a peer review and 2 did not. Both of the two were small and caused no problem, but our agreement is that every change is reviewed. I will ask the team lead to add a rule that blocks a change from being merged without a reviewer, and I will check again in two weeks and send you the result.

A good reply includes:
- Gives the numbers plainly: 10 of 12 changes reviewed and 2 not reviewed.
- Does not hide or excuse the two misses, and says that the agreement covers every change.
- Names a next action, an owner and a date for the follow-up.
- Keeps the promised check-in and reports it without being asked.
- Uses plain words and does not blame a person.

A good reply keeps the promise to report, gives the facts without softening them, and says what happens next with an owner and a date. It does not wait until the problem is large. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0443 — C

AWS says that premature decomposition can be costly when the domain is not clear. It names domain-driven design as a way to understand the domain and event storming as a technique to determine domain boundaries. AWS also describes decomposition by subdomain, where each subdomain has a model whose scope is a bounded context and microservices are built around that bounded context. Splitting one service per table or rewriting everything at once does not address the unclear boundaries.

Sources:
- Strangler fig pattern - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html
- Decompose by subdomain - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-decomposing-monoliths/decompose-subdomain.html

## CL-0444 — D, B, A, C

AWS describes CloudFormation Guard as a policy-as-code tool for shift-left testing that validates templates before deployment, and says it does not provide server-side enforcement. CloudFormation Hooks proactively inspect the configuration of resources before CloudFormation provisions or updates them, and AWS calls this a proactive control that evaluates compliance before a resource is created or updated. AWS Config detective evaluation checks resources that have already been deployed. A quarterly manual review finds a bucket after the most time has passed. The pull request check acts before the template is deployed at all, and the Hook acts at deployment time; that placement of the pull request check before the Hook is reasoning from these statements.

Sources:
- What is AWS CloudFormation Guard?: https://docs.aws.amazon.com/cfn-guard/latest/ug/what-is-guard.html
- What are CloudFormation Hooks?: https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/what-is-cloudformation-hooks.html
- Proactive controls - AWS Prescriptive Guidance: https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-security-controls/proactive-controls.html
- Evaluating your resources with AWS Config rules: https://docs.aws.amazon.com/config/latest/developerguide/evaluating-your-resources.html

## CL-0445 — C, D, A, B, E

AWS describes a listener rule forward action that can include several target groups with weights, used to shift traffic gradually between two versions, to monitor them and to move back if something fails, and to move from one kind of compute to another, such as EC2 to containers, with no downtime. AWS says ECS registers a service's tasks with its load balancer target group when the tasks launch, and that the load balancer configuration of an existing service can be changed with the CLI, an SDK or CloudFormation for the rolling deployment controller. The new target group must exist and be connected to the service first, then it joins the rule with a small weight, then the team watches it, then the weight rises in steps, and the old group is removed only after the new service has taken all requests. This order of the steps is reasoning from the described feature and is judgment, not an AWS statement.

Sources:
- New: Application Load Balancer simplifies deployment with weighted target groups: https://aws.amazon.com/blogs/aws/new-application-load-balancer-simplifies-deployment-with-weighted-target-groups
- Use an Application Load Balancer for Amazon ECS: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/alb.html

## CL-0446 — 1 (accepted: 1 to 2)

AWS states that Porting Assistant for .NET, AWS App2Container, the AWS Toolkit for .NET Refactoring and AWS Microservice Extractor for .NET stopped accepting new customers starting November 7, 2025, and that AWS Transform is the recommended alternative. This customer is new, so it cannot sign up for the two named tools. AWS Transform for .NET modernizes legacy .NET Framework applications to cross-platform .NET, so a plan based on it would have been rated much higher.

Sources:
- AWS .NET Modernization Tools availability change - AWS App2Container: https://docs.aws.amazon.com/app2container/latest/UserGuide/dotnet-modernization-tools-availability-change.html
- Modernizing .NET with AWS Transform: https://docs.aws.amazon.com/transform/latest/userguide/dotnet.html

## CL-0447 — 2 (accepted: 1 to 3)

Keeping a promise includes telling the customer early when it cannot be kept in full. Staying silent until the cause is certain risks a late report with no warning, and the director learns nothing in the meantime. A better action sends the report on day five with what is known, says what is unknown and why, and gives a date for the update. It is not a 1 because wanting a correct report is a good aim. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0448 — A

AWS states that AWS Transform for .NET modernizes legacy .NET Framework applications to cross-platform .NET and lists class libraries and ASP.NET Web API as supported project types. AWS also states that it does not transform Win32 DLLs that do not have core-compatible libraries. The customer should therefore plan to replace or rework the native DLL, for example with a managed library, which is a design decision for the customer.

Sources:
- Modernizing .NET with AWS Transform: https://docs.aws.amazon.com/transform/latest/userguide/dotnet.html

## CL-0449 — C, D, B, A

The AWS code signing page says that with AWS Signer you create signed code packages, and that when you add a code signing configuration to a function, Lambda verifies that all new deployments are signed by a trusted source. A code signing configuration lists signing profile version ARNs, so the signing profile must exist first, and the configuration offers the policies Warn and Enforce. Warn is the default and allows an unsigned deployment with a warning, and only Enforce blocks it. The configuration is then added to the function. AWS also says that code signing configurations only prevent new deployments, and code that already runs stays until a new package is deployed. So deploying the signed package is last.

Sources:
- Using code signing to verify code integrity with Lambda: https://docs.aws.amazon.com/lambda/latest/dg/configuring-codesigning.html
- Creating code signing configurations for Lambda: https://docs.aws.amazon.com/lambda/latest/dg/configuration-codesigning-create.html

## CL-0450 — model reply below

Model reply: Hi Elena, in the first three months your total hosting cost will rise, not fall, because we pay for the old data center and for AWS at the same time. The data center closes at the end of month three, and from month four we expect hosting costs to be about 20 percent lower than today. I will send you a month-by-month cost chart by Friday so you can use it for the next budget meeting.

A good reply includes:
- States plainly that costs rise first and that the 20 percent saving does not start in the first quarter.
- Gives the reason in plain words: both the old data center and AWS are paid for at the same time.
- Says when savings begin and what causes it: month four, after the data center closes.
- Names a next step with an owner and a date, such as a cost chart sent by Friday.
- Uses no technical jargon and does not blame anyone.

A good reply corrects the expectation early, in plain words, without blame, and gives the real timing and the cause of the change. It ends with a concrete next step and a date. This is a judgment question with no AWS source.

Sources: none (judgment question)

