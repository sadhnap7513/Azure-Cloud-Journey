# Azure Virtual Machines

> **Status:** 🔄 In progress (watched up to 40:00; this section continues to 44:00. I have not created a VM yet)
> **Source:** [AZ-900 Azure Fundamentals Full Course](https://www.youtube.com/watch?v=-pX5PjIYTJs&t=2220s) by Tech Tutorials with Piyush, 37:00 to 40:00
> **Notes added:** 2026-12-24, drafted with Claude's help from the video

## Concept

An Azure Virtual Machine (VM) is a computer that runs in Azure. It is an IaaS service, so you manage its operating system.

## Simple explanation

It is like renting a computer in Microsoft's data centre and connecting to it over the internet.

## Important points

Settings covered so far when creating a VM in the portal:

| Setting | What it decides |
| --- | --- |
| Subscription and resource group | Where the VM is billed and organised |
| Name and region | What it is called and where it runs |
| Availability options | How well it handles failures |
| Image | Operating system, such as Ubuntu or Windows |
| Size | CPU and memory, which affect the price |
| Authentication | SSH key or password |
| Inbound ports | Which connections are allowed in, such as port 22 for SSH |
| OS disk | Storage type, such as Standard SSD or Premium SSD |

- Keep private SSH keys secret, and never upload them to GitHub.
- Avoid leaving port 22 open to the whole internet.

## Real-world applications

- Running software that needs full operating system control
- Creating temporary test machines

## What I learned

_[To be written in my own words.]_

## References

- [Course video, from 37:00](https://www.youtube.com/watch?v=-pX5PjIYTJs&t=2220s)
- [Virtual machines in Azure](https://learn.microsoft.com/en-us/azure/virtual-machines/overview)
