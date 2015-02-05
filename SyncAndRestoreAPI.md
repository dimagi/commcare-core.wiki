## Change Log
* CommCare 2.12 - Added the concept of "extension" indices affecting syncing

### Server Device Communication Modes

There are two modes with which a remote device will interact with a server's Case database, **restore** mode, and **sync** mode. **restore** mode presumes that the server will only need to push back a full set of a user's previous case submissions (if a phone is lost, and needs to be replaced, for instance). **sync** mode presumes that the server is potentially pushing down cases to users which they had not seen before, reassigned from other users, or created from an external system. Essentially, **restore** mode is identical to sync mode, merely only performing the base case synchronization from scratch.

Case data is submitted from devices to the server via [[JavaRosa Form HTTP submissions|https://bitbucket.org/javarosa/javarosa/wiki/FormSubmissionAPI]] of XForms containing [[Case XML|casexml20]] transactions. Servers are expected to parse these blocks as outlined in the specification and maintain a repository of the cases which are maintained there. 

### User Scope

When a user syncs with the server, uses their CommCare application, or logs into the sever to use an online CommCare interaction, there exists a set of cases that should be "available" to that user. This (roughly) includes cases that are owned by that user, or cases that are derivative to cases that the user owns. It will not include all cases (even if, for instance, the user was connecting on a web browser to a server storing all cases). This set of cases is referred to as the user's **scope**. 

When syncing the server and phone both determine the current user's scope. They then identify what is currently on each device, what cases should be in scope and out of scope, and what changes need to be made to reconcile the scope so that a user on any device "sees" the same set of data.

This document outlines both how the user's current scope is determined and how a remote device and the central server should negotiate to reconcile them and receive updates for all cases in that scope.

### Case Groups

The first aspect of scope is "ownership". All cases have the concept of an "owner", which is either an individual user or a group of users. 

Case ownership can be determined in two ways. Direct ownership or group ownership. In direct ownership, the owner of a case is specified by setting the `owner_id``` of the case to be the id of a registered user. In group ownership, the server defines a group which has an id, and is associated with a set of user id's. If the ```xml
<sync xmlns="http://commcarehq.org/sync">
   <restore_id>SYNC_TOKEN_HERE</restore_id>
</sync>
```

Special care should be taken when processing case attachments [[as outlined on the appropriate API page|CaseAttachmentAPI]]

#### (optional) Hash State Confirmation
A device can additionally request a confirmation from a server about the what the current set **c_u_l** should be when it is requesting a sync. It does so by producing a digest of the current live cases on the phone and submitting it to be verified on the server.

The digest is computed by first establishing a consistent set **c_u_l** on the device by purging any cases from the phone which are not live. 

The set of cases on the device should now consist of the join of the two sets

**c_l_N** (Case set after the last sync)
**c_l_d_N** (Case transactions from the device since the last sync)

The devices will then iterate through the cases to generate the digest 

{{{
digest = 0x00
for all case c:
   digest = digest ⊕MD5(c.caseid)
```

The server can then recreate the set (**c_l_N**, **c_l_d_N**) and the associated digest and verify that the state is the same before producing and sending the next set of transactions and state tokens. 

The digest should be submitted with the "CommCare State Hash" prefix: 

{{{
ccsh:[digest]
```

If the state is not identical, the server should respond with an HTTP response code 412 for Precondition Failed. The server should not send down any case blocks as part of this transaction. At this point it is the phone's responsibility to reconcile the case lists, typically by submitting any unsent case transactions, submitting logs, purging its case database, and starting from scratch with the server's state. 

### Data Restore

Compatible servers should provide a URL which can be be queried with a GET request. The request should be capable of accepting any of the following URL parameters

|**Parameter**|**Values**|**Optional?**|
|since|**u_t_N** - the last sync token received | Yes - Defaults to sync from scratch|
|state|**s_t_N** - the state token for the phone's current state | Yes - Defaults to not checking the state|
|version|Case XML Spec version (**1.0**, **2.0**, etc)|Yes - Defaults to **1.0**|

The server should respond with an XML payload as specified in the [[OpenRosaRequest API|https://bitbucket.org/javarosa/javarosa/wiki/OpenRosaRequest]] with the appropriate transactions for the sync action. 
