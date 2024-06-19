# The REA model
The REA model gets rid of many accounting objects that are not necessary in the computer age. Most visible of these are debits and credits, double-entry bookkeeping disappears in an REA system. Many general ledger accounts also disappear, at least as persistent objects; e.g., accounts receivable or accounts payable. The computer can generate these accounts in real time using source document records. They become views on the data.

**REA treats the accounting system as a virtual representation of the actual business.** In other words, it creates computer objects that directly represent real-world-business objects. In computer science terms, REA is an ontology. The real objects included in the REA model are:

- goods, services or money, i.e., **resources**
- business transactions or agreements that affect resources, i.e., **events**
- people or other human agencies (other companies, etc.), i.e., **agents**

These objects contrast with conventional accounting terms such as asset or liability, which are less directly tied to real-world objects. **For example, a conventional accounting asset such as goodwill is not an REA resource.**

There is a separate REA model for each business process in the company. A business process roughly corresponds to a functional department, or a function in Michael Porter's value chain. Examples of business processes would be sales, purchases, conversion or manufacturing, human resources, and financing.

At the heart of each REA model there is usually **a pair of events, linked by** an exchange relationship, typically referred to as **the "duality" relation. One of these events usually represents a resource being given away or lost, while the other represents a resource being received or gained.** For example, in the sales process, one event would be "sales"—where goods are given up—and the other would be "cash receipt", where cash is received. These two events are linked: a cash receipt occurs in exchange for a sale, and vice versa. The duality relationship can be more complex, e.g., in the manufacturing process, it would often involve more than two events (see Dunn et al. [2004] for examples).

##The basic REA model

![image](https://github.com/bartbink/bartbink.github.io/assets/17751851/5263848f-2178-4c04-83b2-63ff7a4def6c)

This is the basic REA model consisting of the entities needed for recording the minimal information of two linked events, the exchange of two recourses with the same value to the agents. With this model the following advantages can be recognised:  

**1. Comprehensive View of Business Processes:** Unlike traditional accounting models that focus primarily on financial transactions and their impacts on the financial statements, the REA model provides a more holistic view of business events by capturing both the financial and non-financial aspects of business events.
**2. Event-Oriented Approach:** At the heart of the REA model is its emphasis on events that change resources. This helps in understanding how resources are used in business processes and the roles of various agents (like people or departments) involved in these processes.
**3. Dual Representation of Every Transaction:** The REA model employs a dual event approach where every transaction is represented by at least two events: one decrementing an economic resource and another incrementing it. This dual nature mirrors the double-entry system of accounting but is modeled in a way that directly reflects the actual business processes.
**4. Integration and Flexibility:** Since it models economic phenomena (resources, events, agents) rather than just financial outcomes, the REA model can be integrated more easily with other business information systems like ERP systems. This integration supports better data consistency across different departments.
**5. Adaptability to Various Business Scenarios:** The flexibility of the REA model allows it to be adapted to a wide range of industries and transactions, making it not just limited to accounting but useful in other domains like inventory management, human resources, and supply chain management.
**6. Scalability and Update Capability:** The model can be scaled up or down based on business needs and is conducive to updates and changes in business processes without requiring a complete redesign of the system.

These features make the REA model particularly powerful for organizations looking to have a database that does more than just comply with accounting standards but also aids in comprehensive business process management.

A clearer picture is shown below when two events are recorded.

![image](https://github.com/bartbink/bartbink.github.io/assets/17751851/12612d27-60d2-40ce-b3ee-48f2dfe4d910)


