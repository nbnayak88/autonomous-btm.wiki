**Fact Sheet Modeling** in SAP LeanIX is fundamental to establishing a **single source of truth** for an organization's architectural data. It involves creating, populating, and linking "fact sheets," which are the core containers for all architectural information, enabling efficient navigation and access to architectural insights.

### What is a Fact Sheet?
A **fact sheet** is the main container for an object in SAP LeanIX, designed to capture and store essential information about architectural objects in a single-page format. Every fact sheet provides a comprehensive view by storing relevant data and maintaining its dependencies within the IT landscape.

Each fact sheet typically consists of:
*   A **header** at the top, displaying the fact sheet name, type, tags, and description.
*   A **body** containing detailed information structured in sections for easy access, addition, or updating, such as lifecycle and criticality.
*   **Tabs** for subscriptions, comments, recommendations, to-dos, resources, transformations, metrics, surveys, and last update.
*   A **right-side panel** showing integrations, recently used fact sheets, and to-dos.

### Key Components of Fact Sheets

#### 1. Fact Sheet Types
The SAP LeanIX meta model, which provides the structural foundation for documenting and analyzing enterprise architecture, is built around 12 default **fact sheet types**. These types represent key architectural elements and are fundamental building blocks.
The meta model is organized into four conceptual layers: Strategy & transformation, Business architecture, Application & data architecture, and Technical architecture. Each layer includes three fact sheet types, and **Applications** are the central linking element across all layers.

Key fact sheet types include:
*   **Applications**: These are software systems or programs that process business data to support tasks, processes, or business models. They are the central component of the meta model, connecting both business and IT aspects. Subtypes can include business applications, microservices, and AI agents.
*   **Business Capabilities**: These define "what" an organization does, serving as stable building blocks independent of "how" it operates. They provide a common language between business and IT stakeholders.
*   **Organizations**: These represent hierarchical business architecture, detailing departments and teams who use applications, enabling clarity on ownership and usage patterns. Subtypes can include business units, regions, customers, legal entities, and teams.
*   **IT Components**: These represent the technology (software/hardware) or services that applications depend on for development and operations. They provide insights for obsolescence risk management, operating cost analysis, and risk management. Subtypes include hardware, IaaS, PaaS, SaaS, service, software, and AI model.
*   **Other Fact Sheet Types**: SAP LeanIX also includes types like Objectives, Platforms, Initiatives, Business Contexts, Data Objects, Interfaces, Providers, Tech Categories, and Systems, each serving specific purposes and connecting to others through defined relationships.

#### 2. Attributes
**Attributes** are characteristics that provide additional information about elements in the enterprise architecture. They vary by fact sheet type but often include:
*   **Lifecycle Information**: Crucial for tracking the stage of an application (e.g., plan, phase in, active, phase out].

#### 2. Attributes
**Attributes** are characteristics that provide additional information about elements in the enterprise architecture. They vary by fact sheet type but often include:
*   **Lifecycle Information**: Crucial for tracking the stage of an application (e.g., plan, phase in, active, phase out, end of life), enabling roadmap reports and obsolescence risk identification.
*   **Criticality and Fit**: For applications, these include **Business Criticality** (how important an application is for business operations), **Functional Fit** (how well it meets business requirements), and **Technical Fit** (how well it meets technology standards). These are often used for application portfolio assessment and rationalization.
*   **Relation Attributes**: Such as successors and predecessors, which show what items replace others over time, creating visible links for transformation initiatives.

#### 3. Completeness and Quality
*   **Completeness Score**: Indicates how much information is missing in a fact sheet, with each section having its own score contributing to an overall percentage.
*   **Quality Seal**: Helps track completeness and improve data reliability. It can be set to draft, approved, or broken, and requires responsible owners to review and approve data, ensuring integrity.

#### 4. Subscription Roles
**Subscription roles** define responsibility and accountability for maintaining fact sheet data. Users can subscribe as responsible, accountable, or observer, ensuring data ownership and timely updates. This is critical for data quality and for tracking and approving changes.

