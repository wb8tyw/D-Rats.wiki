The map source editor needed a number of changes just to get the editor to launch. Once those were done, the problem is that the usgs.gov has changed how to request their data for download. I am still experimenting with that.

It appears that we will have to use the latitudes and longitudes of two corners of the map to specify what site codes that you want.

And then the data comes with a Unicode tag in the XML and lxml complains about that.

And while it is now launching, it is only displaying the two static sources, and reporting noting to edit here.
At this point, I do not know if that is an intended behavior for the static sources.
