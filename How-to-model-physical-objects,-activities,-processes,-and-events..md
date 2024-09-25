# Advanced Concepts in Information Modeling
## Introduction
In the realm of information modeling, precision and clarity are paramount. How do we model physical objects, activities, processes and evens? It is not comprehensive but covers classification, relationships, processes and activities. Also geometric and spatial information capturing. There is one important rule and that is that all information is defined once and reused multiple times by reference to the first mention.
This is achieved by making use of a class hierarchy where a subclass inherits characteristics of the whole superclass tree above it. This is the Classification Hierarchy.
we will use a hierarchical structure for classifying objects. Every individual object must be classified by a concept from a class in the Classification Hierarchy. This allows for inheritance of properties and relationships from more general classes to more specific ones.

There are more hierarchies than the classification hierarchy, we will discuss:
* property hierarchy: Properties, including relationships between classes, themselves can be organised hierarchically. This is the next important hierarchy besides the classification hierarchy.
* composition hierarchy. Objects can be decomposed into parts, creating a hierarchical structure.
* processes and activities. Processes and activities are modeled hierarchically, with higher-level processes decomposed into sub-processes or activities. This is also a decomposition hierarchy.
* sequential hierarchy. sequential in time, order of things, activities and processes.

# Classification Hierarchy
Take this one step at a time. Just as humans can be classified in the hierarchy of life, down to the root category of "life," other objects, such as a pump (which we will frequently use as an example), can also be classified down to their root class. This means that we need a root class, followed by distinct classes that establish the hierarchy. 

The top of this hierarchy is often a subject of philosophical debate, with many different proposed root classes. However, in this context, we will take a practical approach, introducing classes as needed and placing them in the hierarchy based on their definitions and properties.

It is important to note that properties are inherited through the classification hierarchy. This means that when defining a property, it should be placed as high up in the hierarchy as possible to avoid duplicating the same property in multiple places. Therefore, the classification hierarchy serves as a system for managing properties efficiently, making the definition of each class crucial.

Additionally, a class can be divided into subclasses based on different characteristics. This means that classes within the same division criterion should be distinct from one another, though they can overlap in other divisions. For example, when classifying an "entity," it can be categorized as either a technical entity or a functional entity. Alternatively, it can be divided into a planned entity or a realized entity. Another way to subclassify "entity" is as an object or an activity. These different subclassifications represent distinct dimensions of division, but they do not necessarily exclude one another, as the dimensions can overlap.

To illustrate, let’s consider a bridge in the Netherlands. The bridge is a realized entity because it physically exists in the landscape. It is also a technical entity, rather than a functional one. Lastly, it is classified as an object, not an activity. 

For the top of the hierarchy we will explore several axioms. These are advanced concepts that are crucial for creating robust and flexible models: the distinctions between Functions, Roles, and Activities and Processes, and the nuanced use of relational expressions such as "can have," "shall have," and "has." These concepts can be applied in modern ontology frameworks using RDF(S) and SHACL.

## Functions and Roles
Understanding the differences between functions and roles is crucial for accurate modelling of complex systems.
### Function
A function is an inherent capability or intended purpose of an object, typically expressed as a combination of a verb and a noun. It represents what the object is designed to do or is capable of doing by its very nature. Functions are permanent, intrinsic characteristics of an object that are closely tied to its classification.
**Example:**
```sh
turtle

ex:Pump ex:hasIntendedFunction ex:FluidPumping .
ex:FluidPumping a ex:Function ;
    rdfs:label "Fluid Pumping" ;
    rdfs:comment "The action of moving fluid by mechanical action" .
```
### Role
A role is a way an object is involved in or used within a specific context, activity, or process. Unlike functions, roles are not inherent to the object but are assigned based on how the object is utilized in a particular situation. Roles can change over time or in different contexts without altering the object's fundamental nature or classification.
**Example:**
```sh
turtle

ex:FeedPump rdfs:subClassOf ex:PumpRole .
ex:PumpRole rdfs:subClassOf ex:Role .
ex:Pump101 ex:hasRole ex:FeedPump ;
    ex:inProcess ex:FeedingProcess1 .
```
## Activity and Process
### Activity
An activity is something that happens or is done, representing a process, action, or occurrence. It can involve various objects playing different roles. Activities are often decomposable into sub-activities and can be part of larger processes.
**Example:**
```sh
turtle

ex:Pumping a ex:Activity ;
    rdfs:subClassOf ex:FluidTransportProcess .
ex:Pump101 ex:performerIn ex:Pumping1 .
ex:Fluid1 ex:subjectIn ex:Pumping1 .
```
## Relational Expressions: Can Have, Shall Have, Has
These expressions allow for nuanced modeling of possibilities, requirements, and actualities.
### Can Have
Expresses possibility or potential. Used for describing general knowledge or capabilities.
**Example:**
```sh
turtle

ex:Pump ex:canHave ex:Capacity .
```
**SHACL constraint:**
```sh
turtle

ex:PumpShape
  a sh:NodeShape ;
  sh:targetClass ex:Pump ;
  sh:property [
    sh:path ex:canHave ;
    sh:minCount 0 ;
  ] .
```
### Shall Have
Expresses requirements or obligations. Used for describing specifications or standards.
**Example:**
```sh
turtle

ex:SafetyValve ex:shallHave ex:PressureRating .
```
**SHACL constraint:**
```sh
turtle

ex:SafetyValveShape
  a sh:NodeShape ;
  sh:targetClass ex:SafetyValve ;
  sh:property [
    sh:path ex:shallHave ;
    sh:minCount 1 ;
    sh:hasValue ex:PressureRating ;
  ] .
```
### Has
Expresses actual possession or characteristic. Used for describing specific instances or facts about individual objects.
**Example:**
```sh
turtle

ex:Pump101 ex:has ex:Capacity100 .
```
**SHACL constraint:**
```sh
turtle

ex:SpecificPumpShape
  a sh:NodeShape ;
  sh:targetClass ex:SpecificPump ;
  sh:property [
    sh:path ex:has ;
    sh:minCount 1 ;
    sh:class ex:Capacity ;
  ] .
```
## Practical Application
By combining these concepts in our information models, we can create more expressive and precise representations of complex systems. For instance, we can model a pump system as follows:

1. Define the function of a pump:
```sh
turtle

ex:Pump ex:hasIntendedFunction ex:FluidPumping .
```
2. Specify potential properties:
```sh
turtle

ex:Pump ex:canHave ex:Capacity .
ex:Pump ex:canHave ex:OperatingPressure .
```
3. Set requirements for specific types:
```sh
turtle

ex:HighPressurePump ex:shallHave ex:PressureRating .
```
4. Describe actual instances:
```sh
turtle

ex:Pump101 a ex:HighPressurePump ;
  ex:has ex:Capacity100 ;
  ex:has ex:PressureRating500 ;
  ex:hasRole ex:FeedPump ;
  ex:performerIn ex:Pumping1 .
```

By using this approach, we create a model that distinguishes between inherent functions, potential properties, required characteristics, and actual data about specific instances. This allows for flexible and precise modeling of complex systems, supporting both general knowledge representation and specific data management.