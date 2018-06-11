##  "Can you send an explanation on why and information on licensing and type of API for the following question:
 
## What is the best way to get an address from a GPS location?  The search term for this is better known as reverse geocoding."

***

"The term geocoding generally refers to translating a human-readable address into a location on a map.  The process of doing the converse, translating a location on the map into a human-readable address, is known as reverse geocoding." 
[https://developers.google.com/maps/documentation/javascript/geocoding#ReverseGeocoding](https://developers.google.com/maps/documentation/javascript/geocoding#ReverseGeocoding)

***
### Alternatives 
1. Google Maps and Google Places APIs
1. Open Streetmap

My recommendation is to use the Google services

## Criteria 

### For 
1 More APIs giving flexibility to chose different solutions i.e Java, Python, Go, Node.js server-side or JavaScript on the client-side

2 Cost to the project, since it has access to a Google license, should be small or zero

Billing 

Standard Usage Limits
Users of the standard API:
2,500 free requests per day, calculated as the sum of client-side and server-side queries.
50 requests per second, calculated as the sum of client-side and server-side queries. 
This is likely to be enough, as there are less than a 1,000 properties in total on the 

Geocoding API Usage Limits
The Geocoding API has the following limits in place:

Users of the standard API: 2,500 free requests per day, calculated as the sum of client-side and server-side queries. 50 requests per second, calculated as the sum of client-side and server-side queries. $0.50 USD / 1000 additional requests, up to 100,000 daily.

Premium Usage Limits are as below, but likely requests won't be frequent enough to justify this
Shared daily free quota of 100,000 requests per 24 hours; additional requests applied against the annual purchase of Maps APIs Credits. 50 server-side requests per second
Note that the client-side service offers Unlimited requests per second, per project.

3. Data Completeness
One independent GIS expert told me that commercial applications usually use Google, as their competitors across Europe, including OSM lack coverage on postcodes and other identifiers.  

### Case Against

1. Functionality

Open Streetmap powers the display on the Reusing Dublin app and website used by the Peter McVerry trust.  This shows a different interface with the streetnumbers visible for the user to select and drilldown on the details.  I could not create a similar interface using the Google APIs, but this is not something I'm familar with.  

2. Supporting Open Source 
Open Source rather than a proprietary solution may bring benefits to the community and the industry

Documentation

1 Google Maps Geocode
https://developers.google.com/maps/documentation/javascript/examples/geocoding-reverse

https://developers.google.com/maps/documentation/geocoding/intro
Maps JavaScript API

Google Maps key API for Peter Nolan is available on request if needed

2 Google Places Data

Example from Google Places API for an existing residential address in Glenageary, County Dublin 
https://maps.googleapis.com/maps/api/place/details/json?placeid=ChIJOd__fiwGZ0gRZONsCbUAZ2k&key=AIzaSyCzVWuGSeG3NSRDVgkKtCu8k1MiV0hP4aI

Note that this and other examples I found in the local area show COUNTY and not the council area, Dun Laoghaire-Rathdown in these cases

3. OSM nominatim reverse geocode tool
https://wiki.openstreetmap.org/wiki/Nominatim

[https://nominatim.openstreetmap.org/details.php?place_id=89675873](https://nominatim.openstreetmap.org/details.php?place_id=89675873)
Same address at 126 Upper Glenageary Road, Dun Laoghaire, County Dublin

[https://nominatim.openstreetmap.org/details.php?place_id=89675873&format=html&daddressdetails=1](https://nominatim.openstreetmap.org/details.php?place_id=89675873&format=html&daddressdetails=1)

[https://nominatim.openstreetmap.org/details.php?place_id=89675873&format=json&addressdetails=1  Others](https://nominatim.openstreetmap.org/details.php?place_id=89675873&format=json&addressdetails=1  Others)

https://spaceengagers.org/#projects

http://www.reusingdublin.ie/#how
Website uses the Open Streetmaps map display

https://developers.google.com/maps/documentation/geocoding/intro#place-id

https://developers.google.com/places/web-service/details

https://developers.google.com/maps/documentation/javascript/examples/place-search

