# Question bank — batch 5 (CL-0101 to CL-0125): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0101 — B, D, A, C

AWS says the VPC directs traffic using the most specific route that matches, which is called the longest prefix match, and gives the example that a /32 route has priority over a /24 route. A longer prefix is more specific, so the order is /32, /24, /16, and then 0.0.0.0/0, which matches everything and is used last.

Sources:
- How route priority works: https://docs.aws.amazon.com/vpc/latest/userguide/route-tables-priority.html

## CL-0102 — B

AWS says network ACLs are stateless, so responses to allowed inbound traffic are not automatically allowed, and for every rule there must be a rule that allows the response traffic. The client chooses the ephemeral port, and AWS says that to cover the different types of clients that might connect to public-facing instances you can open ephemeral ports 1024-65535. The responses leave the subnet, so the missing rule is an outbound rule. AWS says security groups are stateful, so a new security group rule is not needed. An inbound rule does not help outbound responses. The asterisk deny rule is evaluated after all numbered rules, so renumbering does nothing useful.

Sources:
- Control subnet traffic with network access control lists: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html
- Custom network ACLs for your VPC: https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html

## CL-0103 — D

AWS says each NAT gateway is created in a specific Availability Zone. AWS also says that if resources in several zones share one NAT gateway and that zone goes down, resources in the other zones lose internet access. AWS advises one NAT gateway in each zone, with routing so that resources use the NAT gateway in their own zone. Option B adds a gateway in AZ-b but keeps the AZ-b subnet routed to AZ-a, so an AZ-a outage still cuts off AZ-b. The other options leave every NAT gateway in AZ-a, so they have the same problem.

Sources:
- NAT gateway basics: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html
- Regional NAT gateways for automatic multi-AZ expansion: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html

## CL-0104 — C, D, A, B

Firm part of the order: B is last because it breaks the security rule. C meets both other needs, D meets one (high availability), and A meets neither.

AWS says a regional NAT gateway in automatic mode expands automatically across Availability Zones based on workload presence, gives high availability by default, and removes the need to edit route tables when workloads move into a new zone (the expansion can take up to 60 minutes). AWS says to create a NAT gateway in each zone and route each zone's resources to the gateway in the same zone to improve resiliency, and says one shared zonal NAT gateway makes the other zones lose internet access if its zone goes down. So the regional NAT gateway meets both needs, one zonal gateway per zone meets the availability need but still needs a new gateway and route for each added zone, and one shared zonal gateway meets neither. Public IP addresses on servers break the stated security rule, so that design is last. The reading of the stated needs as a count is judgment, not an AWS statement.

Sources:
- Regional NAT gateways for automatic multi-AZ expansion: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html
- NAT gateway basics: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html

## CL-0105 — C

The AWS WAF page lists the resource types a web ACL can protect: Amazon CloudFront distributions, Amazon API Gateway REST APIs, Application Load Balancers, AWS AppSync GraphQL APIs, Amazon Cognito user pools, and others. A Network Load Balancer, EC2 instances, and an internet gateway are not listed. An Application Load Balancer is listed, so it is the supported way to apply the managed rules in this design.

Sources:
- Resources that AWS WAF protects: https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works-resources.html

## CL-0106 — A

AWS says gateway endpoints do not allow access from on-premises networks, and that resources on the other side of a VPN connection cannot use a gateway endpoint to reach S3. For those cases AWS says to use an interface endpoint, which is available for an additional cost. The other options are not supported by anything on the AWS pages: a NAT gateway does not provide private access from a data center, and a customer cannot peer with a VPC that AWS uses to run S3. That last point is judgment, not an AWS statement.

Sources:
- Gateway endpoints for Amazon S3: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html

## CL-0107 — C, D, A, B

Firm part of the order: C meets all three needs, D meets two (it costs more), A meets one (no public IP addresses), and B breaks the security rule so it is last.

AWS says there is no additional charge for gateway endpoints, and that gateway endpoints give S3 and DynamoDB connectivity without an internet gateway or a NAT device. AWS says interface endpoints are available for an additional cost and are needed when on-premises or peered networks must reach S3, which is not required here. So the gateway endpoint meets all three needs and the interface endpoint meets two. A NAT gateway keeps the servers without public IP addresses but sends the uploads over the NAT path the customer wants to avoid, so it meets one. Public IP addresses break the security rule, so that option is last. Counting the needs to order the options is judgment, not an AWS statement.

Sources:
- Gateway endpoints for Amazon S3: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html
- Gateway endpoints: https://docs.aws.amazon.com/vpc/latest/privatelink/vpce-gateway.html

