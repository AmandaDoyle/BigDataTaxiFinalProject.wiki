Welcome to the BigDataTaxiFinalProject wiki!

Saturday April 4, 2015 
We successfully copied all taxi data from 2010 to 2013 onto CUSP's cluster. Had issues using wget with https://uofi.app.box.com/NYCtaxidata to copy files directly from website to CUSP shell. Our theory is that it's b/c of security measures on box.com's site. We had to copy all zip files onto local machines in PP and then copy to shell and finally cluster. We used decompress.py in https://uofi.app.box.com/NYCtaxidata to decompress all folders and files. 

Plan for Sunday: use map.py, reduce.py files from HW3, Task 1 to join all trip and fare data. 

Monday April 6, 2015 

Data Preprocessing 

Gave access to the akabd directory to Amanda and Andrea on the NYU CUSP Cluster.  Ran map.py and reduce.py scripts on the all FOIL directories to join the trips and fares data using the key attributes: medallion, hack_license, vendor_id, and pickup_datetime.  For our first TripFareJoin, we are using 4 reducers.  Its been running for 45 mins; waiting to see if it worked properly.  

The mapper and reducer have some built-in data cleaning. We control mapper and reducer and use an inner join to ensure that each record appears in both tables. 

Analysis

We are going to measure the change in taxi drop-offs at a specific intersection from 2010 to 2013.  

Using a larger regional aggregation (zip code, neighborhood) will remove the geo-spatial granularity. Using intersections still allows for aggregation for analysis but keeps the finer geographic detail. Aggregating intersections also builds in data cleaning--we eliminate records that do not have a pick-up/drop-off or have a pick-up/drop-off on non-existent streets (ie, in the river or in the middle of Central Park).  

The drop-offs we will be focusing on are those that take place on Thursday, Friday, and Saturday from 8 pm to 2 am.  This time window was selected because we wanted to capture young professionals going home after a night in the town. :)  We are also assuming that people of limited resources will not take a taxi home.  

We are also going to look at taxi pick-ups between 7am and 10am during business days and do a similar analysis. 

Also, we will try to validate our findings by looking at the change in real estate prices within a chosen radius of the intersect.  The radius that will be used has not be defined yet.  

Required Data: 
Still need to acquire a csv file with  all the lat/lng for all intersections in NYC.

April 7

Acquired the center line of all street segments in a shapefile from  https://data.cityofnewyork.us/City-Government/CSCL-PUB-Centerline/exjm-f27b. Parsed the shapefile to pull all lats and longs for every street segment. However, not sure which points are intersections.
Attempted approaches: tried only first and last points, first points, all points for each street segment list, points that appeared more than once in every point for manhattan streets.