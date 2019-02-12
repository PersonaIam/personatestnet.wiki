1.  <span>[Persona Development](index.html)</span>
2.  <span>[Persona Development](Persona-Development_65553.html)</span>
3.  <span>[Persona Documentation](Persona-Documentation_44924929.html)</span>

<span id="title-text"> Persona Development : Attributes API </span>
===================================================================

Created by <span class="author"> Remus Golgot</span>, last modified on Jan 31, 2019

*<span style="color: rgb(51,153,102);">**ATTRIBUTES**</span>*
=============================================================

<span style="color: rgb(51,102,255);">List Attribute Types</span>
-----------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

    GET /api/attributes/types/list

### <span style="color: rgb(255,0,0);">Response</span>

    { success: true, 
      attribute_types: [ { 
          id: 1, 
          name: 'first_name', 
          data_type: 'text', 
          validation: '{"required": true, "minLength": 2, "maxLength": 80}', 
          options: '{"documentRequired":true}' }, 
          { ...}
      ], 
      count: 12
    }

<span style="color: rgb(51,102,255);">Get Attribute Type</span>
---------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
GET /api/attributes/types
```

### <span style="color: rgb(255,0,0);">Query Parameters
</span>

| Name | Type   | Description                    | Required |
|------|--------|--------------------------------|----------|
| name | string | The name of the attribute type | **✅**    |

### <span style="color: rgb(255,0,0);">Response</span>

    { 
        success: true, 
        attribute_type: { 
            id: 1, 
            name: 'first_name', 
            data_type: 'text', 
            validation: '{"required": true, "minLength": 2, "maxLength": 80}', 
            options: '{"documentRequired":true}'
        }
    }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                               | Reason                                                         |
|---------------------------------------|----------------------------------------------------------------|
| 'Missing required property: name'     | The 'name' query parameter is missing from the request         |
| 'Attribute type not found'            | An incorrect value was provided for the 'name' query parameter |

<span style="color: rgb(51,102,255);">Create Attribute</span>
-------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/attributes
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>attribute</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>type</td>
<td>string</td>
<td>The type of the attribute that will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the attribute will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>value</td>
<td>string</td>
<td>The attribute value (encrypted with the owner's public key)</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>associations</td>
<td>array</td>
<td>The attribute associations for the new attribute</td>
<td>❌</td>
</tr>
<tr class="odd">
<td>expire_timestamp</td>
<td>integer</td>
<td>The expiration timestamp of the attribute</td>
<td>❌</td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

``` console-output
{"secret":"secret",
"publicKey":"025025025025025025025025025025025025025025025025025025025025025025",
"asset":{"attribute":[{"type":"first_name","owner":"LMs6hQAcRYmQk4vGHgE2PndcXWZxc2Du3w","value":"ABC","associations":[1]}]}}
```

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, "transactionId":"b25f92a95e714d0d9f77ce5f5797ad1a166c265002f6d26596ee059bc1cb5597" }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                    | Reason                                                              |
|------------------------------------------------------------|---------------------------------------------------------------------|
| 'Expire timestamp is required for this attribute type'     | Missing expire\_timestamp for a type that requires it               |
| 'Expire timestamp must be a timestamp in the future'       | Expire\_timestamp value is in the past, for a type that requires it |
| 'Attribute type not found'                                 | An incorrect value was provided for the 'name' body parameter       |

<span style="color: rgb(51,102,255);">Get Attribute Details</span>
------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
GET /api/attributes
```

### <span style="color: rgb(255,0,0);">Query Parameters
</span>

| Name  | Type   | Description                                                | Required |
|-------|--------|------------------------------------------------------------|----------|
| owner | string | The Persona address for which attributes will be retrieved | **✅**    |
| type  | string | The type of the attribute to be retrieved                  | **❌**    |

``` console-output
```

### <span style="color: rgb(255,0,0);">Response</span>

    A. Query made by owner and type

    { "success":true,
      "attributes":[
      {
        "id":15,"type":"address","value":"ABC",
        "owner":"LMs6hQAcRYmQk4vGHgE2PndcXWZxc2Du3w","associations":null,
        "timestamp":56937309,"expire_timestamp":57137309,"active":false,
        "associated":false,"documented":false}
      ],
      "count":1
    }

    B. Query with no results 

    { success: true, attributes: [], count: 0 }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                | Reason                                                  |
|----------------------------------------|---------------------------------------------------------|
| 'Missing required property: owner'     | The 'owner' query parameter is missing from the request |

*<span style="color: rgb(51,153,102);">**ATTRIBUTE VALIDATION REQUESTS
**</span>*
======================================================================

