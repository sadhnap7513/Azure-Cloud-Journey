# Data centres, regions and availability zones

> **Status:** 🔄 In progress (video section watched, my own takeaways still to add)
> **Source:** [AZ-900 Azure Fundamentals Full Course](https://www.youtube.com/watch?v=-pX5PjIYTJs&t=2040s) by Tech Tutorials with Piyush, 34:00 to 37:00
> **Notes added:** 2026-12-24, drafted with Claude's help from the video

## Concept

Azure runs in physical data centres around the world, grouped into availability zones and regions.

## Simple explanation

A data centre is a building full of servers. A zone is one or more of these buildings, and a region is an area containing them.

## Important points

| Term | Meaning |
| --- | --- |
| **Data centre** | A building with servers, power, cooling and networking |
| **Availability zone** | One or more data centres with independent power, cooling and networking |
| **Region** | A geographic area containing data centres, such as East US |
| **Region pair** | Two regions linked by Azure, used by some services for replication |

- Not every region has availability zones.
- Not every region has a pair.
- Using several zones protects against a zone failure. Using several regions helps protect against a regional failure.

> **Differs from the video:** the video says services automatically fail over to the paired region. Microsoft says that using a paired region does not provide automatic failover by itself. You need to plan for it.

## Real-world applications

- Placing an application close to its users
- Running VMs in different zones so one outage does not stop the app

## What I learned

_[To be written in my own words.]_

## References

- [Course video, from 34:00](https://www.youtube.com/watch?v=-pX5PjIYTJs&t=2040s)
- [Availability zones overview](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
- [Region pairs and nonpaired regions](https://learn.microsoft.com/en-us/azure/reliability/regions-paired)
