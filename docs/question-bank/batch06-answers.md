# Question bank — batch 6 (CL-0126 to CL-0150): answers, reasoning and AWS sources

Checked against AWS documentation on 2026-12-25.

## CL-0126 — A, B, C, D

Firm part of the order: A before B before C matches the AWS resiliency models and the AWS SLA conditions. D last is judgment, because it has no second connection at all.

AWS describes three models. Maximum resiliency uses separate connections on separate devices in more than one location and protects against device, connectivity, and complete location failures. High resiliency uses two single connections to multiple locations and protects against a fiber cut or device failure and helps prevent a complete location failure. Development and test resiliency uses separate devices in one location and protects against device failure but not location failure. The AWS Direct Connect SLA gives 99.99 percent only for at least four connections across at least two locations, with at least two in each location and each on a unique AWS device, and 99.9 percent for at least two connections across at least two locations. So design A keeps redundancy after one failure, design B does not, and design C does not survive a location failure. A single connection has no second path, so it ranks last; that placement is my reasoning, not an AWS statement.

Sources:
- Direct Connect resiliency toolkit: https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html
- AWS Direct Connect Service Level Agreement: https://aws.amazon.com/directconnect/sla/

## CL-0127 — B

AWS states that SCPs do not affect users or roles in the management account. They affect only member accounts. So the launch is allowed by design. Moving workloads out of the management account is a judgment about good practice, not an AWS statement. Option A is wrong because AWS lists Principal as an element that is not supported in SCPs. Option C is wrong because an IAM allow never overrides an SCP deny in a member account, and the management account is not restricted by SCPs at all. Option D is wrong because AWS states that SCPs do not affect service-linked roles, and that SCPs restrict IAM users and roles in member accounts.

Sources:
- Service control policies (SCPs): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html
- SCP syntax: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_syntax.html

## CL-0128 — D

AWS states that Direct Connect does not encrypt traffic in transit by default. It names two options: MACsec on connections that support it, and an IPsec VPN combined with Direct Connect. AWS says MACsec is available on dedicated connections and is not supported on hosted connections, so option C is wrong. Options A and B contradict the AWS statement that traffic is not encrypted by default.

Sources:
- Encryption in AWS Direct Connect: https://docs.aws.amazon.com/directconnect/latest/UserGuide/encryption-in-transit.html
- MAC Security in Direct Connect: https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html

## CL-0129 — model reply below

Model reply: Hi Priya, we recommend two private network connections between your data center and AWS, in two different locations. With two, one failure does not stop order processing, which a single connection cannot promise. The connections add a monthly fee and a one-time setup cost, and both figures are in the attached table. They need about ten weeks to be ready, and a low-cost VPN will carry the traffic until then. Please approve the added budget tomorrow so we can order the connections this week.

A good reply includes:
- States the decision in the first sentence in plain words
- Gives the reason in business terms: one failure does not stop order processing
- Mentions the cost (monthly fee and one-time setup) and points to the table
- States the timing: about ten weeks, with the VPN used until then
- States what Priya must approve and by when (tomorrow), and uses no technical terms such as BGP or virtual interface

A finance reader needs the decision first, the business reason, the cost, the timing, and the action wanted from her with a date. Jargon is left out because she is not technical. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0130 — 2 (accepted: 1 to 3)

AWS states that an inbound endpoint needs a minimum of two IP addresses, and the action meets this. AWS also recommends IP addresses in at least two Availability Zones for redundancy. The action puts both addresses in one zone, so a failure of that zone would stop DNS, which the customer wants to avoid, and the VPC has subnets in other zones. The action still works day to day and meets AWS's minimum, so it is not the worst possible action. The score of 2 is judgment based on the AWS recommendation.

Sources:
- Values for inbound endpoints (Route 53 Resolver): https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-forwarding-inbound-queries-values.html
- High availability for Resolver endpoints: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/best-practices-resolver-endpoint-high-availability.html

## CL-0131 — D, A, B, C

AWS states that the most specific matching route is used first (longest prefix match), so the /24 route comes first. For the same prefix, AWS lists the virtual private gateway order as: BGP routes from Direct Connect, then static routes of a Site-to-Site VPN, then BGP routes of a Site-to-Site VPN.