## CL-0108 — 1 (accepted: 1 to 2)

AWS says VPC peering does not support transitive peering. With peering connections A-B and A-C, traffic cannot be routed from B to C through A, and AWS says to create a peering connection between B and C. This plan relies on exactly that forwarding, so it does not work. It is not a 2 or 3 because it cannot meet the requirement at all.

Sources:
- How VPC peering connections work: https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html

## CL-0109 — model reply below

Model reply: Hi Raj, you are right to be frustrated. Each request waited about four working days for approval, and I did not follow up with the security team or tell you why your team was waiting. I will ask the security team lead for a standing approval path for test access, and I will follow up every working day until it is approved. I will send you a status update on Thursday by noon.

A good reply includes:
- Acknowledges the problem and takes responsibility for the part that belongs to the writer (no follow-up, no explanation) without blaming the security team and without defending how the requests were sent
- States the cause in plain words (about four working days waiting for approval)
- Names one concrete action with the owner (ask the security team lead for a standing approval path and follow up every working day)
- Gives a specific time for the next update (Thursday by noon)
- Uses plain words and a calm tone, with no technical jargon and no defensive language

A good reply to an unhappy reader names the problem, accepts the part the writer owns, gives the cause in plain words without blaming another team, says what will be done and by whom, and gives a time for the next update. It is short and calm. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0110 — 5 (accepted: 4 to 5)

AWS says gateway endpoints provide connectivity to S3 and DynamoDB without an internet gateway or a NAT device, that there is no additional charge for them, and that a gateway endpoint is added as a target in the route table. AWS also says gateway endpoints do not serve on-premises or peered networks, which the stem says are not needed here. Keeping the NAT gateways for other traffic is sensible.

Sources:
- Gateway endpoints: https://docs.aws.amazon.com/vpc/latest/privatelink/vpce-gateway.html
- Gateway endpoints for Amazon S3: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html

## CL-0111 — B, C, A

AWS says a Shield Advanced subscription includes access to the Layer 7 Anti-DDoS managed rule group, which detects and manages requests that take part in DDoS attacks and can challenge or block them, and says Application Load Balancers can be protected by Shield Advanced. AWS also says the older Shield Advanced automatic application layer mitigation is superseded by this rule group from 2026-03-26, which is why option B names the rule group. AWS says the Shield Response Team can be contacted by customers on the Business or Enterprise Support plan, and the stem says the customer has Business Support. That matches all three stated needs. AWS says a WAF rate-based rule can block requests that exceed a limit, so it can stop a flood, but the staff must write and tune it and it brings no expert help, so it does not meet the automatic response and expert help needs. AWS says Shield Standard covers common network and transport layer events (layers 3 and 4) and does not provide custom application protections, so it does not address an HTTP flood. The order of the options is judgment based on those statements.

Sources:
- AWS Shield features: https://aws.amazon.com/shield/features
- AWS Shield Advanced summary of capabilities: https://docs.aws.amazon.com/waf/latest/developerguide/ddos-advanced-summary-capabilities.html
- Automatic application layer DDoS mitigation: https://docs.aws.amazon.com/waf/latest/developerguide/ddos-automatic-app-layer-response.html
- AWS WAF Anti-DDoS managed rule group: https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-anti-ddos.html
- AWS Shield Advanced protected resources: https://docs.aws.amazon.com/waf/latest/developerguide/ddos-advanced-summary-protected-resources.html
- Rate-based rule request rate limiting behavior: https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-request-limiting.html

## CL-0112 — C, D, A, B

Firm part of the order: C before D because the NAT gateway can reach the internet only when its public subnet already has the internet gateway route. D before A because the private route needs the NAT gateway as its target. B is last because it tests the whole path.

AWS shows that a NAT gateway sits in a public subnet whose route table sends 0.0.0.0/0 to the internet gateway, which enables the NAT gateway to access the internet, and that the private subnet's route table sends 0.0.0.0/0 to the NAT gateway. AWS also says zonal NAT gateways are created in a specific Availability Zone. So the internet gateway and its public route come first, so that the NAT gateway can reach the internet when it is created. The private route comes after the NAT gateway exists, because the route needs the NAT gateway as its target. The test comes last because it checks the whole path.

Sources:
- NAT gateway use cases: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-scenarios.html
- NAT gateway basics: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html

## CL-0113 — B, D, A, E, C

Order by due time and by harm if missed. The certificate expires first, blocks customer payments, can only be done by you, and takes only 30 minutes. The runbook review is due at 5 pm and blocks twelve people, and after the certificate there is time to finish it by 4:30 pm. The status report is due Friday and the slide in three weeks, so the report comes first. The chat question has no due date and others can answer it, so it is last. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0114 — C, A, B

