
![image](https://github.com/user-attachments/assets/7b4045d1-9328-4a90-8c6c-c197e2abd1d0)


The provided diagram outlines draft version of the EWC-UBO Credential model for the sharing of Ultimate Beneficial Owners (UBOs) within an entity. The model covers the key elements required according to BORIS. The visual layout is easy to understand (for me at least), providing a solid foundation for implementation in a registration system.  
  
* The credential layout is based on the Company Certificate credential provided as a first draft.
* The Credential entities and relations are inspired by BORIS. The attribute notation is/should be conform the EU Core Vocabularies.

## Concerns:
* The credential layout is copied from the first draft of Company Credential. The layout needs to be verified to be according the ARF.
* All attributes, also the metadata attributes need to follow EU Core Vocabulary definitions where possible.

The primary elements and their relationships are described below:

## Key Classes and Attributes

1. **UBOCredentialsOfAPerson**
   - Represents the credentials of a person related to UBO registration.
   - **Attributes:**
     - `issuer_name`: Name of the credential issuer.
     - `issuer_id`: Identifier of the issuer.
     - `issuer_country`: Country of the issuer.
     - `issuance_date`: Date and time of issuance.
     - `expiry_date`: Date and time of expiry.
     - `authentic_source_id`: ID of the authentic source.
     - `authentic_source_name`: Name of the authentic source.
   - **Associations:**
     - Connected to `CredentialStatus` and `CredentialSchema`.
     - Contains `CredentialSubject`.

2. **CredentialSubject**
   - Represents the subject of the credential.
   - **Attributes:**
     - `BeneficialOwner`: Represents the beneficial owner.
     - `ofLPID`: Linked Party Identifier.
     - `registrationDate`: Date of registration.
     - `inactiveDate`: Date of inactivity.
     - `lastChangeDate`: Date of last change.
     - `natureAndExtentOfInterest`: Array describing the nature and extent of interest.
     - `ownershipType`: Enum indicating the type of ownership (direct, indirect, both).
     - `legallntermediaries`: Legal intermediaries involved.
     - `ownershipStructure`: Structure of ownership.
     - `PEPStatus`: Politically Exposed Person status.
     - `specificMention`: Boolean for specific mention.
     - `registrationComments`: Comments on registration.
     - `registrationDocuments`: Documents related to registration.
   - **Associations:**
     - Connected to `NaturalPerson`, `LPID`, and `NatureAndExtentOfInterest`.

3. **NatureAndExtentOfInterest**
   - Describes the nature and extent of the interest held by the beneficial owner.
   - **Attributes:**
     - `natureOfIterestHeld`: Enum indicating the nature of interest (control through ownership, voting rights, senior management position, other means).
     - `extent`: Float indicating the extent of the interest.
     - `extentDescription`: Description of the extent.

4. **LPID**
   - Represents a linked party identifier.
   - **Attributes:**
     - `EUID`: European Unique Identifier.
     - `StatutoryName`: Statutory name of the entity.

5. **NaturalPerson**
   - Represents a natural person who is the beneficial owner.
   - **Attributes:**
     - `dateOfBirth`: Date of birth.
     - `placeOfBirth`: Location of birth.
     - `citizenship`: Jurisdiction of citizenship.
     - `residency`: Jurisdiction of residency.
     - `domicile`: Address of domicile.
     - `tin`: Tax Identification Number.
     - `naturalPersonNumber`: Natural person number.
     - `identificationDocumentNumber`: ID document number.
     - `isAlive`: Boolean indicating if the person is alive.
     - `firstNames`: First names.
     - `surname`: Surname.
   - **Associations:**
     - Connected to `IdentificationDocument`.

6. **IdentificationDocument**
   - Represents identification documents.
   - **Attributes:**
     - `IDDocumentType`: Enum indicating the type of document (ID, passport, driver's license).

7. **CredentialStatus**
   - Represents the status of the credential.
   - **Attributes:**
     - `id`: URI of the status.
     - `type`: Type of status.

8. **CredentialSchema**
   - Represents the schema of the credential.
   - **Attributes:**
     - `id`: ID of the schema.
     - `type`: Type of schema.

## Associations and Relationships

- **UBOCredentialsOfAPerson** is the main class that connects to `CredentialSubject`, `CredentialStatus`, and `CredentialSchema`.
- **CredentialSubject** links to `NaturalPerson`, `LPID`, and `NatureAndExtentOfInterest`.
- **NaturalPerson** is associated with `IdentificationDocument`.

## The draft in J-son

The J-son draft is not yet in J-son LD, but in J-son for now.



