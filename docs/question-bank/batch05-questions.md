# Question bank — batch 5 (CL-0101 to CL-0125): questions only

Answer first, then open the answer file. Rating scale: 1 = very ineffective, 5 = very effective.

## CL-0101 · Cloud Computing · Route selection in a route table · ranking · difficulty 1

You are a consultant at a customer. The VPC itself uses 10.0.0.0/16. A subnet's route table has four routes that all match the destination 10.1.4.9. One route sends 10.1.0.0/16 to a VPC peering connection. One route sends 10.1.4.9/32 to the network interface of a traffic inspection appliance. One route sends 0.0.0.0/0 to a NAT gateway. One route sends 10.1.4.0/24 to a transit gateway. A server in the subnet sends a packet to 10.1.4.9, and the customer's engineer asks which route the VPC uses. Rank the four routes from the route the VPC uses first to the route it would use last if the better routes were removed.

Rank from first/best to last/worst:

- A. Route 10.1.0.0/16 to the VPC peering connection.
- B. Route 10.1.4.9/32 to the traffic inspection appliance.
- C. Route 0.0.0.0/0 to the NAT gateway.
- D. Route 10.1.4.0/24 to the transit gateway.

## CL-0102 · Information Security · Network ACL return traffic · single · difficulty 2

You are a consultant at a customer. A web subnet uses a custom network ACL. Inbound rule 100 allows TCP port 443 from 0.0.0.0/0. Outbound rule 100 allows TCP port 443 to 0.0.0.0/0. All other rules are the default deny rules. The web servers' security groups allow inbound TCP port 443 from anywhere. Internet users cannot load the site, because their connections time out and never complete. The customer does not know which operating systems the clients use. Which single change fixes this and keeps the network ACL as narrow as the AWS guidance for public-facing instances allows?

Choose one:

- A. Add an inbound security group rule that allows TCP ports 1024-65535 from 0.0.0.0/0.
- B. Add an outbound network ACL rule that allows TCP ports 1024-65535 to 0.0.0.0/0.
- C. Add an inbound network ACL rule that allows TCP ports 1024-65535 from 0.0.0.0/0.
- D. Renumber inbound rule 100 to rule 200 so that it is evaluated after the default rule.

## CL-0103 · Cloud Computing · NAT gateway per Availability Zone · single · difficulty 2

You are a consultant at a customer. A VPC has two private subnets, one in AZ-a and one in AZ-b. Both subnets route internet traffic to one zonal NAT gateway that sits in a public subnet in AZ-a. Last week AZ-a had an outage, and the healthy servers in AZ-b could no longer reach the internet for updates. The customer will keep using zonal NAT gateways. Which change removes this dependency on AZ-a?

Choose one:

- A. Associate a second Elastic IP address with the NAT gateway in AZ-a.
- B. Create a second NAT gateway in AZ-b and keep both private subnets routed to the NAT gateway in AZ-a.
- C. Move the NAT gateway to a different public subnet in AZ-a.
- D. Create a NAT gateway in a public subnet in AZ-b and route the AZ-b private subnet to it.

## CL-0104 · Cloud Computing · Choosing a NAT design · ranking · difficulty 3

You are a consultant at a customer. The customer runs servers in private subnets in three Availability Zones and will add a fourth zone next quarter. The servers need outbound internet access for updates. An internet gateway is attached to the VPC, and public subnets may be used to host NAT gateways. The security team does not allow public IP addresses on servers, and a design that breaks this rule ranks last. The design must be highly available across zones. Each zone's private subnets use their own route table. A regional NAT gateway in automatic mode adds coverage for a new zone on its own after a short delay. The network team does not want to edit route tables each time a zone is added, and a short delay before a new zone is covered is acceptable. Rank the designs that keep the security rule by how many of the other two needs they meet. Rank these four designs from best fit to worst fit.

Rank from first/best to last/worst:

