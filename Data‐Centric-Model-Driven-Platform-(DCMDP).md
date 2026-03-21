"The Model is the Application"

We are going to write the specs of a new model driven application. The model will start real meta, it will be a RDF(S) + SHACL based model with the BFO top ontology to bootstrap the model. This means we need to define general stuff first.
Per use case or behaviour we need to extend the ontology and then define the application profile. To accomplish this we need an elaborate ontology editor with two enviroments, the first is the ontology editor with two views to start with:
- a source code (TURTLE) editor
- a graphical editor.

The source code editor will be similar to TopBraid Composer ME and PROTÉGÉ.

The graphical editor will be Express-G. This is better than a UML inspired editor, so no UML.

Each application profile is a projection or part of the ontology to fit a particular use. Uses will vary from:
- IDEF0 design (https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub183.pdf)
- Accounting based on REA (https://github.com/bartbink/bartbink.github.io/wiki/REA-model)
- Hamburger modelling; Functional Unit and Technical solution (https://www.researchgate.net/publication/273126714_General_AEC_reference_model_GARM_an_aid_for_the_integration_of_application_specific_product_definition_models)
- Project Management based on Prince II (https://www.itu.int/en/testweb/v6master/training/Documents/PRINCE2.pdf)

The philosophy is described here: https://datacentricmanifesto.org