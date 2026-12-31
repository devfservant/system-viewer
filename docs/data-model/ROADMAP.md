
# Post-MVP Ideas

This document lists potential evolutions identified during the initial data model design.

These items are ideas for future consideration, not commitments or requirements for the initial MVP.

## 1. Collaboration and User Experience

- Collaborative editing
- Change history
- Undo/redo

## 2. Multi-tenancy

- Multi-tenant support
- Data isolation between tenants (e.g.: using [Row Level Security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html))

## 3. Deployment Management

- Support for multiple deployment environments
- Support for regions, clusters and additional deployment instances
- Ability to represent the actual technologies used by individual deployments
- Comparison between the target technology stack and the operational reality

## 4. User configuration

- Preferences (e.g.: filtered views)
- Roles (reader, contributor, admin)

## 5. Future Considerations

These ideas may evolve as SystemViewer's functional scope and architectural needs become clearer.

Their implementation should be preceded by an assessment of their impact on the existing data model and architectural decisions.