- A. Create one zonal NAT gateway in a public subnet in one zone and route all private subnets to it.
- B. Give each server a public IP address and route the private subnets to an internet gateway.
- C. Create a regional NAT gateway in automatic mode and route all private subnets to it.
- D. Create one zonal NAT gateway in a public subnet in each of the three zones and route each private subnet to the NAT gateway in its own zone.

## CL-0105 · Information Security · AWS WAF and load balancer types · single · difficulty 2

You are a consultant at a customer. A web application runs on EC2 instances behind a Network Load Balancer in one Region. The security team requires AWS WAF managed rules that block common SQL injection patterns before requests reach the instances. A developer proposes to associate a web ACL with the Network Load Balancer. Which change meets the requirement?

Choose one:

- A. Associate the web ACL with the Network Load Balancer, because AWS WAF supports every load balancer type.
- B. Associate the web ACL with each EC2 instance in the target group.
- C. Put an Application Load Balancer in front of the instances and associate the web ACL with it.
- D. Associate the web ACL with the internet gateway of the VPC.

## CL-0106 · Cloud Computing · Private S3 access from a data center · single · difficulty 2

You are a consultant at a customer. The customer's data center is connected to a VPC by an AWS Site-to-Site VPN. Servers in the data center must upload backups to an Amazon S3 bucket in the same Region as the VPC. The traffic must use private IP addresses over the VPN and must not use the internet. The VPC already has a gateway endpoint for S3 that its private subnets use. Which solution meets the requirement?

Choose one:

- A. Create an interface endpoint for S3 in the VPC and send the data center's S3 requests to its private IP addresses over the VPN.
- B. Add a route on the data center router that points S3 traffic to the existing gateway endpoint.
- C. Create a NAT gateway in the VPC and route the data center's S3 traffic through it.
- D. Create a VPC peering connection between the VPC and the VPC that AWS uses to run S3.

## CL-0107 · Cloud Computing · Private access to S3 from private subnets · ranking · difficulty 2

You are a consultant at a customer. Servers in private subnets upload files to an Amazon S3 bucket in the same Region. The security team does not allow public IP addresses on the servers. The customer wants the uploads to stay off the NAT gateway and the internet gateway path, and wants the lowest cost that meets that need. No data center or peered VPC needs this access. Rank the options by how many of the three needs each one meets: no public IP addresses on the servers, uploads off the NAT and internet gateway path, and lowest cost. An option that breaks the security rule ranks last. Rank these four options from best fit to worst fit.

Rank from first/best to last/worst:

- A. Send the uploads through a NAT gateway in a public subnet.
- B. Give the servers public IP addresses and route them to an internet gateway.
- C. Create a gateway endpoint for S3 and add it to the private subnets' route tables.
- D. Create an interface endpoint for S3 in the VPC.

## CL-0108 · Cloud Computing · Transitive routing with VPC peering · rating · difficulty 2

You are a consultant at a customer. The customer has three VPCs in one Region and one account: VPC A (10.0.0.0/16, shared services), VPC B (10.1.0.0/16), and VPC C (10.2.0.0/16). The teams of VPC B and VPC C must exchange traffic over private IP addresses. The customer proposes the following plan and asks how effective it is.

**Action:** Create a peering connection between A and B and another between A and C. Then add a route in VPC B for 10.2.0.0/16 that points to the A-B peering connection, and a route in VPC C for 10.1.0.0/16 that points to the A-C peering connection. VPC A will pass the traffic between B and C.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0109 · Technical Communication · Replying to an unhappy stakeholder · short · difficulty 2

You are a consultant at a customer. Raj, the customer's operations director, wrote to you: "This is the third time this month that my team waited days for access to the test account. This is unacceptable and I am losing confidence in this project." The facts: each access request waited about four working days for approval by the customer's own security team. You did not follow up with the security team after the first two requests, and you did not tell Raj why they were waiting. You will now ask the security team lead for a standing approval path for test access and you will follow up every working day until it is approved. You will send Raj a status update on Thursday by noon. Today is Tuesday. Write a reply to Raj of three to five sentences. Use plain words, no technical terms.

