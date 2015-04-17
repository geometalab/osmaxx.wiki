# URL Structure

| Resource of osmaxx.tld | Application part / View | access |
|--- |--- |--- |
| `/` | &bull; Login mask<br />&bull; Osmaxx welcome page/Overview (links to downloads, new extraction order, ...), <br />&rarr; current `/excerptexport` | public |
| `/downloads` | &bull; Download overview (list of available downloads ordered by extraction order), <br />&rarr; current `/excerptexport/downloads` | protected (user login) |
| &nbsp;&nbsp;&nbsp;&nbsp;`/{downloadUUID}` | &bull; Ships single file for download | public |
| `/orders` | | |
| &nbsp;&nbsp;&nbsp;&nbsp;`/new`<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`#existing-excerpt`<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`#new-excerpt` | &bull; Excerpt creation view, default shown view part: `existing excerpt`<br />&nbsp;&nbsp;&sdot; Use existing excerpts view part<br />&nbsp;&nbsp;&sdot; Create new excerpt view part | protected (user login) |
| &nbsp;&nbsp;&nbsp;&nbsp;`/{extractionOrderRequestId}` | &bull; Status of an extraction order<br />&rarr; page to load after successful creation of extraction order | protected (user login) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`/notify` | Notification api? | protected (api key)
