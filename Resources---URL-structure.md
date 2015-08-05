# URL Structure

## Access

- **public**: public
- **login**: protected by user login / OAuth
- **apikey**: protected by api key

## Resources

| Resource of osmaxx.tld | Application part / View | Access |
|--- |--- |--- |
| `/` | &bull; Login mask<br />&bull; Osmaxx welcome page/Overview (links to downloads, new extraction order, ...), <br />&rarr; current `/excerptexport` | public |
| `/downloads` | &bull; Download overview (list of available downloads ordered by extraction order), <br />&rarr; current `/excerptexport/downloads` | login |
| &nbsp;&nbsp;&nbsp;&nbsp;`/{downloadUUID}` | &bull; Ships single file for download | public |
| `/orders` | &bull; orders overview (list of all orders: processing, finished, deleted, ...) | login |
| &nbsp;&nbsp;&nbsp;&nbsp;`/new`<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`#existing-excerpt`<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`#new-excerpt` | &bull; Extraction order creation view, default shown view part: `existing excerpt`<br />&nbsp;&nbsp;&sdot; Use existing excerpts view part<br />&nbsp;&nbsp;&sdot; Create new excerpt view part | login |
| &nbsp;&nbsp;&nbsp;&nbsp;`/new` [post] | &bull; Create new extraction order | login |
| &nbsp;&nbsp;&nbsp;&nbsp;`/{extractionOrderId}` | &bull; Status of an extraction order<br />&rarr; page to load after successful creation of extraction order | login |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`/notify` | Notification api? | apikey

## Client routing (Form modes)

At the moment, there are only two form modes:
* use existing excerpt
* create new excerpt

![](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/ExcerptExportFormModes.png)