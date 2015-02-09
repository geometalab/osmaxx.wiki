On the osmaxx website, the user can choose how to export the chosen excerpt. The user may do this before or after actually [[choosing the excerpt|User Interaction Suggestion: data scope selection]]. Due to data size and file size limitations (__TBD__), available options might depend on the excerpt chosen. For some user-defined excerpts, no options might be available at all. (See [Conflict handling](#conflict-handling) below)

# Options
## File formats
The following export formats will be available
### GIS
* file geo data base (FileGDB, for use in Esri's ArcGIS platform)
* GeoPackage (an SQL-lite based GIS format)
* Shapefiles

### navigation / routing
* Garmin image (IMG)

## Options for GIS file formats
If any of the [GIS file formats](#gis) are selected, additional options will become available that affect export to these formats:

### Coordinate reference system
The user can choose the target coordinate reference system (CRS) for the exported GIS files. Available CRSs will be those listed on [[Coordinate Reference Systems]]. Available CRSs will be listed in groups, in the following order:
* The 4 "Widely used EPSG codes", ordered by EPGS code
* UTM codes of all UTM zones containing all or parts of the currently chosen excerpt, ordered by area of the respective overlap between zone and excerpt
* all other UTM codes, ordered by EPGS code

A sensible default (**TBD**, probably Pseudo-Merkator (EPSG 3857) or WGS 84 (EPGS 4326)) will be pre-selected initially.

The selected CRS will be used for **all** chosen GIS formats. This option will **not affect the export of navigation / routing** data.

### Detail level
The user can choose a target level of detail (LoD).

Available levels will be
* verbatim
* simplified
* combinded

The default 'verbatim' will be be pre-selected initially.

The selected LoD will be used for **all** chosen GIS formats. This option will **not affect the export of navigation / routing** data.

# Conflict handling
The user may [[change the excerpt|User Interaction Suggestion: data scope selection]] any time, independent of already chosen export options. This means that **already selected options might become unavailable**. Selected options that do become unavailable will **not** be automatically deselected. Rather, their incompatibility with the newly chosen excerpt will be visually highlighted and the user will be unable to [[proceed|User Interaction Suggestion: request submission]] until he either explicitly deselects these options or changes the excerpt again to one that supports the selected options.

Non-selected unavailable options will be inactive (i.e. grayed out and not selectable).

# Finishing
Once the user is satisfied with their selection they can just proceed with the [[final step|User Interaction Suggestion: request submission]] (issue the export request).

Alternatively, the user can go back to the [[previous step|User Interaction Suggestion: data scope selection]] and choose a different excerpt. This [might force](#conflict-handling) the user to adapt their choice of options before issuing the export request.