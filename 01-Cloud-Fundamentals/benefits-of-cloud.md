# Benefits of cloud: availability and scalability

> **Status:** 🔄 In progress (video section watched, my own takeaways still to add)
> **Source:** [AZ-900 Azure Fundamentals Full Course](https://www.youtube.com/watch?v=-pX5PjIYTJs&t=1080s) by Tech Tutorials with Piyush, 18:00 to 23:00
> **Notes added:** 2026-12-24, drafted with Claude's help from the video

## Concept

Cloud platforms make it easier to keep applications running during failures and to adjust resources as demand changes.

## Simple explanation

If one server fails, another keeps the application working. If more users arrive, you add capacity, then remove it when they leave.

## Important points

- **High availability:** the application stays reachable with very little downtime.
- **Fault tolerance:** the application keeps working even when a component fails.
- **Scalability:** the system can handle more or less demand.
- **Elasticity:** resources are adjusted automatically as demand changes.

| | Vertical scaling | Horizontal scaling |
| --- | --- | --- |
| **How** | Use a bigger or smaller VM | Add or remove VMs |
| **Also called** | Scale up / down | Scale out / in |
| **Downtime** | Usually some | Usually avoided |
| **Best for** | Apps that must run on one machine | Changing traffic |

- A **load balancer** spreads traffic across several VMs.
- **Virtual Machine Scale Sets** can add and remove VMs automatically.

## Real-world applications

- Two VMs behind a load balancer, so one can fail safely
- A copy of the database ready if the main one fails
- A shop adding VMs during a sale and removing them afterwards

## What I learned

_[To be written in my own words.]_

## References

- [Course video, from 18:00](https://www.youtube.com/watch?v=-pX5PjIYTJs&t=1080s)
- [Virtual Machine Scale Sets overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview)
