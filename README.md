# Claims Processing Ontology

A comprehensive semantic ontology framework for modeling commercial property insurance claims lifecycle, document ingestion, and ground truth validation.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Standards & Specifications](#standards--specifications)
- [Tools Required](#tools-required)
- [Getting Started](#getting-started)
- [File Descriptions](#file-descriptions)
- [Visualization](#visualization)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

This project provides enterprise-grade semantic ontologies for the insurance claims domain, covering:

- **Claims Data Model (CDM)** - Core claims entities, policies, parties, payments, and reserves
- **Claims Document Ingestion (CDI)** - Document processing pipeline, extraction, validation, and HITL workflows
- **Ground Truth (GT)** - Validation datasets and quality benchmarking

### Key Features

- ✅ OWL 2 DL compliant ontologies
- ✅ SHACL validation shapes
- ✅ SKOS taxonomies for controlled vocabularies
- ✅ PROV-O provenance tracking
- ✅ GeoSPARQL spatial support
- ✅ ACORD & ISO 20022 alignment

---

## 📁 Project Structure

```
ClaimprocessingOntology/
├── claims_Ontology.ttl                    # Core Claims Domain Ontology
├── CDI_Process_Ontology.ttl               # Document Ingestion Process Ontology
│
├── CDM_Conceptual_Model.dbml              # Claims Data Model - Conceptual
├── CDM_Logical_Model.dbml                 # Claims Data Model - Logical
├── CDM_Claims_Ontology_ClassDiagram.mmd   # Claims Class Diagram (Mermaid)
│
├── CDI_Conceptual_Model.dbml              # CDI - Conceptual Model
├── CDI_Logical_Model.dbml                 # CDI - Logical Model
├── CDI_Process_Flow.mmd                   # CDI Process Flow Diagram
│
├── GT_Conceptual_Model.dbml               # Ground Truth - Conceptual Model
├── GT_Logical_Model.dbml                  # Ground Truth - Logical Model
├── GroundTruth_Ontology_Relationships.mmd # Ground Truth Relationships
│
├── WIP_Ontology_relationship_simplified.mmd # Simplified Relationship View
└── README.md                              # This file
```

---

## 📐 Standards & Specifications

### Semantic Web Standards

| Standard | Version | Purpose |
|----------|---------|---------|
| [OWL 2](https://www.w3.org/TR/owl2-overview/) | OWL 2 DL | Ontology language for class/property definitions |
| [RDF](https://www.w3.org/RDF/) | 1.1 | Data model for graph-based representation |
| [RDFS](https://www.w3.org/TR/rdf-schema/) | 1.1 | Schema vocabulary (labels, comments, subclasses) |
| [SKOS](https://www.w3.org/TR/skos-reference/) | 1.0 | Controlled vocabularies and taxonomies |
| [SHACL](https://www.w3.org/TR/shacl/) | 1.0 | Validation constraints and shapes |
| [PROV-O](https://www.w3.org/TR/prov-o/) | 1.0 | Provenance and lineage tracking |
| [GeoSPARQL](https://www.ogc.org/standards/geosparql) | 1.0 | Geospatial data representation |

### Industry Standards

| Standard | Purpose |
|----------|---------|
| [ACORD](https://www.acord.org/) | Insurance data standards |
| [ISO 20022](https://www.iso20022.org/) | Financial messaging standards |

### File Formats

| Extension | Format | Specification |
|-----------|--------|---------------|
| `.ttl` | Turtle | [W3C Turtle](https://www.w3.org/TR/turtle/) |
| `.dbml` | DBML | [Database Markup Language](https://dbml.dbdiagram.io/) |
| `.mmd` | Mermaid | [Mermaid Diagrams](https://mermaid.js.org/) |

---

## 🛠 Tools Required

### Essential Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **VS Code** | Primary IDE | [Download](https://code.visualstudio.com/) |
| **Git** | Version control | `brew install git` |

### VS Code Extensions

Install these extensions for the best experience:

| Extension | ID | Purpose |
|-----------|-----|---------|
| **Stardog RDF Grammars** | `stardog-union.stardog-rdf-grammars` | TTL/SPARQL syntax highlighting |
| **RDF Sketch** | `zazuko.vscode-rdf-sketch` | RDF graph visualization |
| **Mermaid Preview** | `bierner.markdown-mermaid` | Mermaid diagram preview |
| **DBML Entity Relationships** | `bocovo.dbml-erd-visualizer` | DBML visualization |

```bash
# Install all extensions via CLI
code --install-extension stardog-union.stardog-rdf-grammars
code --install-extension zazuko.vscode-rdf-sketch
code --install-extension bierner.markdown-mermaid
code --install-extension bocovo.dbml-erd-visualizer
```

### Optional Tools

| Tool | Purpose | Link |
|------|---------|------|
| **Protégé** | Full ontology editor with reasoning | [Download](https://protege.stanford.edu/) |
| **GraphDB** | Triple store with SPARQL endpoint | [Download](https://graphdb.ontotext.com/) |
| **Apache Jena** | RDF/SPARQL command-line tools | [Download](https://jena.apache.org/) |
| **WebVOWL** | Online ontology visualization | [Open](http://vowl.visualdataweb.org/webvowl.html) |

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/varma324/claimsprocessingOntology.git
cd claimsprocessingOntology
```

### 2. Open in VS Code

```bash
code .
```

### 3. Install Recommended Extensions

When prompted, install the recommended extensions, or run:

```bash
code --install-extension stardog-union.stardog-rdf-grammars
code --install-extension zazuko.vscode-rdf-sketch
```

### 4. View Ontology Files

- **TTL files**: Open any `.ttl` file - syntax highlighting is automatic
- **Visualize**: Press `Cmd+Shift+P` → "RDF Sketch: Open Preview"
- **Mermaid diagrams**: Open `.mmd` files and use Mermaid preview

---

## 📄 File Descriptions

### Ontology Files (TTL)

#### `claims_Ontology.ttl`
**Commercial Property Insurance Claims Ontology**

Core domain model for insurance claims including:
- **Classes**: Claim, Policy, Property, Loss, Coverage, Party, Payment, Reserve
- **Relationships**: hasPolicy, owns, hasLoss, involves, assignedTo, paidTo
- **Taxonomies**: ClaimStatus, CauseOfLoss, PartyRoleType, CoverageType

#### `CDI_Process_Ontology.ttl`
**Claims Document Ingestion Process Ontology**

Operational process model for document ingestion pipeline:
- **Process Stages**: DataReception → EmailProcessing → BlobStorage → BatchIngestion → Classification → Extraction → AgentLookup → Validation → HITLReview → DownstreamPersistence
- **Decision Gates**: SpamSecurityGate, ClassificationConfidenceGate, ValidationResultGate
- **Agents**: IntakeAgent, ClassificationAgent, ExtractionAgent, ValidationAgent, HITLReviewer

### Data Models (DBML)

| File | Description |
|------|-------------|
| `CDM_Conceptual_Model.dbml` | High-level entity relationships for claims domain |
| `CDM_Logical_Model.dbml` | Detailed table structures with columns and types |
| `CDI_Conceptual_Model.dbml` | Document ingestion conceptual entities |
| `CDI_Logical_Model.dbml` | Document ingestion tables and relationships |
| `GT_Conceptual_Model.dbml` | Ground truth validation conceptual model |
| `GT_Logical_Model.dbml` | Ground truth tables for benchmarking |

### Diagrams (Mermaid)

| File | Description |
|------|-------------|
| `CDM_Claims_Ontology_ClassDiagram.mmd` | UML class diagram for claims entities |
| `CDI_Process_Flow.mmd` | Flowchart of document ingestion pipeline |
| `GroundTruth_Ontology_Relationships.mmd` | Ground truth entity relationships |
| `WIP_Ontology_relationship_simplified.mmd` | Simplified cross-ontology relationships |

---

## 👁 Visualization

### Option 1: RDF Sketch (VS Code)

1. Open any `.ttl` file
2. Press `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows)
3. Type "RDF Sketch: Open Preview"
4. Interactive graph appears in side panel

### Option 2: WebVOWL (Online)

1. Go to http://vowl.visualdataweb.org/webvowl.html
2. Click "Ontology" → "Select ontology file"
3. Upload your `.ttl` file
4. Explore the interactive visualization

### Option 3: Protégé (Desktop)

1. Download and install [Protégé](https://protege.stanford.edu/)
2. File → Open → Select `.ttl` file
3. Use OntoGraf or OWLViz plugins for visualization

### Option 4: Mermaid Diagrams

1. Open `.mmd` files in VS Code
2. Use Mermaid preview extension
3. Or paste into [Mermaid Live Editor](https://mermaid.live/)

---

## 🔍 Quick Reference

### Turtle (TTL) Syntax

```turtle
@prefix ins-claims: <https://insurance.example.org/ontology/claims/v1.0#> .

# Class definition
ins-claims:Claim a owl:Class ;
    rdfs:label "Claim"@en ;
    rdfs:comment "Insurance claim record"@en .

# Property definition  
ins-claims:hasPolicy a owl:ObjectProperty ;
    rdfs:domain ins-claims:Claim ;
    rdfs:range ins-claims:Policy .
```

### Key Symbols

| Symbol | Meaning |
|--------|---------|
| `a` | "is a" (rdf:type) |
| `;` | Same subject, new predicate |
| `.` | End of statement |
| `@prefix` | Namespace declaration |
| `rdfs:subClassOf` | Inheritance |
| `rdfs:domain` | Property "from" class |
| `rdfs:range` | Property "to" class |

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-entity`)
3. Commit changes (`git commit -m 'Add new entity'`)
4. Push to branch (`git push origin feature/new-entity`)
5. Open a Pull Request

### Contribution Guidelines

- Follow OWL 2 DL profile constraints
- Add `rdfs:label` and `rdfs:comment` to all entities
- Use SKOS for controlled vocabularies
- Include SHACL shapes for validation
- Update Mermaid diagrams for visual changes

---

## 📜 License

This project is proprietary and confidential. 

Copyright © 2026 Enterprise Insurance Organization. All rights reserved.

---

## 📧 Contact

For questions or support, contact the Data Architecture Team.

---

*Last updated: March 27, 2026*