Write your answer in your own words.

## CL-0110 · Cloud Computing · Gateway endpoints to cut NAT usage · rating · difficulty 2

You are a consultant at a customer. The customer's servers in private subnets reach Amazon S3 and Amazon DynamoDB in the same Region through NAT gateways. The monthly bill shows high NAT gateway charges, and VPC flow logs confirm that most of that traffic goes to S3 and DynamoDB. No bucket or table policy limits access by network path. No data center or peered VPC needs to reach S3 or DynamoDB through this path. The customer wants to lower the cost and asks how effective this action is.

**Action:** Create a gateway endpoint for S3 and a gateway endpoint for DynamoDB in the VPC, and add each endpoint to the route tables of the private subnets. Keep the NAT gateways for the other internet traffic.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0111 · Information Security · Choosing DDoS protection for an ALB · ranking · difficulty 3

You are a consultant at a customer. The customer's web store runs behind an Application Load Balancer. Last month an HTTP request flood slowed the store for 40 minutes. The customer wants an automatic response to application layer floods without staff writing rules at night, wants AWS experts to help during an attack, and accepts a paid subscription. The customer already has an AWS Business Support plan. Rank these three options from best fit to worst fit.

Rank from first/best to last/worst:

- A. Rely on AWS Shield Standard only.
- B. Subscribe to AWS Shield Advanced for the load balancer and add the AWS WAF Anti-DDoS managed rule group to its web ACL.
- C. Write and tune an AWS WAF rate-based rule on the load balancer's web ACL, with no Shield Advanced.

## CL-0112 · Cloud Computing · Order of steps to give private subnets internet access · ranking · difficulty 2

You are a consultant at a customer. A new VPC has a public subnet and a private subnet in one Availability Zone. In this question, a public subnet is a subnet whose route table has a route to an internet gateway. The servers in the private subnet need outbound internet access through a zonal NAT gateway. Nothing is built yet except the VPC and the two subnets. Rank these four actions in the order the team should do them, first to last, so that each action can work as soon as it is done.

Rank from first/best to last/worst:

- A. Add a default route in the private subnet's route table that points to the NAT gateway.
- B. Start a test server in the private subnet and confirm that it can reach an update site.
- C. Attach an internet gateway to the VPC and add a default route to it in the public subnet's route table.
- D. Create the zonal NAT gateway in the public subnet.

## CL-0113 · Workstyles · Prioritizing competing deadlines · ranking · difficulty 2

You are a consultant at a customer. It is 1 pm on Tuesday and you work on one task at a time. Five tasks are waiting. The weekly status report is due Friday at noon and takes about two hours. The payment site's security certificate expires at 4 pm today, only you have access to renew it, it takes about 30 minutes, and customers cannot pay if it expires. A colleague asked you a chat question about naming rules and said there is no due date and other people can answer too. Twelve engineers need your comments on the cutover runbook by 5 pm today to start tomorrow's planned cutover, and the review takes about three hours. The cost comparison slide for next month's steering meeting is due in three weeks. Work first on the task whose due time is soonest, and put a task with no due date last. Rank these five tasks in the order you should work on them, first to last.

Rank from first/best to last/worst:

- A. Write the weekly status report.
- B. Renew the payment site's security certificate.
- C. Answer the colleague's chat question about naming rules.
- D. Review the cutover runbook and send comments.
- E. Prepare the cost comparison slide.

## CL-0114 · Cloud Computing · High availability of an interface endpoint · ranking · difficulty 3

You are a consultant at a customer. Application servers run in two Availability Zones in private subnets. The VPC has no NAT gateway and no internet gateway, and DNS resolution and DNS hostnames are enabled. The servers must send metrics to Amazon CloudWatch using the default AWS SDK settings, with no code changes, and must keep working if one Availability Zone fails. Rank these three designs for a CloudWatch metrics interface endpoint from best fit to worst fit. A design that cannot work at all today ranks last, and a design that works today but fails in a zone outage ranks above it.

