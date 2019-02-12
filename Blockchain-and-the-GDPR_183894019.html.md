1.  <span>[Persona Development](index.html)</span>
2.  <span>[Persona Development](Persona-Development_65553.html)</span>

<span id="title-text"> Persona Development : Blockchain and the GDPR </span>
============================================================================

Created by <span class="author"> Codruta Crizboi</span>, last modified on Nov 05, 2018

<span style="color: rgb(128,0,128);">**PRINCIPLES, RIGHTS AND OBLIGATIONS**</span>

-   **Lawfulness, fairness and transparency**
-   **Purpose limitation**
-   **Data minimization**
-   **Accuracy**
-   **Storage limitation** - personal data must be ‘kept in a form which permits identification of data subjects for no longer than is necessary’ for the stated purposes. This makes it unlawful to keep data indefinitely  and means that controllers must be capable of deleting the data when it is no longer  necessary. here too there are some exceptions for archiving in the public interest and for scientific use.
-   **Integrity and confidentiality** - personal data should be ‘processed in a manner that ensures appropriate security’, meaning that controllers have a responsibility to safeguard the personal data they collect, whether against hacks or against accidental loss, destruction or damage. 

*In addition to these principles, the GDPR says that processing can be lawful if a data subject consents to it, as long as such consent is ‘freely  given, specifc, informed and unambiguous’.Once given, the data subject also has the ‘right to withdraw his or her consent at any time’. However, the GDPR specifies a number of grounds on which data controllers have the right to keep and process personal data even without consent. These include where processing is necessary for the performance of a contract, to protect the vital interests of the data subject or someone else, for the performance of a task carried out in the public interest and if necessary for the legitimate interest pursued by the controller.*

<span style="color: rgb(128,0,128);">**IS THERE A GDPR-COMPLIANT BLOCKCHAIN?**</span>

*GDPR compliance is not about the technology, it is about how the technology is used.*

**Public, permissionless blockchains represent the greatest challenges in terms of GDPRcompliance, because of their extremely distributed nature**. 

<span style="color: rgb(128,0,128);">**ACCOUNTABILITY AND ROLES: WHO IS THE CONTROLLER? - ***this debate has not been conclusively settled by the data protection authorities, the EDPB or in court. *</span>

**<span style="color: rgb(0,0,0);">Private, permissioned blockchain networks </span>**<span style="color: rgb(0,0,0);">**lend themselves well to the above approach**. A</span><span style="color: rgb(0,0,0);">s recommended by the french CNIL </span><span style="color: rgb(0,0,0);">blockchain consortiums should identify </span><span style="color: rgb(0,0,0);">the controller or joint controllers as soon as </span><span style="color: rgb(0,0,0);">possible in the project. </span>

<span style="color: rgb(0,0,0);">I**n public, permissionless blockchains**, where </span><span style="color: rgb(0,0,0);">the idea is to replace the traditional client provider </span><span style="color: rgb(0,0,0);">model with one based on collective </span><span style="color: rgb(0,0,0);">processing of data via a shared protocol, the </span><span style="color: rgb(0,0,0);">question of how to identify a data controller is </span><span style="color: rgb(0,0,0);">less straightforward, and the object of debate.</span>

-   <span style="color: rgb(0,0,0);"> it would be desirable that the **protocol developers** who create and maintain open-source blockchain technology, as is the case for example with bitcoin, **should not be considered data controllers**</span>
-   <span style="color: rgb(0,0,0);"> it would be desirable that **the actors who run the blockchain protocol on their computers in order to act as validating nodes or participating nodes in public, permissionless networks should not be considered data controllers either**</span>
-   <span style="color: rgb(255,102,0);"> **even if it were possible to approach the owners of individual nodes with a request to edit or delete data, due to the immutable structure of the data it is very unlikely that they would be able to comply unless they shut themselves down completely.**</span>
-   <span style="color: rgb(0,0,0);"> **network users** who sign and submit transactions to the blockchain network via a node, **because they submit personal data to the blockchain ledger** as part of a business activity, they **are most likely to be considered data controllers**</span>
    -   <span style="color: rgb(0,0,0);">this would include entities that operate software as well as products or services that post personal data onto a blockchain (which is not recommended). However, if they submit their own personal  data for their own personal use, for example to buy or sell crypto-assets, they are likely to fall under the household exemption of the GDPR and may not be considered data controllers.</span>

<span style="color: rgb(128,0,128);">**HOW SHOULD PERSONAL DATA BE ANONYMISED?**</span>

