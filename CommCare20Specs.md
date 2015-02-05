# CommCare 2.0 Specs
Based on the experiences of CommCare's first specification version, CommCare 2.0's specifications define a more flexible, powerful, and comprehensible application engine.

## Configuration Files
[[Profile Specification|CommCareProfile]]: Unchanged from CommCare 1.0, the profile spec defines the entry point for an application

[[Suite File Specification|Suite20]]: More modular than the previous versions, the suite files define the resources for an application, menu navigation, and how to navigate through available datasets to determine what forms to enter and about what.

## Transaction Layer
[[CaseXML|casexml20]]: Updated to provide a more straightforward structure and a clear way to index between subcases.

[[LedgerXML|ledgerxml]]: Transactions to Stock models, which maintain a list of generically keyed numeric quantities

## Instance Layer Adapters
New to CommCare 2.0, persistent data is now accessed via the [[JavaRosa External Instance|https://bitbucket.org/javarosa/javarosa/wiki/externalinstances]] API. CommCare supports the following abstract external instances

[[CaseDB|casedb]]: For accessing Case data inside of XForms and in suite selection actions

[[Session|commcaresession]]: A hook into the current CommCare entry session to eliminate the last vestiges of the old preloading API.

[[Fixture|fixtures]]: Fixtures (new in 2.0) are a way to maintain read-only dynamic structured data on a device. 

[[LedgerDB|ledgerdb]]: The read-only model for accessing the database of stock models

## XForms
[[https://bitbucket.org/javarosa/javarosa/wiki/xform]]: Specifies the display, validation, and data structure of the JavaRosa-compliant CommCare forms

[[http://www.w3.org/TR/xforms]]: The official xforms spec