<span style="color: rgb(51,102,255);">Create Validation Request </span>
-----------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/attribute-validations/validationrequest
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>attribute</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>type</td>
<td>string</td>
<td>The type of the attribute that will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the attribute will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>validator</td>
<td>string</td>
<td>The Persona address of the validator</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

    { secret: '...', publicKey: '...', 
      asset: { validation: [{
                            "type":"identity_card",
                            "owner":"Lguu3RdVHxdBTsT3B5z6hHd9QsHN2UyZMk",
                            "validator":"LNJJKBGmC1GZ89XbQ4nfRRwVCZiNig2H9M"
                           }]
             }
    }

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, "transactionId":"087810a8fe77e548679dcf11edada4e8521e1473fac7378c7736707a483303f6" }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                               | Reason                                                                                                                                              |
|---------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| 'Attribute not found'                                                                 | The provided attribute does not exist                                                                                                               |
| 'Owner cannot be the validator of his own attribute'                                  | The provided validator is the same as the attribute owner                                                                                           |
| 'Owner address is invalid'                                                            | The owner's address is invalid                                                                                                                      |
| 'Validator address is invalid'                                                        | The validator's address is invalid                                                                                                                  |
| 'Validator already has a pending approval validation                                  
     request for the given attribute'                                                   | A validation request that is pending approval already exists for the attribute and validator                                                        |
| 'Validator already has a completed validation request for the given attribute'        | A validation request that is completed already exists for the attribute and validator                                                               |
| 'Validator already has an in progress validation request for the given attribute'     | The validation request cannot be created since another request which is in progress already exists for the given attribute and validator            |
| 'Attribute has no associations and therefore cannot be validated'                     | The provided attribute has no associations and a type that requires them                                                                            |
| 'Attribute is expired'                                                                | The provided attribute is expired                                                                                                                   |
| ``` console-output                                                                    
 'More than one attribute exists for this owner and type.                               
 Please provide the attributeId instead of the type'                                    
 ```                                                                                    | The attribute referenced by &lt;owner;type&gt; cannot be uniquely determined (multiple attributes of the given type exist for the the given owner). |

<span style="color: rgb(51,102,255);">Get Validation Requests</span>
--------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
GET /api/attribute-validations/validationrequest
```

### <span style="color: rgb(255,0,0);">Query Parameters </span>

| Name        | Type    | Description                                                             | Required |
|-------------|---------|-------------------------------------------------------------------------|----------|
| owner       | string  | The Persona address for which attributes will be retrieved              | **❌**    |
| validator   | string  | The type of the attribute to be retrieved                               | **❌**    |
| attributeId | integer | The ID of the attribute for which validation requests will be retrieved | **❌**    |

-   *At least one of the parameters above must be provided*

``` console-output
```

### <span style="color: rgb(255,0,0);">Response</span>

    A. Query made by validator and attributeId

    { success: true, 
      attribute_validation_requests: [{ 
                                       owner: 'Lguu3RdVHxdBTsT3B5z6hHd9QsHN2UyZMk', 
                                       type: 'identity_card', 
                                       id: 1, 
                                       attribute_id: 5, 
                                       status: 'COMPLETED', 
                                       validator: 'LNJJKBGmC1GZ89XbQ4nfRRwVCZiNig2H9M', 
                                       validation_type: 'FACE_TO_FACE', 
                                       reason: null, 
                                       timestamp: 56937084, 
                                       last_update_timestamp: null 
                                      }], 
      count: 1 
    }

    B. Query with no results 

``` data
{"success":true, "attribute_validation_requests":[], "count":0 }
```

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                                                 | Reason                                                             |
|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| 'Either the attribute id, the validation request validator or the attribute owner must be provided'     | Incorrect parameters were provided                                 |
| 'Object didn't pass validation for format address: '                                                    | Incorrect Persona address was provided for the validator parameter |

<span style="color: rgb(51,102,255);">Get Validation Score</span>
-----------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
GET /api/attribute-validations/validationscore
```

### <span style="color: rgb(255,0,0);">Query Parameters </span>

| Name  | Type   | Description                                                                           | Required |
|-------|--------|---------------------------------------------------------------------------------------|----------|
| owner | string | The Persona address of the attribute for which the validation score will be retrieved | **✅**    |
| type  | string | The type of the attribute for which the validation score will be retrieved            | **✅**    |

### <span style="color: rgb(255,0,0);">Response</span>

``` console-output
{ success: true, attribute_validations: 2 }
```

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                   | Reason                                                                                                                                              |
|-----------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| 'Object didn't pass validation for format address: '      | An incorrect Persona address was provided for the owner parameter                                                                                   |
| 'Attribute not found'                                     | No attribute was found for the given owner and type                                                                                                 |
| 'Missing required property: owner'                        | The 'owner' query parameter is missing from the request                                                                                             |
| 'Missing required property: type'                         | The 'type' query parameter is missing from the request                                                                                              |
| ``` console-output                                        
 'More than one attribute exists for this owner and type.   
 Please provide the attributeId instead of the type'        
 ```                                                        | The attribute referenced by &lt;owner;type&gt; cannot be uniquely determined (multiple attributes of the given type exist for the the given owner). |

