
![image](https://github.com/user-attachments/assets/07f18da7-2801-4712-9c90-fa9cc25658f2)


# Full Mandate model with restrictions

Elaborating on the General Mandate model, this comprehensive model encapsulates the full spectrum of components and relationships involved in the creation, execution, and oversight of mandates. The model is designed to ensure clear understanding and enforceability of mandates in various legal, financial, and organizational contexts. Below is a detailed explanation of each component and their roles in the mandate process. 

In the diagram, the Mandator, Mandatee, Domain and Mandate entities are expanded with other entities that are optional to use, to be able to describe an elaborate mandate in a model, so it can be interpreted by the Wallet.  

This model is crafted to provide a robust framework for understanding and implementing mandates, ensuring all aspects are legally sound, clearly defined, and effectively managed. It is suitable for use across various sectors where clear delegation of authority and responsibility is crucial.  
  
  
# Interfaces
## Ground
* **Purpose:** Serves as the foundational legal or procedural basis for the mandate.
* **Importance:** Critical for ensuring that the mandate is legally valid and enforceable. The Ground establishes the mandate’s legitimacy, aligning it with relevant laws and regulations, which is essential for its acceptance and recognition in legal proceedings and practical applications.
* **Note:** Indicates that the ground can relate to legal attributions from the jurisdiction or specific mandates, providing the necessary legal underpinning.  
  
## Mandator

## Mandatee

## Witness

## Subject

# Classes
## Mandate

## Document

## Restriction

# Specific Restriction Subclasses
## Financial Restriction

## eService Restriction

## NACE-Restriction

## Company Restriction

## Region Restriction

# Relationships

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
