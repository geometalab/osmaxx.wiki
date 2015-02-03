On the osmaxx website, the user can choose what excerpt to export:

* new user-defined bounding box
* any bounding box previously chosen by this user
* any bounding box previously chosen by other users, unless it was marked private
* fixed list of administrative areas (mostly countries)

# Excerpt choice modi
The page has two modi, one for defining a new bounding box and another for selecting previous and pre-defined excerpts. One can switch the modus with a [button group](http://getbootstrap.com/components/#btn-groups) or with [pill navigation buttons](http://getbootstrap.com/components/#nav-pills). Switching __might__ or might not discard the current mode's scope selection, including options directly related to it. Switching __must__ however retain all [[export format choices and export options choices|User Interaction Suggestion: export options]] made so far.

## Map
In both modes, a map is displayed. The map can be navigated freely as follows:

* Zoom in/out with mouse wheel
* Zoom in/out with clickable controls
* Pan through mouse drag
* Pan with arrow keys
Further interaction possibilities depend on the mode.

## Bounding box definition mode
In the bounding box definition mode, the page displays a one-line text input for the **name** of the new excerpt (required), a checkbox to indicated whether the new excerpt shall be **public** (checked by default) and a map.

### Map in bounding box definition mode
![mockup of map when choosing a bounding box](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/bbox-map-mockup.png)

A bounding box is indicated at all times while in this mode, by an opaque line at its border and by a transparent shading __outside__ the box. (So that the inside can be seen unobstructed.) The edges of the box can be moved independently by dragging with the mouse. (When starting to drag near a bounding box edge, this must not pan the map.)

## Excerpt selection mode
In this mode, the page displays a list (fixed or drop-down - __TBD__) of names of available previous or predefined selections, in the following order:

* all bounding boxes previously chosen by this user (__order TBD__, maybe reverse chronological?)
* available administrative areas, in alphabetical order
* all bounding boxes previously chosen by other users and marked public by those, in alphabetical order

The list is separated into sections with appropriate titles. For countries that aren't available as a single administrative area due to data size, but instead as several sub-country administrative areas (e.g. German Bundesländer), there will be subsections titled with the respective country name.

Only one item can be selected in the list at once. Doing so will highlight that item on the map and zoom/pan the map to optimally display it.

### Map in excerpt selection mode
When hovering the map, all available excerpts containing the geographic position of the mouse pointer will be highlighted (differently than the selected one, e.g. different color). When clicking into a single excerpt's area, this excerpt will be selected and highlighted and the selection on the list updated accordingly.

# Finishing
Once the user is satisfied with their selection they can just proceed with the [[other steps|User Interaction Suggestion]] and the selection will be used upon [[issuing the export request|User Interaction Suggestion: request submission]].