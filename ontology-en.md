# Ontology System and Comprehensive ETL Architecture: Design Guide

***

## Executive Summary

In modern data architectures, the **ontology system** and the **ETL pipeline** are no longer isolated components. They are two core building blocks that feed each other at the semantic layer. This document explains what an enterprise-grade ontology system should contain and how an ETL architecture changes when a semantic layer is placed in front of it.

### How to Read This Document

Ontology concepts can look academic at first. In practice, an ontology answers questions such as "What is a customer?", "Who owns an order?", "Which fields contain personal data?", and "Where did this data come from?" in a machine-readable way.

Use the following mental model while reading:

![Ontology and ETL mental model](diagrams/svg-en/01-mental-model.svg)

Simple analogy:

- **Database schema** says: "The customer table has `customer_id` and `name` columns."
- **Ontology** says: "`Customer` may be a person or an organization; it places orders; some properties are personal data; an active customer must have at least one completed order."
- **ETL** converts raw source data into this meaningful model.

***

## Section 1: Ontology System — What Should It Contain?

### 1.1 What Is an Ontology and Why Is It Needed?

An ontology is a formal knowledge representation system that defines the concepts in a domain, the relationships between those concepts, and the rules that govern them. Unlike traditional data models such as ER diagrams or database schemas, an ontology does not only encode structure; it also encodes **meaning**.

In an enterprise context, an ontology provides a consistent semantic model across strategy, processes, capabilities, data, and governance. This helps business units, IT systems, and organizational silos integrate around shared meaning.

Modern platforms such as Palantir Foundry place the ontology at the center of the architecture by combining data, logic, action, and security.

***

### 1.2 Core Components

#### A. Conceptual Layer

The basic building blocks of an ontology are:

- **Classes / Concepts:** Abstract categories that represent real-world entities, such as `Customer`, `Product`, or `Order`.
- **Properties:**
  - **Object properties:** Relationships between classes, such as `customerPlacesOrder -> Order`.
  - **Data properties:** Links from a class to literal values, such as `customerName xsd:string`.
  - **Annotation properties:** Metadata such as description, source, or owner.
- **Individuals / Instances:** Concrete occurrences of classes, such as `Customer_12345` or `Product_ABC`.
- **Restrictions / Axioms:** Logical rules such as cardinality, required properties, equivalence, and disjointness.
- **Taxonomies and hierarchies:** Concept trees created with `subClassOf` and `subPropertyOf`.

**Design principle:** Object types should represent real-world entities, not source systems or department boundaries. Ontology models reality, not systems.

##### Thinking About Concepts Through C# Classes

Ontology concepts can be compared to C# classes and properties. The mapping is not perfect, but it is a useful bridge for understanding.

