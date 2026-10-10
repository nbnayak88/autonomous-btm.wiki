****Portfolio Assessment**, specifically **Application Portfolio Assessment (APA)**, is a foundational and critical use case for organizations utilizing SAP LeanIX. It serves as the **starting point** for understanding and managing an organization's IT landscape, establishing the "single source of truth" for all application data.

### What is Application Portfolio Assessment?

At its core, APA is a **structured process for collecting, documenting, and evaluating all the applications an organization uses**. It's essentially taking a comprehensive inventory of the IT landscape to understand not just what applications exist, but how they connect, who uses them, and how well they serve the business.

### Why is Application Portfolio Assessment Needed?

Many organizations struggle with a lack of clarity regarding their IT landscape. Applications are often added incrementally, leading to unclear ownership, hidden costs, unrecognized risks, and ultimately, reduced agility and slowed transformation.

APA directly addresses these pain points by providing:
*   **Full application inventory** where previously there was none.
*   **Defined owners and accountability** for application data.
*   **Cost and risk transparency**.
*   **Identification of redundant applications**, allowing for rationalization opportunities.
*   **Data-driven decision-making** instead of relying on "gut feeling".

It helps answer crucial questions such as: "What applications do we have?", "How complex is our IT landscape?", "What does each application support and how critical is it?", and "Where do we have redundancies, risks, or opportunities?". The overarching CIO goal of "transparency" is achieved through application portfolio assessment.

### Prerequisites for Application Portfolio Assessment

Before beginning an APA, certain prerequisites should be in place:
*   **Product:** **SAP LeanIX Application Portfolio Management** is the base product required.
*   **Data:** Initial application data should be available (from CMDBs, Excel, existing tools), and business stakeholders identified for input.
*   **People:** An Enterprise Architect should lead the initiative, with key stakeholders from IT, finance, security, and business engaged. Crucially, **application owners** (both business and technology) must be identified for each application.

A recommended "pro tip" is to **start small**, focusing on the most critical applications first (e.g., 20 or more applications) to deliver value quickly.

### Step-by-Step Process for Application Portfolio Assessment in SAP LeanIX

The process of conducting an APA in SAP LeanIX involves three main steps:

#### 1. Add Data
This initial step involves importing core architectural data into the SAP LeanIX workspace.
*   **Core Fact Sheet Types:** For an initial assessment, the focus is on three foundational fact sheet types:
    *   **Applications:** The software systems an organization uses, central to the assessment.
    *   **Business Capabilities:** Define "what" an organization does (e.g., customer management, finance operations) to connect applications to business value.
    *   **Organizations:** Represent structural units (business units, departments, teams) that use applications.
*   **Relations:** Once these fact sheets are in place, they are connected with **relations**, showing which applications support which capabilities and which teams use them.
*   **Key Attributes to Capture:** When importing fact sheets, essential attributes include:
    *   **Name and description** for applications, business capabilities, and organizations.
    *   For applications: **Functional Fit**, **Technical Fit**, **Business Criticality**, and **Lifecycle information**.
    *   Relations between applications and business capabilities, and applications and organizations.
    *   For business capabilities: related parent and child capabilities.
*   **Data Import Methods:** SAP LeanIX provides several options for data import:
    *   **Excel Import:** Recommended for bulk data from spreadsheets.
    *   **SAP Discovery:** For organizations using SAP systems.
    *   **SaaS Discovery:** For cloud applications managed via SSO/CASB.
    *   **AI-assisted Inventory Builder:** If architectural diagrams and images are available, AI can analyze them to suggest fact sheets and relations.
    *   For business capabilities, the **Reference Catalog** is recommended to ensure high data quality and standardization by importing industry-specific capability maps.
    *   **Inline editing** or manual creation on a single fact sheet for relations.
*   **Scoping:** Mark critical applications as "in scope" to focus analysis. Best practices for scoping also define recommended targets for the number of applications, business capabilities (levels 1 and 2), organizations (levels 1 and 2), and their linked relations.

#### 2. Collect and Maintain Data
After initial data import, the focus shifts to establishing data quality practices and collecting additional data from fact sheet owners.
*   **Identify and Assign Fact Sheet Owners:** Define application owners to assign responsibility and accountability for maintaining fact sheet data. These individuals are added to fact sheets as **subscribers** with roles like "responsible," "accountable," or "observer".
*   **Configure Data Quality Controls:** Set up mechanisms to ensure data accuracy over time.
    *   **Quality Seal:** Tracks completeness and data reliability, configurable to "draft," "approved," or "broken" states. It prompts owners to review and approve data.
    *   **Mandatory Attributes:** Fields that must be completed before the quality seal can be approved (e.g., name, description, lifecycle, functional fit, business criticality, technical fit, and relations).
    *   **Completion Score:** Tracks how much required data has been filled out based on assigned weights to individual fields.
*   **Onboard Fact Sheet Owners and Collect Data:** Bring fact sheet owners into SAP LeanIX and collect additional data to enrich the inventory.
    *   **Surveys** are an effective way to collect information from multiple stakeholders at scale, especially for assessments like business criticality or functional fit.
    *   The **Onboarding Dashboard** is a recommended method for owners to learn the tool and contribute data.
    *   For the initial assessment, application owners must fill in four mandatory fields (lifecycle, business criticality, functional fit, technical fit) and approve the quality seal for each assigned fact sheet. Progress is tracked via metrics on the Enterprise Architect Onboarding Dashboard.

#### 3. Assessing Your Application Portfolio
This final step involves leveraging SAP LeanIX's reporting and visualization tools to gain strategic insights into the application portfolio.
*   **Reports Used:** Key reports for this phase include:
    *   **Application Landscape Report:** Provides a color-coded heat map of applications mapped against business capabilities, useful for rationalization, optimization, and risk identification (e.g., identifying phased-out applications). It supports drill-down and can compare changes over time using a differential view.
    *   **Application Matrix Report:** Shows a two-dimensional view, clustering by business capabilities and organizations, to reveal application usage, departmental dependencies, and potential redundancies.
    *   **Application Roadmap Report:** Provides a timeline view of application lifecycle phases, helping to plan for phase-outs and succession strategies.
    *   **Application Radar Report:** Visualizes functional fit and business criticality on radial axes, providing an at-a-glance view of portfolio health, ideal for executive presentations.
    *   **Portfolio Report:** Specifically, the Application Portfolio Report, displays applications at the intersection of technical fit and functional fit, identifying business-critical applications that do not meet requirements.
*   **Dashboards:** The **Architecture Executive Dashboard** is used to monitor data quality KPIs, such as application lifecycle completion, quality seal approvals, and overall portfolio metrics.
*   **Communication:** Insights are shared with stakeholders through various means, tailoring the message for different audiences (e.g., high-level overviews for executives, detailed reports for technical teams). Reports can be exported as PDFs, PNGs, or HTML embed codes for sharing.

### Outcomes and Next Steps

Completing an application portfolio assessment provides a **solid foundation** for further enterprise architecture initiatives. It gives organizations a clear picture of their IT landscape and the tools to analyze it.

This foundation enables organizations to expand their scope, onboard more users, and enrich data further. It directly leads to subsequent use cases such as:
*   **Application Rationalization:** Identifying where to cut costs and reduce complexity by eliminating redundant or underperforming applications.
*   **Application Modernization:** Planning technology upgrades based on insights gained from the assessment.
*   **ERP Transformation:** Providing visibility and control for complex transformation initiatives.

In essence, APA in SAP LeanIX transforms a hidden and complex IT landscape into a transparent, actionable asset, empowering organizations to drive real transformation.