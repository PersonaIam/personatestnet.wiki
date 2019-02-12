1.  <span>[Persona Development](index.html)</span>
2.  <span>[Persona Development](Persona-Development_65553.html)</span>

<span id="title-text"> Persona Development : Technical Paper </span>
====================================================================

Created by <span class="author"> Stefan Neagu</span> on Oct 16, 2018

****<a href="https://docs.google.com/document/d/10cyrxoHTI9TJzSur_u3tH7q7ezGsFdWxkgSa7WTCWW8/edit#heading=h.z6ne0og04bp5" class="uri" class="external-link">https://docs.google.com/document/d/10cyrxoHTI9TJzSur_u3tH7q7ezGsFdWxkgSa7WTCWW8/edit#heading=h.z6ne0og04bp5</a>****

**Technical Paper**

**V1 - September 2018**

****
****

**─**

<span>Codruta Crizboi</span>

<span>Sorin Simplaceanu</span>

<span>Cezar Spatariu-Neagu</span>

<span>Remus Golgot</span>

<span>Florin Spataru</span>

<span>Stefan Neagu</span>

****
****

**Table of contents**<span></span>

**Table of contents   ** <a href="https://docs.google.com/document/d/10cyrxoHTI9TJzSur_u3tH7q7ezGsFdWxkgSa7WTCWW8/edit#heading=h.f6fhcdk10e0n" class="external-link"><strong>2</strong></a>

<span>Summary</span>

<a href="https://docs.google.com/document/d/10cyrxoHTI9TJzSur_u3tH7q7ezGsFdWxkgSa7WTCWW8/edit#heading=h.crx8yws1flbn" class="external-link"><strong>Context   </strong> <strong>4</strong></a>

<a href="https://docs.google.com/document/d/10cyrxoHTI9TJzSur_u3tH7q7ezGsFdWxkgSa7WTCWW8/edit#heading=h.il6z9yiod30c" class="external-link"><strong>Solution   </strong> <strong>6</strong></a>

<a href="https://docs.google.com/document/d/10cyrxoHTI9TJzSur_u3tH7q7ezGsFdWxkgSa7WTCWW8/edit#heading=h.ofgkxwc3ybzi" class="external-link"><span>Overview</span><span>    </span><span>7</span></a>

****
<span></span>****

<span>Summary</span>
====================

<span>The herein paper describes the technological aspects and features that make possible the Persona vision, where we, as individuals, are in control over our personal details while maintaining a highly secure environment for our data and yet giving the means to third parties to consume our identity in line with latest data protection regulations.</span>

****
****

**Important notice**

****
****

<span>This document represents work in progress and refers to some features or implementations that are currently under development. We expect them to be implemented as described in this document but we might be in the position to go for an alternative implementation to maintain the security of the personal details of the Persona’s users.</span>

****
****

<span>Context</span>
====================

<span>Persona is a DPoS blockchain, developed on top of Ark Ecosystem blockchain technology. We picked the Ark technology because of its unique capability to inter-connect with various other blockchains, so by using it we make sure that Persona ID could be used cross-blockchains.</span>

<span>The blockchain is being maintained by 51 delegates with a blocktime of 8 seconds and the rewards are being halved every two years starting from 8 PRSN to 1 PRSN.</span>

****
****

<span>IDENTITY WALLET</span>
============================

****
****

**IDENTITY CLAIMING**

<span>In order to register on Persona and create a Persona ID a user should complete a form with the following fields:</span>

-   **Username**<span> - unique</span>
-   **E-mail**<span> - unique - email format should be validated</span>

<span>After submitting the registration form, user will receive an e-mail with a link that will redirect him to set his password.</span>

-   **Password requirements**<span>: minimum password length of 8 or more characters. Include lowercase and uppercase alphabetic characters, numbers and symbols.</span>

<span>Once the account is set, a PERSONA address is the amount of Persona tokens (PRSN) needed to add the minimum attributes in order to be able to use Persona identity is transferred in the user's account and user's profile is enabled</span>

****
****

<span>Preconditions: user registers on Persona and his balance is topped up with the amount of tokens needed to add the minimum attributes required to have a Persona Identity</span>

****
****

**MINIMUM SET OF ATTRIBUTES**

<span>Minimum attributes that have to be provided by a user in order to have a Persona Identify:</span>

1.  <span> First Name, Last Name</span>
2.  <span> Alias</span>
3.  <span> SSN</span>
4.  <span> DOB</span>
5.  <span> Address/Residence</span>
6.  <span> Email</span>

<span>-once user adds his email attribute, an email will be send to this address in order to validate it. The email will include a confirmation link that once accessed will validate the user's email</span>

1.  <span> Phone Number</span>

<span>-once user adds his phone number attribute, a text message will be send to his number in order to validate it. The message will include a confirmation code that once entered in the app will validate the user's phone number</span>

1.  <span> Mother's Name</span>
2.  <span> Father's Name</span>
3.  <span> Birthplace</span>
4.  <span> Document selection: Passport, Identity Card - radio button</span>

