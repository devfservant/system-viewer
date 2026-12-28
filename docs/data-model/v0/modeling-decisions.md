
# Data Model — Modeling Decisions

## Disclaimer

This document defines the intentional modeling decisions governing the SystemViewer data model.

These decisions are part of the architectural design and MUST be respected by all contributors and AI agents.  
They MUST NOT be changed, bypassed or reinterpreted implicitly.  
Any proposed modification to these decisions must be explicitly discussed and validated before implementation.

The purpose of this document is to explain the reasoning and intended semantics behind the data model, complementing the structural definitions and technical constraints expressed in the DBML schema.

## 1. Capability Implementation and Dependencies

Capabilities represent the primary functional building blocks of the architecture.

A capability belongs to exactly one system node (generally a service component).

A capability's implementation is modeled through dependencies representing the consumption of services or functionalities provided by other system nodes, in addition to the availability of the system node to which the capability belongs.

Two levels of dependency granularity are supported:

- **Capability-to-capability dependencies (preferred)**: express functional dependencies between capabilities. This is the preferred approach as it provides a meaningful functional view of the architecture
- **Capability-to-higher-level-system-node dependencies (more flexible alternative)**: express dependencies on any system node whose `kind.sort_order` is higher than that of a capability. This allows dependencies on service components, service component groups or other higher-level system nodes when appropriate

Capability-to-capability dependencies should be preferred whenever possible, but dependencies on higher-level system nodes remain valid and intentional.

Dependencies must not be interpreted as exclusively technical relationships.  
Their semantics remain consistent regardless of the type of system node involved.

## 2. Dependency Duplicates

Multiple dependencies between the same pair of system nodes are allowed.

This is intentional: two nodes may have several distinct interactions, potentially using different protocols or natures.

Consequently, no uniqueness constraint should be applied to the combination of `dependent_node_id` and `provider_node_id`.

## 3. Deployment — Logical Identity vs Deployed Occurrence

A `service_component` represents its logical architectural identity.

A `deployment` represents a deployed occurrence of that component.

A service component can have multiple deployments.

For the initial MVP, Production is the only represented deployment.  
The model can later be extended to support multiple environments, regions, clusters and deployment instances.

The `service_component_id` references `service_component_details` rather than `system_node` directly.  
This ensures that only service components can have deployments.

A service component can have at most one deployment per deployment instance,  
as enforced by the unique constraint on `(service_component_id, instance)`.

## 4. Service Component Technologies — Target State

`service_component_technology` represents the target technology stack of a service component,  
rather than the technologies actually used from an operational or deployment perspective.

It describes the technologies the component is intended or expected to use, independently of its actual deployed configuration.

This distinction is intentional for the initial MVP.

The model may later be extended to represent the technologies actually used by individual deployments, allowing comparison between the target architecture and the operational reality.

This modeling decision can be revisited as deployment management capabilities evolve.
