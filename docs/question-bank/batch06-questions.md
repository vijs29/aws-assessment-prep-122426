# Question bank — batch 6 (CL-0126 to CL-0150): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0126 · Cloud Computing · Direct Connect resiliency designs · ranking · difficulty 2

You are a consultant at a customer. The customer's order system in AWS reaches its data center over AWS Direct Connect. The network team has four possible designs. The customer wants the design that gives the strongest protection against a device failure, a link failure, and the loss of a whole Direct Connect location, and that keeps the most redundancy after a first failure. Rank these four designs from the most resilient to the least resilient.

Rank from first/best to last/worst:

- A. Four connections, two in each of two Direct Connect locations, each on its own AWS device.
- B. Two connections, one in each of two Direct Connect locations.
- C. Two connections that end on separate devices in one Direct Connect location.
- D. One connection in one Direct Connect location.

## CL-0127 · Information Security · SCPs and the management account · single · difficulty 2

You are a consultant at a customer. The security team attached a service control policy (SCP) to the root of its AWS organization. The SCP denies every action in all Regions except two approved Regions. A month later, an administrator signs in to the organization's management account and launches an Amazon EC2 instance in a denied Region. The launch succeeds. The same action fails in every member account. What is the best explanation and next step?

Choose one:

- A. The SCP has no Principal element, so it covers only the root user. Add the administrator's IAM user to a Principal element in the SCP.
- B. SCPs do not affect users or roles in the management account. Run workloads in member accounts and keep the management account for organization tasks only.
- C. The administrator has an explicit Allow in an IAM policy, and an IAM Allow overrides an SCP Deny. Remove that Allow from the administrator's policy.
- D. SCPs apply only to service-linked roles, so IAM users are never checked. Attach a second SCP directly to the administrator's IAM user.

## CL-0128 · Cloud Computing · Encryption on Direct Connect · single · difficulty 2

You are a consultant at a customer. A hospital group links its data center to AWS with a 10 Gbps dedicated AWS Direct Connect connection. Its policy requires encryption of all traffic in transit between the data center and AWS. The security manager says, "Direct Connect is a private line, so our traffic is already encrypted." What do you tell the manager?

Choose one:

- A. Direct Connect encrypts traffic by default where the location supports it. Only the keys must be rotated and documented each year.
- B. Direct Connect encrypts only traffic to public AWS services. Traffic to VPCs is private, so it needs no extra encryption by the customer.
- C. Encryption is built into hosted connections from a partner where the partner supports it, so the group should replace the dedicated connection with one.
- D. Direct Connect does not encrypt by default. Use MACsec if the connection supports it, or run an IPsec VPN over the connection.

## CL-0129 · Technical Communication · Summarizing a decision for a finance reader · short · difficulty 2

You are a consultant at a customer. The team and the customer's network lead decided to connect the data center to AWS with two AWS Direct Connect connections in two locations. With one connection, a single fault would stop order processing, and two connections remove that risk. The connections need about ten weeks to be ready. Until then, a VPN will carry the traffic, and it is fast enough for that period. The VPN costs little. The connections add a monthly fee and a one-time setup cost, and both figures are in a table you will attach. Priya, the customer's finance vice president, is not technical. She will approve the budget tomorrow. Write a summary of this decision for Priya in three to five sentences.

Write your answer in your own words.

## CL-0130 · Cloud Computing · Resolver inbound endpoint placement · rating · difficulty 2

You are a consultant at a customer. The customer's on-premises DNS servers must resolve names in a private hosted zone that is attached to one VPC. A private network connection between the data center and the VPC already works. The VPC has subnets in three Availability Zones. The customer wants DNS to keep working if one Availability Zone fails. Adding IP addresses in other zones needs no extra design work. The engineer proposes the action below.

**Action:** Create one Route 53 Resolver inbound endpoint in that VPC with two IP addresses, both in the same Availability Zone. Configure the on-premises DNS servers to forward queries for the zone to both addresses.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0131 · Cloud Computing · Route preference on a virtual private gateway · ranking · difficulty 3

You are a consultant at a customer. A VPC has a virtual private gateway. The gateway has learned four routes to the data center network. All four routes are active. Rank these routes from the one the gateway uses first (most preferred) to the one it prefers last, for traffic sent to the address 10.20.5.9.

Rank from first/best to last/worst:

- A. The prefix 10.20.0.0/16, a BGP propagated route from a Direct Connect connection.
- B. The prefix 10.20.0.0/16, a manually added static route for a Site-to-Site VPN connection.
- C. The prefix 10.20.0.0/16, a BGP propagated route from a Site-to-Site VPN connection.
- D. The prefix 10.20.5.0/24, a BGP propagated route from a Site-to-Site VPN connection.