![Ontology concepts through C# classes](diagrams/svg-en/02-ontology-csharp-domain-model.svg)

```csharp
public class Customer
{
    public string Id { get; set; } = string.Empty;
    public string FullName { get; set; } = string.Empty;
    public CustomerSegment Segment { get; set; } = new();
    public List<Order> Orders { get; set; } = new();
}

public class Order
{
    public string Id { get; set; } = string.Empty;
    public DateTime OrderDate { get; set; }
    public decimal TotalAmount { get; set; }
}

public class CustomerSegment
{
    public string Code { get; set; } = string.Empty;
    public string Name { get; set; } = string.Empty;
}
```

| C# Concept | Ontology Concept | Explanation |
|------------|------------------|-------------|
| `Customer` | Class / Concept | The real-world customer concept |
| `Order` | Class / Concept | The order concept |
| `FullName` | Data Property | A literal value of the customer |
| `Orders` | Object Property | A relationship between customer and order |
| `CustomerSegment` | Controlled Vocabulary / SKOS Concept | A controlled value set such as a segment |
| `new Customer { Id = "C-1001" }` | Individual / Instance | A concrete instance of an ontology class |

The difference is important: a C# class works inside an application; an ontology lets multiple systems use the same concept with the same meaning.

#### B. Language and Standards Layer

| Standard | Role | Usage |
|----------|------|-------|
| **RDF** | Triple data model | Represents data as Subject-Predicate-Object |
| **RDFS** | Class hierarchy and basic typing | Basic ontological structure |
| **OWL** | Rich logical definitions | Class conditions, property characteristics, cardinality |
| **SKOS** | Taxonomies and controlled vocabularies | Less strict hierarchical concept systems |
| **SPARQL** | Query language | SQL-like querying over RDF/OWL graphs |
| **SHACL** | Data validation | Validates graph data against shapes and constraints |
| **R2RML / Ontop** | Mapping | Maps relational data into RDF |

##### What Is an RDF Triple?

The basic unit of RDF is the **triple**. A triple is a small three-part sentence: **Subject - Predicate - Object**.

![RDF triple structure](diagrams/svg-en/03-rdf-triple.svg)

Human reading:

> `Customer_1001` placed `Order_9001`.

Examples:

| Subject | Predicate | Object | Human Reading |
|---------|-----------|--------|---------------|
| `crm:Customer_1001` | `rdf:type` | `crm:Customer` | Customer_1001 is a customer |
| `crm:Customer_1001` | `crm:fullName` | `"Ayşe Yılmaz"` | The customer's name is Ayşe Yılmaz |
| `crm:Order_9001` | `crm:totalAmount` | `1250.50` | The order amount is 1250.50 |
| `crm:Order_9001` | `crm:placedBy` | `crm:Customer_1001` | The order was placed by this customer |

Simple C# representation:

```csharp
public class RdfTriple
{
    public string Subject { get; set; } = string.Empty;
    public string Predicate { get; set; } = string.Empty;
    public string Object { get; set; } = string.Empty;
}

var triple = new RdfTriple
{
    Subject = "crm:Customer_1001",
    Predicate = "crm:placedOrder",
    Object = "crm:Order_9001"
};
```

The strength of this model is that every piece of information becomes a small semantic sentence. This allows data from different systems to be combined in the same graph.

##### How the Standards Work Together

![Semantic standards relationship](diagrams/svg-en/04-semantic-standards.svg)

Short version:

- **RDF** is the sentence format of semantic data.
- **RDFS** adds basic class and hierarchy definitions.
- **OWL** adds richer logical meaning and inference.
- **SKOS** manages taxonomies, categories, and controlled vocabularies.
- **SHACL** validates graph data against constraints.
- **SPARQL** queries the graph.

#### C. Reasoning Engine

The strongest capability of an ontology system is **reasoning**: generating new information that is not explicitly stored but can be derived from existing facts and rules.

Common reasoners include HermiT, Pellet, ELK, GraphDB, and Stardog reasoners. They can infer transitive relationships, inverse relationships, class membership, and property hierarchy results.

##### Understanding a Reasoner With a Simple Example

A reasoner is similar to moving some `if` logic from application code into the semantic layer.

> If a customer has spent more than 100,000 TL in total, that customer is also a `HighValueCustomer`.

![Reasoner inference example](diagrams/svg-en/05-reasoner-inference.svg)

Equivalent C# idea:

```csharp
public class CustomerClassificationRule
{
    public bool IsHighValueCustomer(Customer customer)
    {
        var totalSpend = customer.Orders.Sum(order => order.TotalAmount);
        return totalSpend > 100_000m;
    }
}
```

In ontology systems, such rules can live in OWL, SWRL, SHACL, or a rule engine instead of being hard-coded into one application. That lets BI, AI services, APIs, and ETL pipelines share the same meaning.

#### D. Triple Store / Graph Database

RDF data is stored and queried through a triple store or graph database. Common options include Apache Jena/TDB, Virtuoso, GraphDB, Stardog, Amazon Neptune, and Neo4j.

Selection criteria:

- SPARQL 1.1 compatibility
- Reasoning support
- Federated query capability
- Scalability
- Security and authorization model

#### E. Ontology Editors and Development Tools

Typical tools include Protégé, TopBraid Composer, metaphactory, VocBench, and Ontop. Protégé is the most common open-source starting point for OWL/RDF modeling and reasoner integration.

#### F. SPARQL Endpoint and API Layer

External systems consume ontology data through:

- SPARQL endpoints
- GraphQL-on-SPARQL
- REST/OData APIs
- JDBC/ODBC connectors for BI tools

***

### 1.3 Semantic Management Components

#### Business Glossary

A business glossary bridges technical ontology terms and business language. It includes definitions, ownership, related data assets, approval workflows, synonyms, abbreviations, and mappings to industry standards such as FIBO, SNOMED, or GS1.

#### Classification and Taxonomy

Taxonomy organizes concepts with hierarchy and controlled vocabulary. SKOS is useful when the structure is more about classification than strict logical inference.

#### Data Mapping and R2RML Layer

This layer maps relational databases, JSON/XML sources, and APIs to ontology classes. R2RML, RML, YARRRML, and Ontop are common tools.

***

### 1.4 Governance and Lifecycle Components

Ontology governance defines how ontologies are created, reviewed, approved, versioned, and retired.

Key areas:

- Roles and permissions: owner, editor, reviewer, approver
- Approval workflow: draft -> review -> approve -> publish
- Quality assurance: consistency checks and naming convention checks
- Stakeholder participation across departments

#### Versioning and Change Management

Ontologies evolve as the business evolves. Use semantic versioning:

- **MAJOR:** Breaking change
- **MINOR:** Backward-compatible addition
- **PATCH:** Correction or documentation update

Keep changelogs, archive old versions, and store `.owl` or `.ttl` files in version control.

#### Security and Access Control

Security includes RBAC, partial visibility, audit trail, PII labeling, and query-level access controls.

***

### 1.5 Overall Ontology System Architecture

![Ontology system architecture](diagrams/svg-en/06-ontology-system-architecture.svg)

***

## Section 2: Comprehensive ETL Architecture in Front of the Ontology

### 2.1 Ontology-First ETL Concept

Traditional ETL moves data from source to target. **Ontology-driven ETL** also gives the data semantic meaning before it reaches the target layer.

It solves problems such as:

- Different names for the same concept: `customer_id`, `cust_no`, `KlientID`
- Incompatible value sets: `M/F`, `Male/Female`, `1/2`
- Business rules hidden inside ETL code
- AI/ML pipelines needing enriched and meaningful data

***

### 2.2 Layered ETL Architecture: Medallion Architecture

Medallion architecture separates data by quality and semantic maturity:

| Layer | Content | Ontology Role |
|-------|---------|---------------|
| **Bronze** | Raw immutable data, CDC logs, raw JSON/CSV | Source metadata tagging |
| **Silver** | Normalized, cleaned, deduplicated data | Initial ontology mapping and SHACL validation |
| **Gold** | Business-ready enriched data | Ontology individuals are created here |
| **Platinum / Ontology** | RDF triples and knowledge graph instances | Fully semantic and SPARQL-queryable |

##### Thinking About Medallion Layers With C# Objects

![Medallion layers](diagrams/svg-en/07-medallion-layers.svg)

```csharp
public class RawCustomerRecord
{
    public string? CustNo { get; set; }
    public string? Name { get; set; }
    public string? GenderCode { get; set; }
    public string? TotalSpendText { get; set; }
}

public class CleanCustomer
{
    public string CustomerId { get; set; } = string.Empty;
    public string FullName { get; set; } = string.Empty;
    public string Gender { get; set; } = string.Empty;
    public decimal TotalSpend { get; set; }
}

public class CustomerProfile
{
    public string CustomerId { get; set; } = string.Empty;
    public string FullName { get; set; } = string.Empty;
    public string Segment { get; set; } = string.Empty;
    public bool IsHighValue { get; set; }
}
```

The distinction matters:

- `RawCustomerRecord` speaks the source system's language.
- `CleanCustomer` is technically cleaned data.
- `CustomerProfile` has business meaning.
- The RDF/ontology instance is connected to the enterprise semantic model.

***

### 2.3 Data Contracts

A data contract is an API-like agreement between data producers and data consumers.

```yaml
name: customer_profile
version: 2.1.0
owner: crm-team@company.com
schema:
  - name: customer_id
    type: string
    constraints: [not_null, unique]
  - name: birth_date
    type: date
    constraints: [not_null]
  - name: total_spend
    type: decimal(15,2)
    constraints: [gte: 0]
slas:
  freshness: {max_lag_hours: 4}
  completeness: {min_rows: 10000}
semantics:
  ontology_class: "crm:Customer"
  id_mapping: "crm:customerId"
```

Simple C# representation:

```csharp
public class DataContract
{
    public string Name { get; set; } = string.Empty;
    public string Version { get; set; } = string.Empty;
    public string Owner { get; set; } = string.Empty;
    public List<DataFieldContract> Fields { get; set; } = new();
    public SemanticMapping Semantics { get; set; } = new();
}

public class DataFieldContract
{
    public string Name { get; set; } = string.Empty;
    public string Type { get; set; } = string.Empty;
    public bool IsRequired { get; set; }
    public bool IsUnique { get; set; }
}

public class SemanticMapping
{
    public string OntologyClass { get; set; } = string.Empty;
    public string IdentifierProperty { get; set; } = string.Empty;
}
```

Data contracts include schema guarantees, semantic meaning, quality SLAs, ownership, lineage, dependencies, and ontology mappings.

***

### 2.4 Schema Evolution

Source systems change over time. Schema evolution prevents those changes from breaking ETL pipelines.

Common approaches:

- **Schema Registry:** Centralized Avro/Protobuf schema management.
- **Schema-on-Read:** Raw data is stored as-is in Bronze, and schema is applied during transformation.
- **CDC Schema Tracking:** DDL changes are captured and sent to the metadata layer.

Semantic versioning:

- **MAJOR:** Breaking change such as field deletion or type change.
- **MINOR:** Backward-compatible field addition.
- **PATCH:** Constraint or documentation correction.

***

### 2.5 Change Data Capture (CDC)

CDC captures incremental changes without loading the source systems heavily.

Common CDC models:

- Log-based CDC
- Trigger-based CDC
- Timestamp-based CDC
- Event streaming with Kafka and CDC connectors

CDC integration with ontology: changes are written to Bronze, transformed through Silver and Gold, then used to update ontology individuals.

```csharp
public class ChangeEvent<T>
{
    public string SourceSystem { get; set; } = string.Empty;
    public string EntityName { get; set; } = string.Empty;
    public string Operation { get; set; } = string.Empty; // Insert, Update, Delete
    public DateTime OccurredAt { get; set; }
    public T? Before { get; set; }
    public T? After { get; set; }
}
```

***

### 2.6 Fault Tolerance and Resilience

Reliable ETL architecture assumes failure is a normal operational condition.

Core mechanisms:

- Idempotent processing
- Checkpoint-based recovery
- Circuit breaker pattern
- Dead letter queue
- Graceful degradation
- Retry with exponential backoff

***

### 2.7 Orchestration

Orchestration schedules ETL workflows, manages dependencies, monitors SLAs, and coordinates retries.

Common tools:

| Tool | Model | Strength |
|------|-------|----------|
| Apache Airflow | DAG-based | Mature ecosystem |
| Prefect | Flow/task model | Dynamic pipelines |
| Dagster | Asset-centric | Built-in observability |
| dbt | SQL-first | Modular transformation and lineage |
| Spark / Delta Live Tables | Batch + streaming | Big data and ACID lakehouse support |

***

### 2.8 Data Quality and Validation

Quality dimensions:

- Completeness
- Accuracy
- Consistency
- Freshness
- Uniqueness
- Validity

SHACL validates RDF graphs against shapes:

```turtle
ex:CustomerShape a sh:NodeShape ;
    sh:targetClass crm:Customer ;
    sh:property [
        sh:path crm:customerId ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:string
    ] ;
    sh:property [
        sh:path crm:totalSpend ;
        sh:minInclusive 0 ;
        sh:datatype xsd:decimal
    ] .
```

Similar idea in C#:

```csharp
public class CustomerShapeValidator
{
    public List<string> Validate(CleanCustomer customer)
    {
        var errors = new List<string>();

        if (string.IsNullOrWhiteSpace(customer.CustomerId))
        {
            errors.Add("CustomerId is required.");
        }

        if (customer.TotalSpend < 0)
        {
            errors.Add("TotalSpend cannot be negative.");
        }

        return errors;
    }
}
```

The difference: a C# validator runs inside one application; SHACL is a standard validation language over RDF graphs.

***

### 2.9 Metadata Management and Data Lineage

Metadata makes ETL observable and governable.

Types of metadata:

- Technical metadata
- Operational metadata
- Business metadata
- Semantic metadata

Lineage tracks the path from source system to final semantic object:

![Data lineage](diagrams/svg-en/08-data-lineage.svg)

Lineage answers:

> "Which source table, transformations, business rules, and ontology mappings produced this customer segment in the report?"

***

### 2.10 Observability

ETL observability monitors pipeline behavior, data quality, metadata changes, and system health.

Key signals:

- Freshness
- Volume anomalies
- Schema drift
- Transformation correctness
- Lineage integrity
- SLA compliance

Common tools include Monte Carlo, Acceldata, Atlan, dbt Cloud Observability, and Datadog.

***

### 2.11 Architecture Patterns

#### Lambda Architecture

Combines batch and speed layers. It is useful when both historical accuracy and low-latency processing are required, but it often creates two code paths.

#### Kappa Architecture

Uses streaming as the single processing model. Historical reprocessing is done by replaying the stream.

#### Microservice-Based ETL

Each transformation step is an independent containerized service. This supports independent scaling and deployment, often coordinated through Kubernetes and Kafka.

#### Hub-and-Spoke

A centralized ETL hub manages many source and target spokes. It improves governance but can become a bottleneck.

***

### 2.12 Security and Compliance

Security components:

- Least privilege
- TLS encryption
- Secrets vault
- PII masking
- RBAC
- Encryption at rest
- Audit trail

Ontology integration: if an ontology property is tagged as PII, the ETL pipeline can automatically trigger masking or tokenization rules.

***

### 2.13 Cost Optimization

Cost controls:

- Incremental loading
- Partition-aware processing
- Compute-storage separation
- Cold data archiving
- Push-down optimization

***

## Section 3: Integration Points Between Ontology and ETL

### 3.1 Semantic ETL Flow

Ontology-aware ETL follows this flow:

1. Source data from ERP, CRM, IoT, APIs, files, and databases.
2. Bronze raw storage.
3. Silver normalization, cleaning, SHACL validation, and data quality checks.
4. Gold business enrichment and aggregation.
5. Ontology layer with RDF instances, knowledge graph, SPARQL endpoint, and reasoning.
6. Consumers such as BI tools, AI/ML pipelines, APIs, and downstream ETL.

### 3.1.1 End-to-End Mini Example: From Source Record to Ontology Instance

![Semantic ETL flow](diagrams/svg-en/09-semantic-etl-flow.svg)

```csharp
public class CustomerToOntologyMapper
{
    public List<RdfTriple> Map(CustomerProfile profile)
    {
        var subject = $"crm:Customer_{profile.CustomerId}";

        return new List<RdfTriple>
        {
            new()
            {
                Subject = subject,
                Predicate = "rdf:type",
                Object = "crm:Customer"
            },
            new()
            {
                Subject = subject,
                Predicate = "crm:fullName",
                Object = profile.FullName
            },
            new()
            {
                Subject = subject,
                Predicate = "crm:segment",
                Object = $"crm-segment:{profile.Segment}"
            },
            new()
            {
                Subject = subject,
                Predicate = "crm:isHighValue",
                Object = profile.IsHighValue.ToString()
            }
        };
    }
}
```

This example shows:

- ETL standardizes source field names.
- Gold adds business meaning.
- Ontology mapping converts the business object into RDF triples.
- The knowledge graph can now relate this customer to other concepts.

### 3.2 Mapping Strategies

| Strategy | Description | Usage |
|----------|-------------|-------|
| **Top-Down** | Design ontology first, then load data | New system development |
| **Bottom-Up** | Infer schema from existing data, then refine ontology | Legacy integration |
| **Meet-in-the-Middle** | Ontology and data evolve in parallel | Mixed environments |
| **Virtual Mapping (Ontop)** | Query relational data through ontology without physical copy | Read-only semantic access |

### 3.3 AI Readiness

Ontology + ETL architecture should also prepare for AI use cases:

- **RAG:** LLMs retrieve context from the ontology.
- **MCP:** AI agents connect to SPARQL endpoints and structured tools.
- **Knowledge Graph Embeddings:** Graph data becomes ML features.
- **Semantic Search:** Search by concept, not only by keyword.
- **Text2SPARQL:** Natural language queries are converted into SPARQL.

***

## Section 4: Technology Selection Guide

### 4.1 Ontology Component Matrix

| Component | Open Source Options | Enterprise Options |
|-----------|---------------------|--------------------|
| Ontology Editor | Protégé, VocBench | TopBraid, metaphactory |
| Triple Store | Apache Jena, Virtuoso CE | GraphDB Enterprise, Stardog, Amazon Neptune |
| Reasoning Engine | HermiT, ELK, Pellet | GraphDB Reasoner, Stardog Reasoner |
| SPARQL Endpoint | Apache Jena Fuseki, Virtuoso | GraphDB, Stardog, Blazegraph |
| Mapping | Ontop, RMLMapper, YARRRML | Informatica, Talend Semantic |
| Governance | Community tooling | metaphactory, Collibra, Poolparty |
| Validation | Apache Jena SHACL | TopBraid SHACL, Stardog |

### 4.2 ETL Component Matrix

| Component | Open Source | Managed / Cloud |
|-----------|-------------|-----------------|
| Orchestration | Apache Airflow, Prefect, Dagster | Astronomer, Prefect Cloud, Azure Data Factory |
| Streaming | Apache Kafka, Apache Flink | Confluent, AWS Kinesis, Azure Event Hubs |
| CDC | Debezium, Maxwell's Daemon | AWS DMS, Qlik Replicate |
| Transformation | dbt, Apache Spark | dbt Cloud, Databricks, Snowflake |
| Data Quality | Great Expectations, Soda Core | Monte Carlo, Acceldata |
| Metadata / Lineage | OpenMetadata, DataHub | Collibra, Alation, Azure Purview |
| Schema Registry | Confluent Schema Registry | AWS Glue Schema Registry |

***

## Section 5: Implementation Roadmap

### Phase 1 — Foundation (0-3 Months)

1. Design the upper ontology with core domain classes and relationships.
2. Build the business glossary for the most critical 50-100 terms.
3. Install a triple store and expose a SPARQL endpoint.
4. Configure the Bronze raw data layer.
5. Write data contracts for the most critical 5-10 sources.

### Phase 2 — Growth (3-9 Months)

1. Build Silver transformation pipelines and SHACL validation.
2. Develop R2RML/Ontop mappings.
3. Integrate CDC for at least one critical source.
4. Activate reasoning and write inference rules.
5. Establish lineage infrastructure with OpenMetadata or DataHub.
6. Create the ontology governance model.

### Phase 3 — Maturity (9-18 Months)

1. Build the Gold layer and AI-ready semantic layer.
2. Create data contracts for all source systems.
3. Add observability for anomaly detection and SLA monitoring.
4. Detect schema drift automatically.
5. Build an NLP-to-SPARQL query interface.
6. Integrate MCP-based AI agents.

***

## Conclusion and Critical Success Factors

Success requires both technical architecture and organizational alignment:

1. **Model reality, not systems.**
2. **Use real data early and validate early.**
3. **Start small and grow gradually.**
4. **Create a feedback loop with stakeholders.**
5. **Use open standards such as RDF, OWL, SPARQL, SHACL, and SKOS.**
6. **Design ETL pipelines with resilience first.**
7. **Prepare the semantic layer for AI, RAG, and agent integrations.**

---

## Glossary

| Concept | Short Explanation | Simple Analogy |
|---------|-------------------|----------------|
| Ontology | A semantic model of concepts, relationships, and rules | Machine-readable business dictionary |
| Knowledge Graph | Connected data built according to an ontology | A semantic network of concepts and instances |
| RDF Triple | Subject-predicate-object information sentence | "Customer placed order" |
| Class | Entity or concept type | C# `Customer` class |
| Individual | Concrete instance of a class | `Customer_1001` |
| Object Property | Relationship between two entities | `Customer -> Orders` |
| Data Property | Literal value of an entity | `Customer.FullName` |
| OWL | Rich ontology and reasoning language | Rule-based domain model |
| SHACL | RDF graph validation language | Standard validator |
| SPARQL | RDF graph query language | SQL for graphs |
| SKOS | Taxonomy and controlled vocabulary model | Segment/category tree |
| Reasoner | Engine that derives implicit facts | Automatic classifier |
| Semantic ETL | ETL that connects data to ontology meaning | Translating raw data into enterprise language |
| Data Contract | Agreement between producer and consumer | API contract for data |
| Lineage | Path from source to target | Data family tree |
| Observability | Monitoring pipeline and data health | ETL health dashboard |

---

## References

1. [Enterprise Ontology - LEADing Practice](https://www.leadingpractice.com/enterprise-standards/enterprise-engineering/enterprise-ontology/)
2. [Ontology vs. Semantic Layer: Differences & How to Choose](https://atlan.com/know/ontology-vs-semantic-layer/)
3. [The Ontology system - Palantir](https://palantir.com/docs/foundry/architecture-center/ontology-system/)
4. [Ontology design: Best practices and anti-patterns - Palantir](https://www.palantir.com/docs/foundry/ontology/ontology-best-practices-and-anti-patterns)
5. [RDF 1.1 Concepts and Abstract Syntax - W3C](https://www.w3.org/TR/rdf11-concepts/)
6. [SKOS Simple Knowledge Organization System Reference - W3C](https://www.w3.org/TR/skos-reference/)
7. [Shapes Constraint Language (SHACL) - W3C](https://www.w3.org/TR/shacl/)
8. [SPARQL Query Language for RDF - W3C](https://www.w3.org/TR/rdf-sparql-query/)
9. [Reasoning with Big Knowledge Graphs - Ontotext](https://www.ontotext.com/blog/reasoning-with-big-knowledge-graphs/)
10. [ETL Architecture and Design Patterns - Matillion](https://www.matillion.com/blog/etl-architecture-design-patterns-modern-data-pipelines)
