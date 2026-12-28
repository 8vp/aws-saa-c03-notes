# AWS load balancer notes for SAA-C03

Most load balancer questions come down to one choice: ALB or NLB. After that, it's a few settings and their defaults.

- Watch: [Episode 5, Elastic Load Balancing explained](https://youtu.be/M1t_YQEs0NU)
- Read on the website: [balupillai.com/aws/load-balancers](https://balupillai.com/aws/load-balancers/)

## Pick the load balancer

| If the question says | Think |
| --- | --- |
| HTTP or HTTPS, microservices, routing by path or host name | Application Load Balancer (ALB) |
| TCP or UDP, static IP, millions of requests, very low latency | Network Load Balancer (NLB) |
| Third-party firewalls or intrusion detection appliances | Gateway Load Balancer (GWLB) |
| An old application that already uses one | Classic Load Balancer, and plan to move off it |

## ALB and NLB side by side

|  | ALB | NLB |
| --- | --- | --- |
| Works at | Layer 7, HTTP and HTTPS | Layer 4, TCP, UDP and TLS |
| Static IP per zone | No | Yes, and you can use Elastic IPs |
| Finding the client IP | X-Forwarded-For header | Kept by default for instance targets |
| Lambda as a target | Yes | No |
| Many certificates (SNI) | Yes | Yes |

## Cross-zone load balancing

| Type | Default | Data charge between zones |
| --- | --- | --- |
| ALB | On | No |
| NLB and GWLB | Off | Yes, if you turn it on |

If an NLB sends uneven traffic to targets in different zones, check this setting first.

## Health checks

- The load balancer only sends traffic to targets that pass.
- Check a page that tests the application, not one that always says OK.
- By default, an Auto Scaling group only notices when the instance itself fails. Turn on load balancer health checks so it also replaces instances where the application has crashed.

## Settings worth knowing

- **Deregistration delay**, also called connection draining, lets requests finish before a target is removed. The default is 300 seconds.
- **Sticky sessions** keep a user on one target, but can overload it. Storing sessions in ElastiCache or DynamoDB is usually the better answer.
- **TLS certificates** from AWS Certificate Manager can go on the load balancer. If traffic must be encrypted all the way, use HTTPS to the targets as well.

## Practice questions

**1. A customer's firewall only allows traffic to a fixed list of IP addresses. Which load balancer fits?**

- A. Application Load Balancer
- B. Network Load Balancer
- C. Gateway Load Balancer
- D. Classic Load Balancer

<details><summary>Answer</summary>

**B. Network Load Balancer**

An NLB has a static IP address in each Availability Zone, and you can assign Elastic IPs. The addresses of an ALB can change.

</details>

**2. A web application behind an ALB records the same few private IP addresses for every visitor. How can it record the real ones?**

- A. Turn on cross-zone load balancing
- B. Read the X-Forwarded-For header
- C. Turn on sticky sessions
- D. Give each instance an Elastic IP

<details><summary>Answer</summary>

**B. Read the X-Forwarded-For header**

The application is seeing the load balancer's own addresses. The ALB passes the visitor's address in the X-Forwarded-For header.

</details>

**3. Instances in an Auto Scaling group are running, but the application on some of them has crashed. They aren't being replaced. What should change?**

- A. Use load balancer health checks in the Auto Scaling group
- B. Turn on detailed monitoring
- C. Raise the maximum group size
- D. Use larger instances

<details><summary>Answer</summary>

**A. Use load balancer health checks in the Auto Scaling group**

EC2 status checks still pass because the instances are running. Load balancer health checks test the application, so the group can replace the broken ones.

</details>

**4. Some users get errors whenever an Auto Scaling group removes instances. Their requests take about two minutes. What is the most likely cause?**

- A. The deregistration delay is too short
- B. Cross-zone load balancing is on
- C. The certificate has expired
- D. The health check interval is too long

<details><summary>Answer</summary>

**A. The deregistration delay is too short**

Requests are being cut off as instances leave. Set the deregistration delay longer than the slowest normal request, so here well over two minutes.

</details>