<span style="color: rgb(51,102,255);">Approve Validation Request</span>
-----------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/attribute-validations/approve
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>validation</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>type</td>
<td>string</td>
<td>The type of the attribute that will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the attribute will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>validator</td>
<td>string</td>
<td>The Persona address of the validator</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

    { secret: '...', publicKey: '...', 
      asset: { validation: [{
                            "type":"identity_card",
                            "owner":"Lguu3RdVHxdBTsT3B5z6hHd9QsHN2UyZMk",
                            "validator":"LNJJKBGmC1GZ89XbQ4nfRRwVCZiNig2H9M"
                           }]
             }
    }

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: 'd133c35adde2da6c21b585c53d62deeefe2ec329407a12d9d011e7fe792c9233' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                        | Reason                                                                                                                                              |
|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| ``` console-output                                                             
 'Only the validator is allowed to perform this action on a validation request'  
 ```                                                                             | The user that performs the approve action must be the validator of that request                                                                     |
| ``` console-output                                                             
 'The specified attribute validation request must be pending approval            
 for the action to take place'                                                   
 ```                                                                             | The provided request must be in PENDING\_APPROVAL status for the approve action to be performed                                                     |
| ``` console-output                                                             
 'There is no validation request for this action'                                
 ```                                                                             | The validation request to be approved does not exist                                                                                                |
| ``` console-output                                                             
 'More than one attribute exists for this owner and type.                        
 Please provide the attributeId instead of the type'                             
 ```                                                                             | The attribute referenced by &lt;owner;type&gt; cannot be uniquely determined (multiple attributes of the given type exist for the the given owner). |
| 'There is no validation request that is pending approval or in progress        
     for this attribute'                                                         | The approval action cannot be performed since there is no validation request in the required state of PENDING\_APPROVAL                             |

<span style="color: rgb(51,102,255);">Decline Validation Request</span>
-----------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/attribute-validations/decline
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>validation</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>type</td>
<td>string</td>
<td>The type of the attribute that will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the attribute will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>validator</td>
<td>string</td>
<td>The Persona address of the validator</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>reason</td>
<td>string</td>
<td>The reason for declining the request (limited to 1024 characters)</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

    { secret: '...', publicKey: '...', 
      asset: { validation: [{
                            "type":"identity_card",
                            "owner":"Lguu3RdVHxdBTsT3B5z6hHd9QsHN2UyZMk",
                            "validator":"LNJJKBGmC1GZ89XbQ4nfRRwVCZiNig2H9M",
                            "reason":"some reason"
                           }]
             }
    }

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: '9c7fa6d63cf3dcd7765787a43115998a30e0b2e511516b2aee6fcc52f1844726' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                        | Reason                                                                                                                                              |
|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| ``` console-output                                                             
 'Only the validator is allowed to perform this action on a validation request'  
 ```                                                                             | The user that performs the approve action must be the validator of that request                                                                     |
| ``` console-output                                                             
 'The specified attribute validation request must be pending approval            
 for the action to take place'                                                   
 ```                                                                             | The provided request must be in PENDING\_APPROVAL status for the approve action to be performed                                                     |
| ``` console-output                                                             
 'The reason for declining a request is limited to 1024 characters'              
 ```                                                                             | The reason provided for the decline is longer than 1024 characters                                                                                  |
| ``` console-output                                                             
 'A reason must be specified when declining a validation request'                
 ```                                                                             | No reason is provided for the decline                                                                                                               |
| ``` console-output                                                             
 'More than one attribute exists for this owner and type.                        
 Please provide the attributeId instead of the type'                             
 ```                                                                             | The attribute referenced by &lt;owner;type&gt; cannot be uniquely determined (multiple attributes of the given type exist for the the given owner). |
| 'There is no validation request that is pending approval or in progress        
     for this attribute'                                                         | The decline action cannot be performed since there is no validation request in the required state of PENDING\_APPROVAL                              |

<span style="color: rgb(51,102,255);">Notarize Validation Request</span>
------------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/attribute-validations/notarize
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>validation</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>type</td>
<td>string</td>
<td>The type of the attribute that will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the attribute will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>validator</td>
<td>string</td>
<td>The Persona address of the validator</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

    { secret: '...', publicKey: '...', 
      asset: { validation: [{
                            "type":"identity_card",
                            "owner":"Lguu3RdVHxdBTsT3B5z6hHd9QsHN2UyZMk",
                            "validator":"LNJJKBGmC1GZ89XbQ4nfRRwVCZiNig2H9M"
                           }]
             }
    }

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: 'd6c8ed59c126f4d03b5588469f1ceb40b0d99f0ae1e07f5a474f4b9a16fe28ee' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                        | Reason                                                                                                                                              |
|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| ``` console-output                                                             
 'Only the validator is allowed to perform this action on a validation request'  
 ```                                                                             | The user that performs the approve action must be the validator of that request                                                                     |
| ``` console-output                                                             
 'The specified attribute validation request must be in progress                 
 for the action to take place'                                                   
 ```                                                                             | The provided request must be in IN\_PROGRESS status for the approve action to be performed                                                          |
| 'There is no validation request that is pending approval or in progress        
     for this attribute'                                                         | The notarization action cannot be performed since there is no validation request in the required state of IN\_PROGRESS                              |
| ``` console-output                                                             
 'More than one attribute exists for this owner and type.                        
 Please provide the attributeId instead of the type'                             
 ```                                                                             | The attribute referenced by &lt;owner;type&gt; cannot be uniquely determined (multiple attributes of the given type exist for the the given owner). |

