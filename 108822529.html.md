1.  <span>[Persona Development](index.html)</span>
2.  <span>[Persona Development](Persona-Development_65553.html)</span>
3.  <span>[Persona Documentation](Persona-Documentation_44924929.html)</span>

<span id="title-text"> Persona Development : \[DESIGN\] Attribute Consumption Rewards </span>
=============================================================================================

Created by <span class="author"> Remus Golgot</span>, last modified on Jan 31, 2019

The following document details the chosen design of the reward mechanism ( that redistributes attribute consumption amounts back to the validators of the consumed attribute ) and the drawbacks of alternative approaches.

**Actors**

-   Attribute owner (<span style="color: rgb(255,0,0);">O</span>)
    -   The owner of the attribute, the only actor that is allowed to consume his attribute <span style="color: rgb(255,0,0);">A</span>.
-   Validator (<span style="color: rgb(255,0,0);">V</span>)
    -   Entitled to receive a portion of the attribute consumption amount, as reward for the attribute validation effort.
    -   The attribute validation process is not described in this document
-   Reward Faucet (<span style="color: rgb(255,0,0);">RF</span>)
    -   Is the only actor allowed to trigger the reward redistribution mechanism
        -   Run Reward Round (<span style="color: rgb(255,102,0);">RRRTx</span>) transaction
    -   Is the sender of all the Reward (<span style="color: rgb(255,102,0);">RTx</span>) transactions
    -   Is the recipient of all the Consume Attribute (<span style="color: rgb(255,102,0);">CATx</span>) transactions
        -   <span style="color: rgb(255,102,0);">CATx</span> with other recipient values will be invalid, and thus not confirmed in the main chain

**Actions**

-   Attribute validation
    -   The Action performed by <span style="color: rgb(255,0,0);">V</span> as part of the validation process
-   Attribute consumption
    -   The Action performed by <span style="color: rgb(255,0,0);">O</span>, to use his attribute in a scenario required by some outside party.
-   Run Reward Round
    -   The Action can only be performed by <span style="color: rgb(255,0,0);">RF</span>
    -   Calculates all the rewards that must be redistributed, which belong to unrewarded attribute consumptions made before the current reward round timestamp
        -   for each validator that must receive rewards, a new <span style="color: rgb(255,102,0);">RTx <span style="color: rgb(51,51,51);">will be generated.</span></span>
    -   There is a fixed amount of time (<span style="color: rgb(0,0,255);">RRT</span>) that must pass between reward rounds
        -   calculated as difference between the current timestamp and the last round timestamp

**Flow**

1.  <span style="color: rgb(255,0,0);">V</span> validates some attribute <span style="color: rgb(255,0,0);">A<span style="color: rgb(0,51,102);">, which becomes active</span>
    </span>
2.  <span style="color: rgb(255,0,0);">O</span> consumes <span style="color: rgb(255,0,0);">A</span> in some real life scenario
    1.  a subsequent <span style="color: rgb(255,102,0);">CATx <span style="color: rgb(51,51,51);">is triggered</span></span>
    2.  <span style="color: rgb(255,102,0);"><span style="color: rgb(51,51,51);">the amount of the consumption goes to <span style="color: rgb(255,0,0);">RF</span></span></span>
3.  <span style="color: rgb(255,0,0);">RF</span> runs a Reward Round
    1.  if not enough time has passed since the last reward round was created, return an error message
    2.  if enough time has passed, perform the unrewarded consumptions calculation (<span style="color: rgb(0,0,255);">UCC</span>)
        1.  take into consideration only consumptions made after the timestamp of the last <span style="color: rgb(0,255,0);">COMPLETED</span> round (or 0 if no <span style="color: rgb(0,255,0);">COMPLETED</span> round exists) and before the current round timestamp
        2.  take into consideration only validations made in the last calendar year, and after the last attribute update
        3.  if rewards have to be given and the round is successfully created ( <span style="color: rgb(255,102,0);">RRRTx</span> is confirmed ) a new reward round entry is created in the DB
    3.  if enough time has passed, but no rewards have to be given based on <span style="color: rgb(0,0,255);">UCC</span>
        1.  if the last reward round is <span style="color: rgb(0,255,0);">INCOMPLETE</span>, update it to <span style="color: rgb(0,255,0);">COMPLETE</span> (a new <span style="color: rgb(255,102,0);">R</span><span style="color: rgb(255,102,0);">RRTx</span> will be created)
        2.  if the last reward round is <span style="color: rgb(0,255,0);">COMPLETE</span>, return success message stating this ( no <span style="color: rgb(255,102,0);">RRRTx</span> required )
        3.  no new reward round entry is created in the DB

**Economy**

-   <span style="color: rgb(255,102,0);">CATx</span>
    -   the fee of this transaction is supported by the owner of the consumed attribute
    -   the entire amount goes to <span style="color: rgb(255,0,0);">RF</span>