Sources:
- Route tables and Site-to-Site VPN route priority: https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-route-priority.html

## CL-0132 — A

AWS states that for a permission to be allowed there must be an explicit Allow at every level from the root through each OU to the account. Without an Allow in the SCPs at any level, access is denied. AWS also states that SCPs do not grant permissions and restrict even administrator roles in member accounts. Detaching FullAWSAccess from the OU removes the allow at that level, so EC2 is denied.

Sources:
- SCP evaluation: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html
- Strategies for using SCPs: https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_strategies.html
- Service control policies (SCPs): https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

## CL-0133 — C

AWS states that inbound endpoints allow DNS queries into the VPC from the on-premises network, and that outbound endpoints allow queries from the VPC to the on-premises network, so option A has the wrong direction. AWS also warns that forwarding queries from on-premises servers to the VPC network address plus two is not supported and can cause unstable results, and recommends an inbound endpoint instead. Option B changes the exposure of the zone and is not what the requirement asks for.

Sources:
- Route 53 Resolver endpoints and forwarding rules: https://docs.aws.amazon.com/whitepapers/latest/hybrid-cloud-dns-options-for-vpc/route-53-resolver-endpoints-and-forwarding-rules.html
- Resolving DNS queries between VPCs and your network: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-overview-DSN-queries-to-vpc.html
- Values for inbound endpoints (Route 53 Resolver): https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-forwarding-inbound-queries-values.html

## CL-0134 — 1 (accepted: 1 to 2)

You own part of the mistake by fixing it and by telling your manager, but that is not enough. The customer's change policy requires a same-day report of every change that went wrong, and the customer owns the environment and has the right to know, even about a small error. Keeping it from the customer breaks the policy, removes their chance to check for side effects, and weakens their trust in your reports. A good action tells the customer the same day, with facts and the corrective step. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0135 — A

AWS states that you associate a Direct Connect gateway with a transit gateway when you have multiple VPCs in the same Region, and then create a transit virtual interface from the connection to the Direct Connect gateway. Option D can reach the VPCs, but it needs a virtual private gateway in each VPC, which the customer ruled out. Options B and C do not match how Direct Connect attaches to a transit gateway.

Sources:
- Direct Connect gateways and transit gateway associations: https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-transit-gateways.html
- Direct Connect gateways: https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-gateways-intro.html

## CL-0136 — A, B, C, D

Firm part of the order: A before B is stated by AWS. B before C is the compliance lead's rule. D last follows from needing results.

AWS states that Config recording must be on before you deploy a conformance pack and before you use the organization conformance pack APIs, and that deployment is done from the management account or a delegated administrator. An aggregator collects configuration and compliance data from the accounts of an organization, so results can be reviewed in it only after it exists. The order of B and C comes from the compliance lead's stated rule, not from an AWS requirement.

Sources:
- Managing conformance packs across all accounts in your organization: https://docs.aws.amazon.com/config/latest/developerguide/conformance-pack-organization-apis.html
- Prerequisites for conformance packs: https://docs.aws.amazon.com/config/latest/developerguide/cpack-prerequisites.html
- Multi-account multi-Region data aggregation for AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html
- Conformance packs for AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html

## CL-0137 — 5 (accepted: 4 to 5)

AWS states that a Direct Connect gateway is a globally available resource, and that you can use one connection to reach VPCs in different Regions through virtual private gateway associations. The VPCs do not need to reach each other, so the AWS limit on traffic between associations on the same Direct Connect gateway does not matter here. The action matches the AWS design.

Sources:
- Direct Connect gateways: https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-gateways-intro.html

## CL-0138 — C

AWS states that BFD gives fast detection of forwarding path failures. Without it, BGP waits for three keep-alives to fail, with a hold-down time of 90 seconds, before it tears down the neighbor relationship. AWS turns on asynchronous BFD automatically for Direct Connect virtual interfaces, and you must configure your own router to enable it. Option B would make the failover slower. Option D is wrong because AWS enables BFD on its side already. Option A adds a path but does not speed up failure detection on the Direct Connect sessions.

Sources:
- Knowledge Center: enable BFD for Direct Connect: https://aws.amazon.com/de/premiumsupport/knowledge-center/enable-bfd-direct-connect/

## CL-0139 — 3 (accepted: 2 to 4)