<span style="color: rgb(51,102,255);">Reject Validation Request</span>
----------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/attribute-validations/reject
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>validation</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>type</td>
<td>string</td>
<td>The type of the attribute</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>owner</td>
<td>string</td>
<td>The Persona address of the owner</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>validator</td>
<td>string</td>
<td>The Persona address of the validator</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>reason</td>
<td>string</td>
<td>The reason for rejecting the request (limited to 1024 characters)</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

    { secret: '...', publicKey: '...', 
      asset: { validation: [{
                            "type":"identity_card",
                            "owner":"Lguu3RdVHxdBTsT3B5z6hHd9QsHN2UyZMk",
                            "validator":"LNJJKBGmC1GZ89XbQ4nfRRwVCZiNig2H9M",
                            "reason":"some reason"
                           }]
             }
    }

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: 'f85b100fc27d13069ce3ba446d70ff1c9c305c1243ea688cb71297a552fcc0c4' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                        | Reason                                                                                                                                              |
|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| ``` console-output                                                             
 'Only the validator is allowed to perform this action on a validation request'  
 ```                                                                             | The user that performs the approve action must be the validator of that request                                                                     |
| ``` console-output                                                             
 'The specified attribute validation request must be in progress                 
 for the action to take place'                                                   
 ```                                                                             | The provided request must be in IN\_PROGRESS status for the approve action to be performed                                                          |
| ``` console-output                                                             
 'The reason for rejecting a request is limited to 1024 characters'              
 ```                                                                             | The reason provided for the reject is longer than 1024 characters                                                                                   |
| ``` console-output                                                             
 'A reason must be specified when rejecting a validation request'                
 ```                                                                             | No reason is provided for the reject                                                                                                                |
| 'There is no validation request that is pending approval or in progress        
     for this attribute'                                                         | The rejection action cannot be performed since there is no validation request in the required state of IN\_PROGRESS                                 |
| ``` console-output                                                             
 'More than one attribute exists for this owner and type.                        
 Please provide the attributeId instead of the type'                             
 ```                                                                             | The attribute referenced by &lt;owner;type&gt; cannot be uniquely determined (multiple attributes of the given type exist for the the given owner). |

<span style="color: rgb(51,102,255);">Cancel Validation Request</span>
----------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/attribute-validations/cancel
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>validation</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>type</td>
<td>string</td>
<td>The type of the request that will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the request will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>validator</td>
<td>string</td>
<td>The Persona address of the validator</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

    { secret: '...', publicKey: '...', 
      asset: { validation: [{
                            "type":"identity_card",
                            "owner":"Lguu3RdVHxdBTsT3B5z6hHd9QsHN2UyZMk",
                            "validator":"LNJJKBGmC1GZ89XbQ4nfRRwVCZiNig2H9M"
                           }]
             }
    }

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: '59125e2c1bdb4c4132bc6eccb16c16d46355a3d75bc3d80dfe2ee3ec59f70519' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                      | Reason                                                                                                                                              |
|------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| ``` console-output                                                           
 'Only the owner is allowed to perform this action on a validation request'    
 ```                                                                           | The user that performs the approve action must be the owner of that request                                                                         |
| ``` console-output                                                           
 'The specified attribute validation request must be pending approval          
 for the action to take place'                                                 
 ```                                                                           | The provided request must be in PENDING\_APPROVAL status for the approve action to be performed                                                     |
| 'There is no validation request that is pending approval or in progress      
     for this attribute'                                                       | The cancellation action cannot be performed since there is no validation request in the required state of PENDING\_APPROVAL                         |
| ``` console-output                                                           
 'More than one attribute exists for this owner and type.                      
 Please provide the attributeId instead of the type'                           
 ```                                                                           | The attribute referenced by &lt;owner;type&gt; cannot be uniquely determined (multiple attributes of the given type exist for the the given owner). |

*<span style="color: rgb(51,153,102);">**IDENTITY USE REQUESTS**</span>*
========================================================================

<span style="color: rgb(51,102,255);">Create Identity Use Request </span>
-------------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/identity-use
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>identityuse</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the request will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>serviceName</td>
<td>string</td>
<td>The name of the service for which the request will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>serviceProvider</td>
<td>string</td>
<td>The provider of the service for which the request will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>attributes</td>
<td>array</td>
<td>Array of &lt;type, value&gt; pairs with all the required attributes for the given service</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

``` console-output
{"secret":"...","publicKey":"..","asset":{
                                      "identityuse":[{
                                             "owner":"LX9JSTgnd34zPQaE665qQqXdqiPfJ1gAoJ",
                                             "serviceName":"Ada",
                                             "serviceProvider":"LSDquEuwwggJJSHjqN46oNj1QWa3xaDqhD",
                                             "attributes":[
                                                 {"type":"identity_card","value":"HHH"}
                                             ]
                                      }]
                                  }
}
```

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: '578031250c1371069bc285fca78c13407eaca0cb4b87fa0def1cb326611e5d02' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                                                | Reason                                                                                                                                          |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| ``` console-output                                                                                     
 'Only the owner is allowed to create an identity use request'                                           
 ```                                                                                                     | The user that creates the use request cannot be the service provider of the request                                                             |
