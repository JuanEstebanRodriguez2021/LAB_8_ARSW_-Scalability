# AWS Scalability Lab 8 - Juan Esteban Rodriguez

## 1. Architecture Diagram

![Arquitectura.png](docs/Arquitectura.png)

---

## 2. Auto Scaling Group

The Auto Scaling Group was configured using a Launch Template based on an Amazon Machine Image (AMI). The group was deployed across two Availability Zones with the following configuration:

- Desired Capacity: 2
- Minimum Capacity: 2
- Maximum Capacity: 3
- Scaling Policy: Target Tracking
- Target Metric: Average CPU Utilization (50%)

![Auto Scaling Group.png](docs/Auto%20Scaling%20Group.png)

---

## 3. Application Load Balancer

An Internet-facing Application Load Balancer was created to distribute incoming HTTP traffic across all healthy EC2 instances. The Load Balancer forwards requests to the Target Group and performs continuous health checks to ensure availability.

![Application load balancer.png](docs/Application%20load%20balancer.png)



---

## 4. Target Group (Healthy Targets)

The Target Group was configured using HTTP on port 80 with the health check endpoint `/health`. Once the Auto Scaling Group launched the instances and the Availability Zones were correctly configured, all targets became healthy.


![Target Groups.png](docs/Target%20Groups.png)

---

## 5. Evidence of Responses from Multiple Instances

The Application Load Balancer successfully distributed incoming requests between multiple EC2 instances. Refreshing the application or executing multiple HTTP requests returned different Instance IDs, demonstrating effective load balancing.


![Instances.png](docs/Instances.png)

---

## 6. Evidence of Auto Scaling

CPU load was generated using `stress-ng`, increasing the average CPU utilization above the configured threshold. The Auto Scaling Group automatically launched an additional EC2 instance to maintain the target CPU utilization.

The desired capacity increased from **2** to **3** instances during the scaling event.

![App.png](docs/App.png)

---

## 7. CloudWatch Metrics

CloudWatch metrics confirmed the behavior of the infrastructure during the experiment.

Observed metrics included:

- CPUUtilization
- RequestCount
- HealthyHostCount
- TargetResponseTime
- GroupDesiredCapacity

These metrics provided visibility into resource utilization, request traffic, and scaling events.

![Cloud Watch 2.png](docs/Cloud%20Watch%202.png)

![Cloud Watch.png](docs/Cloud%20Watch.png)

---

## 8. Failure Simulation and Recovery

One EC2 instance was manually stopped to simulate a failure.

The following behavior was observed:

- The Target Group marked the instance as unhealthy.
- The Application Load Balancer stopped sending traffic to the failed instance.
- The Auto Scaling Group detected the capacity reduction.
- A replacement EC2 instance was automatically launched.
- Service remained available throughout the entire process.

![Healthy.png](docs/Healthy.png)

![Responses.png](docs/Responses.png)

---

# 9. Scalability Analysis

### What component distributes incoming traffic?

The **Application Load Balancer (ALB)** distributes incoming HTTP requests across all healthy EC2 instances registered in the Target Group.

---

### What component decides how many instances should exist?

The **Auto Scaling Group (ASG)** automatically determines how many EC2 instances should be running according to the configured scaling policy.

---

### What metric triggered the scaling policy?

The scaling policy was triggered by **Average CPU Utilization**, with a target value of **50%**.

---

### How many instances existed before the test?

Initially, the Auto Scaling Group maintained **2 running EC2 instances**.

---

### How many instances existed after scaling?

After CPU utilization exceeded the configured threshold, the Auto Scaling Group increased the desired capacity to **3 EC2 instances**.

---

### How long did the scaling process take?

The scaling process took approximately **3–5 minutes**, including CloudWatch metric collection, policy evaluation, and instance launch time.

---

### What are the limitations of using only CPU utilization for scaling?

CPU utilization does not always represent actual application demand. Applications with low CPU usage but high network traffic or long response times may require additional instances even when CPU usage remains low.

---

### Which additional metric could improve scaling decisions?

Useful additional metrics include:

- RequestCountPerTarget
- TargetResponseTime
- NetworkIn
- NetworkOut
- Memory utilization (with CloudWatch Agent)

These metrics provide a more accurate representation of application workload.

---

# 10. High Availability Analysis

### What happened when one EC2 instance was stopped?

The stopped instance became unhealthy and was removed from the Target Group.

---

### Did the Application Load Balancer continue serving requests?

Yes. The Application Load Balancer automatically redirected all incoming traffic to the remaining healthy instance.

---

### Did the Target Group detect the failure?

Yes. The health checks detected the unavailable instance and marked it as unhealthy.

---

### Did the Auto Scaling Group launch a replacement instance?

Yes. The Auto Scaling Group automatically created a new EC2 instance to restore the desired capacity.

---

### What is the difference between hiding a failure and recovering from a failure?

Hiding a failure means users continue accessing the application without noticing the failure because traffic is redirected to healthy instances. Recovering from a failure means automatically replacing failed resources to restore the original system capacity.

---

### Which software quality attribute is demonstrated in this test?

The experiment demonstrates **High Availability**, **Fault Tolerance**, and **Reliability**.

---

# 11. Observability Analysis

| Metric | AWS Service | Before Load | During Load | After Load | Interpretation |
|---------|------------|-------------|-------------|------------|----------------|
| CPUUtilization | Amazon EC2 | Low | High | Normal | CPU increased during stress generation and returned to normal afterward. |
| HealthyHostCount | Application Load Balancer | 2 | 2–3 | 2 | Healthy instances remained available throughout the experiment. |
| RequestCount | Application Load Balancer | Low | High | Low | HTTP requests increased significantly during the load test. |
| TargetResponseTime | Application Load Balancer | Low | Slightly Higher | Low | Response time increased under load but remained acceptable. |
| GroupDesiredCapacity | Auto Scaling | 2 | 3 | 2 or 3 | Auto Scaling increased capacity to maintain performance. |

---

# 12. Production Improvement Proposal

Although the implemented architecture successfully demonstrates scalability, high availability, and observability, several improvements could make it suitable for production environments.

## Proposed Improvements

- Enable HTTPS using AWS Certificate Manager (ACM).
- Deploy EC2 instances in private subnets.
- Use a NAT Gateway for outbound Internet connectivity.
- Store application data in Amazon RDS Multi-AZ.
- Configure CloudWatch Alarms for CPU utilization, unhealthy hosts, and latency.
- Centralize logs using CloudWatch Logs.
- Implement Blue/Green deployments.
- Scale based on RequestCountPerTarget instead of CPU utilization alone.
- Manage infrastructure using Infrastructure as Code (Terraform or AWS CloudFormation).
- Enable AWS WAF to protect the application against common web attacks.
- Configure Application Load Balancer access logs.
- Use Amazon Route 53 for DNS management and health checks.

## Conclusion

This laboratory demonstrated how Amazon EC2, Auto Scaling Groups, Application Load Balancers, Target Groups, and CloudWatch work together to build a scalable, highly available, and observable cloud architecture.

The infrastructure automatically distributes traffic across healthy instances, scales according to workload demand, replaces failed instances, and provides operational visibility through CloudWatch metrics.

These AWS services together provide a resilient architecture capable of supporting modern cloud-native applications while maintaining performance, reliability, and availability.
