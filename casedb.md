# CaseDB External Instance Definition 
The CaseDB External Instance defines an [[artificial instance interface|https://bitbucket.org/javarosa/javarosa/wiki/externalinstances]] for XForms in CommCare as a mechanism to access case data.

## CaseDB Instance Structure

All CaseDB instances share the same structure, regardless of any URI filtering used to connect the instance. The structure is represented by the abstract XML document 

```xml
<instance id="casedb" src="jr://instance/casedb"/>
<instance id="session" src="jr://instance/session"/>

<bind nodeset="/data/mother_name" calculate="instance('casedb')/casedb/case[@case_id=instance('session')/session/data/pregnancy_id]/@case_name"/>
```

this provides a convenient shorthand for accessing case information for one of the most common use cases, which is to lookup multiple values from a single case.
