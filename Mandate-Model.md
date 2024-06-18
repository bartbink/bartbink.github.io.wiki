# General Mandate Model

![!02 MandateKnowledgeMinimalGraph](https://github.com/bartbink/bartbink.github.io/assets/17751851/8d3f5ec1-052a-49dd-9433-2b2f65f398fc)


The Generalised Mandate Model is designed to represent various types of mandates and transferred powers. Modeling the transfer of power from one person to another requires at least three entities: the person transferring the power (Mandator), the person receiving the power (Mandatee), and an entity representing the power itself (Mandate). This model distinguishes between different types of mandates, such as power of attorney, delegation, signatory rights, and others, by further modeling attributes and additional entities.

In the UML diagram, the Mandator and Mandatee entities represent the individuals involved in the mandate transfer. These roles are always performed by natural persons, not legal entities. A natural person must agree or sign as either the Mandator or Mandatee. If a natural person is signing on behalf of a company, they do so in their role or position within that company.

The Mandate entity represents the power or mandate itself. It has at least three mandatory attributes:

1. `name`: The name or title of the mandate, reflecting its essence.
2. `description`: A detailed description of the mandate, intended for human interpretation.
3. `startDate`: The date on which the mandate becomes valid and effective.

To ensure that the mandate can be processed by a computer system and to clearly identify the target or subject of the mandate, an additional mandatory entity is defined: Domain. The Domain entity can represent a company, for example, in the case of a CEO's mandate.

These are the minimal entities required for the Generalised Mandate Model:

**Mandator**
- **Purpose**: The party that issues the mandate, granting certain powers to another entity.

**Mandatee**
- **Purpose**: The recipient of the mandate, who is authorized to act on behalf of the Mandator.

**Mandate**
- **Attributes**:
 - `name`: The name of the mandate, stating the essence of it.
 - `description`: A description of the mandate itself, to be interpreted by a person.
 - `startDate`: Defines the start of the validity period for the mandate.