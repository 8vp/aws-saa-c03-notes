# Fix a web app that keeps crashing

A growing company runs its web app and MySQL database on one EC2 instance. Every traffic spike takes it down. Here's how to redesign it, one requirement at a time.

- Watch: [Architect It 1, Fix a web app that keeps crashing](https://youtu.be/35ppQsn8BiE)
- Read on the website: [balupillai.com/aws/fix-a-crashing-web-app](https://balupillai.com/aws/fix-a-crashing-web-app/)

## Start by separating the parts

- On one server, the app and the database fight for the same CPU and memory. If it fails, you lose both.
- Move the database to Amazon RDS, which handles patching, backups and failover.
- Put the database in a private subnet, so nothing on the internet can reach it directly.

## Six requirements, six answers

| Requirement | Use | Easy to confuse with |
| --- | --- | --- |
| Survive a zone failure | Two Availability Zones and RDS Multi-AZ | Read replicas, which are for speed |
| Unpredictable spikes | A load balancer and target tracking | Scheduled scaling, which needs known times |
| Fast when reads are heavy | An RDS read replica | A Multi-AZ standby, which is for failover |
| Fast for users worldwide | CloudFront | Global Accelerator, which doesn't cache |
| Cheap, durable uploads | Amazon S3 | EBS or EFS, which are disks and file systems |
| Private, low-cost access to S3 | A gateway endpoint | An interface endpoint, which is charged for |

## How a request travels

1. A visitor reaches CloudFront at a nearby edge location.
2. If the content is cached there, it's returned straight away.
3. If not, images come from S3 and pages come from the load balancer.
4. The load balancer picks a healthy app server in either zone.
5. The app server writes to the main database and can read from the replica.

## The point to remember

- **App servers are active-active.** Servers in both zones take traffic all the time.
- **The database is active-passive.** One copy takes the writes, and the standby waits to take over.

## Practice questions

**1. An app has servers in two Availability Zones behind an Application Load Balancer. Both zones are healthy. Where does traffic go?**

- A. Only to the first zone
- B. To servers in both zones
- C. To the second zone at night
- D. To whichever zone was created first

<details><summary>Answer</summary>

**B. To servers in both zones**

The load balancer uses healthy servers in every zone it's set up for. The second zone isn't a spare.

</details>

**2. Reports are slowing down an RDS database. The team turns on Multi-AZ with one standby, but nothing gets faster. Why?**

- A. The standby needs a bigger disk
- B. The standby is in the wrong Region
- C. A single standby can't serve reads
- D. Multi-AZ takes a week to start

<details><summary>Answer</summary>

**C. A single standby can't serve reads**

That standby only exists for failover. Send the reports to a read replica instead. The separate Multi-AZ DB cluster option does have standbys you can read from.

</details>

**3. App servers in private subnets download a lot of data from S3 through a NAT gateway, and the bill is high. What is the cheapest fix?**

- A. A second NAT gateway
- B. An S3 gateway endpoint
- C. An S3 interface endpoint
- D. Public IP addresses for every server

<details><summary>Answer</summary>

**B. An S3 gateway endpoint**

A gateway endpoint gives the servers a private route to S3 at no extra charge, so that traffic no longer goes through the NAT gateway.

</details>
