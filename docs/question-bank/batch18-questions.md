# Question bank — batch 18 (CL-0426 to CL-0450): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0426 · Cloud Computing · Strangler fig order · ranking · difficulty 2

You are a consultant at a customer. The customer runs its online store as one large monolithic application and has decided to move to microservices step by step with the strangler fig pattern, as described in the AWS Prescriptive Guidance cloud design patterns guide. The new service keeps its own database, and the monolith needs the new service's data only after the monolith's calls to the migrated feature are routed to the new service. Rank these five actions in the order they should be done, first to last.

Rank from first/best to last/worst:

- A. Add a synchronizing agent that updates the monolith's database from events sent by the new service's database.
- B. Remove the anti-corruption layer and decommission the monolith after the last service has moved out.
- C. Place a proxy layer in front of the monolith that at first sends all traffic to the monolith.
- D. Build the first new feature as a separate microservice instead of adding it to the monolith.
- E. Add an anti-corruption layer so that calls from the monolith to the migrated feature reach the new service.

## CL-0427 · Cloud Computing · Mainframe modernization service · single · difficulty 2

You are a consultant at a customer. The customer is a regional insurer. It runs a z/OS mainframe application written in COBOL, with JCL batch jobs, CICS transactions and Db2 data. It has never used an AWS mainframe modernization service. It wants an AWS service that analyzes the code, writes documentation, extracts business logic and refactors the COBOL into Java, with architects approving results along the way. The service must be open to new customers today. Which service do you propose?

Choose one:

- A. AWS Mainframe Modernization, self-managed experience, with tooling that refactors the COBOL code
- B. AWS Mainframe Modernization, Managed Runtime Environment experience, to run the refactored application
- C. AWS Transform for mainframe, to analyze, document, decompose and refactor the COBOL code
- D. AWS Migration Hub Refactor Spaces, to build the refactoring environment and route traffic

## CL-0428 · Information Security · Credentials in CodeBuild · single · difficulty 2

You are a security consultant at a customer. A review of the customer's AWS CodeBuild projects finds one project that deploys to production and has the environment variables AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY set to the access key of an IAM user. Developers can read the values in the console. AWS Security Hub reports the finding as critical. What should the customer do?

Choose one:

- A. Keep the two variables, and turn on encryption for the build logs that the project stores in Amazon S3 for later review.
- B. Keep the two variables, and limit which developers can open the build project and read its settings in the console.
- C. Move the two variables from the project settings into the buildspec file that is kept in the source repository.
- D. Remove the two variables and give the CodeBuild service role least-privilege deployment access.

## CL-0429 · Technical Communication · Aligning two leaders · short · difficulty 2

You are a consultant at a customer. The customer is moving its mainframe billing jobs to AWS. Priya, the operations director, wants the cutover on March 1, because the mainframe contract ends on March 31 and the mainframe must stay available for three weeks after cutover as a fallback. Marcus, the test lead, reports that a side-by-side run of both systems found that 3 percent of invoices differ, and he wants two more weeks of testing before cutover. Both have asked you to help them agree. Write a message of three to five sentences to Priya and Marcus that moves them toward one decision. Use plain words and do not take a side before the facts are shared.

Write your answer in your own words.

## CL-0430 · Cloud Computing · Big-bang rewrite · rating · difficulty 2

You are a consultant at a customer. The customer runs a revenue-critical order system as one monolith of about 1.5 million lines of code, maintained by 40 developers. The customer's architects propose the plan below and ask you to rate it.

**Action:** Stop all feature work for 18 months, rewrite the whole system as microservices in a separate environment, and move all users to the new system in one weekend.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0431 · Cloud Computing · Windows Server licenses on shared tenancy · single · difficulty 2

You are a consultant at a customer. The customer owns perpetual Windows Server 2019 licenses that it bought before October 1, 2019, with active Software Assurance. The licenses meet the AWS eligibility rules for bringing Windows Server licenses. The customer wants to use them on Amazon EC2 instances with default tenancy, which share physical servers with other AWS customers, so that it does not pay the license-included rate. The customer's Microsoft reseller confirms that the licenses are valid. What do you tell the customer?

Choose one:

