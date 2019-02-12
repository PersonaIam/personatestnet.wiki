1.  <span>[Persona Development](index.html)</span>
2.  <span>[Persona Development](Persona-Development_65553.html)</span>
3.  <span>[Persona Documentation](Persona-Documentation_44924929.html)</span>

<span id="title-text"> Persona Development : Notarisation </span>
=================================================================

Created by <span class="author"> Vlad Tomsa</span> on Nov 19, 2018

Becoming a persona notary
-------------------------

Persona Identity API allows three types of users

-   **IDENTITY\_USER:** a Persona User that uses our service to create his/hers identity
-   **NOTARY**: a Persona User that validates IDENTITY\_USER's identity
-   **SYS\_ADMIN**: currently unused. Designed for administrating the platform

As a person that navigates on the identity wallet, I have the possibility to create an account as an IDENTITY\_USER (by default) or a NOTARY. Account creation can be done on the "register" page.

In order to become a NOTARY, there is a "Become a Persona notary" checkbox on the registration form. When checking this checkbox, the user needs to complete his contact info in order to be visible as a notary.

Any user can become a notary, even if an account was already created as an IDENTITY\_USER.

In order to change your user type, you need to go to the "my profile" page, check "Become a Persona notary", and fill in the required contact info.

Required contact info fields:

-   First name
-   Last name
-   Email
-   Address
-   Phone number

###### Request for becoming a notary

Identity service endpoint: 

-   Create: <span style="color: rgb(0,0,255);">/api/users</span>
-   Update: <span style="color: rgb(0,0,255);">/api/users/{userId}</span>

<span style="color: rgb(51,51,51);">Request body:</span><span style="color: rgb(51,51,51);"><span class="labels" style="color: rgb(255,255,255);">SON Data</span></span>

<span class="sBrace structure-1" style="color: rgb(102,102,102);">{<span> </span><span> </span></span>
<span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"contactInfo"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sBrace structure-2" style="color: rgb(102,102,102);">{<span> </span></span>
<span>   </span><span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"firstName"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sObjectV">"John"</span><span class="sComma" style="color: rgb(102,102,102);">,</span>
<span>   </span><span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"lastName"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sObjectV">"Doe"</span><span class="sComma" style="color: rgb(102,102,102);">,</span>
<span>   </span><span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"email"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sObjectV">"email@emai.com"</span><span class="sComma" style="color: rgb(102,102,102);">,</span>
<span>   </span><span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"phoneNumber"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sObjectV">"+12345678910"</span><span class="sComma" style="color: rgb(102,102,102);">,</span>
<span>   </span><span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"address"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sObjectV">"Some address"</span><span class="sComma" style="color: rgb(102,102,102);">,</span>
<span>   </span><span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"city"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sObjectV">"Cluj Napoca"</span><span class="sComma" style="color: rgb(102,102,102);">,</span>
<span>   </span><span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"zipCode"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sObjectV">"400616"</span><span class="sComma" style="color: rgb(102,102,102);">,</span>
<span>   </span><span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"countryId"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sObjectV">153</span><span class="sComma" style="color: rgb(102,102,102);">,</span>
<span>   </span><span class="sBrace structure-2" style="color: rgb(102,102,102);">}</span><span class="sComma" style="color: rgb(102,102,102);">,</span>
<span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"userRoleId"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sObjectV">2</span><span class="sComma" style="color: rgb(102,102,102);">,</span>
<span>   </span><span class="sObjectK" style="color: rgb(51,51,51);">"username"</span><span class="sColon" style="color: rgb(102,102,102);">:</span><span class="sObjectV">"desired.username"</span>
<span class="sBrace structure-1" style="color: rgb(102,102,102);">}</span>

###### GEOLOCATION

Notaries are displayed based on their location. When searching for notaries, they are sorted based on the distance from you.

Once a contact info is uploaded on the Identity Service, an geolocation thread tries to find the exact geolocation (latitude, longitude) of the specified address, using Google as a location provider.

Creating notarisation requests
------------------------------

Once a user creates an identity attribute, this attribute has the option to be notarised. Some validations may appear, depending on the attribute type (eq. some attributes may require an associated document in order to be notarised)

On the identity page, when accessing the attribute details section, you have the option to "Validate attribute". This opens a wizard that allows finding notaries, selecting the desired notary and creating a validation request for the selected notary and attribute.

All validation requests created by a user are displayed on the "My validation requests page". Here the user can see all his/hers requests, their status, and if there are any "Pending approval" requests, he has the option to cancel these requests.

Responding to notarisation requests
-----------------------------------

As a Persona notary, the Identity Wallet allows you to manage your validation requests on the "Validation requests page".

Here you can view/filter all your validation requests and manage them (Accept/Decline/Notarise/Invalidate).

Document generated by Confluence on Feb 07, 2019 20:54

[Atlassian](http://www.atlassian.com/)
