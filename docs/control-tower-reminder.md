# Control Tower memory reminder

Checked against AWS documentation, 2026-12-24. Reminder only, not detail.

## 1. Landing zone

- Multi-account setup on best practices. Orchestrates Organizations, Service Catalog, IAM Identity Center.
- One landing zone per organization.
- Classic setup: Security OU holds Log Archive and Audit accounts. Version 4.0: no Security OU required, you define your own structure.
- IAM Identity Center is set up by default.
- Home Region cannot be changed. You can add Regions to govern.
- Shared account names and Account Factory VPC CIDRs cannot be changed after creation.
- Example: pick the home Region carefully on day one.

## 2. Three control types (what implements them)

- Preventive = SCP (and RCP). Blocks the action. Example: disallow changes to the Log Archive bucket policy.
- Detective = AWS Config rule. Reports, does not block. Example: detect unencrypted EBS volumes.
- Proactive = CloudFormation hook. Checks before creation. Example: a template with an unencrypted volume fails at deploy.
- A control applies to an OU and every account in it.

## 3. Guidance levels (separate from type)

- Mandatory, strongly recommended, elective.
- Strongly recommended and elective are optional, not on by default.
- Version 4.0: mandatory controls no longer applied by default.

## 4. SCPs

- Never grant permissions. Set the maximum.
- Effective permissions = overlap of SCP and IAM policy. Example: IAM allows S3 and EC2, SCP allows only S3, result is S3 only.
- Inherited by child OUs and accounts.

## 5. Management account

- SCPs and preventive controls do not apply to it. Admins there can do what an SCP denies.
- CloudTrail and Config still record it in Log Archive.
- Detective and proactive: AWS states the exemption only for preventive. They apply to enrolled accounts in registered OUs. Say: I would confirm in the docs.
- Keep workloads out of it.

## 6. Accounts

- Account Factory: account template, built on Service Catalog.
- Create account (new) and Enroll account (existing). Enroll does not work while the landing zone has drift.
- Auto-enrollment: landing zone version 3.1 and above.
- Example: an acquired account is enrolled and picks up the OU controls.

## 7. Drift

- Moved or removed member account, changed managed SCP, SCP detached from managed OU.
- Fix by updating the landing zone or the account.
- Example: Log Archive moved to another OU in Organizations causes drift.

## 8. Customization

- CfCT: CloudFormation templates and SCPs, deployed to OUs and accounts.
- AFT: Terraform pipeline. Account request file, git push, pipeline creates and customizes the account. Re-runs customizations when an account moves OU.
- My honest line: I used Account Factory with Service Catalog and CloudFormation. I have not run AFT, but it is the same Account Factory with a Git and Terraform pipeline in front.

## 9. Logging

- Log Archive account holds the central S3 logging bucket. Config history goes there.
- Do not add your own Config resources in the Audit and Log Archive accounts.

## 10. My Oncor line

- Built and tested the landing zone in dev and test with CloudFormation templates I wrote: VPCs, subnets, route tables, Transit Gateway attachments, IAM roles, tagging, VPC endpoints. Same templates created production.
- Wrote the SCPs: deny leaving the organization, restrict Regions, protect CloudTrail and Config, block root user actions, require encryption and tags.
- SAML: users signed in through Okta. I configured the AWS side (roles and trust). Not SCIM, not Entra ID federation.
- No Solutions Architect Professional certification: equivalent expertise.
- Direct Connect: supported, not built.
