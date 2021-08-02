Since CommCare 2.29

A remote-request node defines a session template in the same format as an <entry> node. Rather than defining a session path with ends in form entry, however, it defines a user path which ends in a POST request to a server with data collected during the session. This is used for synchronous search and case claiming.

### Suite File Specification

e.g.

    <remote-request>
        <post url="" relevant="">     <!----------- (Exactly 1) - Defines the post request that will execute when the path is completed
                                                                  @url - Exactly 1 - The POST endpoint to be used
                                                                  @relevant - At Most 1 - an xpath expression that is evaluated before performing the post request. If it evaluates to false, the request is not made. -->

            <data key="" ref=""/>     <!----------- (0 or more) - key value pairs to be included as POST data
                                                                  @key- Exactly 1 - String literal key value
                                                                  @ref - Exactly 1 - XPath expression which will be evaluated to calculate the value -->
        </post>
        <instance/>                   <!----------- As per the <entry> specification -->
        <command id="...">            <!----------- As per the <entry> specification -->
            <display/>
        </command>
        <session/>                    <!----------- As per the <entry> specification, note the <query> datum definition below which is common in remote-requests -->
        <stack/>                      <!----------- As per the <entry> specification -->
    </remote-request>
Query Datum
Since CommCare 2.29

Inside of a session's step declarations, an app can define a query step to perform a synchronous get request to a remote server, and inject the response payload into a virtual instance which will persist for the remainder of the session.

When executing a CommCare Session, a query step should present a set of prompts to the user to enter search parameters and provide a trigger to then execute a query request with the included data and place the response payload into a virtual instance before proceeding to the next step.

Query steps are most commonly used in <remote-request> sessions, but can be included in any session template.

Currently this is used to support searching for remote cases to claim with a remote request.

            <query 
                   url=""                   <!----------- required - The URL endpoint for the GET query request -->
                   storage-instance=""      <!----------- required - The id of the Virtual Session Instance where the result of the request can be queried -->
                   template=""              <!----------- optional - The ID of an instance template to use for the results to optimize performance. Only 'case' is currently supported -->
                   default_search="">       <!----------- optional - One of ('true', 'false'). If true, when the session navigates to the query step, it should be performed immediately (using the <data> values) without requiring user input. -->

                  <data key="" ref=""/>     <!----------- (0 or more) - key value pair for a parameters which will always be included in the search regardless of user input
                                                                        @key - required - String literal key value
                                                                        @ref - required - XPath expression which will be evaluated to calculate the value -->
  
                  <prompt                   <!----------- (0 or more) - key value pairs for parameters for the search whose value should be provided by user input -->
                          key=""            <!----------- required - String literal key value -->
                          input=""          <!----------- optional - A cue for the UI to provide the user with a widget to facilitate input. If not provided, the user should enter a value as a raw string.
                                                                     Supported inputs:
                                                                     select (Since CommCare 2.51) -  Provides a multi-select checkbox widget with choices defined by the nested 'itemset' node. Adds the selected choice values to the query request parameters. 
                                                                     select1 - Provides a single-select dropdown widget with choices defined by the nested 'itemset' node. Adds the selected choice value to the query request parameters.
                                                                     daterange - Allows user to select a range of date for the field. Adds the selected range in format '__range__startDate__endDate' to the query request parameters.
                                                                     address - A geocoder widget that allows user to select an address to query with. -->

                          default=""       <!----------- optional - An XPath expression which should be executed before prompts are displayed to the user to pre-populate a value for the prompt -->
                          receive=""       <!----------- optional - Used in combination with a geocoder widget to retain a specific value like state or city from the geocoder result -->
                          hidden="">       <!----------- optional - Boolean value to hide a prompt from UI -->

                           <display/>       <!-- (Exactly 1) - Label for the prompt. Standard display block as defined in entry elements -->
                           <itemset/>       <!-- (At Most 1) - If the prompt is a select or select1 input, defines the choices to be used. Follows the XForm itemset definition -->
                  </prompt>
            </query>
Note - Different platforms may have different support for input widgets. If an input widget isn't supported, the user will be presented with a raw input text field.


### Remote Request Workflow

Remote request is a 2 part workflow including a Query and a Post request with user selction from results. We first show the user query prompts using the <query> definition allowing the user to input values for query prompts and trigger a search using those prompts from UI. The query request is a http request to the url formed by appending the user inputs as query parameters to the given @url in <query> block. Results from this query request are then showed to the user using the [detail](https://github.com/dimagi/commcare-core/wiki/Suite20#detail) definition specified by session datum in the <remote-request>. The user selection from these results is stored into the session datum to be used in the Post Request. Once the Query workflow completes with a user selection, the engine fires a post request with the session datum collected in query workflow. 

