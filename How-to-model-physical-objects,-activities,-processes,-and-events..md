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
Take tis one step at a time. Analogue to the classification of life, where humans can be defined al the way to the root "life", other objects like a pump (we will use pump a lot as a starting point and example) can be defined all the way back to the root class. This means we nee some root class followed by some distinct classes that kickstarts the hierarchy. The top of the hierarchy is a long debated issue and knows a lot of different, often philosophical, root classes. Here we will be practical, and introduce classes as we need them, giving them a place in the hierarchy according to their definition and properties.
Now this is important, properties are inherited through the classification hierarchy. This means that when defining a property, it must be placed as high in the hierarchy as possible to avoid defining the same property twice. So the classification hierarchy is actually a way of bookkeeping properties. That is why the definition of a class is so important.
Also a class can be divided into subclasses on different characteristics, this means that classes should be distinct from one and other in the same devision criterium. They can overlap in other devisions. An example is how to classify "entity": it can be classified as a technical entity or functional entity. An other way is a planned entity or realised entity. Yet another way to subclass entity is object and activity. These three ways distinct between the two devisions, but not between the different ways of subclassing. This is because the subclassing is done over different dimensions. These dimensions can overlap. Let's take a bridge in The Netherlands as an example. The bridge is a realised entity as it is really in the landscape. it is also a technical entity, not a functional one. and last it is an object and not an activity. 

This chapter explores several advanced concepts that are crucial for creating robust and flexible models: the distinctions between Functions, Roles, and Activities, and the nuanced use of relational expressions such as "can have," "shall have," and "has." These concepts, inspired by the Gellish modeling method, can be applied in modern ontology frameworks using RDF(S) and SHACL.
## Functions, Roles, and Activities
Understanding the differences between functions, roles, and activities is crucial for accurate modeling of complex systems.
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