Rank from first/best to last/worst:

- A. Create the endpoint with a subnet in one Availability Zone and private DNS names enabled.
- B. Create the endpoint with subnets in both Availability Zones and private DNS names disabled.
- C. Create the endpoint with subnets in both Availability Zones and private DNS names enabled.

## CL-0115 · Information Security · Security group source for an application tier · single · difficulty 2

You are a consultant at a customer. In one VPC, an Application Load Balancer uses security group sg-alb. The application servers use security group sg-app and listen on TCP port 8080. Other resources, such as test hosts, also run in the public subnets that host the load balancer. Only the load balancer may connect to the application servers on port 8080, and the rule must not need changes when the load balancer scales and its IP addresses change. Which inbound rule on sg-app meets this?

Choose one:

- A. Allow TCP 8080 from the CIDR ranges of the public subnets that host the load balancer.
- B. Allow TCP 8080 from 0.0.0.0/0 and rely on the subnet's network ACL to limit access.
- C. Allow TCP 8080 from the IP addresses that the load balancer nodes use today.
- D. Allow TCP 8080 with sg-alb as the source.

## CL-0116 · Cloud Computing · Sizing a subnet · single · difficulty 1

You are a consultant at a customer. The customer is creating a new IPv4 subnet in a VPC. The subnet will hold 30 EC2 instances, each with one private IPv4 address, and nothing else will use addresses from this subnet. Which is the smallest subnet size that fits?

Choose one:

- A. /26, which has 64 addresses
- B. /27, which has 32 addresses
- C. /28, which has 16 addresses
- D. /25, which has 128 addresses

## CL-0117 · Cloud Computing · Outbound-only IPv6 access · single · difficulty 2

You are a consultant at a customer. Servers in a dual-stack private subnet have IPv6 addresses. They must start outbound IPv6 connections to patch servers on the internet. The security team wants the network itself, not only security groups, to prevent the internet from starting IPv6 connections to the servers. Which solution meets the requirement?

Choose one:

- A. Create a gateway endpoint and route ::/0 to it.
- B. Attach an internet gateway and route ::/0 to it.
- C. Create an egress-only internet gateway and route ::/0 to it.
- D. Peer with a VPC that has an internet gateway and route ::/0 through the peering connection.

## CL-0118 · Information Security · AWS WAF rate-based rule action · rating · difficulty 2

You are a consultant at a customer. An Application Load Balancer fronts a login page that is being hit by repeated password guesses from a small set of client addresses. The security lead has approved blocking clients that send too many requests, and the team needs the guessing stopped today. A web ACL is already associated with the load balancer. The team proposes the following action and asks how effective it is.

**Action:** Add a rate-based rule for the login path to the web ACL, with a limit based on normal usage and the rule action set to Count.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0119 · Cloud Computing · Cross-account VPC peering steps · ranking · difficulty 2

You are a consultant at a customer. Two business units each own a VPC in their own AWS account, in the same Region. They want a VPC peering connection so that servers can talk over private IP addresses. Nothing has been created yet. Rank these four actions in the order the two owners should do them, first to last.

Rank from first/best to last/worst:

- A. The owner of the other VPC accepts the request.
- B. Both owners add a route to the other VPC's address range in their route tables.
- C. Confirm that the two VPCs have no matching or overlapping CIDR blocks.
- D. The owner of the first VPC sends a peering request to the owner of the other VPC.

## CL-0120 · Technical Communication · Reply to an angry cost question · rating · difficulty 2

You are a consultant at a customer. Dana, the customer's finance vice president, wrote: "Your team's cost estimate for the new system was about 30 percent too low. I must tell the board on Friday what the real number is. Explain." You know that the estimate missed the charges for data moving between servers in different locations. You also know that a corrected number needs the first 30 days of real usage, and that the team can send a corrected range by Wednesday. Below is a proposed reply. Rate how effective it is.

