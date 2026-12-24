# Azure resource hierarchy

> **Status:** 🔄 In progress (video section watched, my own takeaways still to add)
> **Source:** [AZ-900 Azure Fundamentals Full Course](https://www.youtube.com/watch?v=-pX5PjIYTJs&t=1560s) by Tech Tutorials with Piyush, 26:00 to 30:00
> **Notes added:** 2026-12-24, drafted with Claude's help from the video

## Concept

Azure organises everything in levels, so access and rules can be applied to many resources at once.

## Simple explanation

It works like nested folders. Rules set on an outer folder also apply to everything inside it.

## Important points

```mermaid
flowchart TD
    A[Root management group] --> B[Management groups]
    B --> C[Subscriptions]
    C --> D[Resource groups]
    D --> E[Resources]
```

| Level | Purpose |
| --- | --- |
| **Management group** | Organises subscriptions (creating extra ones is optional) |
| **Subscription** | Separates billing and access, for example by department |
| **Resource group** | Holds related resources, for example one environment |
| **Resource** | A single service, such as a VM or database |

- A resource can belong to only one resource group at a time.
- Permissions and policies are inherited from top to bottom.
- Deleting a resource group deletes everything in it.

> **Differs from the video:** the video says a permission added at a lower level overrides a deny from above. In Azure RBAC, role assignments add together, and a deny assignment blocks access even if a role allows it.

## Real-world applications

- Separate subscriptions for Sales and IT
- Separate resource groups for development and production

## What I learned

_[To be written in my own words.]_

## References

- [Course video, from 26:00](https://www.youtube.com/watch?v=-pX5PjIYTJs&t=1560s)
- [Azure Resource Manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Management groups overview](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
