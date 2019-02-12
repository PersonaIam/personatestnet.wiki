1.  <span>[Persona Development](index.html)</span>
2.  <span>[Persona Development](Persona-Development_65553.html)</span>
3.  <span>[Persona Documentation](Persona-Documentation_44924929.html)</span>

<span id="title-text"> Persona Development : Persona Blockchain - IPFS integration </span>
==========================================================================================

Created by <span class="author"> Vlad Tomsa</span> on Sep 03, 2018

<span class="s1">This document highlights current investigation and possible integration of the IPFS module to Persona blockchain.</span>

<span class="s1">**Short intro**</span>

<span class="s1">In essence, for our use case, IPFS (Inter Planetary File System) is a **distributed file sharing network where IPFS nodes can upload/download files**.</span>

<span class="s1">In order to communicate with this network, an I**PFS DAEMON need’s to be started**. This daemon allows communication between IPFS peers.</span>

<span class="s1">IPFS’s file upload mechanism involves requesting an I**PFS ADD command** that receives a given files, splits it into linked chunks of unique data (**IPFS OBJECTS**) , uploads them to the IPFS network. If this upload is done successfully, an **IPFS HASH** will be created. This hash is used in order to retrieve the file from the network. It’s important to remember this hash - it’s the only way you can access files on the network.</span>

<span class="s1">**Status Update**</span>

<span class="s1">Currently, we managed to implement the following functionalities:</span>

1.  <span class="s1"><span class="inline-comment-marker" data-ref="25e67799-a29d-4e3b-92a9-4935aa73f37b">Create an IPFS server that connects to the IPFS network.</span></span>
2.  <span class="s1">Create an HTTP (Proof of Concept - POC) server that accepts file transfer requests. </span>
3.  <span class="s1">Create a web client that allows File Upload and communicates with the HTTP server (2).</span>

<span class="s1">**Example flow - upload**</span>

1.  <span class="s1">The user accesses the web client and choses to upload file(s) to our network.</span>
2.  <span class="s1">After submitting to upload, each file is encrypted on the web client, to avoid plain file transfer.</span>
3.  <span class="s1">The encrypted files are send to the HTTP server.</span>
4.  <span class="s1">The HTTP server prepares each file to be uploaded and send these files to the IPFS server.</span>
5.  <span class="s1">The IPFS server tries to upload each file on the IPFS network.</span>
    1.  <span class="s1"><span class="s1">If the upload was done successfully, an IPFS hash will be associated with the uploaded file. The IPFS server will send back this hash to the HTTP server.</span></span>
    2.  <span class="s1"><span class="s1"><span class="s1">If the upload generated an error, it is send back to the HTTP server.</span></span></span>
6.  <span class="s1">The HTTP server waits for a response from the IPFS server. Once it receives this response, it will send it to the web client that initiated this process.</span>

<span class="s1">**Example flow - download**</span>

1.  <span class="s1">The user accesses the web client and send a request to the HTTP server with the IPFS hash associated to the file he/she wants to download.</span>
2.  <span class="s1">The HTTP server receives the IPFS hash and sends it to the IPFS server.</span>
3.  <span class="s1">The IPFS server tries to download the file from the IPFS network.</span>
    1.  <span class="s1">If the download was done successfully, the entire file content (encrypted) will be sent back to the HTTP server.</span>
    2.  <span class="s1">If the upload generated an error, it is send back to the HTTP server.</span>
4.  <span class="s1">The HTTP server waits for a response from the IPFS server. Once it receives this response, it will send it to the web client that initiated this process.</span>
5.  The web client receives the response and, if it contains the requested file content, will decrypt this content and present the file to the user.

<span class="s1">**Proposed solution for integrating IPFS with Persona Blockchain**</span>

1.  <span class="s1">Integrate the IPFS server module on each node, and start the IPFS server on node star up.</span>
2.  <span class="s1">We can use the ‘assets’/‘rawAssets’ field on the transaction entity for file transfer. \[**Discussion subject on Question 1**\]</span>
3.  <span class="s1">Once a “Upload file” transaction is received by a node (see “Questions” section), it starts verifying if this transaction is valid (account balance, signatures, etc). If the validation process is successful, the node will try to upload the file’s content (encrypted) to the IPFS network and, if the upload is successful, will add the IPFS HASH associated with the uploaded file, will be added to the transaction body. This transaction will be added to the transaction pool and forged hopefully.</span>

<span class="s3">Questions</span>

<span class="s1">We need to make a decision on how to transfer the file between the client and the node. Possible implementations:</span>
1.  <span class="s1">Send the entire file content directly on the “create transaction” request, on the ‘assets’ field. **In order to adapt this implementation we need to change our API request size limit, to support, let’s say, up to ~20MB.**</span>
2.  <span class="s1">Upload the file to a remote file storage, create a link to this file, add this link to the “create transaction request”. The Persona node that receives this request will access the file, add it to the IPFS network and, if the upload process was done successfully, add the IPFS Hash to the transaction body, and remove the file from the remote file storage. **In order to adapt this implementation we need to integrate with a remote file storage system.**</span>
3.  <span class="s1">Feel free to purpose other solutions.</span>

Document generated by Confluence on Feb 07, 2019 20:54

[Atlassian](http://www.atlassian.com/)
