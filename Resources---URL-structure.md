# URL Structure

| Resource of osmaxx.tld | Application part / View | access |
|--- |--- |--- |
| `/` | &bull; Login mask<br />&bull; Osmaxx welcome page/Overview (links to downloads, new extraction order, ...), <br />&rarr; current `/excerptexport` | public |
| `/downloads` | &bull; Download overview (list of excerpt export requests and its available downloads), <br />&rarr; current `/excerptexport/downloads` | protected (user login) |
| `/downloads/{downloadUUID}` | &bull; Ships single file for download | public |
| `/orders/new`<br />&nbsp;&nbsp;`#existing-excerpt`<br />&nbsp;&nbsp;`#new-excerpt` | &bull; Excerpt creation view, default shown view part "use existing excerpts"<br />&nbsp;&nbsp;&sdot; Use existing excerpts view part<br />&nbsp;&nbsp;&sdot; Create new excerpt view part | protected (user login) |
| `/orders/{extractionOrderRequestId}` | &bull; Status of an extraction order, page to load after successful export request creation | protected (user login) |
| `/orders/{extractionOrderRequestId}/notify` | Notification api? | protected (api key)