| ``` console-output                                                                                     
 'Cannot create identity use request : some attributes are expired or are missing required validations'  
 ```                                                                                                     | Some of the attributes that are part of the request are expired or inactive ( have an insufficient number of validations for the given service) |
| ``` console-output                                                                                     
 'Cannot create identity use request : some required attribute values are not provided in the request'   
 ```                                                                                                     | Some of the attributes required by the service are not provided in the actual request                                                           |
| ``` console-output                                                                                     
 'An identity use request cannot be created for an inactive service'                                     
 ```                                                                                                     | The service for which the request will be created is inactive                                                                                   |
| 'A pending approval identity use request already exists'                                               | The request cannot be created because this owner already has a request that is pending approval for this service                                |
| 'An active identity use request already exists'                                                        | The request cannot be created because this owner already has a request that is active for this service                                          |

<span style="color: rgb(51,102,255);">Get Identity Use Requests</span>
----------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
GET /api/identity-use
```

### <span style="color: rgb(255,0,0);">Query Parameters </span>

| Name            | Type   | Description                                                          | Required  |
|-----------------|--------|----------------------------------------------------------------------|-----------|
| owner           | string | The Persona address of user for which the requests will be retrieved | **❌**     |
| serviceName     | string | The name of the service for which the requests will be retrieved     | ****❌**** |
| serviceProvider | string | The provider of the service for which the requests will be retrieved | ****❌**** |
| serviceId       | string | The ID of the service for which the requests will be retrieved       | **❌**     |

-   *At least one of the parameters above must be provided*
-   *If 'serviceName' is specified, then 'serviceProvider' must also be specified*

*Query parameter precedence:*

1.  *&lt;owner; serviceId&gt;*
2.  *serviceId*
3.  *owner*
4.  *&lt;serviceName;serviceProvider&gt;*
5.  *serviceProvider*

### <span style="color: rgb(255,0,0);">Response</span>

    A. Query made by serviceName and serviceProvider

``` console-output
{ success: true,
  identity_use_requests: 
   [ { owner: 'LX9JSTgnd34zPQaE665qQqXdqiPfJ1gAoJ',
       attribute_types: '["identity_card"]',
       name: 'Amelie',
       provider: 'LSDquEuwwggJJSHjqN46oNj1QWa3xaDqhD',
       description: 'Modus',
       timestamp: 56937642,
       id: 1,
       status: 'PENDING_APPROVAL',
       reason: null,
       attributes: '[{"type":"identity_card","value":"QmXaErkZBhwTNSLcesqgmtA3shYqpvqxhdWEydtjo9SEb8"}]',
       service_status: 'ACTIVE' } ],
  count: 1 }
```

    B. Query made by owner and serviceId ( validation_requests are retrieved only in this scenario )

``` console-output
{ success: true,
  identity_use_requests: 
   [ { owner: 'LX9JSTgnd34zPQaE665qQqXdqiPfJ1gAoJ',
       attribute_types: '["identity_card"]',
       name: 'Ada',
       provider: 'LSDquEuwwggJJSHjqN46oNj1QWa3xaDqhD',
       description: 'Modus',
       timestamp: 56937662,
       id: 2,
       status: 'PENDING_APPROVAL',
       reason: null,
       attributes: '[{"type":"identity_card","value":"QmXaErkZBhwTNSLcesqgmtA3shYqpvqxhdWEydtjo9SEb8"}]',
       service_status: 'ACTIVE' } ],
  validation_requests_count: 2,
  validation_requests: 
   [ { id: 6,
       attribute_id: 20,
       validator: 'LbDsDwL3vt9e35f3djJZHxWHfHGXntq3N5',
       status: 'COMPLETED',
       validation_type: 'FACE_TO_FACE',
       type: 'identity_card' },
     { id: 9,
       attribute_id: 20,
       validator: 'LWBeHAE1LjaPXLsedn3aqGtNU4zw6CNkR9',
       status: 'COMPLETED',
       validation_type: 'FACE_TO_FACE',
       type: 'identity_card' } ] }

