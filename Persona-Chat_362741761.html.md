1.  <span>[Persona Development](index.html)</span>
2.  <span>[Persona Development](Persona-Development_65553.html)</span>
3.  <span>[Persona Documentation](Persona-Documentation_44924929.html)</span>

<span id="title-text"> Persona Development : Persona Chat </span>
=================================================================

Created by <span class="author"> Vlad Tomsa</span> on Jan 23, 2019

<span class="s1">This chat involves Websocket communication between client (identity-wallet) and server(identity-api) implementing using <a href="https://socket.io/" class="external-link"><span class="s2">socket.io</span></a></span> .

<span class="s1">Websocket communication involves emitting and receiving named events.</span>

<span>Implementation</span>
===========================

1.  <span>When a client accesses the identity-wallet a websocket channel is established between the client and the server, generating an unique **socketId**.</span>
2.  <span>When a user logs in to his/her account, the user is also registered to the chat, assigning the **socketId **to the user's stored information, on the db.</span>
3.  <span>After registering to the chat, the clients requests all the users conversations</span>
4.  <span>A user can select a previous created conversation or create a new one</span>
5.  <span>After selecting/creating a conversation the user can send messages to that specific conversation</span>
6.  <span>When the user logs out or exits the app, the **socketId **is removed from his user stored information.</span>

<span class="s1">Chat models</span>
===================================

### <span class="s1">User</span>

<span class="s1">For the chat implementation we added the **socketId** field on the user model.</span>

### <span class="s1">Conversation</span>

-   id \[number\] - unique identified
-   name \[string\] - **Persona Addresses involved in the conversation separated by "-"** (eq: Lc8omjmxuWTY4npfYabueER4XADqthomBM-LgnTx9xyenBYxxvzJ6AdhbZ1hgBpoXt5ja)
-   createdAt \[date\]
-   **updatedAt** \[date\] - used for notifications, modified each time a conversation message is added (see "send-message" event)

### <span class="s1">ConversationMember</span>

-   id \[number\] - unique identified
-   conversationId \[number\] - conversation refference
-   personaAddress \[string\] - user's Persona address as an unique identifier for each user
-   createdAt \[date\]
-   updatedAt \[date\] 
-   **lastSeenIn** \[date\] -  used for notifications, modified each time a user accesses a conversation.

### <span class="s1">ConversationMessage</span>

-   id \[number\] - unique identified
-   conversationId \[number\] - conversation refference
-   conversationMemberId \[number\] - author of the message
-   message \[string\]
-   createdAt \[date\]
-   updatedAt \[date\] 

<span class="s1">Available Chat events</span>
=============================================

### <span class="s1">Received by the server, emitted by the client</span>

<span style="color: rgb(0,51,102);"><span style="color: rgb(0,51,102);"><span style="color: rgb(0,51,102);"> 'register'
</span></span></span>

-   Registers a user to the chat
-   Arguments:
    -   userInfo: persona identity user info to perform registration
    -   callback: function to be called with the registered user

<span style="color: rgb(0,51,102);"><span style="color: rgb(0,51,102);"><span style="color: rgb(0,51,102);"> 'logout', 'disconnect'
</span></span></span>

-   Both remove a user from the chat

<span style="color: rgb(0,51,102);">'get-users-conversation'</span>

-   Get all the conversations where the connected user is a member
-   Arguments:
    -   callback: function to be called with the conversationList

<span style="color: rgb(0,51,102);">'get-conversation'</span>

-   Get a specific conversation based on it's conversation members
-   Arguments:
    -   **members string\[\]:**
        -   **An array of personaAddresses associated with the conversation members, excluding the currently connected user. This is a safety feature.**
        -   **Eq. Considering there is a conversation between 2 users with personaAddresses: AAA and BBB, and AAA is connected to the chat. If AAA wants to retrieve this conversation, it's client needs to emit 'get-conversation' with members = \['BBB'\]. The chat server will extract 'AAA' from the current logged in socketId and then search for the conversation with \['AAA', 'BBB'\] members**
    -   callback: function to be called with the conversation 

<span style="color: rgb(0,51,102);">'create-conversation'</span>

-   Creates a new conversation
-   Arguments: **an object containing**: 
    -   **members string\[\]:**
        -   **An array of personaAddresses associated with the conversation members, excluding the currently connected user. This is a safety feature.**
    -   **message**: the first message, REQUIRED. We do not allow creating empty conversations
-   Emits:  'conversation-created' to each member of the conversation

    ** When a conversation is created, it's associated conversationMembers and conversationMessages are created.**

<span style="color: rgb(0,51,102);"><span style="color: rgb(0,51,102);">'send-message'</span></span>

-   Creates a conversationMessage on a specific conversation
-   Arguments: **an object containing**
    -   **conversationId number:**
    -   **message**: the first message, REQUIRED. We do not allow creating empty conversations
-   Emits:  'message-sent' to each member of the conversation

    ** When this event is received the server assigns the client that emitted it as the author of the message. Once a message is created, the Conversation's updatedAt timestamp is updated also, so users can track notifications**

<span style="color: rgb(0,51,102);"><span style="color: rgb(0,51,102);"><span style="color: rgb(0,51,102);"> 'update-last-seen-on',</span></span></span>

-   Updates conversationMember lastSeenOn, in order to track notifications
-   Arguments: 
    -   **conversationId number:**

**      When this event is received the server assigns the client that emitted it as the conversationMember that needs to be updated.**

### <span class="s1">Emitted by the server, received by the client</span>

### <span style="color: rgb(0,51,102);"> 'conversation-created' - sends a new conversation through the websocket
 'message-sent' </span><span style="color: rgb(0,51,102);">- sends a new message through the websocket</span>

### 

Document generated by Confluence on Feb 07, 2019 20:54

[Atlassian](http://www.atlassian.com/)