### <span style="color: rgb(51,153,102);">**1. Personal data, pseudoanonymous and anonymous data**</span>

<span style="color: rgb(255,102,0);">**The GDPR applies to processing of personal data unless it has been anonymised; thus, the GDPR does not apply to anonymised data. <span style="color: rgb(0,0,0);">Not only must the anonymisation technique be good enough to make it impossible to identify a natural person through any and all of the means ‘reasonably likely to be used’, the process must also be irreversible. It should not be possible to reconstitute the original data from the </span><span style="color: rgb(0,0,0);">anonymised form.</span>**</span>

<span style="color: rgb(255,102,0);"><span style="color: rgb(0,0,0);"><span style="color: rgb(255,102,0);">**Any techniques that do not meet this standard are considered ‘pseudonymous’, not anonymous**</span>. Pseudonymised data remains subject to GDPR obligations.</span></span>

There are intense debates within the community as to what specific techniques may be used to turn personal data into anonymous data. These debates have not been fully settled by law nor by regulators.

In practical terms, when considering the use of obfuscation, encryption and aggregation techniques to process personal data, **one must evaluate two risks in detail**:
• **Reversal risk**, or the risk that, despite the cryptographic technique used, it is possible to reverse the process and reconstitute the original data, for example by using brute force decryption.
• **Linkability risk**, or the risk that it is possible to link encrypted data to an individual by examining patterns of usage or context, or by comparison to other pieces of information.

### <span style="color: rgb(51,153,102);">**2. Obfuscation of personal addresses**</span>

**<span style="color: rgb(51,153,102);">a. Public keys or addresses on a blockchain are generally personal data</span>**

Since the public key is a long string of quasirandom characters there is, on the surface, no way to tell anything about the owner of the public key from the private key.

**Because on some public blockchains the addresses of the senders and receivers of transactions can be seen by everyone, under the GDPR such addresses would often be considered pseudonymous, especially in cases where there is a clear likability risk.**

If for example someone uses the same address for multiple transactions, then patterns begin to emerge. These patterns can, perhaps combined with other types of information, be used to indirectly identify individuals, and such techniques are indeed already used.

<span style="color: rgb(51,153,102);">**b. Address obfuscation techniques**</span>

<span style="color: rgb(0,0,0);">The most common address obfuscation technique is called a **third-party indirection service**. It consists in asking a third party to aggregate many blockchain transactions and post them to the ledger using their own public key. This is, for example, what sometimes happens when somebody asks an online trading platform to purchase cryptoassets on their behalf. The person’s own single transaction is usually not revealed on the public blockchain.
**Ring signatures** are another technique whereby multiple parties sign a given transaction in such a way that an outsider can be sure that one of the parties is the legitimate signer, but not which one. 
Address obfuscation techniques can be implemented in many ways, and each needs to be examined in detail on a case-by-case basis in light of the GDPR. There are also some blockchain technologies that do not reveal public keys or addresses on the shared ledger.</span>

### <span style="color: rgb(51,153,102);">3. Encryption of personal data</span>

<span style="color: rgb(51,153,102);">**a. A** <span style="color: rgb(51,153,102);">**simplified**</span>** taxonomy of encryption techniques**</span>

-   <span><span style="color: rgb(255,153,0);">**Reversible encryption**</span>. Reversible encryption involves scrambling a piece of data in such a way that its contents cannot be understood. Only the person in possession of the encryption key can decrypt it. There are various types of reversible encryption, such as symmetric encryption (the same key is used for encryption and decryption) and asymmetric encryption (different keys are used, also referred above as public/private key encryption).</span>
-   <span><span style="color: rgb(255,153,0);">**Hashing (non-reversible encryption)**</span>. Blockchains make heavy use of hashes. a cryptographic hash is a mathematical technique that allows you to generate a unique, fixed length string of characters from any set of digital data. There is no limit to how large a file you can hash. Whether  it’s a short note or the complete contents of the internet, when you run the hashing function you will always get a unique text phrase of a certain fixed length, say 64 characters (it depends on the hashing function used). More importantly, if you change even one byte of the underlying data, the hash itself will be dramatically different, making it extremely clear that this underlying data was modified. Hashes are often referred to as digital fingerprints: no two are alike. Blockchains use hashes, among other things, to secure the current state of the chain (using the fingerprint like a seal to lock the chain every time a new valid block is entered) and to provide a means to uniquely reference data that is kept off the chain. </span>

<span style="color: rgb(51,153,102);">**b. Reversibly encrypted personal data is personal data**</span>