## CL-0132 · Information Security · SCP allow list and FullAWSAccess · single · difficulty 3

You are a consultant at a customer. In the customer's organization, the AWS managed SCP FullAWSAccess is attached to the root. On an OU named Analytics, an administrator detaches FullAWSAccess and attaches a new SCP. Its only Allow statement permits Amazon S3 and Amazon Athena actions. The OU has one member account. A developer in that account signs in with an IAM role that has full administrator permissions in IAM. The developer tries to start an Amazon EC2 instance. What happens, and why?

Choose one:

- A. The call is denied. No SCP at the Analytics OU allows EC2 actions, and an action must be allowed at every level.
- B. The call succeeds. The role has administrator permissions in IAM, and these override any SCP above the account.
- C. The call succeeds. FullAWSAccess is still attached at the root, and that one Allow covers every OU below it.
- D. The call is denied only if a second SCP holds an explicit Deny for EC2. Without a Deny statement the SCP has no effect.

## CL-0133 · Cloud Computing · Hybrid DNS for a private hosted zone · single · difficulty 1

You are a consultant at a customer. A retailer's applications in a VPC use names from an Amazon Route 53 private hosted zone, such as orders.internal.example. A private network connection between the data center and the VPC works. The data center's DNS servers must now resolve those names. Which design meets this need?

Choose one:

- A. Create a Route 53 Resolver outbound endpoint and a forwarding rule for internal.example that points to the on-premises DNS servers.
- B. Turn the private hosted zone into a public hosted zone so that the on-premises DNS servers can resolve it over the internet.
- C. Create a Route 53 Resolver inbound endpoint in the VPC. Forward queries for internal.example from the on-premises DNS servers to its IP addresses.
- D. Point the on-premises DNS servers at the VPC's own DNS address, which is the VPC network address plus two, and keep the rest of the setup as it is.

## CL-0134 · Workstyles · Disclosing your own change error · rating · difficulty 2

You are a consultant at a customer. During the agreed maintenance window you changed a route on the customer's transit gateway. By mistake you attached the wrong route table to the test VPC. For 15 minutes the test VPC could not reach the data center. You corrected the route yourself. The test team has not noticed, and no production system was affected. The customer's change policy says that every change that went wrong must be reported to the customer on the same day.

**Action:** Tell your own manager about the error the next morning, but do not tell the customer, because the problem is fixed, nobody noticed, and production was not affected.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0135 · Cloud Computing · Direct Connect to many VPCs through a transit gateway · single · difficulty 2

You are a consultant at a customer. A manufacturer has 24 VPCs in one AWS Region. They already connect to each other through a transit gateway. The manufacturer has one AWS Direct Connect connection to its data center. All 24 VPCs must reach the data center over this connection. The customer wants the transit gateway to stay the single routing point, and does not want a virtual private gateway in each VPC. What should you set up?

Choose one:

- A. A Direct Connect gateway associated with the transit gateway, and a transit virtual interface from the connection to that Direct Connect gateway.
- B. A private virtual interface for each VPC, with each interface using the VPC's own route table and its own BGP session.
- C. A public virtual interface that attaches directly to the transit gateway, which accepts public virtual interfaces.
- D. A Direct Connect gateway with 24 virtual private gateway associations, and a private virtual interface to that Direct Connect gateway.

## CL-0136 · Information Security · Rolling out AWS Config across an organization · ranking · difficulty 2

You are a consultant at a customer. A hospital group wants every account in its AWS organization checked against the same set of AWS Config rules. Its compliance team wants to see all results in one account. The compliance lead has set one rule: the aggregator is created only after the rules are deployed. Rank these four actions in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Make sure AWS Config recording is turned on in the member accounts.
- B. Deploy the conformance pack to the organization from the management account or a delegated administrator account.
- C. Create an organization aggregator in the compliance team's account.
- D. Review the compliance results of all accounts in the aggregator.

## CL-0137 · Cloud Computing · One Direct Connect connection to VPCs in two Regions · rating · difficulty 2

You are a consultant at a customer. A logistics company has one AWS Direct Connect connection at a location near its data center. It has one VPC in the us-east-1 Region and one VPC in the eu-west-1 Region. Each VPC has a virtual private gateway. The company wants the data center to reach both VPCs over that one connection. The two VPCs do not need to talk to each other through the data center. The engineer proposes the action below.

