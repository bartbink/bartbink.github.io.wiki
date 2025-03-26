# Comprehensive Description of the Power of Attorney Model

## Overview

The Power of Attorney (PoA) model is a specialized implementation of the general authorization framework, designed specifically to formalize and document the delegation of legal authority from one party (Principal) to another (Attorney). This model implements a two-part structure: first establishing the Principal's own authority (Entitlement), and then creating the actual delegation of power (Power of Attorney).

The model maintains the core chain-of-authority concept from the general framework while using domain-specific terminology and focusing on the elements most relevant to legal representation. It creates a verifiable chain that allows any claimed authority to be traced back to its legitimate source.

![image](https://github.com/user-attachments/assets/5bbde741-f3df-419a-a62d-9682d26a5c33)

> NOTE: The diagram uses an underscore at the end of some class names to easily read the diagram, Title and Title_ for instance. In reality these classes are the same.

## Model Structure

The PoA model consists of two connected parts that together form a complete chain of authority:

1. **Entitlement Part**: Establishes that the Principal has the authority to represent the Legal Entity
2. **Power of Attorney Part**: Documents the actual delegation of authority from the Principal to the Attorney

## Core Classes and Their Purpose

### Part 1: Entitlement Classes

#### Legal_entity Class
- **Purpose**: Represents the organization or legal person being represented
- **Key Attributes**:
  - Statutory name
  - Kind of legal entity
  - Identifiers (KVK number, EUID)
- **Significance**: The original source of authority that will be represented

#### Entitlement Class
- **Purpose**: Represents the Principal's right to act on behalf of the Legal Entity
- **Key Attributes**:
  - Name (typically "the principal is entitled to represent the legal entity on his/her own")
  - State (active/inactive)
  - Start/end dates
  - Delegable flag (set to Y to enable creation of PoA)
  - Including responsibility flag
- **Significance**: Establishes the Principal's legitimate authority to delegate

#### Law Class
- **Purpose**: Provides the legal foundation that justifies the Principal's authority
- **Key Attributes**:
  - Jurisdiction
  - Code and name (identifying the specific legal basis)
- **Significance**: Ensures the Principal's authority has proper legal standing

#### Representation_rule Class
- **Purpose**: Defines the constraints on how the Principal's authority can be exercised
- **Key Attributes**:
  - Legal representation flag (set to Y)
  - Joint approval flag (N for sole representation, Y for joint representation)
  - Joint type (typically "Alone" for sole representation)
  - Number of assignees
- **Significance**: Specifies whether the Principal can act alone or requires joint approval

#### Post_or_Principal Class
- **Purpose**: Represents the position or role that has authority to represent the Legal Entity
- **Key Attributes**:
  - Code and name
  - Associated person and title
  - Organizational affiliation
- **Significance**: The entity that receives authority from the Legal Entity and will delegate it further

#### Person Class
- **Purpose**: Represents the individual acting as the Principal
- **Key Attributes**:
  - Identifying information (names, birth date)
- **Significance**: The actual individual who holds the Principal position

#### Title Class
- **Purpose**: Defines the Principal's role within the Legal Entity
- **Key Attributes**:
  - Name
  - Organizational context
- **Significance**: Provides context for the Principal's authority within the organization

### Part 2: Power of Attorney Classes

#### Power_of_attorney Class
- **Purpose**: Represents the actual delegation of authority from Principal to Attorney
- **Key Attributes**:
  - Name (typically "one authorized representative")
  - State (active/inactive)
  - Start/end dates
  - Delegable flag (controls whether Attorney can further delegate)
  - Is assigned by (reference to Principal)
- **Significance**: The formal transfer of authority that empowers the Attorney

#### Representation_rule_ Class
- **Purpose**: Defines how the Attorney's delegated authority can be exercised
- **Key Attributes**:
  - Legal representation flag (set to Y)
  - Joint approval flag (N for sole representation, Y for joint representation)
  - Joint type (typically "Alone" for sole representation)
  - Number of assignees
- **Significance**: Specifies whether multiple Attorneys must act jointly or can act alone

#### Attorney Class
- **Purpose**: Represents the position receiving the delegated authority
- **Key Attributes**:
  - Code and name
  - Associated person and title
  - Organizational affiliation
- **Significance**: The entity that receives and can exercise the delegated authority

#### Person_ Class
- **Purpose**: Represents the individual acting as the Attorney
- **Key Attributes**:
  - Identifying information (names, birth date)
- **Significance**: The actual individual who holds the Attorney designation

#### Title_ Class
- **Purpose**: Defines the Attorney's role
- **Key Attributes**:
  - Name
  - Organizational context
- **Significance**: Provides context for the Attorney's position

#### Scope_of_representation Class
- **Purpose**: Defines the precise boundaries of the Attorney's authority
- **Key Attributes**:
  - Name
  - Associated restrictions
- **Significance**: Ensures the delegated powers have clear limitations

#### PoA_representation Class
- **Purpose**: Lists specific activities the Attorney is authorized to perform
- **Key Attributes**:
  - Coded list of specific powers (e.g., formation of companies, registration of branches)
- **Significance**: Provides detailed enumeration of permitted activities

## Key Relationships

### Entitlement Relationships
1. **Legal_entity to Entitlement**:
   - Legal_entity has_authorisations 0..n Entitlement
   - Establishes that a legal entity grants entitlements

2. **Entitlement to Law**:
   - Entitlement is_grounded_in 0..n Law
   - Identifies the legal basis for the Principal's authority

3. **Entitlement to Representation_rule**:
   - Entitlement has_rule 1 Representation_rule
   - Specifies how the Principal's authority must be exercised

4. **Representation_rule to Post_or_Principal**:
   - Representation_rule is_assigned_to 1..n Post_or_Principal
   - Specifies which positions can represent the Legal Entity

5. **Post_or_Principal to Person**:
   - Post_or_Principal held_by_person 0..1 Person
   - Connects organizational positions to actual individuals

6. **Post_or_Principal to Title**:
   - Post_or_Principal has_title 0..n Title
   - Associates positions with organizational roles

### Power of Attorney Relationships
1. **Power_of_attorney to Post_or_Principal**:
   - Power_of_attorney is_assigned_by 1 Post_or_Principal
   - Identifies who granted the power of attorney

2. **Power_of_attorney to Representation_rule_**:
   - Power_of_attorney has_rule 1 Representation_rule_
   - Specifies how the Attorney's authority must be exercised

3. **Representation_rule_ to Attorney**:
   - Representation_rule_ is_granted_to 1 Attorney
   - Specifies who receives the delegated authority

4. **Attorney to Person_**:
   - Attorney held_by_person 0..1 Person_
   - Connects Attorney positions to actual individuals

5. **Attorney to Title_**:
   - Attorney has_title 0..n Title_
   - Associates Attorney with organizational roles

6. **Power_of_attorney to Scope_of_representation**:
   - Power_of_attorney has_scope 0..1 Scope_of_representation
   - Defines the boundaries of the delegated authority

7. **Scope_of_representation to PoA_representation**:
   - Scope_of_representation has_restriction 0..n PoA_representation
   - Lists specific activities the Attorney can perform

8. **Power_of_attorney to Law**:
   - Power_of_attorney is_grounded_in 0..n Law
   - Identifies the legal basis for the delegation

9. **Power_of_attorney to Entitlement**:
   - Power_of_attorney is_grounded_in 0..n Entitlement
   - Establishes that the PoA is based on the Principal's legitimate authority

## Chain of Authority

The model implements a complete chain of authority where:

1. **Source of Authority**: The Legal Entity possesses original authority

2. **Entitlement Chain**:
   - Legal Entity → Principal (with appropriate Representation Rules)
   - Establishes Principal's legitimate right to represent the entity

3. **Delegation Chain**:
   - Principal → Attorney (with appropriate Representation Rules and Scope)
   - Transfers specific powers from Principal to Attorney

4. **Verification Mechanism**:
   - Attorney's authority can be traced back to Principal
   - Principal's authority can be traced back to Legal Entity
   - Each link has proper legal grounding

## Applications

This Power of Attorney model is particularly valuable for:

1. **Legal Compliance**: Ensuring proper delegation follows all legal requirements

2. **Cross-border Transactions**: Creating standardized powers of attorney that work across different jurisdictions

3. **Authority Verification**: Allowing third parties to verify claimed authority

4. **Limited Delegation**: Precisely controlling what powers are granted to attorneys

5. **Audit & Governance**: Maintaining clear records of who can act on behalf of an organization

The model provides a structured way to implement legal delegation that balances flexibility with proper controls, ensuring both practical utility and regulatory compliance.