**Action:** Reply: "Hi Dana, I understand your frustration. The estimate missed some of the charges for data moving between servers in different locations. We will rebuild the estimate using real usage data. We are also looking at ways to reduce the cost."

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0121 · Cloud Computing · PrivateLink service setup order · ranking · difficulty 3

You are a consultant at a software company. The company runs an API on EC2 instances in its VPC and will offer it to 30 customers in separate AWS accounts. The customers' VPC address ranges overlap with each other and with the company's. Customers must be the only side that starts connections, and the company wants to approve each connection. The company chooses AWS PrivateLink in the same Region. By default, no customer account may connect to an endpoint service until the company allows it. Rank these five steps in the order they should be done, first to last.

Rank from first/best to last/worst:

- A. A customer creates an interface endpoint that uses the endpoint service name.
- B. The company accepts the customer's connection request.
- C. The company creates a Network Load Balancer in its VPC and registers the API instances as targets.
- D. The company creates the endpoint service for the load balancer and sets acceptance to required.
- E. The company adds the customer's AWS account as a principal that is allowed to connect to the endpoint service.

## CL-0122 · Information Security · Domain filtering with Network Firewall · ranking · difficulty 3

You are a consultant at a customer. The customer wants outbound HTTPS from its workload subnets to reach only five approved vendor domain names. An AWS Network Firewall firewall already exists with an empty policy, and its firewall endpoints are in dedicated firewall subnets in each Availability Zone. The firewall policy uses default action order, and the workloads run in the same VPC as the firewall. No workload traffic is sent to it yet. Rank these four actions in the order the team should do them, first to last, so that the firewall applies the five-domain rule to the first workload packet it receives.

Rank from first/best to last/worst:

- A. Change the route tables of the workload subnets so that outbound traffic goes to the firewall endpoints.
- B. Create a domain list rule group that allows HTTPS to the five domain names.
- C. From a workload server, test that an approved domain works and an unapproved domain is blocked.
- D. Add the rule group to the firewall's policy.

## CL-0123 · Cloud Computing · Adding a NAT gateway without changing routes · rating · difficulty 2

You are a consultant at a customer. Private subnets in AZ-a and AZ-b both route 0.0.0.0/0 to one zonal NAT gateway in a public subnet in AZ-a. The customer wants internet access for AZ-b servers to survive an AZ-a outage. A teammate proposes the following action and asks how effective it is.

**Action:** Create a second zonal NAT gateway in a public subnet in AZ-b, and leave all route tables unchanged.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

## CL-0124 · Workstyles · Telling two leads about a priority choice · short · difficulty 2

You are a consultant at a customer. Priya, a project lead, needs your migration test report by Thursday noon for a go or no-go meeting with her director on Friday. Marcus, another project lead, asked for a clean-up of his team's dashboard by Thursday noon, and he said it is useful for a review next Wednesday. You can decide the order yourself, and you can finish only one of them by Thursday noon. The dashboard clean-up can be finished by Friday noon. Write a message of two to four sentences to both leads. Say what you will do, why, and what each of them can expect. Use plain words.

Write your answer in your own words.

## CL-0125 · Information Security · Auditing security groups across accounts · rating · difficulty 2

You are a consultant at a customer. The customer has 60 accounts in AWS Organizations, and its security team has already set up AWS Firewall Manager for the organization, and AWS Config is enabled in all accounts and Regions as Firewall Manager requires. The security team wants to find security group rules that allow SSH from 0.0.0.0/0 and to find security groups that are unused or redundant, in all accounts. Any change to a rule must be confirmed by the account owner first. The team proposes the following action and asks how effective it is.

**Action:** Create a Firewall Manager security group content audit policy for the SSH rule and a usage audit policy for unused and redundant groups, scoped to all accounts, with automatic remediation turned off. Send the findings to the account owners, and remove or change rules only after each owner confirms.

Rate 1 to 5 (1 = very ineffective, 5 = very effective).

