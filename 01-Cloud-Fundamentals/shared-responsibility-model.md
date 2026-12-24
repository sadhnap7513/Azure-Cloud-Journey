# Shared responsibility model

> **Status:** 🔄 In progress (video section watched, my own takeaways still to add)
> **Source:** [AZ-900 Azure Fundamentals Full Course](https://www.youtube.com/watch?v=-pX5PjIYTJs&t=600s) by Tech Tutorials with Piyush, 10:00 to 14:00
> **Notes added:** 2026-12-24, drafted with Claude's help from the video

## Concept

An understanding of which security and management tasks belong to Microsoft, which belong to the customer, and which are shared.

## Simple explanation

The more managed the service is, the more Microsoft looks after. You always stay responsible for your data, devices and accounts.

## Important points

| Responsibility | On-premises | IaaS | PaaS | SaaS |
| --- | --- | --- | --- | --- |
| Data, devices and accounts | Customer | Customer | Customer | Customer |
| Identity and directory | Customer | Customer | Shared | Shared |
| Applications | Customer | Customer | Shared | Shared |
| Network controls | Customer | Customer | Shared | Microsoft |
| Operating system | Customer | Customer | Microsoft | Microsoft |
| Physical hosts, network and data centre | Customer | Microsoft | Microsoft | Microsoft |

- The main difference between IaaS and PaaS is who manages the operating system.
- In SaaS, Microsoft runs the application, but you still control its settings and who has access.

## Real-world applications

- On an Azure VM, installing operating system updates is your job.
- In Microsoft 365, Microsoft runs the service, but you decide who can sign in.

## What I learned

_[To be written in my own words.]_

## References

- [Course video, from 10:00](https://www.youtube.com/watch?v=-pX5PjIYTJs&t=600s)
- [Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
