Note: this is the new version of the CaseXML specification, which is a replacement for the 1.N spec located at

https://bitbucket.org/javarosa/javarosa/wiki/casexml

# Changes

CaseXML 2.0 is a replacement for the CaseXML 1.0 data persistence specification. The major differences between CaseXML 1.0 and CaseXML 2.0 are as follows:

* Introduction of namespace for <case /> element.
* Moving case_id, user_id, and date_modified to attributes on the <case /> element.
* Introduction of <owner_id /> as a new concept for case ownership.
* Introduction of <index /> element for working with linked cases.

# Case Workflow XML Schema 

CommCare applications depend primarily on the use of the Case model to persist data of ongoing interactions. Currently, the operations which can be performed on a case are all manually extracted and manipulated in code. In order to generalize the model and allow for true decoupling of the contents of a case from the code which provides it, this document provides a schema for an XML element which will encapsulate operations that are performed on cases. 

## Case XML Element

The top-level element of all case interactions is the xml element `<case>`, inside of the '''http://commcarehq.org/case/transaction/v2''' namespace. For the purposes of this document, all xml will be assumed to be in that namespace other than the longform examples at the bottom.

The `<case>` element contains a subset of possible case action elements which manipulate the abstract representation of a case on the current platform. Depending on which action elements are available, the case will be modified accordingly. An arbitrary set of the subcases can be present, but their ordering is specified.

The `<case>` element schema is defined as 

```xml
<referral_visit>
 <meta>
    ....
 </meta>
 <case xmlns="http://commcarehq.org/case/transaction/v2" case_id="SADF2343223I4IU43A0C0305E82C3301" date_modified="11/17/09 21:23:43" user_id="9R3504E04F8911D39A0C0305E82C3301">
    <close/>
 </case>
</referral_visit>
```