-   <span style="color: rgb(255,102,0);">RTx</span>
    -   <span style="color: rgb(51,51,51);">the fee of this transaction is supported by <span style="color: rgb(255,0,0);">RF</span></span>
    -   <span style="color: rgb(51,51,51);">the entire amount goes to <span style="color: rgb(255,0,0);">V</span> ( the amount is the sum of all the individual rewards in the current reward round minus the fee of the <span style="color: rgb(255,102,0);">RTx</span>)</span>
    -   <span style="color: rgb(51,51,51);"><span style="color: rgb(255,0,0);">RF</span> can never have less than 2 times the fee required for <span style="color: rgb(255,102,0);">RRRTx</span> ( one for running the next round and one for a possible update of the last round )</span>
    -   <span style="color: rgb(51,51,51);">Each <span style="color: rgb(255,102,0);">RTx</span> asset will contain information as to what were the actual consumptions that are part of that reward
        </span>
        -   <span style="color: rgb(51,51,51);">to be used during <span style="color: rgb(0,0,255);">UCC</span></span>
-   <span style="color: rgb(255,102,0);">RRRTx</span>
    -   <span style="color: rgb(51,51,51);">the fee <span style="color: rgb(51,51,51);">of this transaction is supported by <span style="color: rgb(255,0,0);">RF</span></span></span>
    -   <span style="color: rgb(51,51,51);">the amount is <span style="color: rgb(0,0,255);">0</span></span>
    -   <span style="color: rgb(51,51,51);">for the first ever reward round, <span style="color: rgb(255,0,0);">RF</span> will not be empty, because </span><span style="color: rgb(51,51,51);">the first ever round will only be triggered if at least one <span style="color: rgb(255,102,0);">CATx</span> exists.
        </span>

**<span style="color: rgb(51,51,51);">Security</span>**

-   <span style="color: rgb(51,51,51);">Only <span style="color: rgb(255,0,0);">RF</span> can run a reward round ( <span style="color: rgb(255,102,0);">RRRTx</span> will fail during the verification stage if someone tries to impersonate), so there is no way of an attacker to hijack the triggering mechanism</span>
-   <span style="color: rgb(51,51,51);"><span style="color: rgb(0,0,255);">UCC</span> will consider only existing transactions in the blockchain, and not locally saved data from the DB.</span>

**<span style="color: rgb(51,51,51);">Other approaches and their drawbacks</span>**

1.  <span style="color: rgb(51,51,51);">Each <span style="color: rgb(255,102,0);">CATx</span> triggers an individual <span style="color: rgb(255,102,0);">RTx</span> for each validator ( no <span style="color: rgb(0,0,255);">UCC</span> and no reward rounds )</span>
    1.  <span style="color: rgb(51,51,51);">the number of <span style="color: rgb(255,102,0);">RTx</span> is very large ( each <span style="color: rgb(255,102,0);">CATx</span> triggers a minimum of 1 <span style="color: rgb(255,102,0);">RTx, <span style="color: rgb(255,0,0);">but potentially a lot, lot more</span></span> )</span>
    2.  <span style="color: rgb(51,51,51);"><span style="color: rgb(255,102,0);"><span style="color: rgb(51,51,51);">instead of the <span style="color: rgb(255,102,0);">RTx</span> fee being subtracted once, the validator will "lose" the <span style="color: rgb(255,102,0);">RTx</span> fee for each such transaction</span></span></span>
2.  <span style="color: rgb(51,51,51);"><span style="color: rgb(255,102,0);"><span style="color: rgb(51,51,51);">Ad hoc calculation of rewards ( <span style="color: rgb(0,0,255);">UCC</span> with no rounds  )</span></span></span>
    1.  <span style="color: rgb(51,51,51);"><span style="color: rgb(255,102,0);"><span style="color: rgb(51,51,51);">each <span style="color: rgb(51,51,51);"><span style="color: rgb(255,102,0);"><span style="color: rgb(51,51,51);"><span style="color: rgb(0,0,255);">UCC</span> </span></span></span>would require going through the entire blockchain </span></span></span>
        1.  <span style="color: rgb(51,51,51);"><span style="color: rgb(255,102,0);"><span style="color: rgb(51,51,51);">considering all the <span style="color: rgb(255,102,0);">CATx</span> and <span style="color: rgb(255,102,0);">RTx</span> and all their timestamps</span></span></span>
        2.  <span style="color: rgb(51,51,51);"><span style="color: rgb(255,102,0);"><span style="color: rgb(51,51,51);"><span style="color: rgb(0,0,255);">UCC</span> will eventually be too exhaustive, especially after lots of <span style="color: rgb(255,102,0);">CATx</span> and <span style="color: rgb(255,102,0);">RTx</span> are made. </span></span></span>
    2.  <span style="color: rgb(51,51,51);"><span style="color: rgb(255,102,0);"><span style="color: rgb(51,51,51);">s<span style="color: rgb(51,51,51);"><span style="color: rgb(255,102,0);"><span style="color: rgb(51,51,51);">o there has to be a way to limit the <span style="color: rgb(51,51,51);"><span style="color: rgb(255,102,0);"><span style="color: rgb(51,51,51);"><span style="color: rgb(0,0,255);">UCC</span> </span></span></span>( like using a last completed round timestamp )</span></span></span></span></span></span>

Document generated by Confluence on Feb 07, 2019 20:54

[Atlassian](http://www.atlassian.com/)