C. Query with no results
```

``` data
{"success":true,"identity_use_requests":[],"count":0}
```

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                                                 | Reason                                                                             |
|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| 'Either the attribute id, the validation request validator or the attribute owner must be provided'     | Incorrect parameters were provided                                                 |
| 'Object didn't pass validation for format address: '                                                    | Incorrect Persona address was provided for the owner or serviceProvider parameters |
| 'If the serviceName parameter is specified, the serviceProvider parameter  must also be specified'      | The query contains the serviceName, but not the serviceProvider as well            |

<span style="color: rgb(51,102,255);">Approve Identity Use Request</span>
-------------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/identity-use/approve
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>identityuse</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the request will be approved</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>serviceName</td>
<td>string</td>
<td>The name of the service for which the request will be approved</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>serviceProvider</td>
<td>string</td>
<td>The provider of the service for which the request will be approved</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

    { secret: '...', publicKey: '...', 
      asset: { identityuse:  [{
                      "owner":"LX9JSTgnd34zPQaE665qQqXdqiPfJ1gAoJ",
                      "serviceName":"Ada",
                      "serviceProvider":"LSDquEuwwggJJSHjqN46oNj1QWa3xaDqhD"
                      }]
             }
    }

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: '6d62b60538a25040719ebbfe4bf472a75fbbef9207532da68202c5f4aaad9b98' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                                      | Reason                                                                                                                                                                                |
|----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ``` console-output                                                                           
 'Only the service provider is allowed to perform this action on a validation request'         
 ```                                                                                           | The user that performs the approve action must be the provider of the service of that request                                                                                         |
| ``` console-output                                                                           
 'The specified identity use request must be in pending approval status                        
 for the action to take place'                                                                 
 ```                                                                                           | The provided request must be in PENDING\_APPROVAL status for the approve action to be performed                                                                                       |
| ``` console-output                                                                           
 'No action can be performed on an identity use request which belongs to                       
 an inactive service'                                                                          
 ```                                                                                           | The service on which the request was created is now inactive, and no action can subsequently be performed on the request                                                              |
| 'There is no identity use request that is pending approval or active for this attribute'     | The given action (APPROVE) cannot be performed on the request, since it has a status that does not allow it to be changed. Only Pending Approval and Active requests can be answered. |
| ``` console-output                                                                           
 'There is no identity use request for this action'                                            
 ```                                                                                           | The identity use request to be approved does not exist                                                                                                                                |

<span style="color: rgb(51,102,255);">Decline Identity Use Request</span>
-------------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/identity-use/decline
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>identityuse</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the request will be declined</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>serviceName</td>
<td>string</td>
<td>The name of the service for which the request will be declined</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>serviceProvider</td>
<td>string</td>
<td>The provider of the service for which the request will be declined</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>reason</td>
<td>string</td>
<td>The reason for declining the request (limited to 1024 characters)</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

    { secret: '...', publicKey: '...', 
      asset: { validation: [{                   
                            "owner":"Lguu3RdVHxdBTsT3B5z6hHd9QsHN2UyZMk", 
                            "serviceName":"Ada",
                            "serviceProvider":"LSDquEuwwggJJSHjqN46oNj1QWa3xaDqhD",
                            "reason":"some reason"
                           }]
             }
    }

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: '030cca25405fa440277a2d226656bc281744657f805c1e66480c132d8f89a8692e' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                                      | Reason                                                                                                                                                                                |
|----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ``` console-output                                                                           
 'Only the service provider is allowed to perform this action on an identity use request'      
 ```                                                                                           | The user that performs the approve action must be the service provider of that request                                                                                                |
| ``` console-output                                                                           
 'The specified attribute validation request must be pending approval                          
 for the action to take place'                                                                 
 ```                                                                                           | The provided request must be in PENDING\_APPROVAL status for the approve action to be performed                                                                                       |
| ``` console-output                                                                           
 'The reason for declining a request is limited to 1024 characters'                            
 ```                                                                                           | The reason provided for the decline is longer than 1024 characters                                                                                                                    |
| ``` console-output                                                                           
 'A reason must be specified when declining an identity use request'                           
 ```                                                                                           | No reason is provided for the decline action                                                                                                                                          |
| 'There is no identity use request that is pending approval or active for this attribute'     | The given action (DECLINE) cannot be performed on the request, since it has a status that does not allow it to be changed. Only Pending Approval and Active requests can be answered. |
| ``` console-output                                                                           
 'No action can be performed on an identity use request which belongs to an inactive service'  
 ```                                                                                           | The service on which the request was created is now inactive, and no action can subsequently be performed on the request                                                              |

<span style="color: rgb(51,102,255);">End Identity Use Request</span>
---------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/identity-use/end
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>identityuse</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the request will be ended</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>serviceName</td>
<td>string</td>
<td>The name of the service for which the request will be ended</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>serviceProvider</td>
<td>string</td>
<td>The provider of the service for which the request will be ended</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>reason</td>
<td>string</td>
<td>The reason for ending the request (limited to 1024 characters)</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

    { secret: '...', publicKey: '...', 
      asset: { identityuse: [{
                            "owner":"Lguu3RdVHxdBTsT3B5z6hHd9QsHN2UyZMk",
                            "serviceName":"Ada",
                            "serviceProvider":"LSDquEuwwggJJSHjqN46oNj1QWa3xaDqhD"
                           }]
             }
    }

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: '2086a2a0d773f1eecf07c6e0158caadb3017b015272c7c3d8ac391ec960aa8a5' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                                      | Reason                                                                                                                                                                            |
|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ``` console-output                                                                           
 'Only the owner is allowed to perform this action on an identity use request'                 
 ```                                                                                           | The user that performs the approve action must be the owner of that request                                                                                                       |
| ``` console-output                                                                           
 'The specified identity use request must be active for the action to take place'              
 ```                                                                                           | The provided request must be in ACTIVE status for the approve action to be performed                                                                                              |
| ``` console-output                                                                           
 'No action can be performed on an identity use request which belongs to an inactive service'  
 ```                                                                                           | The service on which the request was created is now inactive, and no action can subsequently be performed on the request                                                          |
| 'The reason for ending a request is limited to 1024 characters'                              | The reason provided for ending the identity use request exceeds the limit of 1024 characters                                                                                      |
| 'There is no identity use request that is pending approval or active for this attribute'     | The given action (END) cannot be performed on the request, since it has a status that does not allow it to be changed. Only Pending Approval and Active requests can be answered. |
| 'A reason must be specified when ending an identity use request'                             | The action to end the identity use request was made without providing a reason                                                                                                    |

<span style="color: rgb(51,102,255);">Cancel Identity Use Request</span>
------------------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/identity-use/cancel
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the sender</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>identityuse</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>owner</td>
<td>string</td>
<td>The Persona address for which the request will be canceled</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>serviceName</td>
<td>string</td>
<td>The name of the service for which the request will be canceled</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>serviceProvider</td>
<td>string</td>
<td>The provider of the service for which the request will be canceled</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

    { secret: '...', publicKey: '...', 
      asset: { identityuse: [{
                            "owner":"Lguu3RdVHxdBTsT3B5z6hHd9QsHN2UyZMk",
                            "serviceName":"Ada",
                            "serviceProvider":"LSDquEuwwggJJSHjqN46oNj1QWa3xaDqhD"
                           }]
             }
    }

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: '3c31c46586ce38fe7ba1b32194dd8952eacc8a4336d0d7ed82cc0dde294c9e0e' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                                                      | Reason                                                                                                                                                                               |
|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ``` console-output                                                                           
 'Only the service provider is allowed to perform this action on an identity use request'      
 ```                                                                                           | The user that performs the approve action must be the service provider of that request                                                                                               |
| ``` console-output                                                                           
 'The specified identity use request must be in pending approval status                        
 for the action to take place'                                                                 
 ```                                                                                           | The provided request must be in PENDING\_APPROVAL status for the approve action to be performed                                                                                      |
| 'There is no identity use request that is pending approval or active for this attribute'     | The given action (CANCEL) cannot be performed on the request, since it has a status that does not allow it to be changed. Only Pending Approval and Active requests can be answered. |
| ``` console-output                                                                           
 'No action can be performed on an identity use request which belongs to an inactive service'  
 ```                                                                                           | The service on which the request was created is now inactive, and no action can subsequently be performed on the request                                                             |

*<span style="color: rgb(51,153,102);">**SERVICES**</span>*
===========================================================

<span style="color: rgb(51,102,255);">Create Service
</span>
----------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
POST /api/services
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the service provider user</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the service provider user</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>service</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>name</td>
<td>string</td>
<td>The name of the service that will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>provider</td>
<td>string</td>
<td>The provider of the service that will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>description</td>
<td>string</td>
<td>The description of the service that will be created</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>validations_required</td>
<td>integer</td>
<td>The minimum number of completed and active validations each attribute that is part of the service must have</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>attributeTypes</td>
<td>array</td>
<td>Array of &lt;type, value&gt; pairs with all the required attributes for the given service</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

``` console-output
{"secret":"...","publicKey":"..","asset":{
                                      "service":{
                                             "name":"serviceExample",
                                             "description":"descriptionExample",
                                             "provider":"LSDquEuwwggJJSHjqN46oNj1QWa3xaDqhD",
                                             "validations_required":2,
                                             "attributeTypes":["identity_card"]
                                       }
                                  }
}
```

### <span style="color: rgb(255,0,0);">Response</span>

    { "success":true, transactionId: '0469f4ed37422d0daccbd9e37f7846e3e3220fc8242cc6d0b0856520ff6e6136' }

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                                     | Reason                                                                |
|-------------------------------------------------------------|-----------------------------------------------------------------------|
| ``` console-output                                          
 'A service with this name already exists for this provider'  
 ```                                                          | The provider already has a service with the same name                 |
| ``` console-output                                          
 'The service description is limited to 2048 characters'      
 ```                                                          | The provided service description exceeds the limit of 2048 characters |

<span style="color: rgb(51,102,255);">Get Services
</span>
--------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

    GET /api/services

### <span style="color: rgb(255,0,0);">Query Parameters
</span>

| Name     | Type    | Description                                                              | Required  |
|----------|---------|--------------------------------------------------------------------------|-----------|
| name     | string  | The name based on which services will be retrieved                       | ****❌**** |
| provider | string  | The Persona address of the provider for which services will be retrieved | **❌**     |
| id       | integer | The ID of the service to be retrieved                                    | **❌**     |
| status   | string  | The status based on which services will be retrieved                     | **❌**     |

### <span style="color: rgb(255,0,0);">Response</span>

    A. With results (by service provider) 

``` console-output
GET /api/services?provider=LTAAFiSnPSsZXnNPGD6dg7cfy2gm4o6Fu7
```

``` data
{ "success":true, "services":[
                    {"id":1,
                     "name":"firstService",
                     "provider":"LTAAFiSnPSsZXnNPGD6dg7cfy2gm4o6Fu7",
                     "description":"description",
                     "status":"INACTIVE",
                     "timestamp":57360971,
                     "attribute_types":"[\"identity_card\"]",
                     "validations_required":2
                    },
                    {"id":2,
                     "name":"secondService",
                     "provider":"LTAAFiSnPSsZXnNPGD6dg7cfy2gm4o6Fu7",
                     "description":"xyz",
                     "status":"ACTIVE",
                     "timestamp":57360981,
                     "attribute_types":"[\"identity_card\"]",
                     "validations_required":1}
                ],
"count":2 
}
```

    B. With results (by service name) 

``` console-output
GET /api/services?name=firstService
```

    { "success":true, "services":[
                        {   "id":1,
                            "name":"firstService",
                            "provider":"LTAAFiSnPSsZXnNPGD6dg7cfy2gm4o6Fu7",
                            "description":"description",
                            "status":"INACTIVE",
                            "timestamp":57360971,
                            "attribute_types":"[\"identity_card\"]",
                            "validations_required":2
                        }
                      ],
      "count":1
    }

    C. With results (by status and provider) 

``` console-output
GET /api/services?provider=LTAAFiSnPSsZXnNPGD6dg7cfy2gm4o6Fu7&status=INACTIVE
```

    { "success":true, "services":[

                              { "id":1,
                                "name":"firstService",
                                "provider":"LTAAFiSnPSsZXnNPGD6dg7cfy2gm4o6Fu7",
                                "description":"description",
                                "status":"INACTIVE",
                                "timestamp":57360971,
                                "attribute_types":"[\"identity_card\"]",
                                "validations_required":2
                              }
                       ],
      "count":1
    }


    C. Query with no results

``` console-output
{ success: true, services: [], count: 0 }
```

<span style="color: rgb(51,102,255);">Get Service Attribute Types
</span>
-----------------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

    GET /api/services/attributeTypes

### <span style="color: rgb(255,0,0);">Query Parameters
</span>

| Name     | Type   | Description                                                                                                 | Required |
|----------|--------|-------------------------------------------------------------------------------------------------------------|----------|
| name     | string | The name of the service for which the required attribute types will be retrieved                            | **✅**    |
| provider | string | The Persona address of the provider of the service for which the required attribute types will be retrieved | **✅**    |

### <span style="color: rgb(255,0,0);">Response</span>

``` console-output
GET api/services/attributeTypes?name=firstService&provider=LTAAFiSnPSsZXnNPGD6dg7cfy2gm4o6Fu7
```

``` data
{"success":true,"service_attribute_types":["identity_card"]}
```

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                         | Reason                                                                  |
|-------------------------------------------------|-------------------------------------------------------------------------|
| ``` console-output                              
 'No service was found for the given parameters'  
 ```                                              | The provided name and provider do not correspond to an existing service |

<span style="color: rgb(51,102,255);">Inactivate Service
</span>
--------------------------------------------------------

### <span style="color: rgb(255,0,0);">Endpoint</span>

``` console-output
PUT /api/services/inactivate
```

### <span style="color: rgb(255,0,0);">Body Parameters
</span>

<table>
<thead>
<tr class="header">
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Required</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>secret</td>
<td>string</td>
<td>The secret of the service provider user</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>publicKey</td>
<td>string</td>
<td>The publicKey of the service provider user</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>asset</td>
<td>object</td>
<td>The request asset</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>service</td>
<td>object</td>
<td><br />
</td>
<td><strong>✅</strong></td>
</tr>
<tr class="odd">
<td>name</td>
<td>string</td>
<td>The name of the service that will be inactivated</td>
<td><strong>✅</strong></td>
</tr>
<tr class="even">
<td>provider</td>
<td>string</td>
<td>The provider of the service that will be inactivated</td>
<td><strong>✅</strong></td>
</tr>
</tbody>
</table>

### <span style="color: rgb(255,0,0);">Request</span>

``` console-output
{ "secret":"...",
  "publicKey":"...","asset":{"service":{"name":"Ali","provider":"LSDquEuwwggJJSHjqN46oNj1QWa3xaDqhD"}}}