<span>-Based on the document selected, user will need to provide:</span>

-   <span>Passport number/ID number</span>
-   <span>Expiration date of the document</span>

<span>On the attributes tab, user should see a progress bar with the number of attributes still needed in order to be able to begin the notarization process</span>

<span>After all the attributes are added, KYC bank transfer is done and at least a document the validates them is uploaded, Persona user should be able to have access to the Notarization tab.</span>

****
****

**DOCUMENTS UPLOAD**

<span>After the minimum attributes are added, user has the option to upload a document. Document can be uploaded in any format (img, pdf, etc).</span>

<span>User should upload only one file for each type of document. E.g. one passport, one ID, etc. Once a file is uploaded for a type of document, user should only have the options to replace  / delete it. </span><span>Stefan Neagu</span><span> please confirm</span>

<span>Once the document is uploaded, user will select the attributes that are validated by this document from the list of minimum attributes. After submitting the selection, document will be associated with the selected attributes. This association will be displayed on the list of user's attributes.</span>

<span>Once all the attributes have an associated uploaded document and the KYC bank transfer is validated, Persona User can start the notarization process</span>

****
****

**RE-USE KYC\***

<span>In order to complete his Persona Identity, Persona user needs to make a payment of 1 EURO (similar to Pay Pal). After the payment is made, Persona user will have to provide a code received in the payment confirmation in order to validate his KYC bank transfer.</span>

<span>Once all the attributes are added have an associated uploaded document and the KYC bank transfer is validated, Persona User can start the notarization process</span>

<span>\*To be implemented later down the road.</span>

****
****

**DELETE/UPDATE NEW DOCUMENT**

<span>A Persona User should have the option to delete an uploaded document. Action should require confirmation. If a document is deleted and attributes are validated by it, the notarization of those attributes is not valid anymore and Persona User should start the notarization process for them.</span>

<span>A Persona User should have the option to replace an uploaded document. Action should require confirmation. If a document is replaced and attributes are validated by it, the notarization of those attributes is not valid anymore and Persona User should start the notarization process for them.</span>

****
****

**ADDING NEW ATTRIBUTES**

<span>Once added, an attribute should be editable and Persona user should have an action icon enabled that will allow him to update an attribute.</span>

<span>Action should require confirmation.</span>

<span>If the selected attribute has already been notarized, all the notarization will be removed once the attribute is updated and the whole notarization process needs to start from the beginning.</span>

****
****

**MANAGING ATTRIBUTES**

<span>Persona User should be able to view a list of his attributes that will include the following columns:</span>

1.  <span>Attribute Name</span>
2.  <span>Attribute Value</span>
3.  <span>Associated Document - uploaded document associated to the attribute</span>
4.  <span>Attribute Status: pending notarization, notarized</span>
5.  <span>Expiration Date - it is calculated based on the date when the attribute is validated by the 16th notary. Empty in case the attribute is not yet notarized by 16 notaries</span>
6.  <span>Notaries - link/button/icon that opens list on notaries that notarized the attribute</span>
7.  <span>Notarization progress - x/16 notarization. x = number of notaries that have notarized the attribute</span>
8.  <span>Actions: Edit attribute</span>

****
****

**ATTRIBUTE EXPIRATION**

<span>The expiration date of an attribute is calculated as one year from the date the attribute was notarized for the 16th time.</span>

<span>When the attribute expires, all the notarizations are removed and the Persona User has to re-begin the attribute notarization process.</span>

<span>Persona User should receive a notification that his identity is about to expire 60 days before the expiration date. The notification should be active until the user starts the re-notarization process. Also, if the process is not started until the identity expires, user should receive a notification that his identity is expired This process still needs to be discussed. </span>

<span>NOTARIZATION</span>
=========================

**NOTARIES DIRECTORY**

****
****

<span>Once his Persona Identity is set, a Persona User should be able to access the list of Persona Notaries in order to select the ones that can notarize his attributes.</span>

<span>List of notaries should include the following columns:</span>

1.  <span>Notary Name</span>
2.  <span>Notary username</span>
3.  <span>Notary location</span>
4.  <span>Actions: "Send a notarization request" button/icon</span>

<span>Columns are populated based on the options selected by the Persona Notary when he checks the option to become a Persona Notary. User is able to select the information he wants to share with the other users. At least one option should be shared.</span>

<span>Persona User should be able to search for notary included in the list. If no notary matches the search</span>

****
****

**ASK FOR VERIFICATION & VALIDATION**

<span>Once my Identity is set, as a Persona User I am able to send notarization requests to Persona Notaries.</span>

<span>In order to send a notarization request, Persona User clicks on "Send a notarization request" button/icon and list of his attributes is displayed. Persona User selects the attributes that he wants to be notarized by selected Persona Notary and clicks "Submit Request" button. Action should require confirmation.</span>

