# AWS SAA-C03 notes

Short revision notes and practice questions for the AWS Certified Solutions Architect – Associate exam. They go with my podcast and videos, [Tech Talk with Balu](https://www.youtube.com/@techtalkwithbalu).

| Topic | What it covers |
| --- | --- |
| [EC2](notes/ec2.md) | Instance families, ways to pay, storage and placement groups |
| [IAM](notes/iam.md) | Users, policies, roles, MFA and why an explicit deny always wins |
| [Global infrastructure](notes/global-infrastructure.md) | Regions, Availability Zones, edge locations and disaster recovery |
| [Load balancers](notes/load-balancers.md) | ALB or NLB, health checks, cross-zone rules and certificates |
| [Auto Scaling](notes/auto-scaling.md) | Scaling policies, health checks, lifecycle hooks and capacity limits |
| [Amazon S3](notes/s3.md) | Storage classes, versioning, replication, lifecycle rules and access |
| [Worked example](notes/fix-a-crashing-web-app.md) | Redesign a web app that crashes at every traffic spike |

There are 27 practice questions, with answers hidden until you open them.

## AWS changes, and notes go out of date

I checked these against the AWS documentation in December 2026. Three things have changed or were wrong in the episodes:

- gp3 volumes go up to 80,000 IOPS, not 16,000.
- An S3 object can be up to 50 TB, not 5 TB.
- Capacity Reservations are charged at the On-Demand rate even when you're not using them.

Found something else? Please [open an issue](https://github.com/8vp/aws-saa-c03-notes/issues) with a link to the AWS page.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): share and adapt these notes, with credit. The practice questions are my own and don't come from the real exam. This project isn't connected to AWS.
