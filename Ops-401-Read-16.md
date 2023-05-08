# Lessons learned from the Capital One Attack

## What were the three commands used for the attack?

While we don't know the exact commands used in the attack, the attacker typically followed these general steps:

- a. Scanning the target environment for misconfigured or vulnerable instances.
- b. Exploiting the misconfiguration to execute commands on the target environment with elevated privileges.
- c. Exfiltrating sensitive data from the target environment to the attacker's machine or storage location.

## What misconfiguration of AWS components allowed the attacker to access sensitive data?

The primary misconfiguration that allowed the attacker to access sensitive data was an overly permissive AWS Identity and Access Management (IAM) role assigned to the WAF. This IAM role had permission to access various AWS services, including Amazon S3 buckets containing sensitive data. The attacker exploited a Server-Side Request Forgery (SSRF) vulnerability in the WAF to gain access to the AWS Metadata service, which in turn exposed the IAM role's credentials.
What are two of the AWS Governance practices that could have prevented such attack?

- a. Principle of Least Privilege: Adhering to the principle of least privilege by assigning only the minimum necessary permissions to IAM roles would have limited the attacker's access. In this case, the IAM role assigned to the WAF should not have had access to the sensitive S3 buckets.

- b. Monitoring and Auditing: Implementing effective monitoring and auditing of AWS infrastructure using services like AWS CloudTrail and Amazon GuardDuty can help detect unusual or suspicious activities early on. Proper monitoring could have alerted Capital One to the unauthorized access, allowing for a quicker response and potentially limiting the impact of the breach.