# Running a Cloud Security Assessment on AWS: IAM, S3, Networking and Inspector

A walkthrough of the AWS areas worth reviewing first, the native services that help, and the findings that turn up most often.
Amazon Web Services gives you a lot of building blocks and very few opinions about how you should assemble them. That freedom is the reason a [cloud security assessment](https://www.futurismsecurity.com/services/cloud-security-assessment/) of an AWS environment tends to produce findings even in well-run teams. The platform is secure by design at the infrastructure level, but the settings, permissions, and network layouts built on top of it are yours. This article follows the order I would use when reviewing an account: identity, storage, networking, logging, vulnerabilities, and then the services that tie it together.
Start with the account structure
Before examining individual services, look at how accounts are organized. A single account holding development, testing, and production is harder to protect than several accounts separated by purpose. Separate accounts give you a hard boundary for permissions and a smaller blast radius if something is compromised.
If the company has more than a couple of accounts, check whether they are grouped under AWS Organizations. With it in place, you can apply service control policies, which set guardrails on what any account in a group can do, regardless of what its own administrators grant. Typical guardrails include blocking the disabling of logging, restricting use of unneeded regions, and preventing member accounts from leaving the organization.
Then look at the root user of each account. It should have multi-factor authentication, a strong unique password, no access keys, and an email address that belongs to a monitored shared mailbox rather than to one person.
IAM: where most of the risk lives
In AWS, identity and access management is the control plane for everything else. A typical cloud security assessment looks at several things in IAM.
Users, roles, and keys
Human access should come through a central identity provider and temporary role-based credentials where possible, rather than individual IAM users with permanent passwords. Where IAM users still exist, check that multi-factor authentication is on. Then pull the credential report, which lists every user, when their password and access keys were last used, and whether MFA is enabled. Old, unused keys are the easiest wins. Delete them.
Long-lived access keys deserve particular suspicion. They leak through code repositories, laptops, and build systems. Wherever a workload runs on AWS itself, an instance profile or task role removes the need for stored keys entirely.
Policies
Read the policies that grant the most power. Look for wildcards in both actions and resources, such as full administrative access attached to an everyday role. Check for permissions that allow someone to create or modify IAM policies, since those can be used to escalate to full control. Check trust policies on roles, too, because they decide who can assume the role. A role that trusts an entire external account, or any principal at all, is a common and serious finding.
IAM Access Analyzer helps here. It identifies resources shared outside your account or organization, and it can generate least-privilege policy suggestions based on what a role has actually done, using activity recorded in CloudTrail.
S3: public access and beyond
S3 has a long history of making headlines for exposed data, and the causes are almost always configuration, not any flaw in the service.
Start with Block Public Access. It can be enabled for the whole account and for individual buckets, and it overrides policies and ACLs that would otherwise make data public. Unless you have a deliberate need for public content, such as a static website, turn it on at the account level.
Then, in your cloud security assessment, review each bucket for:
•	Bucket policies that allow access to everyone, or to broad groups of principals
•	Legacy ACLs granting access to all users
•	Encryption settings and, for sensitive data, the use of customer-managed keys with a clear key policy
•	Versioning and deletion protection on buckets that hold data you cannot afford to lose
•	Access logging or data event logging for the most sensitive buckets
Public buckets that serve website assets can be perfectly legitimate. The point of review is to confirm that each one is public on purpose and holds nothing it should not.
Networking and VPC design
Network review in an [AWS security assessment](https://x.com/Futurismcyber/status/2120486703119135224?s=20) begins with an inventory of what is reachable from the internet. Look at public IP addresses, internet-facing load balancers, and any resource in a subnet with a route to an internet gateway.
Security groups
Security groups act as stateful firewalls attached to resources. The classic finding is a rule allowing SSH or RDP from anywhere, often left from a quick test. The same applies to database ports. Look for rules that allow all traffic from all sources, and for groups so widely reused that nobody knows what depends on them. Where possible, reference other security groups as sources instead of listing address ranges, and use Systems Manager Session Manager in place of open administration ports.
VPC layout
Check that databases and internal services sit in private subnets with no direct internet route. Outbound access from them can go through a NAT gateway or, better, through VPC endpoints so traffic to AWS services stays off the public internet.
Logging and detection
A cloud security assessment should confirm that CloudTrail is recording management events in every region, ideally through an organization-wide trail delivering to a bucket in a dedicated logging account. That bucket should have restricted write access, log file validation, and protection against deletion. Many teams find, during an incident, that logs existed only in the account the intruder controlled.
Beyond CloudTrail, look at:
•	VPC Flow Logs for network visibility
•	AWS Config, which records resource configurations over time and can evaluate them against rules
•	Amazon GuardDuty, which analyzes logs and network activity for suspicious behavior
•	CloudWatch alarms or equivalent alerts for events like root logins and changes to security configuration
Having these services enabled matters less than having someone responsible for the findings they produce.
Amazon Inspector for vulnerabilities
Amazon Inspector scans for software vulnerabilities and unintended network exposure. It can assess EC2 instances, container images stored in Amazon ECR, and Lambda functions, and it runs continuously once enabled rather than as a periodic scan.
A few practical notes from using it in reviews:
•	For EC2, Inspector relies on the Systems Manager agent. Instances that are not managed by Systems Manager will not be assessed, so unmanaged instances are themselves a finding.
•	Findings carry a severity and an exploitability-aware score, which helps with ordering the work. Combine this with exposure: a flaw on an internet-facing instance matters more than the same flaw on an isolated one.
•	Inspector reports on packages and known vulnerabilities. It does not review your IAM policies, bucket settings, or application logic, so it complements configuration review without replacing it.
Bringing the results together
AWS Security Hub aggregates findings from Inspector, GuardDuty, Config, and others, and checks accounts against standards such as the AWS foundational best practices and the CIS benchmark. It is a useful single place to start, though a human still has to decide which findings reflect real risk in your context.
Findings that show up again and again
After running a good number of cloud security assessments, certain items become predictable:
1.	Root users without MFA or with unused access keys
2.	IAM roles with administrator-level permissions that nobody can justify
3.	Security groups open to the world on administration or database ports
4.	S3 buckets without Block Public Access and with unreviewed policies
5.	CloudTrail enabled in some regions or accounts but not others
6.	EC2 instances running old images and missing patches
7.	Unattached volumes, old snapshots, and unused resources nobody owns
What to do with it
Once the cloud security assessment is finished, fix the identity and exposure findings first, since those are the ones an outsider can use directly. Then improve logging so future problems are visible, and move patching into a routine. Where you can, codify the good settings in templates and organization-level guardrails so a fix stays fixed. Starting with a read-only role and the credential report in a single account is a perfectly good first step, and the rest builds from there.