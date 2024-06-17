Mandate model is a model
![!02 MandateKnowledgeGraph](https://github.com/bartbink/bartbink.github.io/assets/17751851/f3a7e7da-1b1e-4571-9e1d-4a9814a366e9)
# Generalised Mandate Model

## Interfaces

### Ground
- **Purpose**: Acts as the legal or procedural foundation for the mandate.
- **Note**: "Can be an attribution of rules from the Jurisdiction or a mandate," clarifying that it relates to the legal grounding of the mandate.

### Mandator
- **Purpose**: The party that issues the mandate, granting certain powers to another entity.

### Mandatee
- **Purpose**: The recipient of the mandate, who is authorized to act on behalf of the Mandator.

### Witness
- **Purpose**: Observes and verifies the issuance and potentially the execution of the mandate, adding a layer of trust and verification.

### Subject
- **Purpose**: Represents the subject matter or domain to which the mandate applies.

## Classes

### Document
- **Purpose**: Contains the formal documentation of the mandate, likely including terms, conditions, and other relevant details.

### Restriction
- **Purpose**: Acts as a superclass for specific types of restrictions that can be applied to a mandate, ensuring certain limits are respected within the mandate's execution.

### Mandate
- **Attributes**:
  - `state`: Status of the mandate (e.g., active, suspended).
  - `startDate` and `endDate`: Define the validity period of the mandate.
  - `delegable`: Whether the mandate can be delegated further.
  - `including responsibility`: Whether responsibilities are included within the mandate.
  - `joint approval`: Requirement for joint approval in decision-making.
  - `jointType`: Specifies how joint decisions are made (alone, by all, one of, majority, or at least a certain number).
  - `number of mandatees`: Indicates how many individuals or entities are designated as Mandatees.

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
