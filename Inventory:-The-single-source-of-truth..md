In SAP LeanIX, the **Inventory** is a fundamental component designed for **managing an organization's architectural data**. It is considered the **single source of truth** for all architectural information.

Here's a detailed discussion of Inventory Management within SAP LeanIX:

### What is the Inventory?
The Inventory tab, accessible from the **main navigation bar at the top of the screen**, serves as a central repository for all architectural information. It allows for **efficient navigation and access to architectural insights**.

### Core Components: Fact Sheets
The Inventory stores all architectural information in the form of **fact sheets**. A fact sheet is the main container for an object in SAP LeanIX, designed to **capture and store essential information about architectural objects** in a single-page format.
Common fact sheet types include:
*   **Applications**: Software systems or programs that process business data. They are central to the meta model, connecting business and IT aspects.
*   **Business Capabilities**: Stable building blocks defining "what" an organization does, independent of "how" it operates.
*   **Organizations**: Represent hierarchical business architecture, detailing departments and teams who use applications.
*   **IT Components**: The technology (software/hardware) or services that applications depend on.
*   **Other Fact Sheet Types**: Objectives, Platforms, Initiatives, Business Contexts, Data Objects, Interfaces, Providers, Tech Categories, and Systems.

Each fact sheet provides a **comprehensive view** by storing relevant data about an architectural object and **maintaining its dependencies** within the IT landscape. They include:
*   A **header** with the fact sheet name, type, tags, and description.
*   A **body** containing detailed information such as lifecycle, criticality, and dependencies.
*   **Tabs** for subscriptions, comments, recommendations, to-dos, resources, transformations, metrics, surveys, and last update.
*   A **right-side panel** showing integrations, recently used fact sheets, and to-dos.

### Key Features for Fact Sheet Management
*   **Completeness Score**: Indicates how much information is missing, with sections having their own completeness scores that combine into an overall percentage.
*   **Quality Seal**: Helps track completeness and improve data reliability. It can be set to draft, approved, or broken and requires responsible owners to review and approve data.
*   **Subscription Roles**: Define responsibility and accountability for maintaining fact sheet data. Users can subscribe as responsible, accountable, or observer, ensuring data ownership and timely updates.
*   **Attributes**: Characteristics that provide additional information about elements. They vary by fact sheet type but often include lifecycle, criticality (business, functional, technical fit), and relation attributes like successors and predecessors.
*   **Tags**: A lightweight way to classify and connect fact sheets, requiring no configuration, and appearing prominently for easy filtering and clustering.
*   **Relations**: Logical connections between fact sheets that transform the inventory from a flat list into a meaningful architectural landscape. These include:
    *   **Explicit Relations**: Specific, named relationships between two different fact sheet types, such as applications and IT components.
    *   **Parent/Child Relations**: Create structured hierarchies within a single fact sheet type, forming organizational structures like business capability maps.
    *   **Generic (Requires/Required by) Relations**: Versatile relations connecting any type of fact sheets, often showing logical or technical dependencies.
    *   **Transitive Relations**: Indirect connections visible through the relations explorer, facilitating hierarchical filtering and comprehensive reporting.

### Populating and Maintaining the Inventory
SAP LeanIX offers various methods to **populate and maintain your inventory**, ensuring data quality and reducing manual effort:
*   **Manual Creation**: Creating individual fact sheets directly from the Inventory tab using the "New Fact Sheet" button.
*   **Excel Import/Export**: A recommended method for bulk data entry, allowing users to export a template, populate it, and import it back.
*   **Inline Editing**: Directly editing fact sheet data in the Inventory table view, similar to working in a spreadsheet.
*   **Automated Discovery**:
    *   **SaaS Discovery**: Automatically discovers SaaS applications by integrating with SSO providers (Okta, Microsoft Entra ID) and CASB systems.
    *   **SAP Discovery**: Automatically discovers SAP on-premise and cloud systems, products, and extensions through integration with SAP Cloud ALM, SAP Build, and SAP BTP Cloud Foundry.
    *   **AI Agent Discovery**: Automatically scans and imports AI agents and MCP servers from connected platforms (AWS, Azure, Google Cloud, SAP) into a discovery inbox.
*   **AI-assisted Inventory Builder**: Leverages AI to analyze and import data from documents, diagrams, images, and text files, identifying architectural elements and their relations.
*   **Surveys**: An automated way to collect information from multiple stakeholders at scale, crowdsourcing data collection for aspects like business criticality or functional fit.
*   **Reference Catalog**: Imports standardized reference data, including industry-specific capability maps, TBM taxonomies, and automatically links items to enrich data and build relationships.
*   **Open APIs and Integrations**: Allows data import from external systems using REST, GraphQL, or low-code integration API.

### Data Governance and Quality
Effective Inventory Management emphasizes **data quality and governance**. This includes:
*   **Identifying and assigning fact sheet owners** to ensure accountability for data maintenance.
*   **Configuring data quality controls** such as the quality seal, mandatory attributes (

### Data Governance and Quality
Effective Inventory Management emphasizes **data quality and governance**. This includes:
*   **Identifying and assigning fact sheet owners** to ensure accountability for data maintenance.
*   **Configuring data quality controls** such as the quality seal, mandatory attributes (e.g., name, description, lifecycle, functional fit, business criticality, technical fit), and completion scores.
*   **Onboarding fact sheet owners** and continuously collecting additional data to enrich the inventory.

### User Roles and Permissions
What a user can do within the SAP LeanIX Inventory depends on their **user roles and permissions**. Common roles include:
*   **Admin**: Full permissions, including workspace configuration and user management.
*   **Member**: Can view, create, and modify fact sheets and collaborate.
*   **Viewer**: Can view, subscribe to, and comment on fact sheets, but not edit content.

Ultimately, the comprehensive approach to Inventory Management in SAP LeanIX, from defining fact sheets and their relations to diverse population methods and rigorous data governance, creates an **interconnected view of the IT landscape**, enabling better decision-making, impact analysis, and strategic planning. This foundation is crucial for use cases like Application Portfolio Assessment and Application Rationalization.



**Truth**

The SAP LeanIX Inventory is consistently highlighted as the "**single source of truth**" for an organization's architectural data, serving as a **central repository** for all architectural information. This concept of being the ultimate, reliable, and central point of information makes "Truth" a fitting and catchy one-word title for inventory management within SAP LeanIX.], serving as a **central repository** for all architectural information. This concept of being the ultimate, reliable, and central point of information makes "Truth" a fitting and catchy one-word title for inventory management within SAP LeanIX.