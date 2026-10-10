SAP LeanIX offers a variety of methods to **populate its inventory**, which serves as the "single source of truth" for an organization's architectural data. These methods are designed to facilitate data entry, improve data quality, and reduce manual effort, ensuring a comprehensive and accurate view of the IT landscape.

Here are the key data import methods available in SAP LeanIX:

*   **Manual Creation**
    *   Users can **create individual fact sheets directly from the Inventory tab** by clicking the "New Fact Sheet" button. This process involves filling in required attributes and can leverage recommendations to avoid duplicates or pre-fill essential information from the catalog. A new fact sheet can also be created from an existing one, similar to cloning, which is useful for creating successors or multiple similar fact sheets.

*   **Excel Import/Export**
    *   This is a **recommended starting method for bulk data entry**. Users can export a template from the Inventory, populate it with data, and then import it back.
    *   **Key Rules and Best Practices**:
        *   Do not change the first two rows of the template, as they contain critical technical keys and translations.
        *   Leave the ID field empty for new fact sheets; for existing ones, leave ID and type fields pre-populated.
        *   Follow specific formatting rules for dates (year-month-date) and multi-select fields (semicolons, no spaces).
        *   Be aware of the **overwrite principle**: imported data replaces existing data. For multi-value fields, include both existing and new values to prevent data loss.
        *   Test with a small batch first to ensure correct formatting.
    *   The import process includes a preview of proposed changes, an error summary report, and allows users to continue working while the file processes.

*   **Inline Editing**
    *   Users can **edit fact sheet data directly in the Inventory table view**, similar to working in a spreadsheet, with drag-and-fill capabilities. Edits can be persisted by clicking save.

*   **Automated Discovery**
    *   **SaaS Discovery**: Automatically discovers SaaS applications by integrating with **SSO providers** (Okta, Microsoft Entra ID) and **Cloud Access Security Broker (CASB) systems** (Netskope, Zscaler, MDCA). Discovered applications appear in a discovery inbox for review and can be enriched with data from the reference catalog.
    *   **SAP Discovery**: Provides automated visibility into your SAP landscape, including on-premise and cloud systems, products, and extensions built on SAP Build and SAP BTP Cloud Foundry. This is achieved through integration with SAP Cloud ALM and other SAP systems.
    *   **AI Agent Discovery**: Serves as an **automated data ingestion and management system for populating AI-related components**. It scans and imports AI agents and MCP servers from connected platforms like AWS, Azure, Google Cloud, and SAP into a discovery inbox. This eliminates manual data entry, provides complete visibility across the AI landscape, and automatically maps relationships to business capabilities and IT components.

*   **AI-assisted Inventory Builder**
    *   Leverages AI to **import data from documents, diagrams, images, and text files** (e.g., JPEG, PNG, CSV, XML, TXT, MD, JSON). The AI analyzes uploaded content, identifies architectural elements and their relations, and suggests fact sheets for creation. This significantly **reduces manual effort** and accelerates inventory building by transforming unstructured data into structured architectural data. It's a premium AI feature.

*   **Surveys**
    *   Surveys are an **automated way to collect information from multiple stakeholders at scale**, crowdsourcing data collection. They are used to improve data quality, collect assessments (e.g., business criticality, functional fit) from application owners, and run regular data quality checks. Survey design is flexible, allowing for custom questions and recipient selection based on subscription roles.

*   **Reference Catalog**
    *   This tool is foundational for **importing standardized reference data** into the SAP LeanIX inventory. It includes:
        *   **Industry-specific capability maps** for business capabilities .

*   **Reference Catalog**
    *   This tool is foundational for **importing standardized reference data** into the SAP LeanIX inventory. It includes:
        *   **Industry-specific capability maps** for business capabilities.
        *   **Technology Business Management (TBM) taxonomies** for tech categories.
        *   **Automatic linking and enrichment** for applications and IT components, populating missing attributes (e.g., vendor lifecycle, hosting options) and building relationships (e.g., to providers and tech categories).
        *   It also acts as a tool for **portfolio standardization**, **continuous updates**, and **gap identification**.

*   **Open APIs and Integrations**
    *   SAP LeanIX provides **Open APIs** (REST, GraphQL, or low-code integration API) to import data from external systems. This enables flexible integration with other tools and platforms.

These diverse methods allow organizations to efficiently and accurately build and maintain their SAP LeanIX inventory, providing the foundation for comprehensive analysis and strategic decision-making in enterprise architecture.