The reply gives the decision, one plain reason, and a cost direction, and it avoids jargon. It does not say what changes for Marcus. It gives no cost figure, no date, no owner, and no next step, so he cannot act on it or plan around it. A strong reply would add the cost figure, the start date, what stays the same, and when the next update comes. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0140 — A, B, C, D

AWS lists the route evaluation order for routes with the same CIDR: static routes first, then VPC propagated routes, then Direct Connect gateway propagated routes, then Site-to-Site VPN propagated routes (with other types in between that are not in this question).

Sources:
- How AWS Transit Gateway works: https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html

## CL-0141 — 2 (accepted: 1 to 3)

Deploying the conformance pack to all accounts is a sound step, and Config recording is already on. AWS states that conformance packs, as sample templates, are not designed to fully ensure compliance with a specific governance or compliance standard, and that the customer is responsible for assessing whether its use of the services meets legal and regulatory requirements. Presenting the pack results as complete proof, with no other evidence, goes against that statement. A better action uses the results as one part of the evidence and adds evidence for the controls that Config rules cannot check. That last point is judgment, not an AWS statement.

Sources:
- Operational Best Practices for HIPAA Security: https://docs.aws.amazon.com/config/latest/developerguide/operational-best-practices-for-hipaa_security.html
- Prerequisites for conformance packs: https://docs.aws.amazon.com/config/latest/developerguide/cpack-prerequisites.html

## CL-0142 — 4 (accepted: 3 to 5)

AWS states that for the same prefix the virtual private gateway prefers BGP routes from Direct Connect over VPN routes, and AWS advises setting a higher local preference on Direct Connect (for example 200 against 100) on your own routers so that return traffic uses Direct Connect. The first two steps are correct. AWS also states that AS path prepending is not recommended for this setup and is not needed, because Direct Connect wins when the prefix lengths match, whatever the prepend length. The prepending step is therefore extra and not advised, so the score is 4 and not 5.

Sources:
- Route tables and Site-to-Site VPN route priority: https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-route-priority.html
- Knowledge Center: asymmetric routing with VPN as backup to Direct Connect: https://aws.amazon.com/premiumsupport/knowledge-center/direct-connect-asymmetric-routing

## CL-0143 — model reply below

Model reply: Hi Alan, this morning I deleted the wrong DNS forwarding rule during the cleanup. For about 40 minutes your applications could not resolve on-premises names, and the service desk logged 12 tickets. I restored the rule and checked that names resolve again. The cause was that no second person reviewed my deletion list. From now on I will send you the list of rule names and IDs before any deletion and wait for your approval. I will send you a short written summary by end of day.

A good reply includes:
- States plainly what you did wrong, in the first person, with no blame on others
- States the impact with the time and the number of tickets
- States that the rule is restored and that names were checked
- Names the cause (no second review) and one concrete step to prevent it
- Gives a time for the next update or written summary

Ownership means saying what happened in plain words, accepting your part, giving the impact, the fix, the cause, and the concrete prevention step with a time for the next update. Excuses and blame are left out. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0144 — B

AWS states that standard tunnels carry up to 1.25 Gbps and Large Bandwidth Tunnels carry up to 5 Gbps. Large Bandwidth Tunnels are available only for VPN connections attached to a transit gateway or Cloud WAN, and are not supported on virtual private gateway VPNs. The blog says a single flow maps to one tunnel, so extra tunnels or connections cannot make one flow faster. The blog describes moving to a new connection, rather than changing the setting in place.

Sources:
- Tunnel options for Site-to-Site VPN: https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html
- Introducing Site-to-Site VPN 5 Gbps tunnels: https://aws.amazon.com/blogs/networking-and-content-delivery/introducing-aws-site-to-site-vpn-5-gbps-tunnels-to-support-high-throughput-workloads

## CL-0145 — D

AWS states that an aggregator collects AWS Config configuration and compliance data from multiple accounts and Regions, including an organization and its accounts. It gives a read-only view of the source accounts. A conformance pack deploys rules and does not by itself give one combined view. An SCP prevents actions, and Artifact is where agreements such as the BAA are reviewed and accepted, not where your own Config results are shown.

Sources:
- Multi-account multi-Region data aggregation for AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html
- Conformance packs for AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html
- Managing agreements in AWS Artifact: https://docs.aws.amazon.com/artifact/latest/ug/managing-agreements.html