```

### <span style="color: rgb(255,0,0);">Response</span>

``` console-output
{"success":true,"transactionId":"247f8a353b47a990328f83444e7fea56c96af391f036471cc7ba6dc6fa0b4632"}
```

### <span style="color: rgb(255,0,0);">Errors</span>

| Message                                         | Reason                                        |
|-------------------------------------------------|-----------------------------------------------|
| ``` console-output                              
 'No service was found for the given parameters'  
 ```                                              | The service to inactivate does not exist      |
| ``` console-output                              
 'The service is already inactive'                
 ```                                              | The service to inactivate is already inactive |

*<span style="color: rgb(255,0,0);"><span style="color: rgb(51,51,51);text-decoration: none;"><span style="color: rgb(51,51,51);text-decoration: none;"><span style="color: rgb(0,136,0);text-decoration: none;"><span style="color: rgb(51,51,51);text-decoration: none;"><span style="color: rgb(51,51,51);text-decoration: none;"><span style="color: rgb(0,136,0);text-decoration: none;">
</span></span></span></span></span></span></span>*

Attachments:
------------

<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [image2019-1-11\_12-12-9.png](attachments/23494657/340000775.png) (image/png)

Document generated by Confluence on Feb 07, 2019 20:54

[Atlassian](http://www.atlassian.com/)
