# IslandLinks

IslandLinks groups software by where it runs. A component's language is a build detail; its repo boundary follows what builds, deploys, and ships together.

## Architecture roles

| Role | Purpose in the repository map |
| --- | --- |
| Core | Core server components |
| Peer | Handheld, mobile, and web clients |
| UltraPeer | UltraPeer clients and servers |
| Provider | Provider server components |
| Integrator | Integration clients, services, and supporting data |
| Vendor | Vendor-operated server and client components |

Use `islandlinks-<role>-<project>` for an independently shipped component. When several roles use the same build, keep one source repository and document the roles it serves. Keep distinct implementations or releases separate until their differences are understood.

This umbrella is the index for component repositories. Add an entry only when its destination repository and default branch are verified. Each component should document its build and deployment requirements. Private repositories and unreleased work are not published here.

## Existing source

The existing folders are retained while components are inventoried and migrated. No source has been moved by this documentation change.
