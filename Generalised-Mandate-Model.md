
![!02 MandateKnowledgeMinimalGraph](https://github.com/bartbink/bartbink.github.io/assets/17751851/1b83897a-58d6-4458-9383-4b8564f334fa)

# Generalised Mandate Model

The Generalised Mandate Model defines a credential and designed to represent various types of authority, mandates and transferred powers. **Modelling any credential requires all information in the credential to be explicit and unambiguous!** This is arguably the mods important rule for semantic modelling of credentials.

Modelling the mandate model for stating authority or the transfer of power from one person to another, requires at least three entities: the person transferring the power (Mandator), the person receiving the power (Mandatee), and an entity representing the power itself (Mandate). This model distinguishes between different types of mandates, such as authority, power of attorney, delegation, signatory rights, and others, by further modelling attributes and additional entities.

In the diagram, the Mandator and Mandatee entities represent the individuals involved in the mandate transfer. These roles are always performed by natural persons, not legal entities. A natural person must agree or sign as either the Mandator or Mandatee. If a natural person is signing on behalf of a company, they do so in their role or position within that company.

The Mandate entity represents the power or mandate itself. It has at least three mandatory attributes:
* name: The name or title of the mandate, reflecting its essence.
* description: A detailed description of the mandate, intended for human interpretation.
* startDate: The date on which the mandate becomes valid and effective.

To ensure that the mandate can be processed by a computer system and to clearly identify the target or subject of the mandate, an additional mandatory entity is defined: Domain. The Domain entity can represent a company, for example, in the case of a CEO's mandate.
These are the minimal entities required for the Generalised Mandate Model:

## Mandator
- **Purpose**: The party that issues the mandate, stating or granting certain powers to the Mandatee.
- **Contextual Role**: This could be an individual, an individual representing a corporate entity, or an individual representing a governmental body that has the authority to declare or delegate responsibilities and/or rights to another party. The mandator is crucial as the initiator of the mandate's lifecycle.
- **Importance**: Critical in defining the source of authority for the mandate and **establishing accountability at the beginning of the mandate chain**.


## Mandatee
- **Purpose**: The recipient of the mandate, who is authorized to act by law or on behalf of the Mandator, depending on the context.
- **Contextual Role**: The mandatee is used for persons that are given certain powers, duties or rights via authority or under the mandate. They are responsible for carrying out the tasks or exercising the rights as stipulated in the mandate.
- **Importance**: Fundamental for operationalising the mandate, as mandatees are the actors who implement or act upon the terms and conditions set forth.


## Mandate
- **Purpose**: represents the power or mandate itself, naming and describing the scope and terms of the transferred authority.
- **Contextual Role**: Acts as the central entity in the model, detailing the specifics of the mandate such as its validity period (start and end dates). It serves as the contractual basis between the Mandator (Principal) and Mandatee (Agent or Attorney in fact). Not all kinds of conditions of a mandate can be modelled, these conditions are described and can not be machine interpretable.
- **Importance**: Fundamental to the functionality of the entire model, as it not only anchors the terms and scope of the delegated powers but also provides the framework within which these powers can be exercised responsibly and legally. It ensures clarity and enforceability of the agreement.
- **Attributes**:
  - `name`: The name of the mandate, stating the essence of it.
  - `description`: A description of the mandate itself, to be interpreted by a person.
  - `startDate`: Defines the start of the validity period for the mandate.

## Domain
- **Purpose**: defines what or whom the mandate applies to. The Domain entity can, for instance, represent a company or organisation, to which the transferred powers apply.
- **Contextual Role**: This is limited to an organisation at this moment, but could represent a range of entities depending on the mandate's nature, such as specific tasks, projects, roles, rights, or physical assets. The domain specifies the scope and focus of the mandate, delineating the boundaries of the mandatee's authority or responsibility.
- **Importance**: Essential for clarity and specificity in the mandate, as it directs and confines the mandatee’s actions.




### Witness
- **Purpose**: Observes and verifies the issuance and potentially the execution of the mandate, adding a layer of trust and verification.

## Classes

### Document
- **Purpose**: Contains the formal documentation of the mandate, likely including terms, conditions, and other relevant details.

### Restriction
- **Purpose**: Acts as a superclass for specific types of restrictions that can be applied to a mandate, ensuring certain limits are respected within the mandate's execution.


## Specific Restriction Subclasses

### FinancialRestriction
- **Attributes**:
  - `amount`, `frequency`, `currency`: Define financial limits and the frequency of financial transactions or responsibilities, tailored to different currencies.

### NACERestriction
- **Methods**:
  - `selectInstance(A Agriculture, Forestry and Fishing)`: Specifies allowable industries or sectors for the mandate, based on the NACE classification system.

### eServiceRestriction
- **Methods**:
  - `selectInstance(Buy, Sell, Pay, Issue, Revoke, Decide)`: Defines permissions related to electronic services or actions.

### CompanyRestriction
- **Attributes**:
  - `EUID`, `statutairyName`: Relates the mandate to specific companies, identified by their European Union Identifier and legal names.

### RegionRestriction
- **Methods**:
  - `selectInstance(State, Province, Municipality)`: Restricts or specifies the geographical scope of the mandate.

## Relationships
- **Mandate to Mandator**: Mandate is provided by one or more Mandators.
- **Mandate to Witness**: Mandate may be witnessed by zero or more Witnesses.
- **Mandate to Ground**: Mandate is based on zero or one legal Ground.
- **Mandate to Subject**: Mandate applies to one or more Subjects.
- **Mandate to Document**: Mandate is defined in zero or more Documents.
- **Mandate to Mandatee**: Mandate is designated for one or more Mandatees.
- **Subject to Restriction**: Subjects can have zero or more Restrictions.

## Styling
- **Background Color**: Light yellow for visual clarity.
- **Arrow Color**: Sea green, distinguishing relationships visually.
- **Border Color**: Dark red, providing a visual boundary and emphasis.