## CL-0146 — A, D, C, B

By the group's rules, draft B is last: it uses terms that finance and operations cannot read. Draft A gives the decision first, the reason in business terms, the cost location, the decision wanted and the date, and keeps technical detail for the engineers. Draft D is readable and gives the decision first, a business reason and the cost, but it does not say what is asked. Draft C is readable but gives the decision last, with no reason, no cost and no request. This is a judgment question with no AWS source.

Sources: none (judgment question)

## CL-0147 — model reply below

Model reply: Hi Sam, no. If the location of your one connection fails, only the VPN is left. A standard VPN tunnel carries up to 1.25 Gbps and a VPN connection has two tunnels, so at most 2.5 Gbps, well below the 4 Gbps your order system needs. AWS describes maximum resiliency as separate connections that end on separate devices in more than one location, with a 99.99 percent SLA when all SLA requirements are met. I suggest we price a second connection in a second location, and keep the VPN as an extra path if you wish.

A good reply includes:
- Says plainly that the current design is not enough
- Explains that if the location fails only the VPN is left, and a standard-bandwidth VPN (up to 1.25 Gbps per tunnel, two tunnels per connection) cannot carry the 4 Gbps need
- Names the AWS maximum resiliency design: separate connections on separate devices in more than one location
- Mentions the 99.99 percent SLA with the condition that all SLA requirements are met
- Proposes a next step such as pricing a second location

AWS describes maximum resiliency for critical workloads as separate connections ending on separate devices in more than one location, with a 99.99 percent SLA when all SLA requirements are met. AWS states that a standard Site-to-Site VPN tunnel carries up to 1.25 Gbps per tunnel. AWS also states that each Site-to-Site VPN connection has two tunnels. AWS offers large bandwidth tunnels of up to 5 Gbps per tunnel, but only for VPN connections attached to a transit gateway or Cloud WAN, and the stem says the customer's VPN does not use them. The stem gives the need of 4 Gbps, so the standard VPN alone cannot keep normal speed if the location fails. Whether to keep the VPN as an extra path is my judgment, not an AWS statement.

Sources:
- Direct Connect resiliency toolkit: https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html
- Tunnel options for Site-to-Site VPN: https://docs.aws.amazon.com/vpn/latest/s2svpn/VPNTunnels.html

## CL-0148 — A, B, C, D

The compliance lead's first rule puts the eligibility check first. The second rule puts the agreement before any configuration, so it comes second. The third rule puts loading real patient records after configuration, so it comes last. AWS states that the BAA is accepted in AWS Artifact and that customers should only process, store, and transmit protected health information in HIPAA eligible services. The order of the steps comes from the stated rules, not from an AWS requirement.

Sources:
- AWS HIPAA compliance: https://aws.amazon.com/compliance/hipaa-compliance/
- Managing agreements in AWS Artifact: https://docs.aws.amazon.com/artifact/latest/ug/managing-agreements.html

## CL-0149 — A, B, C, D

AWS states that the security group of an inbound endpoint must have inbound rules that allow TCP and UDP on port 53, so it exists before the endpoint. AWS states that on-premises resolvers forward queries to the IP address of the inbound endpoint, so that address exists before the forwarding is configured. The test needs the forwarding in place, so it comes last. AWS also says to use at least two IP addresses, ideally in two Availability Zones.

Sources:
- Values for inbound endpoints (Route 53 Resolver): https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-forwarding-inbound-queries-values.html
- High availability for Resolver endpoints: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/best-practices-resolver-endpoint-high-availability.html
- Resolving DNS queries between VPCs and your network: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-overview-DSN-queries-to-vpc.html

## CL-0150 — A, B, C, D

Firm part of the order: A first and D last are firm. B before C is clear because C leaves the bad data in place at go-live and tells no one at the customer.

Ownership means telling the person who is affected as soon as you know, with facts and a plan, while you start the fix. Response B fixes the problem before go-live but tells the customer too late for them to prepare. Response C leaves the data wrong at go-live, tells no one at the customer, and waits for someone who cannot answer in time. Response D hides the problem and blames a limit that was never stated, so it is the worst. This is a judgment question with no AWS source.

Sources: none (judgment question)

