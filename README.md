# Stage 5: Cloud Security for Defenders

Part of the [Blue Team Roadmap](https://github.com/abdullah-talib/blue-team-roadmap). Previous: [DFIR](https://github.com/abdullah-talib/roadmap-04-dfir)

**Goal:** investigate attacks in Microsoft Azure / Entra ID and AWS, because most companies in Germany now run at least part of their business in the cloud, and many SOC tickets are about identities, not servers.

**Time:** 6 to 8 weeks at about 10 hours a week.

## What to learn

- [ ] Shared responsibility model: what the cloud provider secures and what you secure
- [ ] Identity first: Entra ID (Azure AD) users, groups, roles, conditional access, MFA
- [ ] Identity attacks: password spraying, MFA fatigue, token theft, consent phishing
- [ ] Cloud logs: Entra ID sign-in and audit logs, Azure Activity Log, AWS CloudTrail
- [ ] Common misconfigurations: public storage buckets, overly broad IAM roles, exposed keys
- [ ] Cloud security posture tools (CSPM) and what their findings mean
- [ ] Investigating a cloud incident with KQL in Sentinel and with CloudTrail queries
- [ ] Containers and Kubernetes security basics

## Free resources

| Resource | Type | Why |
|---|---|---|
| [Microsoft Learn: SC-900 and AZ-900](https://learn.microsoft.com/en-us/training/) | Courses | Free fundamentals for Microsoft security and Azure |
| [AWS Skill Builder](https://skillbuilder.aws) | Courses | Free AWS cloud and security fundamentals |
| [flAWS](http://flaws.cloud) and [flAWS 2](http://flaws2.cloud) | Challenges | Learn common AWS mistakes from both attacker and defender views |
| [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) | Vulnerable lab | Intentionally vulnerable AWS environment to practise on |
| [Prowler](https://github.com/prowler-cloud/prowler) | Tool | Open-source cloud security assessment for AWS, Azure and GCP |
| [Azure-Sentinel repository](https://github.com/Azure/Azure-Sentinel) | Detections | Microsoft's own KQL hunting and detection queries |

## Hands-on labs

1. Create a free Azure account and turn on MFA (security defaults) for a test user, then review the Entra ID sign-in logs. Conditional access needs an Entra ID P1 licence, so test it with a time-limited trial if you can.
2. Complete flAWS level 1 to 6 and write down how a defender would have detected each step in CloudTrail.
3. Run Prowler against your own test AWS or Azure account and fix three findings.
4. Write two KQL queries for Sentinel: impossible travel sign-ins and many failed sign-ins followed by a success.

Always delete test resources when you finish, to avoid costs.

## Portfolio project

Write a **cloud incident playbook** for one scenario (for example a compromised Entra ID account): detection queries in KQL, investigation steps, containment actions and evidence to collect. Publish it with screenshots from your test tenant.

## Done when

- [ ] You can explain how an attacker gets from a phished password to cloud data, and where each step shows up in logs
- [ ] You can query sign-in logs with KQL without a template
- [ ] You have a published playbook with tested queries

## License

[MIT](LICENSE)
