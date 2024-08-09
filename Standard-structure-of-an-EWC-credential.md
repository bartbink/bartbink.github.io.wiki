# Combining JSON and JSON-LD:
In this approach, you have a hybrid structure where credentialSubject is defined in JSON-LD, allowing it to participate in the linked data ecosystem, while the rest of the schema remains in standard JSON. This approach is proposed for it to encapsulate the benefits of linked data  while keeping the overall document structure familiar and compatible with standard JSON tools.  

***
## INTERMEZZO
JSON-LD provides all the benefits of regular JSON with the added advantages of semantic meaning, data linking, and enhanced interoperability. It is particularly valuable in environments where data needs to be integrated across different systems, or where the data should be made part of the global web of data. Its backward compatibility with JSON also makes it easy to adopt without disrupting existing systems.

***

## Example: LPID credential

This is an example of the LPID credential with the `CredentialSubject` in Json-LD. 

```json
{
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "title": "EWC - Legal PID",
    "description": "Schema for Legal PID - EWC WP3",
    "type": "object",
    "properties": {
        "issuer_name": {
            "description": "Name of issuer from the MS that issued the ODI instance",
            "type": "string"
        },
        "issuer_id": {
            "description": "ODI Id of the issuing authority. (Business register identifier for BRIS)",
            "type": "string"
        },
        "issuer_country": {
            "description": "Alpha-2 country code, as defined in ISO 3166-1, of the issuing country or territory.",
            "type": "string",
            "minLength": 2,
            "maxLength": 2
        },
        "issuance_date": {
            "description": "Date and possibly time of issuance",
            "type": "string",
            "format": "datetime"
        },
        "expiry_date": {
            "description": "Date and possibly time of ODI expiration",
            "type": "string",
            "format": "datetime"
        },
        "authentic_source_id": {
            "description": "ODI Id of the issuing authority. (Business register identifier for BRIS)",
            "type": "string"
        },
        "authentic_source_name": {
            "description": "Name of issuer from the MS that issued the ODI instance",
            "type": "string"
        },
# LPID itself
        "credentialSubject": {
            "@context": {
                "EUID" : {
                  "@id" : "http://kvk.nl/data/ODI#EUID",
                  "@type" : "http://www.w3.org/2001/XMLSchema#ID"
                         },
                "label" : {
                  "@id" : "http://www.w3.org/2000/01/rdf-schema#label"
                         },
            "id": "ODI:b81d8d28-9de1-4f1b-b2b3-e64d56b50a03",
            "rdf:type" : {"@id" : "ODI:LPID"},
            "EUID" : "NL-NHR.67435955",
            "rdfs:label" : "Example B.V.",
        },
# end of LPID itself
        "credentialStatus": {
            "description": "Defines suspension and/or revocation details for the issued credential. Further redefined by the type extension",
            "type": "object",
            "properties": {
                "id": {
                    "description": "Exact identity for the credential status",
                    "type": "string",
                    "format": "uri"
                },
                "type": {
                    "description": "Defines the revocation type extension",
                    "type": "string"
                }
            },
            "required": [
                "id",
                "type"
            ]
        },
        "credentialSchema": {
            "description": "One or more schemas that validate the Verifiable Credential.",
            "anyOf": [
                {
                    "$ref": "#/$defs/credentialSchema"
                },
                {
                    "type": "array",
                    "items": {
                        "$ref": "#/$defs/credentialSchema"
                    }
                }
            ]
        }
    },
    "required": [
        "credentialSubject",
        "credentialStatus",
        "credentialSchema",
        "issuer_name",
        "issuer_id",
        "issuer_country",
        "issuance_date",
        "expiry_date",
        "authentic_source_id",
        "authentic_source_name"
    ],
    "$defs": {
        "credentialSchema": {
            "description": "Contains information about the credential schema on which the issued credential is based",
            "type": "object",
            "properties": {
                "id": {
                    "description": "References the credential schema stored on the Trusted Schemas Registry (TSR) on which the Verifiable Authorisation is based on",
                    "type": "string",
                    "format": "uri"
                },
                "type": {
                    "description": "Defines credential schema type",
                    "type": "string",
                    "enum": [
                        "FullJsonSchemaValidator2021"
                    ]
                }
            },
            "required": [
                "id",
                "type"
            ]
        }
    }
}
```