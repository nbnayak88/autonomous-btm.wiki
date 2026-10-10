The **SAP LeanIX meta model** provides the structural foundation for documenting, analyzing, and transforming an organization's enterprise architecture (EA). It defines what types of information are captured, how they are connected, and how business and IT are linked in a consistent, standardized way.

Here's a detailed discussion of the SAP LeanIX Model:

### Purpose and Value of the Meta Model
SAP LeanIX comes with a predefined meta model that reflects best practices derived from working with many customers. This approach enables **fast time to value** and supports consistent modeling, reporting, and use case execution across the organization. While the meta model is fully configurable, SAP LeanIX follows a prescriptive approach, strongly recommending the adoption of the out-of-the-box meta model, especially for organizations new to EA, to ensure compatibility with supported reports and use cases and to avoid unnecessary complexity.

The meta model is central to Enterprise Architecture Management (EAM), helping organizations understand how business and IT are connected by documenting the IT landscape, designing target architectures, guiding architectural changes, and establishing governance.

### Fundamental Concepts
The SAP LeanIX meta model is built around three fundamental concepts:
*   **Fact sheet types**: These represent the key architectural elements and are the fundamental building blocks of the meta model. Each architectural object is documented as a fact sheet, having relations, attributes, subscriptions, tags, and access defined.
*   **Relations**: These define how fact sheets are connected, describing dependencies and support structures across business and IT.
*   **Layers**: These structure the enterprise architecture into logical domains, helping users understand and communicate how strategy, business, applications, and technology are connected.

### Layers of the Meta Model
The meta model is organized into four conceptual layers, each including three fact sheet types:
1.  **Strategy & transformation**: This layer spans across all other layers, connecting business goals with architectural change. It enables modeling why changes happen, what initiatives drive them, and their impact on business, applications, and technology.
2.  **Business architecture**: This layer describes "what" the business does and how it is structured.
3.  **Application & data architecture**: This layer connects business needs to IT solutions. **Applications are the central linking element** in SAP LeanIX, connecting business capabilities to underlying technologies and are key to most analyses and reports.
4.  **Technical architecture**: This layer represents how applications are technically implemented and operated, supporting risk management, technology lifecycle planning, and cost transparency.

### Key Fact Sheet Types
Fact sheets are the main containers for objects in SAP LeanIX, capturing and storing essential information in a single-page format. Some of the key fact sheet types include:
*   **Applications**: Software systems that process business data, serving as the central component connecting business and IT aspects. Subtypes can include business applications, microservices, and AI agents.
*   **Business Capabilities**: Stable building blocks defining "what" an organization does, providing a common language between business and IT stakeholders.
*   **Organizations**: Represent hierarchical business architecture, detailing departments and teams who use applications. Subtypes include business unit, customer, region, legal entity, and team.
*   **IT Components**: The technology (software/hardware) or services that applications depend on, providing insights for obsolescence risk management and operating cost analysis. Subtypes include hardware, IaaS, PaaS, SaaS, service, software, and AI Model. It is recommended to introduce IT components at a later, advanced stage, after establishing core application inventory.
*   **Platforms**: Strategic groupings of business capabilities, applications, and technologies that provide common, reusable functionalities. They are not end-user tools but a strategic language for C-level discussions on IT evolution.
*   **Initiatives**: Represent planned projects or programs that impact EA and contribute to specific goals. Subtypes include idea, program, project, and epic.
*   **Objectives**: Capture the goals an organization aims to achieve, driving initiatives to improve capabilities and transform the IT landscape.
*   **Data Objects**: Provide an overview of general data processed and exchanged by applications.
*   **Interfaces**: Connections between applications illustrating data exchange.
*   **Providers**: Companies or entities supplying IT solutions, services, or technologies.
*   **Tech Categories**: Used to group IT components into different categories of technology.

### Fact Sheet Components
Each fact sheet provides a comprehensive view through:
*   **Header**: Name, type, tags, and description.
*   **Body**: Structured sections containing detailed information like lifecycle, criticality, and dependencies.
*   **Attributes**: Characteristics providing additional information. These vary by fact sheet type but often include:
    *   **Lifecycle information**: Tracks the stage of an application (e.g., plan, active, phase out, end of life), crucial for roadmapping and obsolescence risk.
    *   **Criticality and Fit**: For applications, this includes Business Criticality,70]:
    *   **Lifecycle information**: Tracks the stage of an application (e.g., plan, active, phase out, end of life), crucial for roadmapping and obsolescence risk.
    *   **Criticality and Fit**: For applications, this includes Business Criticality, Functional Fit, and Technical Fit, used for assessment and rationalization.
*   **Completeness Score**: Indicates missing information, with sections contributing to an overall percentage.
*   **Quality Seal**: Helps track completeness and improve data reliability, configurable to "draft," "approved," or "broken" states. It ensures owners review and approve data.
*   **Subscription Roles**: Define responsibility and accountability for maintaining fact sheet data (e.g., responsible, accountable, observer).
*   **Tags**: A lightweight way to classify and connect fact sheets, requiring no configuration, and appearing prominently for easy filtering and clustering.

### Relations and Dependencies
Relations are crucial for transforming the inventory from a flat list into a meaningful architectural landscape by showing dependencies. There are four distinct types:
1.  **Explicit Relations**: Specific, named relationships between two different fact sheet types (e.g., applications and IT components). These are recommended due to their strong integration with filtering and reporting capabilities.
2.  **Parent/Child (Hierarchical) Relations**: Create structured hierarchies within a single fact sheet type, such as business capability maps or organizational structures. These are used in reports for clustering and aggregation.
3.  **Generic (Requires/Required by) Relations**: Versatile relations that can connect any type of fact sheets, showing logical or technical dependencies. While powerful, caution is advised, prioritizing explicit relations first.
4.  **Transitive Relations**: Indirect connections between fact sheets, visible through the relations explorer, facilitating hierarchical filtering, comprehensive reporting, and discovery of hidden dependencies.

The **relations explorer** provides a powerful way to visualize these dependencies, allowing users to quickly grasp the context of a fact sheet and explore its connections.

### Modeling Guidelines and Best Practices
To build a consistent, maintainable, and insight-driven EA model, SAP LeanIX recommends general modeling guidelines:
*   **Think backward**: Define goals and desired reports first to guide what you model.
*   **Use elements wisely**: Prefer default elements and only add new subtypes, tags, or custom fields when necessary to avoid unnecessary maintenance.
*   **Follow established standards**: Leverage existing documentation and best practices.
*   **Document all changes**: Ensure transparency and consistency across stakeholders.
*   **Start simple**: Begin with critical relations and build progressively. For instance, for an initial application portfolio assessment, focus on applications, business capabilities, and organizations.
*   **Maintain consistency**: Establish naming conventions and relation patterns.
*   **Leverage completeness scores**: Use these indicators to identify fact sheets with missing data.
*   **Assign ownership**: Define application owners and add them as subscribers for accountability.
*   **AI-powered recommendations** assist in filling fact sheet descriptions and suggesting business capability relations for applications based on semantic comparison.

Ultimately, the comprehensive approach to the SAP LeanIX Model, from defining fact sheets and their relations to diverse population methods and rigorous data governance, creates an **interconnected view of the IT landscape**, enabling better decision-making, impact analysis, and strategic planning. This foundation is crucial for various use cases and the ability to generate meaningful reports and diagrams.