- A. This works under License Mobility through Software Assurance, once the customer sends the verification form to Microsoft.
- B. Windows Server has no License Mobility rights, so the licenses need dedicated infrastructure, or use license-included instances.
- C. This works if the customer builds its own AMI from its own media, because own media allows any tenancy for these licenses.
- D. This works if the customer joins the Microsoft Flexible Virtualization Program, which AWS supports for Windows Server.

## CL-0432 · Information Security · Pipeline access to AWS · ranking · difficulty 2

You are a security consultant at a customer. The customer's pipelines in GitHub Actions deploy to a production AWS account. The security lead is comparing four ways to give the pipeline AWS permissions. All four give the same deployment permissions. Rank them from most secure to least secure.

Rank from first/best to last/worst:

- A. An IAM user whose access key is written in a configuration file committed to the repository.
- B. An IAM role trusted by the GitHub OIDC provider, with a trust condition that limits the sub claim to one repository and its main branch.
- C. An IAM role trusted by the GitHub OIDC provider, with a trust condition that limits the sub claim to any repository in the customer's GitHub organization.
- D. An IAM user whose access key never expires and is stored as an encrypted secret in the repository settings.

## CL-0433 · Workstyles · Follow-through after an incident · ranking · difficulty 2

You are a consultant at a customer. Last Friday a change made by your team to a security group blocked traffic to the customer's payment application for 40 minutes. The cause is known. Service was restored on Friday evening, but nobody has looked at the application since then. You promised the customer's director a written report by Tuesday, and the report must state the current status of the application. The customer's engineers can meet about a prevention step only from Wednesday. It is now Monday morning. Rank these four follow-up actions from the one you should do first to the one you should do last.

Rank from first/best to last/worst:

- A. Agree with the customer's engineers on a review step for security group changes that addresses the cause of this outage, with an owner and a date.
- B. Send the director a short written report with the timeline, the cause and the impact, before the promised date.
- C. Check after a few weeks that the new review step was followed, and tell the director what you found.
- D. Confirm that the payment application is still healthy now, and ask the director whether anyone is still affected.

## CL-0434 · Cloud Computing · Mainframe modernization workflow · ranking · difficulty 2

You are a consultant at a customer. The customer will use AWS Transform for mainframe with the assess-and-reimagine path to modernize a COBOL application. The customer's architects must approve results before anything is built. Rank these six actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Prepare the S3 bucket with the source code, data files and configuration files, and then create the job and set up the connector to the bucket.
- B. Build the modernized application from the approved requirements.
- C. Run the assess step, which breaks the code into business functions.
- D. Select the business functions to reimagine.
- E. Let the reimagine step extract the business logic and generate requirements for the selected functions.
- F. Review the requirements and the coverage report, and have the architects approve the requirements.

## CL-0435 · Cloud Computing · Switching to BYOL · single · difficulty 2

You are a consultant at a customer. The customer launched 30 Windows Server instances from Amazon-provided AMIs with license included. It now wants to use Windows Server licenses it owns and asks you to switch these instances to bring-your-own-license with the AWS License Manager license type conversion, without rebuilding them. What do you advise?

Choose one:

- A. Stop the instances, point Windows at the customer's own KMS server, and run the License Manager conversion.
- B. Install the customer's own Windows Server media on each instance first, and then run the conversion.
- C. Move the instances to Dedicated Hosts first, because conversion is allowed for any instance on a Dedicated Host.
- D. These instances cannot be converted, so deploy new instances launched from the customer's own virtual machine image.

## CL-0436 · Information Security · Database password in a template · rating · difficulty 2

You are a security consultant at a customer. The customer's CloudFormation template creates an Amazon RDS database, and its master password is a plain-text parameter default that is stored in the Git repository. The team proposes the change below and asks you to rate it.

**Action:** Store the password in AWS Secrets Manager, reference it in the template with a secretsmanager dynamic reference, and allow the deployment role to read only that one secret. When the password must change, update only the secret value, and expect the next stack update to apply the new password to the database.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0437 · Cloud Computing · Windows BYOL with SQL Server · single · difficulty 3

You are a consultant at a customer. The customer has Windows Server licenses that are eligible to be brought to AWS. It will run Windows Server as bring-your-own-license on EC2 Dedicated Hosts, because Windows Server BYOL needs dedicated infrastructure. It also wants SQL Server on the same instances at the license-included rate, so it does not have to buy SQL Server licenses. What do you tell the customer?

Choose one:

- A. The mix is unsupported, so use BYOL for both products or license included for both.
- B. Use license-included SQL Server on the same instances, because the SQL Server rate is billed apart from Windows Server.
- C. Use license-included SQL Server on the same instances, as long as the edition is SQL Server Standard.
- D. Use license-included SQL Server on the same instances, after Microsoft grants License Mobility for Windows Server.

## CL-0438 · Technical Communication · Aligning a freeze and a cutover · rating · difficulty 2

You are a consultant at a customer. Omar, the security lead, wants all database changes frozen for two weeks during an audit that starts on the 15th. Lena, the delivery lead, has a migration cutover planned for the 18th, inside that freeze. In a call with both, you agreed on one plan: the cutover moves six days earlier, to the 12th, so that it finishes before the freeze, and all other database changes wait until the freeze ends on the 29th. You now send a message to both.

**Action:** Reply to both: "Omar and Lena, thank you for your time today. We agreed on one plan. The cutover moves from the 18th to the 12th, so that it finishes before the audit freeze starts on the 15th. All other database changes wait until the freeze ends on the 29th. Please reply if either of you sees a problem with this."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0439 · Cloud Computing · Order of service extraction · ranking · difficulty 2

You are a consultant at a customer. The customer is splitting a retail monolith into services. The team's policy is to extract first the part with the fewest dependencies on the monolith and its shared database, and last the part that is most tangled with them. Rank these four parts in the order they should be extracted, first to last.

Rank from first/best to last/worst:

- A. Order processing and payments, which writes to 12 tables shared with 8 modules, in transactions across those tables.
- B. Product image resizing, which uses no database tables and is called by one module.
- C. Customer profiles, which owns 4 tables, is used by 5 modules and is mostly read.
- D. Email notifications, which reads 2 tables and is called by 3 modules.

## CL-0440 · Information Security · Dependency substitution · single · difficulty 2

You are a security consultant at a customer. The customer's build jobs install packages from an AWS CodeArtifact repository that has an external connection to a public npm registry, and the builds need many public packages. The company also publishes internal packages whose names are not registered on the public registry. The security team fears that an attacker will publish a package with the same name and a higher version number to the public registry so that the builds fetch it. What should you recommend?

Choose one:

- A. Remove the external connection from the repository, so that no package can come from a public registry.
- B. Set origin controls on the internal packages to allow direct publishing and block ingestion from upstream and public sources.
- C. Set origin controls on the internal packages to block direct publishing and allow ingestion from upstream and public sources.
- D. Tell the build jobs to install the highest version number that is available for each internal package name.

## CL-0441 · Cloud Computing · Approving mainframe requirements · rating · difficulty 2

You are a consultant at a customer. The customer uses AWS Transform for mainframe to modernize a COBOL application. The reimagine step has generated requirements for each of the six business functions the customer selected, and a requirements coverage report that lists unresolved code, open questions and out-of-scope items. Two functions have no open questions. Four functions have open questions that need answers from the business. The customer's process lets the architects approve requirements one business function at a time. The customer's lead architect proposes the next step and asks you to rate it.

**Action:** Have the architects read the requirements and the coverage report, and approve the requirements for the two functions that have no open questions. Keep the other four on hold until the business has answered their open questions, and build only the two approved functions now.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0442 · Workstyles · Checking that a fix is used · short · difficulty 2

You are a consultant at a customer. Thirty days ago a change made without review caused an outage. The customer's team agreed to add a peer-review step for all changes, and you promised the director, Sam, that you would check after thirty days whether it was followed. Today you check the last 12 changes. Ten had a peer review. Two did not; both were small changes that caused no problem. Write a message of two to four sentences to Sam that reports the result as you promised.

Write your answer in your own words.

## CL-0443 · Cloud Computing · Finding service boundaries · single · difficulty 2

You are a consultant at a customer. A logistics company has a 15-year-old monolith. Developers have started to split it by technical layers, with one service for all data access and another for all screens, and calls between the services now fail often. Nobody agrees where the business boundaries are. The architects ask what to do before splitting more. What do you advise, following AWS guidance?

Choose one:

- A. Split the monolith into one service per database table, so that every table has exactly one owner.
- B. Keep splitting along technical layers, and add a proxy layer and an anti-corruption layer between the services.
- C. Run domain-driven design and event storming sessions to find the domain boundaries, then split along them.
- D. Stop splitting and rewrite the whole monolith in one release, because the domain is unclear.

