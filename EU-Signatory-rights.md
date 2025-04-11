# Comprehensive Description of the Signatory Rights Model

## Overview

The Signatory Rights model is another specialized implementation of the general authorization framework, specifically designed to formalize and document who has the legal right to sign on behalf of a legal entity. Unlike the Power of Attorney model, this implementation focuses on the direct representation rights of board members that are typically registered with official business registries or chambers of commerce.

This model captures the essential governance structure where shareholders or association members (governance rights holders) appoint board members who then have the authority to represent and sign for the company. The model focuses on the core legal and governance aspects, omitting more detailed scope restrictions since these are typically not registered in official business registries.

The following class names have been changed to fit the context:


| Authorisation model           | Signatory rights     | Remark.                     |
|-------------------------------|----------------------|-----------------------------|
| Registered_organisation (all) | 
| Authorisation                 |
| Post_                         |
| Role_                         |
| Person_                       |
| Witness                       |
| Assignment_rule |
| Post |
| Role                         |
| Person                       |
| Scope |
| Restriction |
| Financial_restriction |
| Code_list |




![image](https://github.com/user-attachments/assets/943e4d3d-249d-43ad-895e-75abcba7029d)

> NOTE: The diagram uses an underscore at the end of some class names to easily read the diagram, Post and Post_ for instance. In reality these classes are the same.

## Core Classes and Their Purpose

### Legal_entity Class
- **Purpose**: Represents the organization being governed and represented
- **Key Attributes**:
  - Statutory name
  - Kind of legal entity
  - Identifiers (KVK number, EUID)
- **Significance**: The legal entity that board members will have the right to represent

### Governance_rights_holder Class
- **Purpose**: Represents the ultimate source of authority within the organization
- **Key Attributes**:
  - Code and name
  - Associated person and role
  - Organizational affiliation
- **Significance**: Shareholders (for companies) or members (for associations) who have the authority to appoint board members

### Signatory_right Class
- **Purpose**: Represents a board member's authority to represent and sign for the legal entity
- **Key Attributes**:
  - Name (typically "the board member is entitled to represent the legal entity on his/her own")
  - State (active/inactive)
  - Start/end dates
  - Delegable flag
  - Including responsibility flag
  - Is appointed by (link to governance rights holders)
- **Significance**: The formal authorization that gives a board member signatory power

### Signatory_rule Class
- **Purpose**: Defines how the signatory right can be exercised
- **Key Attributes**:
  - Legal representation flag (set to Y)
  - Joint approval flag (N for sole representation, Y for joint representation)
  - Joint type (typically "Alone" for sole representation)
  - Number of assignees parameters
- **Significance**: Specifies whether the board member can sign alone or must sign jointly with others

### Board_member Class
- **Purpose**: Represents the position that receives signatory rights
- **Key Attributes**:
  - Code and name
  - Associated person and title
  - Organizational affiliation
- **Significance**: The organizational position that can exercise signatory rights

### Law Class
- **Purpose**: Provides the legal foundation for the signatory rights
- **Key Attributes**:
  - Jurisdiction
  - Code and name (identifying the specific legal basis)
- **Significance**: Ensures signatory rights have proper legal standing

### Document Class
- **Purpose**: Stores formal evidence of the signatory rights
- **Key Attributes**:
  - Code and name (identifying the document)
- **Significance**: References official documentation like board resolutions or registry filings

### Person and Person_ Classes
- **Purpose**: Represent individuals on either side of the signatory rights relationship
- **Key Attributes**:
  - Identifying information (names, birth date)
- **Significance**: Connect the model to actual individuals (board members and governance rights holders)

### Title Class
- **Purpose**: Defines the board member's role within the legal entity
- **Key Attributes**:
  - Code and name
  - Organizational context
- **Significance**: Specifies the official position (e.g., CEO, CFO, Board Member)

### Role_ Class
- **Purpose**: Defines the governance rights holder's role
- **Key Attributes**:
  - Code and name
  - Organizational context
- **Significance**: Specifies the role of shareholders or members

### Witness Class
- **Purpose**: Represents entities that observe or attest to the signatory rights
- **Key Attributes**:
  - Can be held by either a person or a post
- **Significance**: Provides additional verification for signatory assignments

### Optional Scope-Related Classes
While typically not registered in business registries, the model includes optional scope and restriction classes that can be used for internal governance:

#### Scope Class
- **Purpose**: Defines optional boundaries on signatory powers
- **Key Attributes**:
  - Name
  - Associated restrictions
- **Significance**: Can define additional limitations on signatory authority

#### Restriction Class and Subclasses
- **Purpose**: Define specific limitations that can be applied to signatory rights
- **Subclasses**:
  - Financial_restriction
  - Code_list (with further specializations: NACE, eService, Region)
- **Significance**: Allow for fine-grained control of signatory authority

## Key Relationships

1. **Legal_entity to Signatory_right**:
   - Legal_entity has_authorisations 0..n Signatory_right
   - Establishes that a legal entity grants signatory rights

2. **Governance_rights_holder to Signatory_right**:
   - Signatory_right is_appointed_by 1..n Governance_rights_holder
   - Identifies who appointed the board member with signatory rights

3. **Signatory_right to Law**:
   - Signatory_right is_grounded_in 0..n Law
   - Identifies the legal basis for the signatory authority

4. **Signatory_right to Signatory_rule**:
   - Signatory_right has_rule 1 Signatory_rule
   - Specifies how the signatory authority must be exercised

5. **Signatory_rule to Board_member**:
   - Signatory_rule is_appointed_to 1..n Board_member
   - Specifies which board members receive signatory rights

6. **Board_member to Person**:
   - Board_member held_by_person 0..1 Person
   - Connects board positions to actual individuals

7. **Board_member to Title**:
   - Board_member has_title 0..n Title
   - Associates board members with their official titles

8. **Governance_rights_holder to Person_**:
   - Governance_rights_holder held_by_person 0..1 Person_
   - Connects governance positions to actual individuals

9. **Governance_rights_holder to Role_**:
   - Governance_rights_holder has_role 0..n Role_
   - Specifies the role of shareholders or members

10. **Signatory_right to Document**:
    - Signatory_right is_documented_in 0..1 Document
    - References the official documentation of signatory rights

11. **Signatory_right to Witness**:
    - Signatory_right is_witnessed_by 0..n Witness
    - Identifies who witnessed the signatory right assignment

12. **Optional Scope Relationships**:
    - Signatory_right has_scope 0..1 Scope
    - Scope has_restriction 0..n Restriction
    - Can provide additional constraints when needed

## Chain of Authority

The Signatory Rights model implements a clear chain of authority:

1. **Ultimate Source of Authority**: Governance rights holders (shareholders/members)
   
2. **Authorization Chain**:
   - Governance Rights Holders → Board Members (with appropriate Signatory Rules)
   - Establishes board members' legitimate right to represent the entity
   
3. **Verification Elements**:
   - Legal grounding through the Law class
   - Documentation through the Document class
   - Witness attestation through the Witness class

## Practical Applications

The Signatory Rights model is particularly valuable for:

1. **Official Registration**: Creating standardized records for business registries and chambers of commerce

2. **Corporate Governance**: Establishing clear rules about who can sign for the company

3. **Third-Party Verification**: Allowing external parties to verify who has the authority to bind the company

4. **Compliance**: Ensuring proper documentation of representation rights

5. **Legal Certainty**: Providing clarity on who can legally represent the organization

## Distinctions from Power of Attorney

Unlike the Power of Attorney model, the Signatory Rights model:

1. **Focuses on Direct Authority**: Represents rights directly granted by the organization's ultimate authority holders

2. **Has Limited Scope Information**: Typically registers only whether signing must be done jointly or individually

3. **Is Publicly Registered**: Designed to align with information maintained in official business registries

4. **Represents Organizational Structure**: Directly reflects the governance structure of the organization

The model provides a structured way to implement and verify signatory rights that balances simplicity (for registration purposes) with proper governance controls.