**Action:** Create one Direct Connect gateway. Create a private virtual interface from the connection to it. Associate the virtual private gateway of each VPC with the Direct Connect gateway.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0138 · Cloud Computing · Faster Direct Connect failover · single · difficulty 2

You are a consultant at a customer. A customer has two AWS Direct Connect connections, each with a BGP session to its data center routers. In a test, the team breaks the primary path inside the network provider, so the router port stays up but no traffic flows. Traffic moves to the backup connection only after more than a minute. The router settings are still at their defaults. The customer wants faster failover. What do you recommend?

Choose one:

- A. Add a Site-to-Site VPN as a third path and let the VPN take over before the backup connection.
- B. Raise the BGP hold timer on both routers so that the sessions stay up longer during a failure.
- C. Enable asynchronous Bidirectional Forwarding Detection (BFD) on the customer routers. AWS already enables it on its side.
- D. Open a support case so that AWS turns on BFD for the connection, which AWS does only on request.

## CL-0139 · Technical Communication · Explaining a network choice to an operations leader · rating · difficulty 1

You are a consultant. The team decided to use AWS Direct Connect, not an internet VPN, to move about 200 TB of backup data from the customer's data center to AWS every night. Marcus, the customer's chief operating officer, is not technical. He asked, "Why did we choose Direct Connect, and what does it change for me?"

**Action:** Reply: "Hi Marcus, we chose Direct Connect because it is a dedicated network link with steady speed, and the nightly backups need that. It costs more each month than a VPN. We think it is worth it for the backups."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0140 · Cloud Computing · Route order on a transit gateway · ranking · difficulty 3

You are a consultant at a customer. A transit gateway route table holds four routes for the same destination, 172.16.0.0/16. The routes differ only in how the transit gateway learned them. Rank these routes from the one the transit gateway uses first to the one it uses last.

Rank from first/best to last/worst:

- A. A static route that points to a Site-to-Site VPN attachment.
- B. A route propagated from a VPC attachment.
- C. A route propagated from a Direct Connect gateway attachment.
- D. A route propagated from a Site-to-Site VPN attachment.

## CL-0141 · Information Security · Config HIPAA conformance pack as audit evidence · rating · difficulty 3

You are a consultant at a customer. A health-care company has 40 accounts in AWS Organizations, and AWS Config recording is on in every account. It must give evidence to a HIPAA auditor next month. Its security engineer proposes the action below.

**Action:** Deploy the AWS Config conformance pack named Operational Best Practices for HIPAA Security to all accounts. Give the auditor its compliance results as the complete proof that the company meets HIPAA, with no other evidence.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0142 · Cloud Computing · VPN as a backup to Direct Connect · rating · difficulty 3

You are a consultant at a customer. A customer has one Direct Connect connection with a private virtual interface to a virtual private gateway. It advertises its data center range 10.30.0.0/16 over BGP. The customer adds a Site-to-Site VPN connection to the same virtual private gateway as a backup. Traffic must use Direct Connect when it is up, and the VPN only when it is not, in both directions. The engineer proposes the action below.

**Action:** Use BGP on the VPN and advertise 10.30.0.0/16 over both paths. On the data center routers, add AS path prepending to the routes advertised over the VPN. Also on the data center routers, set BGP local preference 200 for the Direct Connect path and 100 for the VPN path.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0143 · Workstyles · Owning a deletion error · short · difficulty 2

You are a consultant at a customer. During a cleanup the customer asked you to do, you deleted the wrong Amazon Route 53 Resolver forwarding rule in the shared services account. For about 40 minutes this morning, the customer's applications could not resolve on-premises names, and the service desk logged 12 tickets. You restored the rule from your notes and checked that names resolve again. No second person had reviewed your deletion list. Write a message of three to five sentences to Alan, the customer's operations manager, who owns the account.

Write your answer in your own words.

## CL-0144 · Cloud Computing · Bandwidth of a single VPN stream · single · difficulty 3

You are a consultant at a customer. A customer has one Site-to-Site VPN connection from its data center to a virtual private gateway. A new workload sends one large data stream (a single flow) of about 4 Gbps to AWS. The customer's firewall can handle that speed. Standard tunnels carry up to 1.25 Gbps. What should you recommend?

Choose one:

- A. Add a second VPN connection to the same virtual private gateway. The two connections split the single stream between them.
- B. Create a new VPN connection attached to a transit gateway with the large bandwidth tunnel option, then move routing to it.
- C. Change the existing connection on the virtual private gateway to the large bandwidth tunnel option, which allows up to 5 Gbps.
- D. Switch the existing connection to static routing so that both of its tunnels carry the single stream at the same time.