<span>When request is submitted, it is added on </span>*<span>My Notarization Requests</span>*<span> list with </span>*<span>Pending</span>*<span> status of the Persona User that submitted it and on </span>*<span>Notarization Requests Received</span>*<span> with the </span>*<span>Pending</span>*<span> status of the Persona Notary user to which the request was sent.</span>

<span>The communication is order to establish how the notarization will be made will be done offline between the Persona User and the Persona Notary</span>

****
****

**LIST OF NOTARIZATION REQUESTS**

<span>As a Persona user I want to view list of the notarization requests I have sent. List should include the following columns:</span>

1.  <span>Request Date</span>
2.  <span>Notary</span>
3.  <span>Attributes</span>
4.  <span>Status - Pending Approval/In Progress/ Declined/ Completed/ Rejected</span>
5.  <span>Actions: Cancel (in case request is not completed)</span>

<span>List should be sorted by default by status: Pending Approval, In Progress, Completed, Declined</span>

<span>Sorting, filtering, pagination should be considered</span>

<span>Requests's Statuses</span><span>(please check the attachment)</span>

**Pending Approval**<span> - status of the request after it is submitted</span>

**In Progress**<span> - status of the request after the Notary approves that he wants to review the attributes included in the request and notarize them</span>

**Declined**<span> - status of the request if the Notary declines it</span>

**Completed**<span> - status of the request if the Notary reviews it and notarize the attributes included in it</span>

**Rejected**<span> - status of the request if the Notary review it and doesn't validate the attributes included in it</span>

****
****

**NOTARY NOTIFICATION**

<span>As a Persona Notary user I want to view list of the notarization requests that I received. List should include the following columns:</span>

1.  <span>Request Date</span>
2.  <span>Requester</span>
3.  <span>Attributes</span>
4.  <span>Status - Pending Approval/In Progress/ Declined/ Completed/ Rejected</span>
5.  <span>Actions: </span>**Approve/Decline**<span> request, once this is set, approve/decline buttons/icons should be disabled and </span>**Notarize/Reject**<span> actions should be enabled in case request was approved</span>

<span>List should be sorted by default by status: Pending Approval, In Progress, Completed, Declined</span>

<span>Sorting, filtering, pagination should be considered</span>

<span>Requests's Statuses</span><span>(please check the attachment)</span>

**Pending Approval**<span> - status of the request after it is submitted</span>

**In Progress**<span> - status of the request after the Notary approves that he wants to review the attributes included in the request and notarize them</span>

**Declined**<span> - status of the request if the Notary declines it</span>

**Completed**<span> - status of the request if the Notary reviews it and notarize the attributes included in it</span>

**Rejected**<span> - status of the request if the Notary review it and doesn't validate the attributes included in it</span>

****
****

**BECOMING A NOTARY**

<span>All Persona Users should have the option to become a Persona Notary. This should be a check box that requires confirmation each time the option is updated.</span>

<span>When Persona User selects "become a Persona Notary" option, he should select what type of information he wants to share with the Persona Users that will have access to the list of Persona Notaries (multiple-selection list):</span>

-   <span>Name</span>
-   <span>Email</span>
-   <span>Username</span>
-   <span>Location - this also has to be provided if selected</span>

<span>Note: at least one attribute should be selected</span>

<span>This options are editable</span>

****
****

**ACCEPT/DECLINE TO NOTARIZE**

<span>Persona Notary user should be able to approve/decline the requests he received while the requests have Pending Approval status.</span>

-   <span>If the user selects </span>**Approve**<span> option, the request's status should be updated to "In Progress" , Notarize/Reject options should be enabled and approve/decline options should be disabled</span>
-   <span>If the user selects </span>**Decline**<span> option, the request's status should be updated to "Declined" and approve/decline options should be disabled</span>

<span>Note: status updated should be reflected as well on the Persona User that has submitted the request</span>

****
****

<span>As a Persona Notary, I should be able to Notarize/Reject a request that I received and approved (request status is </span>*<span>In Progress</span>*<span>)</span>

-   <span>In case I notarize the request I have to select how the notarization has been made by selecting one of the following 2 options: </span>*<span>Face to face</span>*<span>, </span>*<span>Remote</span>*<span>. The request's status is updated to </span>**Completed**
-   <span>In case I reject the request, its status is updated to </span>**Rejected**

<span>Both actions should require confirmation</span>

<span>If Persona Notary user notarize the attributes included in a request he receives, then:</span>

-   <span>the notarization is displayed on the list of attributes of the Persona User that has sent the request: number of the notarization of the attributes included in the request is increased for each attribute, and Persona Notary is added on the lists of notaries that have notarized the attributes</span>
-   **in case the notarization is the 16th notarization**<span> of one/multiple attribute/attributes of the ones included in the request, the attribute/attributes is added to the list of attributes that can be included in Persona Identity usage requests and attribute's/attributes' expiration date is set to 1 year from the current date.</span>

**
**

Document generated by Confluence on Feb 07, 2019 20:54

[Atlassian](http://www.atlassian.com/)
