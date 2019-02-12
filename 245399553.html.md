1.  <span>[Persona Development](index.html)</span>
2.  <span>[Persona Development](Persona-Development_65553.html)</span>
3.  <span>[Decision log](Decision-log_26181634.html)</span>

<span id="title-text"> Persona Development : "Invite a friend" workflow </span>
===============================================================================

Created by <span class="author"> Codruta Crizboi</span>, last modified on Nov 19, 2018

|              |                                                                                                                                                                                                                                                                                   |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Status       | <span class="status-macro aui-lozenge aui-lozenge-current">IN PROGRESS</span>                                                                                                                                                                                                     |
| Stakeholders | <a href="https://personablockchain.atlassian.net/wiki/display/~admin" class="confluence-userlink user-mention">Stefan Neagu</a> <a href="https://personablockchain.atlassian.net/wiki/display/~sorin.simplaceanu" class="confluence-userlink user-mention">Sorin Simplaceanu</a>  |
| Outcome      |                                                                                                                                                                                                                                                                                   |
| Due date     | 21 Nov 2018                                                                                                                                                                                                                                                                       |
| Owner        | <a href="https://personablockchain.atlassian.net/wiki/display/~codruta" class="confluence-userlink user-mention">Codruta Crizboi</a>                                                                                                                                              |

Background
----------

**Option 1:**

1.  User registers and confirms his account
2.  Persona User is asked to share his unique link with his friends (copy the link and send it via whatever channel he wants)
3.  After 5 friends use the link in order to register and Persona User confirms them, <span style="color: rgb(23,43,77);">the amount of Persona tokens (PRSN) needed to add the minimum attributes in order to be able to use Persona identity is transferred in the user's account and user's profile is enabled</span>
    1.  <span style="color: rgb(23,43,77);"><span style="color: rgb(255,0,0);">Should the link be active until Persona User confirms 5 friends accounts (*this means that Persona User has the option to choose the friends, however he has the same benefit as the amount of PRSN received by the friends is not based on the registration method used*) or until it is used 5 times?</span></span>
    2.  <span style="color: rgb(23,43,77);"><span style="color: rgb(255,0,0);">Is the account confirmation action really needed?</span></span>
    3.  <span style="color: rgb(255,0,0);">User registered using invitation link should not be limited to use Persona by Persona User confirmation - TBD</span>
    4.  <span style="color: rgb(255,0,0);">What happens if the user wants to buy PRSN and not wait until the 5 friends register using his link? (we may complicate the flow from the implementation perspective)</span>

<span style="color: rgb(0,0,0);">Pros:</span><span style="color: rgb(0,0,0);"> We ensure that the network grows faster </span>

<span style="color: rgb(0,0,0);">Cons: Persona User may abandon the registration process and not use Persona anymore as he needs to comply with too many conditions</span>

**<span style="color: rgb(23,43,77);">Option 2:</span>**

1.  User registers and confirms his account
2.  Once the account is confirmed, <span style="color: rgb(23,43,77);">the amount of Persona tokens (PRSN) needed to add the minimum attributes in order to be able to use Persona identity is transferred in the user's account, user's profile is enabled and unique invitation link is generated</span>
3.  <span style="color: rgb(23,43,77);">Persona User copies the unique link and shares it via whatever channel he wants with his friends.</span>
    1.  **<span style="color: rgb(23,43,77);">Initially the link can be used only for 5 friend registrations  </span>**<span style="color: rgb(23,43,77);"> - after it is used 5 times, link is blocked (users that try to use it, will be notified that the link is inactive and will be advised to access the registration page) </span>
    2.  **<span style="color: rgb(23,43,77);">Once link is used 5 times by the friends that receive it, Persona User receives X new friend registrations and link is reactivated </span>**<span style="color: rgb(255,0,0);">X=? <span style="color: rgb(0,0,0);">(link can be shared again or can be used by the friends that already have it and did not use it so far)</span></span>
4.  <span style="color: rgb(23,43,77);">For each registration done using the link, after Persona User confirms the friend registration, he receives Y PRSN (e.g. equivalent of the technical fee for a transaction) <span style="color: rgb(255,0,0);">Y=?</span></span>

<span style="color: rgb(0,0,0);">Pros: Registration process is fast and easy and users are motivated to grow the network by the rewards (which we can control) received when using the invitation link</span>

<span style="color: rgb(0,0,0);">Cons: Persona User may not want to use the invitation link. Therefore, the network will not grow that fast.</span>

**<span style="color: rgb(0,0,0);">Attachments:</span>**

<span style="color: rgb(0,0,0);"><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="assets/images/245399553/246022154.jpg?height=250" class="confluence-embedded-image" height="250" /></span><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="assets/images/245399553/245989380.jpg?height=250" class="confluence-embedded-image" height="250" /></span><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="assets/images/245399553/246087685.jpg?height=250" class="confluence-embedded-image" height="250" /></span> </span>

<span style="color: rgb(0,0,0);">Here is my invite link: <a href="https://initiativeq.com/invite/rX9c0E2pQ" class="uri" class="external-link">https://initiativeq.com/invite/rX9c0E2pQ</a></span>

-   <a href="https://personablockchain.atlassian.net/wiki/display/~admin" class="confluence-userlink user-mention">Stefan Neagu</a> <a href="https://personablockchain.atlassian.net/wiki/display/~sorin.simplaceanu" class="confluence-userlink user-mention">Sorin Simplaceanu</a> please review and provide your feedback/answers to the questions highlighted in red

Attachments:
------------

<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [File (1).jpg](attachments/245399553/246022154.jpg) (image/jpeg)
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [File.jpg](attachments/245399553/246087685.jpg) (image/jpeg)
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [File (2).jpg](attachments/245399553/245989380.jpg) (image/jpeg)

Document generated by Confluence on Feb 07, 2019 20:54

[Atlassian](http://www.atlassian.com/)