AWS recommends enabling private DNS names so that requests to the public service endpoint, such as SDK requests, resolve to the VPC endpoint. AWS also recommends at least two Availability Zones per endpoint for high availability, and says that with an endpoint in one zone, if that zone is impaired, resources in the other zone lose access. The two-zone design with private DNS meets both needs. The one-zone design works until that zone fails. With private DNS disabled, the default name does not resolve to the endpoint, and this VPC has no NAT gateway or internet gateway, so default SDK settings cannot reach the service and that design cannot work at all. Applying the stem's ranking rule to these facts is judgment, not an AWS statement.

Sources:
- Access AWS services through AWS PrivateLink: https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html
- Configure an interface endpoint: https://docs.aws.amazon.com/vpc/latest/privatelink/interface-endpoints.html

## CL-0115 — D

AWS says you can reference a security group as the source in the inbound rule of another security group when both are in the same VPC, and that a rule with a security group as the source affects all instances associated with that group. The rule then follows the load balancer without listing IP addresses. A subnet range would also allow the test hosts and any other resource in those subnets. Opening 0.0.0.0/0 or listing today's IP addresses does not meet the stated needs.

Sources:
- Security group rules: https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html
- Control traffic to your AWS resources using security groups: https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html

## CL-0116 — A

AWS says five IPv4 addresses in every subnet are reserved: the network address, the VPC router, the DNS server, one for future use, and the broadcast address. A /27 has 32 addresses, which leaves 27 usable, so it cannot hold 30 instances. A /26 has 64 addresses and leaves 59 usable, so it is the smallest that fits. A /28 is smaller still, and a /25 is larger than needed. AWS also says the allowed subnet size is between /28 and /16.

Sources:
- Subnet CIDR blocks: https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html

## CL-0117 — C

AWS says an egress-only internet gateway allows outbound IPv6 communication from instances to the internet and prevents the internet from starting an IPv6 connection to the instances, and that the route is ::/0 to the gateway. Gateway endpoints are only for Amazon S3 and DynamoDB. Using an internet gateway for this need is judgment, not an AWS statement, because the stem asks the network to block inbound IPv6 connections. AWS also says resources in one VPC cannot use another peered VPC's internet gateway to reach the internet.

Sources:
- Enable outbound IPv6 traffic using an egress-only internet gateway: https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html
- Gateway endpoints: https://docs.aws.amazon.com/vpc/latest/privatelink/vpce-gateway.html
- How VPC peering connections work: https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html

## CL-0118 — 1 (accepted: 1 to 2)

AWS says a rate-based rule with the Count action counts the requests and continues the evaluation of the web ACL, and that the Count action does not limit the rate of requests, while Block blocks the request. A Count action only records matching requests, so the guessing continues, which fails the stated need to stop it today. The rate limit and the scope on the login path are sound, and Count can help to test a limit, so the action is not harmful, but it does not do what the team needs. Setting the action to Block would make it effective. The score weighing is judgment.

Sources:
- Rate-based rule request rate limiting behavior: https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-request-limiting.html

## CL-0119 — C, D, A, B

Firm part of the order: D before A, A before B, as the AWS steps require. C comes first because AWS does not allow a peering connection between VPCs with overlapping ranges, so checking first avoids a request that cannot be created.

AWS says you cannot create a peering connection between VPCs with matching or overlapping CIDR blocks, so that check comes first. The requester sends the request and the owner of the accepter VPC accepts it to activate the connection. After that, AWS says the owner of each VPC must manually add a route to the other VPC's address range to allow private traffic. The route step is last.

Sources:
- How VPC peering connections work: https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html

## CL-0120 — 2 (accepted: 1 to 3)

The reply names the cause in plain words, accepts the miss without blaming anyone, and says what will be done. It is weak because it gives no date and no owner, even though Dana must report to the board on Friday and the team can send a corrected range by Wednesday. It does not say what Dana can tell the board, and it does not say that a firm number needs the first 30 days of real usage. It also promises cost reductions that the facts do not support. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0121 — C, D, E, A, B

Firm part of the order: C before D, D before E, E before A, A before B. By default no customer may connect until the company allows the account, and the company can accept only a request that exists.

AWS says an endpoint service is created for a Network Load Balancer or a Gateway Load Balancer, with instances registered in a target group, and that the provider can require acceptance. AWS says that by default an endpoint service is not available to service consumers, and that the provider must add permissions that allow specific principals to create an interface endpoint to connect. AWS says the consumer creates the interface endpoint with the service name and the provider accepts the connection request, and that without acceptance the consumer cannot access the service. AWS also says that with PrivateLink the consumer and provider VPCs can have overlapping IP address ranges, which is why peering is not used here. So acceptance is the last step.

