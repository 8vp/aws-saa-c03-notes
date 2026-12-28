# AWS IAM notes for SAA-C03

Design Secure Architectures is the largest part of the SAA-C03 exam, at 30% of the scored content, and IAM is at the centre of it.

- Watch: [Episode 3, AWS IAM explained](https://youtu.be/x6RdzE0qOB4)
- Read on the website: [balupillai.com/aws/iam](https://balupillai.com/aws/iam/)

## Who is who

| Part | What it is |
| --- | --- |
| Root user | Full control of the account. Turn on MFA and use it only for tasks that need it. |
| User | One person or application. Never share one between people. |
| Group | A set of users with the same permissions. Groups can't contain other groups. |
| Role | Temporary permissions that a person, application or AWS service takes on when needed. |
| Policy | A JSON document that says what is allowed or denied. |

## How AWS decides

1. Everything is denied to begin with.
2. An allow in a policy grants access.
3. An explicit deny beats every allow, wherever it comes from.

Users in several groups get the permissions of all of them combined, unless one contains a deny.

## Reading a policy

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::company-data/*"
  }]
}
```

Read it as a sentence: allow reading objects, in this one bucket. The exam often asks for the smallest set of permissions that does the job.

## A role has two policies

- The **trust policy** says who can take on the role. Think of it as the guest list.
- The **permissions policy** says what the role can do. Think of it as the job description.
- For code running on EC2 or Lambda, the answer is nearly always a role, not access keys.

## Two audit tools that get mixed up

| Tool | Use it to find |
| --- | --- |
| Credentials report | The status of every user's password, access keys and MFA across the account |
| Last accessed information (Access Advisor) | Which services a user or role has actually used, so you can remove the rest |

## What has changed since the episode

- **AWS now recommends temporary credentials for people too,** through IAM Identity Center or another identity provider. Episode 3 suggests access keys for people using the command line. They still work, but they're no longer the first choice.

## Practice questions

**1. Priya is in two groups. One allows every S3 action. The other has an explicit deny on s3:DeleteObject. Can Priya delete objects?**

- A. Yes, because the allow covers every action
- B. Yes, if the allow was added first
- C. No, because an explicit deny always wins
- D. Only from the root user

<details><summary>Answer</summary>

**C. No, because an explicit deny always wins**

The order doesn't matter. If any policy that applies has an explicit deny, the request is refused.

</details>

**2. A security team needs one list showing which users have access keys that haven't been used for 90 days. What should they use?**

- A. The IAM credentials report
- B. Access Advisor
- C. AWS Trusted Advisor cost checks
- D. A trust policy

<details><summary>Answer</summary>

**A. The IAM credentials report**

The credentials report covers every user in the account, including when each access key was last used. Access Advisor shows the services used by one identity.

</details>

**3. An architect wants a Lambda function to be able to take on an existing role. Which part of the role must allow this?**

- A. The permissions policy
- B. The trust policy
- C. The password policy
- D. An inline policy on a group

<details><summary>Answer</summary>

**B. The trust policy**

The trust policy names who can take on the role, in this case the Lambda service. The permissions policy only covers what the role can do afterwards.

</details>

**4. A company has a Developers group and a Testers group, and wants an Engineering group that contains both. What is true?**

- A. Nested groups inherit permissions
- B. Nesting works up to two levels
- C. IAM groups can only contain users
- D. Nesting needs AWS Organizations

<details><summary>Answer</summary>

**C. IAM groups can only contain users**

IAM groups can't be nested. Add the users to the Engineering group directly. A user can belong to more than one group.

</details>