<span style="color: rgb(0,0,0);">It may seem surprising at first, but **even if strong encryption is employed on personal data, the result is almost surely pseudonymous, not anonymous.** This means that reversibly encrypted personal data remains in the scope of the GDPR. </span>

<span style="color: rgb(51,153,102);">**c. Hashed personal data is a grey area**</span>

<span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">When it comes to the <span style="color: rgb(255,153,0);">**reversibility risk**</span>, a brute force attack could succeed in reversing the hash if the original data is of a known, and relatively small size, as pointed out by the article 29 Working party:</span>
*‘If the range of input values the hash function are known they can be replayed through the hash function in order to derive the correct value for a particular record. For instance, if a *<span style="color: rgb(0,0,0);">*data-set *</span>*was pseudonymised by hashing the national <span style="color: rgb(0,0,0);">identification number, then this can be derived </span>simply by hashing all possible input values and comparing the result with those values in the <span style="color: rgb(0,0,0);">data-set.’</span>*</span>

<span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">**It is possible to mitigate this risk using techniques such as ‘salting’ or ‘peppering’ hashes**, which involve adding extra information to the data to make it large enough that a brute force attack would be extremely unlikely to reverse the data in, say, the next fifty years. (the difference between a salt and a pepper is that the salt is stored off-chain alongside the hash by the actor who generated the hash, whereas a pepper is stored secretly or even not stored at all).</span></span>

<span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">When it comes to the<span style="color: rgb(255,153,0);"> **likability risk**</span>, there are situations where pattern analysis makes it possible to uncover information regarding a particular individual. For example, if an application that performs certain buy or sell transactions on someone's behalf is used, and posts a hash of his address to a blockchain ledger to notarise each transaction. In this case, the recorded hash is the same every time that a given user orders a transaction, which makes it possible for someone to analyse the times and frequency of the transactions of each user. The entire transaction behavior can be uncovered if someone happens to learn about one particular transaction that the user has completed at a specific date and time.</span></span>

<span style="color: rgb(51,153,102);">**d. Many advanced cryptographic techniques are promising for the mid-term**</span>

-   <span style="color: rgb(255,153,0);">**Zero-knowledge proofs (ZKP) <span style="color: rgb(0,0,0);">- </span>**<span style="color: rgb(0,0,0);">are advanced </span><span style="color: rgb(0,0,0);">cryptographic techniques that allow someone to produce proof of a statement without disclosing the data underlying that statement. </span></span>
-   <span style="color: rgb(255,153,0);">**Homomorphic encryption **<span style="color: rgb(0,0,0);">- techniques are advanced cryptographic methods that allow someone to request distributed computations to be performed by private servers. While the underlying data of these computations is never revealed or shared on the blockchain, It is
    theoretically possible to obtain a cryptographic proof that the aggregated result of these computations is correct. These techniques would be implemented outside of the blockchain network (‘off-chain’) but it could potentially be useful to use the blockchain to store these proofs of computation for every stakeholder to see. </span></span>

### <span style="color: rgb(51,153,102);">4. Aggregation of personal data</span>

<span style="color: rgb(0,0,0);">Data aggregation techniques can be used in conjunction with obfuscation and encryption techniques. For example, large amounts of data from many data subjects can be aggregated into a single digital signature that is added to the blockchain ledger. That digital signature can then serve as proof-of-existence of every single underlying piece of data. Many of these techniques rely on data structures called **Merkle trees** that involve hashing functions and make the hashing process even more robust and potentially anonymised. Under certain conditions, it should be possible to anonymise personal data using these data aggregation techniques. </span>

<span style="color: rgb(128,0,128);">**BLOCKCHAINS AND THE GDPR’S RIGHTS AND OBLIGATIONS**</span>

<span style="color: rgb(51,153,102);">**1. Lawfulness of processing**</span>

<span style="color: rgb(0,0,0);">It could be argued that, by choosing to use a decentralized network like bitcoin, the user is de fact providing consent. the GDPR, however, stipulates that consent be specific  and unambiguous, which seems to imply an active granting of permission, not a passive one.
Similarly, one could argue that by initiating a transaction a user is entering into a contractual obligation with the platform and that this could form the basis for processing. But here too we are dealing with a passive act. and without explicit terms or a named counterpart, it would be an odd contract and one difficult to enforce. =&gt;** we are dealing with a grey area where, in some cases, it will not be possible to identify a controller**. This does not mean that all applications built on public, permissionless blockchains fall into that grey area. **In many cases, it will be possible to identify an entity that operates the product or service and acts as an intermediary between individual users and the blockchain.**</span>

