# AWS global infrastructure notes for SAA-C03

These questions test one skill: matching the size of the failure, or the distance to the user, to the right building block.

- Watch: [Episode 4, AWS global infrastructure](https://youtu.be/HJ4URoevZEU)
- Read on the website: [balupillai.com/aws/global-infrastructure](https://balupillai.com/aws/global-infrastructure/)

## The three building blocks

| Part | What it is | Use it for |
| --- | --- | --- |
| Region | A separate geographic area with several Availability Zones | Data location, being near users, recovery from a regional failure |
| Availability Zone | One or more data centres with their own power and networking | Surviving a data centre failure |
| Edge location | A small site close to users | Caching with CloudFront. You can't run EC2 there. |

## Choose a Region in this order

1. Compliance: where the data is allowed to be.
2. Latency: how close it is to your users.
3. Services: whether the Region offers what you need.
4. Price: it varies from Region to Region.

A legal or data residency rule beats everything else in the question.

## Match the clue to the answer

| If the question says | Think |
| --- | --- |
| Survive a data centre failure | Several Availability Zones, with a load balancer and Auto Scaling |
| Survive a whole Region failing | A second Region |
| Users worldwide, slow images or pages | CloudFront |
| Slow uploads to S3 from far away | S3 Transfer Acceleration |
| Share files between zones | Amazon EFS, because an EBS volume stays in one zone |

## Four ways to recover from a disaster

| Strategy | What runs in the second Region | Recovery |
| --- | --- | --- |
| Backup and restore | Only backups | Hours. The cheapest. |
| Pilot light | Live data, with servers switched off | Tens of minutes |
| Warm standby | A smaller working copy | Minutes |
| Active-active | A full copy taking traffic | Close to zero. The most expensive. |

**RTO** is how long you can be down. **RPO** is how much recent data you can lose.

## Route 53 routing policies

- **Latency** sends users to the Region that responds fastest, which isn't always the nearest.
- **Geolocation** goes by where the user is, for licensing or language.
- **Weighted** splits traffic by percentage, for testing a new version.
- **Failover** moves traffic to a standby when a health check fails.

## Practice questions

**1. A clinic's patient records must legally stay in Germany. Most of its staff work remotely from the United States. Where should the data be stored?**

- A. A US Region, for the lowest latency
- B. The cheapest Region
- C. The Frankfurt Region
- D. Two Regions, one in each country

<details><summary>Answer</summary>

**C. The Frankfurt Region**

Compliance comes first, even when another Region would be faster. A second copy in the US would break the rule too.

</details>

**2. Offices around the world upload large video files to one S3 bucket. The offices furthest away find it slow. What is the simplest fix?**

- A. S3 Transfer Acceleration
- B. A bigger EC2 instance
- C. S3 Versioning
- D. A placement group

<details><summary>Answer</summary>

**A. S3 Transfer Acceleration**

Transfer Acceleration takes the upload in at a nearby edge location and carries it over the AWS network to the bucket.

</details>

**3. A company can be down for up to 45 minutes and can lose a few minutes of data. It wants to keep the cost of its recovery Region low. Which strategy fits best?**

- A. Backup and restore
- B. Pilot light
- C. Warm standby
- D. Active-active

<details><summary>Answer</summary>

**B. Pilot light**

Pilot light keeps the data live and starts the servers only when needed. Backup and restore is usually too slow, and the other two cost more than this needs.

</details>

**4. A streaming service may only show certain films in certain countries. Which Route 53 routing policy should it use?**

- A. Latency
- B. Weighted
- C. Simple
- D. Geolocation

<details><summary>Answer</summary>

**D. Geolocation**

Geolocation routes by where the user is. Latency routing goes by speed, so a user could be sent to another country's version.

</details>
