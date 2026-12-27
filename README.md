# SystemViewer

Understand your Information System. Explore its dependencies. Anticipate its failures.  
SystemViewer is an open-source application designed to model, explore and understand complex Information Systems.

It provides a unified view of an organization's Information System, connecting capabilities, service components, technologies, organizational ownership and operational health.  
Its purpose is to **make complex IT landscapes easier to understand, maintain and evolve**.

## Why SystemViewer?

In large organizations, understanding an Information System is challenging.

Understanding how everything fits together requires answering questions such as:
- What capabilities does our Information System provide?
- Which application components implement these capabilities?
- What are the direct and indirect dependencies of a given component?
- Which capabilities would be impacted if a component became unavailable?
- Who owns/sponsors/operates each component?
- Which technologies are used, and when will they reach End of Life?
- What is the current operational health of our components?
- How can we anticipate the impact of a technology or infrastructure failure?

SystemViewer aims to bring these answers together through a structured, interconnected and visual representation of the Information System.

## Features

SystemViewer is being developed incrementally, starting with a local-first MVP.

### Back-office — System modeling

- [ ] Import an Information System model
- [ ] Create, update and delete capabilities
- [ ] Create, update and delete service components
- [ ] Organize components and capabilities hierarchically
- [ ] Create and manage dependencies between system nodes
- [ ] Support multi-level dependency relationships
- [ ] Manage organizations and ownership information
- [ ] Manage labels and classifications
- [ ] Associate technologies with service components
- [ ] Automatically retrieve technology End-of-Life information (e.g.: from https://endoflife.date)
- [ ] Integrate observability plugins to retrieve component health information (e.g.: from Application Insights)
- [ ] Integrate source-code repositories to retrieve projects information (e.g.: from GitLab)

### Front-office — System exploration

- [ ] Export an Information System model
- [ ] Visualize the dependency graph
- [ ] Navigate direct and transitive dependencies
- [ ] Focus on selected elements
- [ ] Include or exclude elements from a visualization
- [ ] Filter views using labels and architectural attributes
- [ ] Visualize upcoming technology End-of-Life dates
- [ ] Visualize component and capability health statuses
- [ ] Simulate a service component becoming unhealthy
- [ ] Identify all capabilities impacted by a component outage

### Future directions

Potential future extensions include:

- [ ] Additional architecture viewpoints
- [ ] Infrastructure topology visualization
- [ ] More observability integrations
- [ ] Historical health and availability tracking
- [ ] Change impact analysis
- [ ] Advanced architecture analytics

## Technology stack

SystemViewer is designed as a containerizable monorepo.

| Layer                         | Technology | Purpose |
| ----------------------------- | ------- | --------------------- |
| Frontend                      | Angular | Application interface |
| Graph visualization           | D3.js | Interactive dependency graphs |
| Testing E2E                   | Playwright | Non-regression tests |
| Backend                       | Python | Application services and business logic |
| Python tooling                | uv | Dependency and project management |
| Python type checker           | ty | Static type checking |
| Data validation               | Pydantic | Domain and API data validation |
| Database                      | PostgreSQL | Persistent storage |
| Identity & Access Management  | Keycloak | Authentication and authorization |
| Containerization              | Docker | Local deployment and portability |

## Development tooling

The project embraces modern development practices and AI-assisted engineering.

- Specifications-Driven Development (SDD)
- Incremental specification and implementation
- AI-assisted code generation
- Trunk-Based Development
- Strict typing and automated validation
- Official Angular MCP tooling for frontend development assistance

The goal is to maintain a codebase where specifications drive implementation, rather than relying exclusively on manually maintained documentation.

## Architecture Principles

The project follows a few key principles:

1. **A single source of truth**  
   All architecture views are derived from a shared domain model
2. **Explicit relationships**  
   Dependencies, ownership and hierarchical relationships are first-class domain concepts
3. **Separation of concerns**  
   Capabilities, service components, technologies and organizations remain distinct entities
4. **Extensibility**  
   Observability integrations and external data providers should be implemented through modular plugins or adapters
5. **Data portability**  
    The Information System model should be importable and exportable through documented formats
6. **Local-first**  
    The initial version is designed to run locally through a containerized environment, without requiring an enterprise infrastructure

## Getting Started

SystemViewer is currently in its early development stage.

Installation and local deployment instructions will be provided as the initial application architecture and containerization are implemented.

The intended deployment model is a containerized environment including:

- Angular frontend
- Python backend
- PostgreSQL database
- Keycloak identity provider

## Development Approach

SystemViewer is developed incrementally using Specifications-Driven Development.

The intended development workflow is:

1. Define and refine the product requirements
2. Write or update the corresponding technical specifications
3. Generate and implement the code using AI-assisted development
4. Validate the implementation through automated tests and static analysis
5. Integrate changes continuously into the main branch

The main branch is intended to remain the single integration branch, following Trunk-Based Development principles.

## Contributing

This repository does not accept pull requests (only issues).

## License

SystemViewer is licensed under [the PolyForm Internal Use License 1.0.0](https://polyformproject.org/licenses/internal-use/1.0.0).  
Commercial redistribution and external commercial use are not permitted.

See [LICENSE](LICENSE) for details.
