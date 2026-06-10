
# BIM Spatial Intelligence Dashboard

**Course:** MBL 549E – Special Topics in Architectural Design Computing  
**CRN:** 22242  
**Institution:** Istanbul Technical University  
**Program:** Master Program in Architectural Design Computing  
**Author:** Nur Gizem Ağırbaş Künan  
**Year:** 2026  

## Project Overview

This project presents an interactive BIM Spatial Intelligence Dashboard developed through IFC-based data extraction and visualization workflows. The dashboard transforms BIM model information into spatial, material, inventory and methodological analytics.

The project includes four main modules:

- Spatial Analytics
- Finish Analytics
- Inventory Analytics
- BIM Data Pipeline

## Research Question

How can IFC-based BIM data be transformed into an interactive Spatial Intelligence Dashboard that supports architectural analysis, material inventory exploration and data-driven decision-making?

## Dataset Description

The dataset was generated from IFC hospital building models. Data was extracted through Python-based IFC parsing workflows and transformed into structured analytical datasets.

The extracted data includes:

- Building levels
- Rooms and spaces
- Room areas
- Wall, floor, ceiling and base finishes
- Furniture and equipment
- Door elements
- IFC classes and object relationships

## Data Consistency Check

Spatial hierarchy, room-level relationships, finish classifications and inventory categories were checked during IFC parsing. Inconsistent naming, missing references and duplicated identifiers were reviewed and corrected where necessary before dashboard generation.

## Missing Data Analysis

Some IFC elements contained incomplete optional property fields such as material descriptions, family names or classification attributes. These records were examined and retained when their geometric or spatial information was still meaningful for analysis. Critical missing values were filtered or handled during preprocessing.

## Outlier Analysis

Outlier analysis focused on unusually large room areas, high object counts and rare finish material groups. These values were reviewed to distinguish between valid project-specific conditions and potential IFC export or modeling inconsistencies.

## Distribution Plots and Statistical Summary

The dashboard visualizes multiple distribution patterns, including:

- Area distribution by floor
- Spatial hierarchy and room composition
- Finish material distribution
- Inventory item counts
- Door and furniture object distribution
- Floor-based inventory comparison

These visualizations help reveal spatial and material patterns that are not immediately visible in the original BIM model.

## Repeated Data Check

Repeated data was checked using IFC identifiers, room names, object names and classification fields. Duplicate entries caused by export or parsing inconsistencies were removed or consolidated during data preparation.

## Bias Check

The analysis is based on a single hospital case study. Therefore, the results reflect the modeling quality, classification consistency and project-specific characteristics of the selected IFC models. Missing BIM parameters or inconsistent authoring practices may influence the analytical outputs.

## Visualization Narrative

The main narrative of the project is that BIM models contain valuable spatial intelligence beyond geometric representation. By extracting and structuring IFC data, the dashboard turns complex building information into readable and interactive visual knowledge.

## Intended Audience

The dashboard is designed for:

- Architects
- BIM managers
- Facility managers
- Researchers
- Construction and project stakeholders

The interface was designed to support users with different levels of technical and data literacy by prioritizing clarity, hierarchy and visual readability.

## Design Decisions

The dashboard uses a calm architectural color palette, large visual cards, interactive diagrams and simplified analytical modules. The design aims to reduce cognitive load while preserving the complexity of BIM information.

The visual structure separates the project into four analytical layers: spatial organization, finish materials, inventory assets and IFC data processing methodology.

## Key Message

BIM models can function not only as design and documentation tools, but also as structured data sources for spatial intelligence, material analysis and decision-support systems.

## Critical Reflection

This project demonstrates how IFC-based BIM models can be transformed into interactive analytical dashboards for architectural design computing.

Beyond conventional BIM visualization, the dashboard reveals hidden relationships between spaces, finish materials, furniture inventories and building components through data-driven exploration.

Unexpected findings emerged during the analysis process. Certain room groups showed higher inventory densities, while finish material distributions revealed recurring specification patterns across multiple levels. These observations demonstrated that IFC data can serve not only as a geometric representation but also as a valuable analytical resource.

The project also revealed limitations. The quality of the dashboard depends strongly on the completeness and consistency of the original BIM model. Missing property sets, inconsistent naming conventions and incomplete material assignments can affect the accuracy of the analysis.

Overall, the project highlights the potential of BIM-based data analytics for architects, BIM managers, facility managers and decision-makers by enabling more transparent interpretation of building information.

## Technologies and Tools Used

### BIM & Data Processing
- IfcOpenShell
- Python
- Pandas
- NumPy
- OpenPyXL

### Data Visualization
- Plotly
- D3.js
- Apache ECharts
- HTML5
- CSS3
- JavaScript

### Design & Presentation
- Canva

### AI-Assisted Development
- ChatGPT (OpenAI)
- Claude (Anthropic)

### Development Environment
- Google Colab
- GitHub
