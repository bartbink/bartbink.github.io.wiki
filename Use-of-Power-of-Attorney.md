# Description
## Scenario: Implementing Mandate Chains in Business Operations

### Background
In business settings, owners often delegate specific tasks to trusted employees to streamline operations and focus on strategic decisions. However, this delegation must be supported by a clear and legally verifiable authorization chain to ensure compliance and legitimacy. 

### Example
Consider a company owner who has full signatory rights but prefers not to manage routine yet important tasks, such as opening bank accounts for the company. The owner decides to delegate this responsibility to their secretary.

### Process
1. **Issuance of Mandate**:
   - The owner issues a mandate to the secretary, empowering her to act on behalf of the company for specific financial tasks.
   - This mandate is formally documented and includes the secretary's rights and limitations.

2. **Bank Verification**:
   - When the secretary approaches the bank to open an account, she presents her power of attorney or mandate document.
   - The bank requires proof not only of this mandate but also verification that the owner, who delegated this power, possesses the authority to do so.

3. **Chaining the Mandate**:
   - To satisfy the bank's requirements, the grounding of the secretary’s mandate includes a reference to the owner’s original mandate or signatory rights.
   - This chain confirms that the owner has full authority over such decisions and has legitimately passed on certain rights to the secretary.

### Conclusion
Mandate chains are essential in business environments to maintain the integrity of delegated tasks. By establishing a clear and verifiable link back to the ultimate holder of rights, companies can ensure that all actions taken under such mandates are both legal and accepted by external entities, such as banks.


# Mandate chaining
This part captures the practical complexities and necessity of establishing a clear, verifiable chain of authority within mandates, especially in business contexts where delegated powers are common. Implementing a "mandate chain" is a robust solution to ensure that each delegation is grounded in legitimate authority.

## Purpose of Mandate Chaining
* **Validation of Authority:** Mandate chaining allows each participant to trace back the source of authority through a clear lineage, ensuring that the mandate has been issued by an individual who legitimately holds the power to delegate those specific rights.
* **Preventing Fraud:** By requiring a chain that connects the Mandatee's authority back to the original holder of the rights, you reduce the risk of fraudulent mandates and unauthorized actions.
* **Legal Compliance:** In many jurisdictions, the legality of actions taken under a mandate can depend heavily on the unbroken and verifiable chain of authorization from the ultimate holder of those rights (such as a company owner).
## Implementation in the Model
* **Use of the Ground Interface:** In the model, the 'Ground' could be expanded to include not just a legal basis, but also references to prior mandates as a legal basis, essentially serving as a link in the mandate chain. This means that for a delegate's mandate, the Ground would include or reference the delegator's full signatory rights.
* **Documentation through the Document Class:** Each mandate, including that of the company owner and the secretary, should be documented formally. This documentation should be comprehensive enough to include the scope of powers granted and the source of these powers.
* **Verification by Witnesses:** Involving witnesses or legal verifications as part of the mandate issuance process can add an additional layer of trust and authenticity to each link in the mandate chain. This is optional, but in some cases legally needed.

The EWC Wallet ecosystem should be able to automatically verify the validity of a mandate chain by checking against mandate credentials in an organisational wallet and could streamline processes where such verifications are frequently required.

# Importance in Practical Scenarios
* **Ease of Business Transactions:** In the scenario, the bank requires proof that the secretary is duly authorized to open a bank account on behalf of the company. A well-established mandate chain helps the bank quickly verify this authority without extensive manual checks.
* **Confidence among Stakeholders:** Clear mandate chains ensure that all stakeholders, including business partners, regulatory bodies, and internal personnel, are confident in the legitimacy of delegated actions, reducing the risk of disputes and compliance issues.
Overall, the concept of a mandate chain is crucial for ensuring the integrity and legality of delegated authorities in a business setting. Enhancing the model to robustly support this concept not only aids in legal compliance but also boosts trust and efficiency in business operations. Your model appears to be on the right path to addressing these needs effectively.

# Prerequisite
* The delegator has been added to the Organisational Wallet and has received a DID.
* The delegator has the required signatory rights or a PoA Credential with the required rights.
* The delegatee has been added to the Organisational Wallet and has received a DID.