<span style="color: rgb(51,153,102);">**2. Data minimization and right to erasure and rectification**</span>

How can a data subject exercise his or her right to erasure or<span style="color: rgb(0,0,0);"> <span style="color: rgb(51,153,102);">rectification</span></span>? It should be noted that the GDPR doesn’t specify what constitutes erasure. in this context, the french SNIL acknowledges that some encryption techniques, coupled with key destruction, can potentially be considered erasure even if it’s not erasure in the strictest sense. 

<span style="color: rgb(51,153,102);">**3. Right of access**</span>

<span style="color: rgb(0,0,0);">the GDPR understands a ‘right of access’, meaning that the data subject has the right to find out from the controller if his or her data is being processed, and if so, for what purpose, who the data is being shared with, and so on. 
Here too we have the problem of who to turn to get this information if there is no identified controller. and even if the data subject could identify and communicate with a specific  node, the node wouldn’t necessarily be able to answer these questions.</span>

<span style="color: rgb(51,153,102);">**4. Automated processing** - not the most pressing issue at the moment</span>

<span style="color: rgb(0,0,0);">The GDPR cares about automated decision making because, among other things, it wants to protect people against indiscriminate profiling, or being subject to some legal or other consequence solely on the basis of a decision made by a machine.
For this reason the regulation stipulates that data subjects have the right to be informed that such processing is taking place and that they have a right to request human intervention or challenge a decision.</span>

<span style="color: rgb(51,153,102);">**5. Territoriality**</span>

<span style="color: rgb(0,0,0);">The GDPR specifies that personal data can generally only be transferred to third countries if they are deemed ‘adequate’5 — that is, if they are deemed to provide data protection that is essentially equivalent to that in the EU — or if the data controller can otherwise introduce appropriate safeguards that the data will be processed in a manner consistent with that law. **This can be problematic if personal data is stored on a permissionless blockchain, and is also an issue for permissioned blockchain networks if their scope is global, as is often the case.**</span>

<span style="color: rgb(51,153,102);">**6. Data protection by design and by default**</span>

<span style="color: rgb(0,0,0);">There are issues involved with how blockchains are designed and governed.Ffor instance, the GDPR stipulates that **data protection should be ‘baked in’ to platforms, and not added on top. this is the principle of data protection by design and by default**. As blockchain technology is still immature and often developed by open source communities, the way that personal data protection is built in may leave some room for improvement. the good news is that the technology is at a stage where the foundations are still being built, and some of these foundations will be able to incorporate the spirit and the letter of the GDPR over time.</span>

<span style="color: rgb(153,51,102);">**4 rule-of-thumb principles that should be considered when designing blockchain-based applications**</span>
--------------------------------------------------------------------------------------------------------------------------------------------------

### <span style="color: rgb(255,153,0);">**Principle 1. Start with the big picture: how is user value created, how is data used, and do you really need blockchain?**</span>

### <span style="color: rgb(255,153,0);">**Principle 2. Avoid storing personal data on a blockchain. Make full use of data obfuscation, encryption and aggregation techniques in order to anonymise data.**</span>

<span style="color: rgb(0,0,0);">Practically, this means that if a business is likely to be identified as a data controller by a regulator or the courts, this business should avoid storing any personal data on any blockchain. This recommendation applies even if the data is encrypted using reversible encryption techniques.</span>

### <span style="color: rgb(255,153,0);">Principle 3. Collect personal data off-chain or, if the blockchain can’t be avoided, on private, permissioned blockchain networks. Consider personal data carefully when connecting private blockchains with public ones.</span>

<span style="color: rgb(255,153,0);"><span style="color: rgb(0,0,0);">To the extent that some personal data must be stored or processed on a blockchain, for example in the regulated financial services  sector, it is absolutely essential that the data should be stored and processed in a blockchain that is as tightly controlled as </span><span style="color: rgb(0,0,0);">possible</span>.</span>

### **<span style="color: rgb(255,153,0);">Principle 4. Continue to innovate, and be as clear and transparent as possible with users.</span>**

**<span style="color: rgb(255,153,0);"><span style="color: rgb(0,0,0);">Source:</span> <a href="https://www.eublockchainforum.eu/sites/default/files/reports/20181016_report_gdpr.pdf" class="uri" class="external-link">https://www.eublockchainforum.eu/sites/default/files/reports/20181016_report_gdpr.pdf</a></span>**

Document generated by Confluence on Feb 07, 2019 20:54

[Atlassian](http://www.atlassian.com/)
