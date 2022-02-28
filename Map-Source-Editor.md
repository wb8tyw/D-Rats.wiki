The map source editor needed a number of changes just to get the editor to launch. Once those were done, the problem is that the usgs.gov has changed how to request their data for download. I am still experimenting with that.

The biggest issue was that my d-rats.config had a partially configured rivers section where it had a rivers data item with no sites.  For python3, that resulted in the Map Source code trying to open a site named "", which generated an error.

It took me a while to find that, and in the mean time, there appear to be changes in the USGS data and queries.

The hard part was in finding a good site code to use as test data.
I finally found that by using a query on the https://waterdata.usgs.gov site.

Then I found that the data format had changed slightly, and that the results of the dialog were initially not being retrieved.

The results of the map-source editor for USGS and probably the buoy sites are not being saved by the unit test program, and are only saved by d-rats once the program exits normally.   We may want to change that in the future.

The GUI interface also needs work.   Buttons should be marked "Save" or "Cancel", and the operation of the add button is non-intuitive that you need to set the map source type first.   And we have a lot of active menus where many functions do not work.

As finding site codes is such a pain, that should also be enhanced.

It appears that we will have to use the latitudes and longitudes of two corners of the map to specify what site codes that you want.