## CL-0145 · Information Security · Central view of Config compliance · single · difficulty 2

You are a consultant at a customer. An insurance company has 60 accounts in AWS Organizations. AWS Config is on in two Regions in every account. An auditor asks for one read-only place where the compliance team can see the AWS Config rule results of every account and both Regions. What should you set up?

Choose one:

- A. An AWS Config organization conformance pack deployed in each member account, with results read account by account.
- B. An AWS Artifact organization agreement that covers all accounts.
- C. An SCP on the root that denies changes to AWS Config rules.
- D. An AWS Config aggregator for the organization, in the compliance team's account.

## CL-0146 · Technical Communication · Choosing the best decision summary · ranking · difficulty 2

You are a consultant at a customer. A steering group of finance, operations, and two engineers asked for a short written summary of why the team chose two Direct Connect connections over one. Four drafts are below. The group agreed on two rules. A draft that part of the group cannot read is the worst. Among readable drafts, the better one gives the decision first, a reason in business terms, the cost, and what is asked of the reader. Rank the drafts from the most effective to the least effective.

Rank from first/best to last/worst:

- A. "We recommend two connections in two locations. With one, a single cable or device fault would stop order processing until it is fixed. With two, one fault leaves the other running. The added monthly cost is in the table on page 2. Please approve by Friday. Technical details for the engineers are in the appendix."
- B. "We will deploy a redundant Direct Connect gateway with two transit virtual interfaces in separate locations, with BGP failover and BFD enabled on both routers."
- C. "Over four weeks we compared several options, held workshops with each team, and reviewed cost and risk. After that work we recommend two connections instead of one."
- D. "We recommend two connections instead of one. With one, a single cable or device fault would stop order processing. The added monthly cost is in the table on page 2."

## CL-0147 · Cloud Computing · Resilience advice for a single connection · short · difficulty 2

You are a consultant at a customer. Sam, the customer's head of infrastructure, writes: "We have one Direct Connect connection with a Site-to-Site VPN as backup. The VPN uses the standard tunnel bandwidth and does not use large bandwidth tunnels. Our order system must stay reachable and keep its normal speed of about 4 Gbps even if a whole Direct Connect location goes down. Is this enough?" Write a reply of two to four sentences to Sam.

Write your answer in your own words.

## CL-0148 · Information Security · Order of steps for protected health information · ranking · difficulty 2

You are a consultant at a customer. A clinic software company with a single AWS account will store patient records (protected health information) in AWS for the first time. Its compliance lead has set three rules. First, every service planned for patient records is checked against the AWS list of HIPAA eligible services before anything else is done. Second, no service may be configured for patient records until the AWS Business Associate Addendum is accepted for the account. Third, real patient records are loaded only after the services are configured. Rank these four steps in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Check that every AWS service planned for patient records is on the AWS list of HIPAA eligible services.
- B. Accept the AWS Business Associate Addendum for the account in AWS Artifact.
- C. Set up encryption and logging on each service that will hold patient records.
- D. Load the first real patient records.

## CL-0149 · Cloud Computing · Steps to resolve AWS names from on premises · ranking · difficulty 1

You are a consultant at a customer. A private network link between the customer's data center and a VPC already works. The customer's on-premises DNS servers must resolve names from a Route 53 private hosted zone through a Resolver inbound endpoint. Rank these four steps in the order they must be finished, first to last.

Rank from first/best to last/worst:

- A. Create a security group that allows TCP and UDP on port 53 from the data center address range.
- B. Create the inbound endpoint in the VPC with two IP addresses in two Availability Zones, using that security group.
- C. Configure the on-premises DNS servers to forward queries for the zone to the endpoint's IP addresses.
- D. Query a name from the private hosted zone from an on-premises host and check the answer.

## CL-0150 · Workstyles · Responding to your own data copy error · ranking · difficulty 2

You are a consultant at a customer. On Sunday afternoon you find that a script you ran on Friday copied only 90 percent of the rows of one table to the new database. The customer's go-live is Monday at 8 am. Nobody else has noticed. You can re-run the copy in about three hours. Rank these four responses from best to worst.

Rank from first/best to last/worst:

- A. Tell the customer's project owner now. Name the table and the missing rows, and give the plan and the time for the re-copy and the check before Monday at 8 am.
- B. Re-run the copy tonight, check the row counts, and then tell the project owner about the problem in Monday's status note.
- C. Leave a message for your own manager, who is on leave until Monday afternoon, and do nothing else until the manager answers.
- D. Wait until Monday morning to see whether anyone notices, and then say the script had a known limit.

