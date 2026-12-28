# Amazon EC2 notes for SAA-C03

EC2 questions usually give you a workload and ask for the best fit. Learn the clue words and most of them get much easier.

- Watch: [Episode 1, EC2 deep dive](https://youtu.be/IWpiZAYPIRc)
- Watch: [Episode 2, 12 EC2 exam traps](https://youtu.be/P85_8zFV1vw)
- Read on the website: [balupillai.com/aws/ec2](https://balupillai.com/aws/ec2/)

## Pick the instance family

| If the question says | Think |
| --- | --- |
| Balanced, or you don't know the workload | M, general purpose |
| Mostly quiet with short bursts | T, burstable |
| CPU-heavy, batch, high performance computing | C, compute optimised |
| In-memory cache or very large datasets | R or X, memory optimised |
| High random I/O on local storage, NoSQL | I, storage optimised |
| Machine learning training or graphics | P or G, with GPUs |

## Pick how to pay

| If the question says | Think |
| --- | --- |
| Short term, unpredictable, can't be interrupted | On-Demand |
| Steady, runs all day for a year or more | Reserved Instances or Savings Plans, up to 72% off |
| Can be interrupted, lowest cost | Spot, up to 90% off with a two-minute warning |
| Licences tied to sockets or cores | Dedicated Hosts |
| Capacity must be there in one Availability Zone | On-Demand Capacity Reservation, which gives no discount by itself |

## Stop, reboot or terminate

|  | Reboot | Stop, then start | Terminate |
| --- | --- | --- | --- |
| Auto-assigned public IP | Kept | Changes | Gone |
| Private IP and Elastic IP | Kept | Kept | Elastic IP stays in your account |
| Instance store data | Kept | Lost | Lost |
| EBS root volume | Kept | Kept | Deleted by default |

## Pick the storage

- **gp3** is the sensible default for most volumes, including boot volumes.
- **io2 Block Express** is for critical databases that need the highest IOPS and steady, very low latency.
- **st1** suits large sequential reads, such as logs. **sc1** is the cheapest, for data you rarely touch. Neither can be a boot volume.
- **Instance store** is very fast but temporary, so only use it for data you can afford to lose.
- An EBS volume lives in one Availability Zone. To move it, take a snapshot and create a new volume.

## Pick the placement group

- **Cluster** keeps instances close together for the lowest latency.
- **Spread** puts each instance on separate hardware, with up to 7 running instances per Availability Zone.
- **Partition** separates groups of instances, for large distributed systems such as Hadoop or Cassandra.

## What has changed since the episode

- **gp3 volumes now go up to 80,000 IOPS.** Episodes 1 and 2 use the old 16,000 limit, so "more than 16,000 IOPS" no longer means io2 on its own. Older practice questions may still use it. Look for other clues, such as sub-millisecond latency or higher durability.
- **You pay for a Capacity Reservation even when it's empty.** Episode 2 says you only pay once you launch. In fact AWS bills reserved capacity at the On-Demand rate until you cancel it.
- **Every public IPv4 address is now charged for,** whether it's in use or idle. It used to be only idle Elastic IPs.
- **T3 instances start in unlimited mode by default.** They can keep bursting for an extra charge. Dropping back to baseline when credits run out happens in standard mode.

## Practice questions

**1. A company resizes thousands of images every night. The job can be stopped and restarted at any point. Which option costs the least?**

- A. On-Demand Instances
- B. Spot Instances
- C. Reserved Instances
- D. Dedicated Hosts

<details><summary>Answer</summary>

**B. Spot Instances**

The job can be interrupted, so Spot is the cheapest fit. Reserved Instances suit steady use, and this only runs at night.

</details>

**2. An administrator stops an instance on Friday and starts it again on Monday. It has no Elastic IP. What will have changed?**

- A. The instance ID
- B. The private IP address
- C. The public IP address
- D. The data on its EBS root volume

<details><summary>Answer</summary>

**C. The public IP address**

An auto-assigned public IP is released when the instance stops, and a new one is given at start. Use an Elastic IP if the address must stay the same.

</details>

**3. A company wants to bring its own database licences, which are priced per physical core. What should it use?**

- A. Dedicated Instances
- B. Dedicated Hosts
- C. A cluster placement group
- D. Compute Savings Plans

<details><summary>Answer</summary>

**B. Dedicated Hosts**

Dedicated Hosts let you see the physical sockets and cores, which per-core licences need. Dedicated Instances give you isolated hardware without that view.

</details>

**4. An operations team wants to see memory use for its EC2 instances in CloudWatch, but the metric isn't there. What should they do?**

- A. Turn on detailed monitoring
- B. Install the CloudWatch agent
- C. Use a larger instance type
- D. Turn on termination protection

<details><summary>Answer</summary>

**B. Install the CloudWatch agent**

Memory use isn't a default EC2 metric. The CloudWatch agent collects it from inside the operating system. Detailed monitoring only sends the default metrics more often.

</details>