#### 5. Tags
**Tags** are a lightweight way to classify and connect fact sheets, requiring no configuration, and appearing prominently for easy filtering and clustering. They are ideal for strategic initiatives or cross-functional clustering.

### Modeling Relations and Dependencies
**Relations** are the logical connections between fact sheets that transform the inventory from a flat list into a meaningful architectural landscape. They define dependencies and support structures across business and IT, such as which applications support which business capabilities.

There are four distinct types of relations:
1.  **Explicit Relations**: These are specific, named relationships defined between two different fact sheet types on the meta model, such as connections between applications and IT components. These work exceptionally well with SAP LeanIX's filtering and reporting capabilities.
2.  **Parent/Child (Hierarchical) Relations**: These create structured hierarchies within a single fact sheet type, forming organizational structures like business capability maps (e.g., Level 1 capabilities containing Level 2 children) or regional structures for organizations. These hierarchies are used in reports for clustering and aggregation.
3.  **Generic (Requires/Required by) Relations**: These are versatile relations that can connect any type of fact sheets, showing logical or technical dependencies. While powerful, caution is advised against overuse, prioritizing explicit relations first.
4.  **Transitive Relations**: These are indirect connections between fact sheets, visible through the relations explorer, facilitating hierarchical filtering, comprehensive reporting, and the discovery of hidden dependencies.

The **relations explorer** provides a powerful way to visualize these dependencies, allowing users to quickly grasp the context of a fact sheet and explore its relations and the relations of linked fact sheets.

### Modeling Guidelines and Best Practices
To build a consistent, maintainable, and insight-driven enterprise architecture model, SAP LeanIX recommends general modeling guidelines:
*   **Think backward**: Define goals and desired reports first to guide what you model.
*   **Use elements wisely**: Prefer default SAP LeanIX elements and only add new subtypes, tags, or custom fields when truly necessary to avoid unnecessary maintenance.
*   **Follow established standards**: Leverage existing documentation and best practices.
*   **Document all changes**: Ensure transparency and consistency across stakeholders.
*   **Start simple**: Begin with critical relations and build progressively. For instance, during an initial application portfolio assessment, focus on applications, business capabilities, and organizations.
*   **Maintain consistency**: Establish naming conventions and relation patterns.
*   **Leverage completeness scores**: Use these indicators to identify fact sheets with missing data.
*   **Assign ownership**: Define application owners and add them as subscribers to ensure accountability.
*   For Business Capabilities: Start with limited hierarchy levels (e.g., two levels for quicker adoption), aim for 7-10 top-level capabilities, and ensure they are mutually exclusive.
*   For Organizations: Choose a maximum of two dimensions and use subtypes.
*   For IT Components: It is recommended to focus on IT components at a later, advanced stage, after establishing core application inventory and relationships, unless there is an urgent need for specific information like obsolescence risk management.

### AI-Assisted Features
SAP LeanIX leverages **Generative AI capabilities** to reduce manual documentation effort. This includes:
*   **AI-assisted text features**: To generate content for description fields, rewrite text, create bullet points, summarize content, or explain relations between fact sheets.
*   **AI-powered recommendations**: For fact sheet descriptions and, significantly, for suggesting business capability relations for applications based on semantic comparison of names and descriptions.

### Impact on Analysis and Reporting
Effective fact sheet modeling directly underpins the ability to generate meaningful **Reports and Diagrams**. Reports transform raw fact sheet data into visual insights, helping analyze enterprise architecture, identify risks and redundancies, and communicate findings effectively. Diagrams help visualize complex architectures and data flows, useful for design, analysis, and communication purposes.

### User Roles and Permissions
What a user can do within the SAP LeanIX workspace, including creating and editing fact sheets, depends on their **user roles and permissions**. Common roles include Admin (full administrative rights), Member (can view, create, and modify fact sheets), and Viewer (can view but not edit). For example, during initial learning, users may have Viewer rights in a demo workspace, but enterprise architects often hold the Admin perspective.