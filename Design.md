# Bootstrap / Setup
_Add Marker and Remove Marker_ is an IITC plugin and, at a high-level, follows the standard bootstrap/setup pattern for IITC plugins:
* Function `wrapper()` uses the typical JavaScript module pattern to define the plugin object, `window.plugin.addRemoveMarker`, with its specific properties and methods including function `setup()`.
* An HTML `script ` element is created containing a call to `wrapper()`
* The `script` element is appended to the HTML document in the browser which will, in turn, execute `wrapper()`

# Methods
All the methods and properties are members of `window.plugin.poiMarker`.
* setup
* addMarker
* checkPortalDetailsUpdated
* removeMarker

## setup
Setup function called by IITC.
* Performs standard IITC plugin setup
* Checks if the _draw tools_ IITC plugin is installed.
* Adds a `link `to Google Material Icons
* Adds the HTML for the plugin controls to the IITC toolbox
* Installs an IITC run hook (callback) for the `portalDetailsUpdated` event

## addMarker
Adds a portal marker (map pin) if the selected portal is not already marked. If a portal is not selected, there will be no saved portal data, and the user will get an alert to select a portal.  Method `checkPortalDetailsUpdated()` saves the portal data.

## checkPortalDetailsUpdated
This method is installed, in `setup()` as an IITC run hook (callback) for the `portalDetailsUpdated` event.  When it is run by IITC, it caches in a module-level variable the portal details of the selected portal.

This method takes a single data object provided by IITC.  The object has the following portal related properties:
* guid, 
* portal object
* portalData object
* portalDetails object.

## removeMarker
Removes the marker (map pin) on the portal shown in the sidebar portal details.  A portal must be selected so that there is saved portal data to identify the selected portal (See method `checkPortalDetailsUpdated()`).  If no portal is selected, an alert box will be displayed asking the user to select a portal.

This method iterates over the [Leaflet](http://leafletjs.com/) `layers` in `drawTools.drawnItems`. `drawTools.drawnItems` is a Leaflet FeatureGroup. If a marker with the latitude and longitude of the selected portal is found, it is removed from the `drawnItems` FeatureGroup.  The FeatureGroup is saved, the `pluginDrawTools` run hooks for the import event are run and, if the Ingress Planner is being used, an `update-drawing` message is sent to the Ingress Planner.
