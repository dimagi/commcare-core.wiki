There are certain data instances that CommCare makes available in the CommCare Session based on the user input in the session. These dynamic instances are referred as "Virtual" data instances inside CommCare. The primary use case of these virtual instances is to make more complicated user input available in a structured form that can be queried with the help of Xpath functions.

### Types of Virtual Instances

CommCare currently supports 2 distinct types of virtual instances -

1. [Selected Cases Instance](https://github.com/dimagi/commcare-core/wiki/Virtual-Data-Instances#selected-cases-instance)
2. [Search Input Instance](https://github.com/dimagi/commcare-core/wiki/Virtual-Data-Instances#search-input-instance)

### Selected Cases Instance

This virtual instance represents the cases selected on a case list screen that allows user to select multiple cases at once into the session. This instance has following xml structure - 

````
<results id="selected_cases">
    <value>SADF2343223I4IU43A0C0305E82C3301</value>
    <value>3F2504E04F8911D39A0C0305E82C3301</value>
</results>

````

and with the corresponsding instance connector defined as - 
`<instance id="selected_cases" src="jr://instance/selected-cases"/>`

The `value` nodes above represents the selected cases on the case list screen and `@id` is the id of datum that the case list screen represents. 

CommCare makes the selected cases instance available in the session when the user confirms the selection on a multi-select case list screen. This instance can then be referenced in the subsequent screens as long as the session is alive and doesn't end.

### Search Input Instance

This instance represents the search data entered by user on the case search screen and has following xml structure - 

````
<input id="search-input">
	<field name="key0">val0</field>
	<field name="key1">val1</field>
	<field name="key2">val2</field>
</input>
````

The instance connector for this instance is defined as -
`<instance id="search-input" src="jr://instance/search-input"/>`

The `field` nodes here represent user input for every [query datum](https://github.com/dimagi/commcare-core/wiki/Suite20#query-datum) prompt on the case search screen with `@name` corresponding to the query prompts `key` attributes.

CommCare forms this instance as soon as user gets to any case search screen in the session. As soon as user inputs any of the case search fields, CommCare updates the correspnding field value in the search input instance making this instance useful in cases when you want to calculate a search input field based on the value of some other search input. For eg. you can filter the list of cities based on the value entered for the state field by making use if this instance in a Xpath query. 

 This instance is also retained during the whole CommCare session lifecycle and can be referenced in the subsequent screens of the session. 