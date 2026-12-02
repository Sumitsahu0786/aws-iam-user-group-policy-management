# aws-iam-user-group-policy-management
Hands-on AWS IAM project covering IAM users, user groups, managed policies, custom IAM policies, password policy configuration, MFA, and identity-based access control with IP, tag, and S3 resource restrictions.
# AWS IAM User, Group & Policy Management

## Project Overview
This project demonstrates practical implementation of AWS Identity and Access Management (IAM) using the AWS Management Console.

The objective was to create IAM users, organize permissions through groups, configure account-level password security, enable MFA, and implement a custom IAM policy with conditional access restrictions.

## Objectives
- Create and configure four IAM users.
- Configure programmatic and console access.
- Assign appropriate IAM permissions.
- Create S3 and EC2 IAM groups.
- Configure password policy requirements.
- Enable MFA for the third IAM user.
- Implement a custom IAM policy with conditional access.

## IAM Users
| IAM User | Access & Permissions |
|---|---|
| first-user | Programmatic access, Route 53 Full Access |
| second-user | ReadOnlyAccess, S3 Full Access through group |
| third-user | Console and programmatic access, AdministratorAccess, MFA |
| fourth-user | AdministratorAccess, Route 53 Full Access, ReadOnlyAccess |

## IAM Groups

### 1. S3-FullAccess-Group
- Attached policy: AmazonS3FullAccess
- Members: first-user, second-user

### 2. EC2-FullAccess-Group
- Attached policy: AmazonEC2FullAccess
- Member: third-user

## Password Policy
Configured account-level password requirements:
- Minimum password length: 16 characters
- Uppercase and lowercase letters required
- Number required
- Special character required
- Password expiration: 30 days
- Prevent password reuse: 24 previous passwords
- Allow users to change their own passwords

## MFA Configuration
- Enabled virtual MFA for third-user.

## Custom IAM Policy
Created a customer-managed policy named `userpolicy`.

The policy includes:
- S3 access for bucket names starting with `mybucket`
- MFA-based access condition
- Source IP restriction: 'YOUR_PUBLIC_IP/32'
- IAM principal tag condition: `Type=Devops`
- Explicit Deny statements for requests that do not satisfy the restrictions

## AWS Services & Concepts Used
- AWS IAM
- IAM Users
- IAM Groups
- AWS Managed Policies
- Customer Managed Policies
- IAM JSON Policies
- MFA
- Access Keys
- IAM Tags
- Conditional Access Control
- Amazon S3
- Amazon EC2
- Amazon Route 53

## Learning Outcomes
- Understanding IAM users and groups
- Managing AWS permissions using managed policies
- Writing and understanding IAM JSON policies
- Implementing MFA and password security
- Applying tag-based and IP-based access restrictions
- Understanding least-privilege access principles

## Important Notes
- This is a hands-on learning project, not a production deployment.
- The second user's console access is currently disabled because the assignment also specified disabling that user's password. These two requirements need clarification.
- The custom policy is currently named `userpolicy`; the assignment's requested name was `usermanagementpolicy`.
- The policy configuration has been reviewed, but end-to-end access testing is not yet documented.
- Account IDs, credentials, and other sensitive information are intentionally excluded.

## Author
AWS Cloud & DevOps Learner

**Project:** AWS IAM User, Group & Policy Management
