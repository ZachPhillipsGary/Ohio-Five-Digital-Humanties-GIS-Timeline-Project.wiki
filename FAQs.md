# How do I share a map?

Easy! Once you load a map into the app, simply copy the app URL and then email, tweet, or otherwise share the link with whomever you wish to share your map with. The map URL automatically updates when ever you move forwards or backwards on the timeline, zoom in or out on the map, or move forwards or back in time on the timeline. Hence, the current URL at any time will take a visitor to a snapshot of however you currently see the map.

### Creating a map manually. 
You can create a map either by going to the app and pressing the _create_ button or by creating a new spreadsheet in Google Drive. Once you have created sheet, _place the following values in the columns of the first row_.
![fields](http://s3.postimg.org/m2nprxv6b/Screen_Shot_2015_08_17_at_2_38_35_PM.png)
Next, you'll need to publish the Google sheets document to the internet. This will allow others (include the App) to see your your data on the map. Open the document in Google Drive and follow these steps.
To publish a file:

Open a document, spreadsheet, presentation, or drawing.
1. Click the File menu.
2. Select Publish to the Web.
3. Click Publish.


#The background of my map is all white! 
If you wish to include imagery (say from Google Maps) on your map, you must add a Google maps layer to your map using the Add Layer wizard. (Click on the white bar at the top of the page and then click 'add layer')

# I'm getting an error when I try to load my map!
Common errors and how to fix them:
## Could not find required column: 
If you see this error, make sure your map has all the required columns. Remember, for the app to read a google sheet, the first row of the file must have fields with the following labels:
 `type	category	latitude	longitude	datasource	startDate	endDate	 tags	format	parameters	`	
**Don't forget: The column names are case sensitive!*
##I'm getting an Oops! error
This error can error if you haven't published the Google Sheet you are attempting to load *or* the map you are attempting to loads contains a unpublished map in a map row.

How to publish a Drive Document
* Go to the File menu.
* Select Publish to the web.
* Click Publish
* RELOAD THE FILE