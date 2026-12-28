# AWS Auto Scaling notes for SAA-C03

An Auto Scaling group keeps the right number of instances running. The exam tests how you tell it what "right" means.

- Watch: [Episode 6, Auto Scaling groups explained](https://youtu.be/3IkNkLEX-eE)
- Read on the website: [balupillai.com/aws/auto-scaling](https://balupillai.com/aws/auto-scaling/)

## The parts of a group

- A **launch template** says what to launch. Launch configurations are the older version, so choose templates.
- **Minimum, desired and maximum** set the limits. Desired always sits between the other two.
- **Subnets in several zones** spread the instances, so one zone failing doesn't take everything down.
- **Health checks** decide when an instance needs replacing.

Auto Scaling itself is free. You pay for what it launches.

## Pick the scaling policy

| If the question says | Think |
| --- | --- |
| Keep average CPU at 50%, or simply scale with demand | Target tracking, the usual first choice |
| React more strongly when load jumps further | Step scaling |
| Busy at known times | Scheduled scaling |
| A repeating pattern you want forecast for you | Predictive scaling |
| One alarm, one action, then wait | Simple scaling, the older option |

## Health checks

| Check | Notices |
| --- | --- |
| EC2 status checks, the default | The instance or its hardware has failed |
| Load balancer health checks | The application has stopped responding |

The **grace period** gives a new instance time to start before failed checks count. If it's too short, healthy instances are replaced before they're ready.

## Lifecycle hooks

- A hook pauses an instance as it launches or terminates, so you can do something first.
- Typical uses are installing software at launch, or saving logs before shutdown.
- The pause ends when your script says it's finished, or when the timeout is reached.

## Designing a web tier that copes

- At least two instances, in different Availability Zones.
- A load balancer in front, with its health checks turned on in the group.
- A custom machine image with the application already installed, so new instances start faster.
- Target tracking for everyday changes, plus scheduled scaling for busy times you know about.

## Practice questions

**1. New instances in an Auto Scaling group are terminated and replaced again and again. The application takes four minutes to start. What is the most likely cause?**

- A. The maximum capacity is too low
- B. The health check grace period is too short
- C. The launch template has two versions
- D. Scheduled scaling is turned off

<details><summary>Answer</summary>

**B. The health check grace period is too short**

The checks fail while the application is still starting, so the group replaces the instance. Set the grace period longer than the start-up time.

</details>

**2. A team must copy log files off each instance before Auto Scaling terminates it. What should they use?**

- A. A longer cooldown
- B. Detailed monitoring
- C. A lifecycle hook on termination
- D. A larger EBS volume

<details><summary>Answer</summary>

**C. A lifecycle hook on termination**

A termination hook pauses the instance so the logs can be copied. The script then tells Auto Scaling to carry on.

</details>

**3. A group has a minimum of 2, a maximum of 6 and is running 6 instances. CPU is at 90% and target tracking is on, but nothing launches. Why?**

- A. The group is already at its maximum
- B. Target tracking only scales in
- C. The minimum is too low
- D. The health checks are failing

<details><summary>Answer</summary>

**A. The group is already at its maximum**

A scaling policy can't go past the maximum. Raise it, or use larger instances if there's a reason to keep the number small.

</details>

**4. Staff log in at 9:00 every weekday. A scheduled action adds instances at 9:00, but the first few minutes are still slow. What is the simplest fix?**

- A. Turn off scheduled scaling
- B. Lower the maximum capacity
- C. Run the scheduled action earlier
- D. Use one large instance

<details><summary>Answer</summary>

**C. Run the scheduled action earlier**

New instances need a few minutes to start and pass their checks. Scale out before the rush, for example at 8:45.

</details>
