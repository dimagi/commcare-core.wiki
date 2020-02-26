CommCare uses the core [OpenRosa Form Submission API](https://bitbucket.org/javarosa/javarosa/wiki/FormSubmissionAPI) standard for submitting Form Data to servers. In addition to those core behaviors, there are additional mechanisms used in CommCare servers to provide further metadata or signaling between devices and the server.

## Headers

CommCare submissions should contain additional headers with requests

| Header                     | Value                | Details                                                                    |
|----------------------------|----------------------|----------------------------------------------------------------------------|
| `X-OpenRosa-Version`         | `3.0`                  |                                                                            |
| `X-CommCareHQ-LastSyncToken` | Last Successful Sync | Outlined [Here](https://github.com/dimagi/commcare-core/wiki/SyncAndRestoreAPI) |
| `x-openrosa-deviceid`        | current device id    | Unique identifier for the physical device underneath the runtime           |

## Responses

Form submission requests can have 
