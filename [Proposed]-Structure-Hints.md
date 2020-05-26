Tuning transactions are included in a restore envelope to provide metadata and/or cues about the structure of the way the local data sandbox should be optimized for the program.

Implementing platforms are not required to implement successful processing for tuning directives, but should processing tuning blocks atomically (IE: the whole tuning block should be processed or none of it should). 

Platforms are welcome to process tuning blocks at any time after receiving them. They do not need to be executed before processing other data in the restore (IE: The restore can be considered successful after tuning block is received and queued, rather than processed).

```xml

<tuning xmlns="http://commcarehq.org/tuning/v1">
    <case case_type="">        <!--- 0 or More: information about a case model
                                     @case_type - Optional -->
        <index property=""/>   <!--- 0 or More: Provides an indication that the id'd property will be frequently used to filter data, and should ideally be optimized for lookups in the platform --->
    </case>
</tuning>
```

