# URL Structure

## Access

- **public**: public
- **login**: protected by user login / OAuth
- **apikey**: protected by api key

## Resources

<table>
  <thead>
    <tr><th>Resource of osmaxx.tld</th><th>Application part / View</th><th>Access</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>`/login`</td><td>&bull; Login mask</td><td>public</td>
    </tr>
    <tr>
      <td>`/`</td>
      <td>&bull; Osmaxx welcome page/Overview</td>
      <td>public</td>
    </tr><tr>
      <td>`/downloads`</td>
      <td>&bull; Download overview (list of available downloads ordered by extraction order)</td>
      <td>login</td>
    </tr><tr>
      <td>&nbsp;&nbsp;&nbsp;&nbsp;`/{downloadUUID}`</td>
      <td>&bull; Ships single file for download</td>
      <td>public</td>
    </tr><tr>
      <td>`/orders`</td>
      <td>&bull; orders overview (list of all orders: processing, finished, deleted, ...)</td>
      <td>login</td>
    </tr><tr>
      <td>&nbsp;&nbsp;&nbsp;&nbsp;`/new`
        <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`/existing_excerpt`
        <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`/new_excerpt`</td>
      <td>&bull; Extraction order creation view
        <br />&nbsp;&nbsp;&sdot; Create order from existing excerpt
        <br />&nbsp;&nbsp;&sdot; Create order from new excerpt</td>
      <td>login</td>
    </tr><tr>
      <td>&nbsp;&nbsp;&nbsp;&nbsp;`/{extractionOrderId}`</td>
      <td>&bull; Status of an extraction order
        <br />&rarr; page to load after successful creation of extraction order</td>
      <td>login</td>
    </tr>
  </tbody>
</table>