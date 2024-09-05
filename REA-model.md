![image](https://github.com/bartbink/bartbink.github.io/assets/17751851/5263848f-2178-4c04-83b2-63ff7a4def6c)
# The REA model
The REA model gets rid of many accounting objects that are not necessary in the computer age. Most visible of these are debits and credits, double-entry bookkeeping disappears in an REA system. Many general ledger accounts also disappear, at least as persistent objects; e.g., accounts receivable or accounts payable. The computer can generate these accounts in real time using source document records. They become views on the data.

**REA treats the accounting system as a virtual representation of the actual business.** In other words, it creates computer objects that directly represent real-world-business objects. In computer science terms, REA is an ontology. The real objects included in the REA model are:

- goods, services or money, i.e., **resources**
- business transactions or agreements that affect resources, i.e., **events**
- people or other human agencies (other companies, etc.), i.e., **agents**

These objects contrast with conventional accounting terms such as asset or liability, which are less directly tied to real-world objects. **For example, a conventional accounting asset such as goodwill is not an REA resource.**

There is a separate REA model for each business process in the company. A business process roughly corresponds to a functional department, or a function in Michael Porter's value chain. Examples of business processes would be sales, purchases, conversion or manufacturing, human resources, and financing.

At the heart of each REA model there is usually **a pair of events, linked by** an exchange relationship, typically referred to as **the "duality" relation. One of these events usually represents a resource being given away or lost, while the other represents a resource being received or gained.** For example, in the sales process, one event would be "sales"—where goods are given up—and the other would be "cash receipt", where cash is received. These two events are linked: a cash receipt occurs in exchange for a sale, and vice versa. The duality relationship can be more complex, e.g., in the manufacturing process, it would often involve more than two events (see Dunn et al. [2004] for examples).

## The basic REA model

![image](https://github.com/bartbink/bartbink.github.io/assets/17751851/5263848f-2178-4c04-83b2-63ff7a4def6c)

This is the basic REA model consisting of the entities needed for recording the minimal information of two linked events, the exchange of two recourses with the same value to the agents. With this model the following advantages can be recognised:  

**1. Comprehensive View of Business Processes:** Unlike traditional accounting models that focus primarily on financial transactions and their impacts on the financial statements, the REA model provides a more holistic view of business events by capturing both the financial and non-financial aspects of business events.  
**2. Event-Oriented Approach:** At the heart of the REA model is its emphasis on events that change resources. This helps in understanding how resources are used in business processes and the roles of various agents (like people or departments) involved in these processes.  
**3. Dual Representation of Every Transaction:** The REA model employs a dual event approach where every transaction is represented by at least two events: one decrementing an economic resource and another incrementing it. This dual nature mirrors the double-entry system of accounting but is modeled in a way that directly reflects the actual business processes.  
**4. Integration and Flexibility:** Since it models economic phenomena (resources, events, agents) rather than just financial outcomes, the REA model can be integrated more easily with other business information systems like ERP systems. This integration supports better data consistency across different departments.  
**5. Adaptability to Various Business Scenarios:** The flexibility of the REA model allows it to be adapted to a wide range of industries and transactions, making it not just limited to accounting but useful in other domains like inventory management, human resources, and supply chain management.  
**6. Scalability and Update Capability:** The model can be scaled up or down based on business needs and is conducive to updates and changes in business processes without requiring a complete redesign of the system.  

These features make the REA model particularly powerful for organizations looking to have a database that does more than just comply with accounting standards but also aids in comprehensive business process management.  

A typical REA model transaction involving the delivery and payment events, along with the associated agents and resources is drawn below: 

![image](https://github.com/bartbink/bartbink.github.io/assets/17751851/12612d27-60d2-40ce-b3ee-48f2dfe4d910)

### Agents:

Agent 1 and Agent 2 represent the entities involved in the transaction. For instance, Agent 1 could be the seller (store), and Agent 2 could be the buyer (customer).  
### Events:

**Delivery Event:** This event represents the transfer of the Inventory Resource (e.g., Coca-Cola) from the seller to the buyer.  
**Payment Event:** This event represents the transfer of the Money Resource (cash or credit) from the buyer to the seller.
### Resources:

**Inventory Resource:** This represents the goods being exchanged (e.g., a bottle of Coca-Cola).  
**Money Resource:** This represents the payment for the goods.  
### Duality:

The Duality relationship links the Delivery Event and the Payment Event, indicating that these events are economically related and part of the same transaction.  
## An example of a grocer buying a supply of apples and making a tax reservation.
A greengrocer buys a supply of 200 apples from the wholesaler. The stock of the greengrocer grows from 150 apples to 350 apples. The price paid for the 200 apples is 20 euro incl tax. So the EURO stock goes from €1357.75 to €1337.75. But then, the greengrocer needs to adjust his TAX reservation. The current reservation is still €0.00. As he paid the wholesaler €20.00 with 6% VAT, he expects a tax return of €1.20. So from his TAX reservation stock he initiates a reservation event for €1.20 to his general EURO stock.  

![image](https://github.com/bartbink/bartbink.github.io/assets/17751851/402d28e4-813d-4caa-8138-e8ab0e6c0322)

Let's break down the REA model diagram for the greengrocer example and ensure it captures the transaction accurately. Here's a step-by-step review:

### Diagram Breakdown
**Top Section: Purchase of Apples**  
**Economic Resource:**  
> Initial:150 apples  
> Change: +200 apples (indicating the purchase of new stock)  
  
**Economic Event:** Delivery of 200 apples  
**Agent (Seller):** Wholesaler (role: seller)  
**Agent (Buyer):** Greengrocer (role: buyer)  
**Duality:** Links the delivery event and payment event  
**Payment Event:** Payment of €20.00 to the wholesaler  
**Resource:** Money stock  
> Initial: €1357.75  
> Change: -€20.00 (indicating the payment made)  
  
**Bottom Section: VAT Adjustment**  
**Economic Resource:**  
**General stock:**  
> Initial: €1337.75  
> Change: +€1.20 (indicating the VAT return expected)  
  
**Economic Event:** Reservation for VAT return  
**Agent (VAT Stock):** TAX office (role: VAT stock)  
**Agent (General Stock):** Greengrocer (role: general stock)  
**Duality:** Links the reservation event with the adjustment in the VAT stock  
**Reservation Event:** €1.20 reservation from VAT stock to the general stock  
**Resource:** VAT stock  
> Initial: €0.00  
> Change: -€1.20 (indicating the reservation of VAT return)  

Labeling different money stocks and agents in the REA ecosystem requires clear and consistent naming conventions to ensure clarity and avoid confusion. Here's how you can approach this:

## Labeling Money Stocks  
### General Principles:  

> Use specific names to clearly identify different money stocks.  
Indicate the purpose or nature of each money stock to distinguish them from one another.  
  
**Examples:**  
  
> **Cash on Hand:** For physical cash held by the business.  
**Bank Account:** For money held in a bank account. If there are multiple bank accounts, use specific names or numbers (e.g., Bank Account 1, Bank Account 2).  
**Sales Revenue:** For money received from sales transactions.  
**Expense Account:** For money reserved or used for expenses.  
**Tax Reserve:** For money set aside for tax payments or expected tax returns.  
**Accounts Receivable:** For money owed to the business by customers.  
**Accounts Payable:** For money the business owes to suppliers.  
  
## Labeling Agents  
### General Principles:  
  
> Use descriptive labels that clearly indicate the role and identity of each agent.  
If an agent can have multiple roles (e.g., a person who can be both a buyer and a seller), specify the role in the context of each transaction.  
  
**Examples:**  
  
> **Agent (Buyer):** Greengrocer in the context of purchasing apples.  
**Agent (Seller):** Wholesaler in the context of selling apples.  
**Agent (Tax Authority):** Tax office involved in tax transactions.  
**Agent (Customer):** End customer purchasing goods from the greengrocer.  
**Agent (Supplier):** Supplier providing goods or services to the business.  

# The REA Graph

![image](https://github.com/bartbink/bartbink.github.io/assets/17751851/4025b053-8c81-4622-8373-f3d83d66ce21)

