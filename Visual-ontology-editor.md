# Requirements for an app to visually edit ontologies.

The name is Triple Tinker it is a professional development tool for managing semantic models (ontologies), with capabilities for editing RDF(S), SHACL, and OWL models. It includes features like standards-based development, re-use of legacy models, visualization, diagram editing, refactoring, consistency checking, debugging, reasoning, SHACL support, and support for both Graph/RDF and SQL database back-ends. It is similarity to TopBraid Composer and Protégé. the diagram is generated from the turtle file like in PlantUML. The diagram can also be edited like diagrams in NodeRed.

The file types Triple Tinker handles (.rdf, .rdfs, .ttl, .nt, .jsonld) and mentioned the ability to import additional formats through Import wizards.

The user interface components of Triple Tinker, including the Project Explorer, Classes, Properties, and Associations views, Instances, Details view, Code view, Diagram view, and SPARQL view.

An example Turtle file is:
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix base: <http://example.org/base#> .

base:anything rdf:type base:Class, sh:NodeShape ;
skos:prefLabel "Anything"@en ;
skos:definition "is everything."@en ;
rdfs:isDefinedBy base: ;
rdfs:subClassOf rdfs:Resource .

base:role rdf:type base:Class, sh:NodeShape ;
skos:prefLabel "Role"@en ;
skos:definition "is a..."@en ;
rdfs:isDefinedBy base: ;
base:isFulfilledBy base:Person,
base:Role ;
rdfs:subClassOf base:Anything ;
sh:property [
sh:path base:isFulfilledBy ;
sh:minCount 1 ;
sh:or (
[ sh:class base:Person ]
[ sh:class base:Role ]
)
] .

base:person rdf:type base:Class, sh:NodeShape ;
skos:prefLabel "Person"@en ;
skos:definition "is a..."@en ;
rdfs:isDefinedBy base: ;
rdfs:subClassOf base:Anything .

Triple Tinker with a modern, professional interface. Here's what's included:

Core Features:

Split view between Code and Diagram editors
TTL content editing with syntax highlighting
Interactive graph visualization using ReactFlow
Project explorer sidebar
State management with Zustand
UI Components:

Professional header with view toggles
Clean, minimal sidebar with project navigation
Full-screen editor views
Modern, accessible color scheme
Technical Stack:

N3 for RDF parsing
ReactFlow for diagram visualization
Zustand for state management
Tailwind CSS for styling
This is the foundation - we can now add more features like:

File import/export
SHACL validation
Advanced graph visualization
Ontology reasoning
SPARQL querying