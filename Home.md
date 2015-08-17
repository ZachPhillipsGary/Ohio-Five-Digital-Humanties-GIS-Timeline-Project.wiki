# Welcome to the Ohio-Five-Digital-Humanties-GIS-Timeline-Project wiki!
The goal of this project is to create an embeddable and easy to use tool for students and academics to utilize to visualize geospatial information from a public Google Sheet on a timeline. The app was built using AngularJS, Angular Openlayers3, and Vis,js.
***



## Overview

### Markers
Marker are used to represent single points of data on the time map. 

| Field        | Required           | Purpose  |
| ------------- |:-------------:| -----:|
| type     | y | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |



 | | Legal values      |       y        marker           | Let's the program know what type of data to expect in this row
category   n        any alphanumeric | Allows the user to organize data items in many-to-one families
latitude   y        decimal          |
longitude  y        decimal          |
datasource n        any alphanumeric | Stores description of marker
startDate  y         [valid date](https://msdn.microsoft.com/library/ff743760(v=vs.94).aspx) | First date at which item is visible


### Layers
Supported Formats:
* KML / KMLz
* geoJSON 
* inline openlayers3 JSON objects (experimental)

[Need to convert a Esri ArcGIS shape file into a supported format? ](http://blogs.library.duke.edu/data/2011/09/12/converting-arcgis-layers-to-google-earth/)

Required columns