## CL-0444 · Information Security · Stopping public buckets early · ranking · difficulty 2

You are a security consultant at a customer. The customer wants to keep S3 buckets with public access from reaching production through its CloudFormation templates. It is comparing four controls. Rank them from the control that acts earliest in the change process to the control that acts latest.

Rank from first/best to last/worst:

- A. An AWS Config detective rule that flags a deployed bucket as noncompliant.
- B. A CloudFormation Hook that evaluates the bucket configuration before CloudFormation provisions or updates the bucket.
- C. A quarterly manual review of the account's buckets by the security team.
- D. A CloudFormation Guard rule that runs on the template in the pull request check.

## CL-0445 · Cloud Computing · Gradual traffic shift · ranking · difficulty 2

You are a consultant at a customer. The customer runs a monolith on EC2 instances behind an Application Load Balancer. The team has built one extracted service on Amazon ECS, which uses the rolling deployment controller. A listener rule sends all requests for /search to the monolith's target group. The team wants to move these requests to the new service gradually with weighted target groups, and to be able to go back at any time. Rank these five actions in the order they should be started, first to last. An action that continues over time, such as watching, counts from when it starts.

Rank from first/best to last/worst:

- A. Watch error rates and response times of the new service while it receives its small share of requests.
- B. Raise the new group's weight in steps while the metrics stay healthy, until it receives all requests.
- C. Create a target group for the new service and connect the ECS service to it, so that ECS registers the service's tasks in it.
- D. Edit the listener rule so that its forward action lists both target groups, with the new group at a small weight such as 10 percent.
- E. Remove the monolith's target group from the rule once the new service has taken all requests and has been stable.

## CL-0446 · Cloud Computing · Choosing .NET modernization tools · rating · difficulty 2

You are a consultant at a customer. The customer has never used an AWS .NET modernization tool. It has 20 older .NET Framework applications that it wants to port to cross-platform .NET and run on Linux. The customer's lead developer proposes the plan below and asks you to rate it.

**Action:** Sign up now for Porting Assistant for .NET and AWS App2Container, and use them this year to port and containerize the 20 applications.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0447 · Workstyles · Staying silent before a promised report · rating · difficulty 2

You are a consultant at a customer. After an outage caused by a change from your team, you promised the customer's director a written incident report within five working days. It is day four. The cause is still unclear, because some logs are missing, and you are not sure of it yet. You decide what to do.

**Action:** Tell the director nothing until the cause is certain, and send the full report when it is ready, even if that is after day five.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0448 · Cloud Computing · .NET port with a native library · single · difficulty 2

You are a consultant at a customer. The customer has an older .NET Framework solution with three class libraries, an ASP.NET Web API project and a native Win32 DLL for which no .NET-compatible library exists. The customer plans to use AWS Transform for .NET to port the solution to cross-platform .NET so that it can run on Linux. What do you tell the customer to plan for?

Choose one:

- A. It ports the .NET projects but not the Win32 DLL, so plan to replace or rework that DLL.
- B. It ports all four projects and turns the Win32 DLL into a managed library on its own.
- C. It rejects the whole solution because the solution holds a native component.
- D. It ports the class libraries but not the ASP.NET Web API project, which must be rewritten by hand.

## CL-0449 · Information Security · Signed Lambda deployments · ranking · difficulty 2

You are a security consultant at a customer. The customer's production Lambda function currently runs unsigned code. The customer wants every new deployment to that function to be accepted only if the build pipeline signed it with AWS Signer, and unsigned code must be blocked. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Deploy to the function a package that is signed with the signing profile.
- B. Add the code signing configuration to the production function.
- C. Create a signing profile in AWS Signer.
- D. Create a code signing configuration that allows the signing profile version and uses the Enforce policy.

## CL-0450 · Technical Communication · Setting a cost expectation · short · difficulty 2

You are a consultant at a customer. Elena, the customer's chief financial officer, is not technical. She expects the cloud migration to cut hosting costs by 20 percent in the first quarter after cutover. Your cost review shows the opposite for the first three months: the old data center and AWS both run, so total cost rises. The data center closes at the end of month three, and from month four the cost review shows hosting costs about 20 percent lower than today. Write a reply of two to four sentences to Elena that aligns her expectation with the facts and says what happens next.

Write your answer in your own words.

