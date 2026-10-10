In SAP LeanIX, **relations are the logical connections between fact sheets that transform your inventory from a flat list into a meaningful architectural landscape**. They are fundamental to the SAP LeanIX meta model, defining how fact sheets are connected and describing dependencies and support structures across business and IT. These connections are crucial for making an interconnected view of your IT landscape, enabling better decision-making, impact analysis, and strategic planning.

The SAP LeanIX meta model is organized into four conceptual layers: Strategy & transformation, Business architecture, Application & data architecture, and Technical architecture. Relations connect fact sheets across these layers to show dependencies and impact. **Applications are the central linking element across all layers of the architecture**.

There are four distinct types of relations in SAP LeanIX:

1.  **Explicit Relations**:
    *   These are **specific, named relationships defined between two different fact sheet types** on the meta model.
    *   Examples include the connection between applications and IT components, or applications and data objects.
    *   They **work exceptionally well with SAP LeanIX's filtering and reporting capabilities**, making them the recommended choice when available for a use case.
    *   Some explicit relations can include specific attributes, such as "total annual costs" on the application-IT component relation, to further detail the relationship.
    *   While typically used between different fact sheet types, explicit relations can also connect fact sheets of the same type, such as a "blocked/blocked by" relation between projects.

2.  **Parent/Child (Hierarchical) Relations**:
    *   These relations **create structured hierarchies within a single fact sheet type**, forming tree-like organizational structures.
    *   A child fact sheet can have only one parent, but a parent can have multiple children.
    *   You'll find this hierarchical information in the **dependency section of every fact sheet**.
    *   Examples include:
        *   Building regional structures for organizations (e.g., Europe → Western Europe → Netherlands).
        *   Creating **business capability maps** with Level 1 capabilities containing Level 2 children (e.g., "Human Resources" with "Employee Lifecycle Management" and "Recruiting").
        *   Tech category classifications (e.g., Database → Relational Database).
    *   These hierarchies are **used in landscape and matrix reports for clustering and aggregation**.
    *   **Best Practices for Hierarchical Relations**:
        *   Start with a flat hierarchy and only use relations where necessary.
        *   Keep hierarchies manageable with 2-3 levels maximum, and 5-10 items per level.
        *   Ensure hierarchies are full-coverage and mutually exclusive.
        *   Hierarchical relationships can be edited in the dependency section.

3.  **Generic or Requires/Required by Relations**:
    *   These are **versatile relations that can connect any type of fact sheets**, showing logical or technical dependencies.
    *   
        *   Hierarchical relationships can be edited in the dependency section.

3.  **Generic or Requires/Required by Relations**:
    *   These are **versatile relations that can connect any type of fact sheets**, showing logical or technical dependencies.
    *   They can be used within the same fact sheet type (e.g., a server requires an operating system) or between different fact sheet types (e.g., data object to process).
    *   **Caution is advised** when using these, as overuse can slow down the system, and they **cannot be visualized in standard reports**. Explicit relations should be considered first.

4.  **Transitive Relations**:
    *   These are **indirect connections between fact sheets that are not explicitly displayed on the fact sheet itself**.
    *   They become **visible through the relations explorer**.
    *   Transitive relations enable:
        *   **Hierarchical filtering**.
        *   **Comprehensive reporting**.
        *   Intuitive navigation across multiple relationship levels.
        *   **Discovery of hidden dependencies**.
    *   For example, if a Level 2 business capability is a child of a Level 1 capability, and the Level 1 capability is linked to an initiative, the Level 2 capability is transitively related to that initiative.

### Visualization and Exploration of Relations
The **Relations Explorer** is a powerful feature that allows you to **visualize these dependencies**, quickly grasping the context of a fact sheet and exploring its relations and the relations of linked fact sheets, extending outward to map your entire architectural landscape.

### AI-Assisted Relation Modeling
SAP LeanIX leverages AI to improve data quality and reduce manual effort in establishing relations. This includes:
*   **AI-powered recommendations** for fact sheet descriptions.
*   **Suggesting business capability relations for applications** by semantically comparing the application's name and description with those of business capabilities in your workspace. These recommendations appear while linking business capabilities to applications.

### General Modeling Guidelines for Relations
To build a consistent and insight-driven enterprise architecture model, it is recommended to:
*   **Start simple**: Begin with the most critical relations, avoiding the attempt to map everything at once.
*   **Use the relations explorer**: Regularly explore fact sheet contexts to discover gaps or errors.
*   **Maintain consistency**: Establish naming conventions and relation patterns for your team.
*   **Leverage completeness scores**: Use these indicators to identify fact sheets with missing relationship data.
*   **Document as you go**: Utilize description fields to explain why connections exist.
*   **Use semantic search/semantic analysis**: When adding relations between business capabilities and applications.

By effectively defining and managing these relations, SAP LeanIX empowers organizations to gain a comprehensive, interconnected view of their IT landscape, which is essential for impact analysis, strategic planning, and overall enterprise architecture management.