Sources:
- Create a service powered by AWS PrivateLink: https://docs.aws.amazon.com/vpc/latest/privatelink/create-endpoint-service.html
- Configure an endpoint service: https://docs.aws.amazon.com/vpc/latest/privatelink/configure-endpoint-service.html
- AWS PrivateLink - Building a Scalable and Secure Multi-VPC AWS Network Infrastructure: https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/aws-privatelink.html

## CL-0122 — B, D, A, C

Firm part of the order: B before D, D before A, and C last, because the rule group must exist before the policy can use it and the policy must hold it before traffic is rerouted.

AWS says that to build a policy you need rule groups that are already defined, so the rule group comes first, then the policy that uses it. AWS says you reroute VPC traffic through the firewall endpoints after the firewall is created so that it starts filtering, so the route change comes after the policy holds the rule group and the firewall applies the rule from the first packet. AWS says a domain list rule group with the Allow action denies traffic that does not match the listed domains when the firewall policy uses default action order, and that domain list rules use the TLS server name for HTTPS and, by default, inspect traffic from the VPC where the firewall is deployed. The test is last because it checks the whole path, including that an unapproved domain is blocked.

Sources:
- Creating a firewall policy: https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-creating.html
- VPC route table configuration for AWS Network Firewall: https://docs.aws.amazon.com/network-firewall/latest/developerguide/vpc-config-route-tables.html
- Domain name stateful rule groups: https://docs.aws.amazon.com/network-firewall/latest/developerguide/stateful-rule-groups-domain-names.html
- What is AWS Network Firewall?: https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html

## CL-0123 — 2 (accepted: 1 to 3)

AWS advises one NAT gateway in each zone and routing so that resources use the NAT gateway in their own zone. Here the second NAT gateway exists, but every private subnet still routes to the NAT gateway in AZ-a, so the AZ-b servers still lose internet access in an AZ-a outage and the customer pays for a gateway that carries no traffic. The action is a necessary first part of the fix, so it is not a 1. The score weighing is judgment.

Sources:
- NAT gateway basics: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html
- Regional NAT gateways for automatic multi-AZ expansion: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html

## CL-0124 — model reply below

Model reply: Hi Priya and Marcus, I can finish only one task by Thursday noon, so I will finish the migration test report for Priya, because it is needed for Friday's go or no-go meeting. Marcus, I will finish the dashboard clean-up by Friday noon, which is before your review next Wednesday. If either of you sees a problem with this plan, please tell me by end of day today and we can decide together with your managers.

A good reply includes:
- States which task comes first and gives the reason (Friday go or no-go meeting)
- Gives the other lead a specific new date and time (Friday noon) and links it to his need (review next Wednesday)
- Invites objections with a deadline and a way to settle them
- Is addressed to both leads, polite, and free of blame or jargon

A good reply states the choice, gives the reason in terms of the business need and deadline, gives the other person a firm new date that still meets their need, and asks for objections with a time limit. It does not hide the decision or leave the lead guessing. This is judgment, not an AWS statement.

Sources: none (judgment question)

## CL-0125 — 5 (accepted: 4 to 5)

AWS says Firewall Manager security group policies can audit security group rules to locate and remediate noncompliant rules (content audit) and audit usage of security groups to clean up unused and redundant groups (usage audit), and that they can apply to an entire organization or a subset of accounts. AWS says an audit security group can be set to deny rules, so that any matching rule is noncompliant, and that a content audit policy can detect rules that allow all IP ranges (0.0.0.0/0 and ::/0). AWS says a policy that audits security groups must be created with automatic remediation disabled, and recommends reviewing its effects before enabling it, so no rule is changed until a person decides. AWS says Firewall Manager requires AWS Config, which the stem says is enabled. Sharing the findings with owners and changing rules only after owner confirmation matches the stated rule. Whether to remediate automatically later is the customer's choice, so the action stays within the stated limits. The score weighing is judgment.

Sources:
- Firewall Manager security group policies: https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies.html
- Use content audit security group policies: https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html
- Usage audit security group policies: https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-usage.html
- Enabling AWS Config for using Firewall Manager: https://docs.aws.amazon.com/waf/latest/developerguide/enable-config.html
- AWS Firewall Manager improves auditing capabilities for security groups: https://aws.amazon.com/about-aws/whats-new/2023/08/aws-firewall-manager-auditing-capabilities-security-groups

