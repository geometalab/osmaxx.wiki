# Interfaces & Notifications

## Map data conversion service interface

The web application will call the data conversion service passing the following params:

| Parameter | Type | Description |
|--- |--- |--- |
| Options | dictionary | List of <br />&bull; export formats <br />&bull; file names (UUID's)<br />&bull; export options. <br />See [source/excerptexport/settings/export_options.py](https://github.com/geometalab/osmaxx/blob/develop/source/excerptexport/settings/export_options.py) |
| Data directory | string | Directory to store finished files |
| Type | COUNTRY, BOUNDINGBOX | |