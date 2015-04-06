Welcome to the BigDataTaxiFinalProject wiki!

Saturday April 4, 2015 
We successfully copied all taxi data from 2010 to 2013 onto CUSP's cluster. Had issues using wget with https://uofi.app.box.com/NYCtaxidata to copy files directly from website to CUSP shell. Our theory is that it's b/c of security measures on box.com's site. We had to copy all zip files onto local machines in PP and then copy to shell and finally cluster. We used decompress.py in https://uofi.app.box.com/NYCtaxidata to decompress all folders and files. 

Plan for Sunday: use map.py, reduce.py files from HW3, Task 1 to join all trip and fare data. 
