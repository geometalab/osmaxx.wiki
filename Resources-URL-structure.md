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
      <td><code>/login</code></td><td>&bull; Login mask</td><td>public</td>
    </tr>
    <tr>
      <td><code>/</code></td>
      <td>&bull; Osmaxx welcome page/Overview</td>
      <td>public</td>
    </tr><tr>
      <td><code>/downloads</code></td>
      <td>&bull; Download overview (list of available downloads ordered by extraction order)</td>
      <td>login</td>
    </tr><tr>
      <td>&nbsp;&nbsp;&nbsp;&nbsp;<code>/{downloadUUID}</code></td>
      <td>&bull; Ships single file for download</td>
      <td>public</td>
    </tr><tr>
      <td><code>/orders</code></td>
      <td>&bull; orders overview (list of all orders: processing, finished, deleted, ...)</td>
      <td>login</td>
    </tr><tr>
      <td>&nbsp;&nbsp;&nbsp;&nbsp;<code>/new</code>
        <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>/existing_excerpt</code>
        <br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<code>/new_excerpt</code>
      </td>
      <td>&bull; Extraction order creation view
        <br />&nbsp;&nbsp;&sdot; Create order from existing excerpt
        <br />&nbsp;&nbsp;&sdot; Create order from new excerpt
      </td>
      <td>login</td>
    </tr><tr>
      <td>&nbsp;&nbsp;&nbsp;&nbsp;<code>/{extractionOrderId}`</td>
      <td>&bull; Status of an extraction order
        <br />&rarr; page to load after successful creation of extraction order
      </td>
      <td>login</td>
    </tr>
  </tbody>
</table>

## API
<table>
  <thead>
    <tr><th>Resource of osmaxx.tld</th><th>Application part / View</th><th>Access</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>/api/bounding_geometry_from_excerpt/{ID}</code></td>
      <td>[GeoJSON] Bounding geometry details used for visualization on map</td>
      <td>login</td>
    </tr>
  </body>
</table>

