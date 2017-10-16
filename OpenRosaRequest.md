CommCare recognizes the following OpenRosaRequest versions, provided as an `X-OpenRosa-Version` header in HTTP requests

| X-OpenRosa-Version | Description | Default as Of |
| --------- | ------ | --------- |
| 1.0 | Base sync semantics | 2.0 |
| 2.0 | Signals that the device can process Asynchronous Sync responses | 2.29 |
| 2.1 | Minor release to signal CommCare 2.38 or above  | 2.38 |
| 3.0 | Signals that CommCare will accept a 422 form submission response to quarantine the submission | 2.40 |