# Comprehensive Description of the General Authorisation Model

## Overview

The General Authorisation Model is a comprehensive blueprint framework designed to manage, track, and verify the flow of authority within organisations. It creates a structured representation of how power and responsibilities are delegated from the ultimate source of authority (shareholders or a general assembly) through various organisational positions, with appropriate controls and documentation.

The model's key strength is its ability to establish and verify complete chains of authority, allowing any authorisation to be traced back to its legitimate source.

This general model serves as the foundation for various context-specific implementations such as signatory rights, mandates, and powers of attorney - each using a subset of the classes and potentially different naming conventions. For example, in a power of attorney context, the Post_ (Assignor) becomes "Principal," Post (Assignee) becomes "Attorney," Authorization becomes "Power of Attorney," and Assignment_rule becomes "Representation rule." Despite these contextual variations in terminology and scope, all these implementations share the same fundamental structure for tracking and verifying delegated authority.

![image](https://github.com/user-attachments/assets/f77e35a2-fff9-4ed3-b0be-60c3e02fc5cd)

> NOTE: The diagram uses an underscore at the end of some class names to easily read the diagram, Post and Post_ for instance. In reality these classes are the same.

## Core Classes and Their Purpose

### Authorisation Class
- **Purpose**: Represents a specific permission or right granted from one position to another
- **Key Attributes**:
  - Name (identifies the specific permission)
  - State (active/inactive)
  - Start/end dates (temporal boundaries)
  - Delegable flag (controls whether it can be further delegated)
  - Including responsibility flag (indicates if responsibility transfers with authority)
- **Significance**: Central entity that connects assignors, assignees, rules, and limitations

### Assignment_rule Class
- **Purpose**: Defines the specific constraints on how an authorisation can be exercised
- **Key Attributes**:
  - Legal representation flag (indicates if it confers legal representational power)
  - Joint approval parameters (specifies if multiple assignees must act together)
  - Joint type (alone, all, majority, etc.)
  - Number of required assignees (x of y people must approve)
- **Significance**: Ensures proper governance through structured approval requirements

### Ground Class
- **Purpose**: Provides the legal or policy foundation that justifies an authorisation
- **Key Attributes**:
  - Code and name (identifying the specific legal basis)
- **Significance**: Ensures all authorisations have proper legal standing or policy justification

### Witness Class
- **Purpose**: Represents entities that attest to or validate an authorisation
- **Key Attributes**:
  - Can be held by either a person or a post in an organisation
  - May have an associated role
- **Significance**: Adds accountability and verification to the authorisation process

### Document Class
- **Purpose**: Stores formal evidence and documentation of an authorisation
- **Key Attributes**:
  - Code and name (identifying the document)
- **Significance**: Provides official record for audit, compliance, and verification

### Scope Class
- **Purpose**: Defines the precise boundaries and limitations of an authorisation
- **Key Attributes**:
  - Name
  - Associated restrictions
- **Significance**: Ensures authorisations have well-defined constraints

## Organisational Entities

### Registered_organisation Class
- **Purpose**: Represents the legal entity within which authorisations operate
- **Key Attributes**:
  - Statutory name
  - Identifiers (EUID, KVK number)
- **Significance**: Provides the organisational context for the authorisation framework

### Post Class (Assignee)
- **Purpose**: Represents positions that receive and can exercise authorisations
- **Key Attributes**:
  - Code and name
  - Associated person and role
  - Organisational affiliation
- **Significance**: The operational entity that uses the granted authorisations

### Post_ Class (Assignor)
- **Purpose**: Represents positions that have the power to grant authorisations
- **Key Attributes**:
  - Same structure as Post, but represents the "giving" side
- **Significance**: Represents the authority to delegate powers to others

### Person and Person_ Classes
- **Purpose**: Represent individuals on either side of the authorisation relationship
- **Key Attributes**:
  - Identifying information (names, birth date)
- **Significance**: Connect the authorisation model to actual individuals

### Role and Role_ Classes
- **Purpose**: Define the functional responsibilities associated with positions
- **Key Attributes**:
  - Name
  - Organisational context
- **Significance**: Provide context for what responsibilities are associated with authorisations

## Restriction Classes

### Restriction (Abstract Parent Class)
- **Purpose**: Base class for various types of authorisation limitations

### Financial_restriction Class
- **Purpose**: Limits authorisations based on monetary values
- **Key Attributes**:
  - Amount, frequency, currency
- **Significance**: Controls financial risks through explicit authorisation boundaries

### Code_list and Derived Classes
- **Purpose**: Provide standardised categorisations for different restriction types
- **Derived Classes**:
  - **NACE**: Industry classification restrictions
  - **eService**: Service type restrictions (Buy, Sell, Pay, Issue, Decide)
  - **Region**: Geographic restrictions (State, Province, Municipality)
  - **Registered_organisation_**: restrictions to operate only with specific Organisations
- **Significance**: Enable precise definition of what activities an authorization covers

> NOTE: the code lists can be extended with any code list agreed between the assignor and assignee. Key is to utilise standard code lists as much as possible.

## Key Relationships

1. **Organisation to Authorisation**: 
   - Registered_organisation has 0..n Authorisations
   - Establishes organisational ownership of authorisations

2. **Authorisation to Assignor**: 
   - Authorisation is_assigned_by 1..n Post_
   - Identifies who granted the authorisation

3. **Authorisation to Assignee** (via Assignment Rule): 
   - Authorisation has_rule 1 Assignment_rule which is_assigned_to 1..n Post
   - Specifies who can exercise the authorisation and under what conditions

4. **Authorisation Constraints**:
   - Authorisation is_grounded_in 0..n Ground, and optionally a higher Authorisation (not drawn in diagram)
   - Authorisation is_witnessed_by 0..n Witness
   - Authorisation is_documented_in 0..1 Document
   - Authorisation has_scope 0..1 Scope (which has_restriction 0..n Restriction)
   - Provides the complete context, limitations and evidence for the authorisation

5. **Position to Individual**:
   - Post and Post_ held_by_person 0..1 Person/Person_
   - Post and Post_ has_role 0..1 Role/Role_
   - Connect organisational positions to people and responsibilities

## The Authorisation Chain

The model supports a complete chain of authority where:

1. **Ultimate Authority Source**: Shareholders (for capital companies) or General Assembly (for associations) hold initial authority

2. **Delegation Chain**:
   - Shareholders/Assembly → Initial Posts (Board/Executives)
   - Initial Posts delegate to operational positions
   - Those positions may further delegate (if authorized)

3. **Verification Mechanism**:
   - Any authorization can be traced back through its complete chain
   - Each link has proper documentation, witnesses, and scope limitations
   - The delegation capability is explicitly controlled at each step

4. **Governance Features**:
   - Joint approval requirements can be specified at each level
   - Temporal limitations through start/end dates
   - Explicit documentation requirements
   - Responsibility transfer control

## Applications

This model is particularly valuable for:

1. **Regulatory Compliance**: Ensuring proper delegation and documentation of authority

2. **Verification**: Allowing relying parties to verify claimed authority

3. **Risk Management**: Controlling what authority can be exercised by whom

4. **Governance**: Establishing clear lines of accountability and responsibility

5. **Audit**: Providing complete historical records of authorisations

> Note: the model can also be used outside organisational contexts, in for instance:
> * lasting power of attorney
> * court appointed deputy
> * financial guardian
> * deputy for personal welfare

The model's strength lies in its comprehensive representation of not just who has authority, but where it came from, who witnessed it, what evidence exists, and what limitations apply.