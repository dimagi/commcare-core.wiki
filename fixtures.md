# Fixture External Instance Definition 
The Fixture External Instance defines an [[artificial instance interface|https://bitbucket.org/javarosa/javarosa/wiki/externalinstances]] for XForms in CommCare to access fixtures.
## Fixture Instance Structure

Fixtures are inherently self-structured XML documents. The root element of a fixture's instance is simply the root element of the defined document

## Fixture URI's
The following URI's can be used to reference fixtures.

#### jr://instance/fixture/**FIXTUREID**
Creates an instance which references the fixture defined by **FIXTUREID**. Fixtures may be defined both for a particular user on a device as well as globally, in which case the [[current session's|commcaresession]] **userid** value is used to index the appropriate fixture.

## Providing Fixtures to a CommCare Application

Fixtures can be loaded onto the phone in one of two ways. Either the fixture will be included as part of a [[Structured OpenRosa Response|https://bitbucket.org/javarosa/javarosa/wiki/OpenRosaAPI]] payload, or it can be included in [[the suite file declaration for an application|Suite20]] for fixtures which are not user specific.

Fixture declarations contain a unique ID for a fixture as well as an optional id for a specific user which the fixture is assigned to. CommCare will maintain one fixture per ID/User, and if another with the same id and user_id is provided (during a restore for instance) it will overwrite the current fixture all-at-once (not incrementally).

The fixture declaration XML is

```xml

<fixture id="" user_id="">                  <!-- id is the unique id for this fixture. user_id is optional -->
    <*>                                     <!-- Exactly One: The root node of the fixture. treated as the root node of an independent XML document -->
      ....                                  <!-- The rest of the fixture structure is an arbitrary XML doc -->
    </*>
</fixture>
```
