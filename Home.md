# Current Good Datasets
These are datasets we feel are good and should be used.  Please add to this list as you find sources.

### Crime Data
* [KCPD Crime Data 2015, data.kcmo.gov](https://data.kcmo.org/Crime/KCPD-Crime-Data-2015/kbzx-7ehe) Crime data by address, type of crime, and over time. 
Eric: Crime Data is accurate, but rounded to the nearest 100 level block. So if a crime happened at 414 East 12th Street it’s location is noted as 400 East 12th Street. Police does this to protect victims’ identities.

  Developers see the [KCPD Crime Data 2015 API page](http://dev.socrata.com/foundry/#/data.kcmo.org/geta-wrqs) it contains documentation on getting API keys, the updated API endpoints (search within_polygon), and documentation on the fields.

* [Sex Offender Registry, Missouri State Highway Patrol](http://www.mshp.dps.mo.gov/CJ38/search.jsp) This page has a download tab, that downloads three .xls files.


### Reported Issues

* [311 Call Center Service Requests](https://data.kcmo.org/311/311-Call-Center-Service-Requests/7at3-sxhp) This data set contains call record data from the 311 call center in Kansas City, MO. This dataset used to be published under the name "KCMOPS311". This name was changed to make the dataset name more reflective of it's contents.

  Developers see the [311 Call Center Service Requests API page](http://dev.socrata.com/foundry/#/data.kcmo.org/7at3-sxhp) it contains documentation on getting API keys, the updated API endpoints (search within_polygon), and documentation on the fields.

* [Property Violations](https://data.kcmo.org/Housing/Property-Violations/nhtf-e75a) Peter with Legal Aid went through different types of code violations and [scored them](https://slack-files.com/files-pri-safe/T0423273A-F0A2AK6G4/code_citation_rankings_lawmo.pdf?c=1441250607-3e4ec89b97d2979f3b91adefdd320eacf8a96baa), from weakest (1) to strongest (3). 

  Developers see the [Property Violations API page](http://dev.socrata.com/foundry/#/data.kcmo.org/nhtf-e75a) it contains documentation on getting API keys, the updated API endpoints (search within_polygon), and documentation on the fields.

  * [Failure to Register Vacants](https://data.kcmo.org/Housing/Failure-to-Register-Vacants/gcsv-q7a9) Based on Property Violations


### Business

You can also search through MO Open Data and see if they have any sort of information that would be useful.

* [Business License Holders, data.kcmo.org](https://data.kcmo.org/Business/Business-License-Holders/pnm4-68wg)
A business operating in the city must obtain an occupational license. This requirement applies to business entities regardless of their size or composition: corporation, partnership, association, company, individual, or any other type of business arrangement. A few professions, which are licensed by the state--most notably doctors, dentists, and lawyers--are not required to have occupational licenses. To verify if you need a business/occupational license, contact the Business License section at (816) 513-1135.

* City of Independence [business licenses](http://www.ci.independence.mo.us/Open/businesslicense). Data formats include csv and json. Information available includes address, business name, SIC, business description, status, start date, effective date, account status, account status description, latitude, longitude, number of employees, employee range, and whether it is a home-based business. 

* City of Independence [contractor licenses](http://www.ci.independence.mo.us/Open/contractorlicense). Data formats include csv and json. Information available includes license number, buiding name, business address, phone number, contractor type, status, application date, and expiration date.

* City of Independence [Limited Liability Companies (LLCs)](http://www.ci.independence.mo.us/Open/llc). Data formats include csv and json. Information available includes license number, business name, and natural person name.

* City of Independence [landlord licenses](http://www.ci.independence.mo.us/Open/landlordlicense). Data formats include csv and json. Information available includes license number, business name, status, application date, and expiration date. You may also be interested in the data on rental properties, which is listed below in the Buildings section.

### Liquor Licenses

* [New Liquor Licenses data.mo.gov](https://data.mo.gov/Regulatory/New-Liquor-Licenses/dymb-xy5c)
Weekly listing of new Liquor Licenses for the past 3 weeks


* [Missouri Active Alcohol License Data data.mo.gov](https://data.mo.gov/Regulatory/Missouri-Active-Alcohol-License-Data/yyhn-562y)
Current license information of businesses involved in the manufacture, shipping, and/or sale of alcohol in the State of Missouri


* [County Clerk License Information, data.mo.gov](https://data.mo.gov/Regulatory/County-Clerk-License-Information/hbmv-rqk9)
Alcohol Licensing information by County compiled weekly storing 3 weeks at a time


* [Missouri Beer, Wine and Liquor Wholesaler List with Zip Code, data.mo.gov](https://data.mo.gov/Regulatory/Missouri-Beer-Wine-and-Liquor-Wholesaler-List-with/fkt2-8smh)
Listing of current Missouri beer, wine and liquor wholesalers with their associated zip codes. This listing is updated daily.


* [Missouri Alcohol Licenses Not Renewed, data.mo.gov](https://data.mo.gov/Regulatory/Missouri-Alcohol-Licenses-Not-Renewed/mtgj-bnbx)
List of Missouri alcohol licenses not renewed. This dataset is generated during the months of April through July for the license renewal period. This dataset will be empty the rest of the year.


* [Missouri Alcohol Licenses Out of Business, data.mo.gov](https://data.mo.gov/Regulatory/Missouri-Alcohol-Licenses-Out-of-Business/nytw-fmz3)
List of alcohol licenses of businesses who have gone out of business


* [Missouri Beer, Wine and Liquor Solicitor List with Zip Code, data.mo.gov](https://data.mo.gov/browse?limitTo=datasets&utf8=%E2%9C%93)
Listing of all current beer, wine and liquor solicitors and their associated zip code. This is updated daily

* City of Independence [Liquor Licenses](http://www.ci.independence.mo.us/Open/liquorlicense). All city liquor licenses. Data formats include csv and json. Information available includes account number, business name, business address, latitude, longitude, license type description, license issue date, license number, Sunday type description, Sunday issue date, Sunday license number, other type description, other issue date, other license number, SIC, business type description, council district, status, original application date.

### Food

* [Food Access Research Atlas](http://www.ers.usda.gov/data-products/food-access-research-atlas/go-to-the-atlas.aspx) A map and data showing limited access to supermarkets, supercenters, grocery stores, or other sources of healthy and affordable food may make it harder for some Americans to eat a healthy diet.  Has good [documentation](http://www.ers.usda.gov/data-products/food-access-research-atlas/documentation.aspx#definitions) and data is downloadable [http://gis.ers.usda.gov/arcgis/rest/services/foodaccess/MapServer?f=jsapi](http://gis.ers.usda.gov/arcgis/rest/services/foodaccess/MapServer?f=jsapi) through ArcGIS.

* City of Independence [Restaurant Violations](http://www.ci.independence.mo.us/Open/restaurantinspections), all violations observed during food inspections in the last year. Data formats include csv and json. Information available includes name of the restaurant, address, whether smoking is allowed, whether it is an excellence award winner, latitude, longitude, violation date, violation, and whether there was a critical violation. 
 
### Traffic
Are there online services that will share their data?  MARC may be another source.

* [Traffic Counts at Signals, data.kcmo.org](https://data.kcmo.org/Traffic/Traffic-Counts-at-Signals/s7kw-x59n)
Traffic Counts at signals include a link to the traffic study in a pdf. Status of signals is either warranted or under review.

### Special Events

* The City of Independence requires permits for special events. One type of special event is [described](https://www.ci.independence.mo.us/userdocs/EconDev/Special%20Event%20Permit%20and%20New%20Event%20App%20and%20Info%20May%202018%20Fillable.pdf) as any non-traditional or non-routine uses of city facilities or property; another is a gathering on private property with significant impact on city resources not otherwise permited by zoning regulations. The city maintains a database of all [special event permits](http://www.ci.independence.mo.us/Open/SpecialEvents) issued since September 2018. Data formats include csv and json. Information available includes event name, event date, location, description, and estimated attendance.

### Bus Transit

* KC Bus Routes by Route in Google Fusion Table, Kansas City Transit Data from Google Public Transit Data Feed (https://code.google.com/p/googletransitdatafeed/wiki/PublicFeeds) - Located at (https://www.google.com/fusiontables/DataSource?docid=12Q-kOL7tSssLOu6uu142OdOyYgCUfE9_HgszYJRt#map:id=3). Generated by converting Route points to polylines then imported to GFT.
For reference: (http://marc-gis.maps.arcgis.com/apps/OnePane/basicviewer/index.html?appid=952de98f6eda46bd8d45d8658f565973)

### Census
They have a new [API](http://uscensusbureau.github.io/citysdk/) and some [old docs](http://www.census.gov/data/developers/data-sets.html) about APIs.  
Also of interest will be the Census Bureau [Relationship Files](http://www.census.gov/geo/maps-data/data/relationship.html) which include the relationship of Census tabulation geography to zip code.

### Election

* KCMO Election Precincts 2012, A dataset of the 2012 KCMO Voter Election Precincts. This map was built using four counties datasets and may not be the most up-to-date. However, it is the most recent file that KCMO has on record. 
GIS Data -> https://data.kcmo.org/GIS/KCMO-Election-Precincts-2012/rhmh-gw3p/data?enable_2017_grid_view_refresh_for_users_who_can_create_datasets=true

### Misc

* GIS/Polygon data for Economic incentive districts - EDC and tax abatement boundaries (including MO 353), LCRA, historic, Urban Renewal - so we should show there outlines on a map..
GIS Data -> http://maps.kcmo.org/apps/parcelviewer/ Is it contained in the Download tab > “Other?” I can display them on the map via Layers > TIF, PIEA, ETC.

## Parks, Boulevards, Buildings, Parcels, Lots

### Kansas City Missouri Parks and Boulevards Map
A map of Kansas City Missouri [Parks and Boulevards](https://data.kcmo.org/dataset/Kansas-City-Missouri-Parks-and-Boulevards-Map/h5fe-gwsc),  in the correct format to allow for shapefile/kml/geojson extraction.

### City of Independence Recreation
* [All parks](http://www.ci.independence.mo.us/Open/parks) located in the city. The available format is json.

* [All trails](http://www.ci.independence.mo.us/Open/trails) located in the city. The available format is json.
 
### Land Bank Properties
* [Land Bank Data, data.kcmo.gov](https://data.kcmo.org/Property/Land-Bank-Data/2ebw-sp7f) 

### Parcels
See also, GIS section.

* [Geocoded Kansas City Addresses](https://data.kcmo.org/GIS/Geocoded-Kansas-City-Addresses/3639-4c86) A list of addresses in Kansas City as of 3/9/16 that have been geocoded by the city and provide latitude and longitude.
* [Delinquent Land Tax](http://www.16thcircuit.org/delinquent-land-tax) has all properties that have gone through tax foreclosure in the 16th Circuit Court of Jackson County, Missouri (NOT MACHINE READABLE)
* [City Owned Parcels](https://data.kcmo.org/Property/City-Owned-Parcels/3t3u-dnp5)
This is a list of parcels owned by the City of Kansas City, Missouri.

### Loan

* [Home Mortgage Applicaiton/Loan data](http://www.consumerfinance.gov/hmda/).  Data is  loan level data, 
but has a census tract identifier. You will have to following the links to the download section.  
It has a nice preview, and data is avaliable in csv, json, as well as others.  

### Buildings
* [Demolished Dangerous Buildings, data.kcmo.org](https://data.kcmo.org/dataset/Demolished-Dangerous-Buildings/u8q5-qug6)
This is a list of buildings that were once on the dangerous buildings list (https://data.kcmo.org/Property/Dangerous-Buildings-List/ax3m-jhxx) but have been demolished. Once a structure is demolished it is removed from the dangerous buildings list.

* [Dangerous Buildings List, data.kcmo.org](https://data.kcmo.org/Property/Dangerous-Buildings-List/ax3m-jhxx)
Updated daily. Dangerous Buildings are scored according to several objective criteria. The higher the score, the more likely it is that the City will be forced to demolish the property, and the shorter the timeline the property owner has to avoid this. Non-emergency cases start with the owner being given a 30 day Order to Repair or Demolish.

* [$10M Demolition List, data.kcmo.org](https://data.kcmo.org/Housing/-10M-Demolition-List/843w-mn7j) This dataset contains a list of the dangerous buildings that are scheduled to be demolished through the $10,000,000 demolition program. 

   How is this different than the [dangerous buildings list](https://data.kcmo.org/Property/Dangerous-Buildings-List/ax3m-jhxx)? - This is a list of the structures that are being demolished through the $10M program. No additional buildings will be added to the $10M Demolition list, however as the city discovers new dangerous buildings they will be added to the [Dangerous Buildings List, data.kcmo.org](https://data.kcmo.org/Property/Dangerous-Buildings-List/ax3m-jhxx). This dataset also contains additional information on the status of dangerous buildings being demolished.

* [Permits - Core Dataset - Development](https://data.kcmo.org/Development/Permits-Core-Dataset/ue52-x8g8) This dataset contains Permits from the CompassKC system. It is structured according to the Building & Land Development Specification. Specifically, this dataset is the "core" portion of the standard. Information about the standard can be found.

* Permits, older datasets

    * [2014 January to March Building Permit Listing](https://data.kcmo.org/Construction/2014-January-to-March-Building-Permit-Listing/me2w-29tx)
listing of building permits for new construction, demolition and additions/alterations/repairs and their characteristics
    * [2010-2013 Building Permit Listing, data.kcmo.gov](https://data.kcmo.org/Construction/2010-2013-Building-Permit-Listing/vcj3-ncb3)
listing of building permits for new construction, demolition and additions/alterations/repairs and their characteristics
    * [2000-2009 Building Permit Listing](https://data.kcmo.org/Construction/2000-2009-Building-Permit-Listing/cvnj-fvgf)
listing of building permits for new construction, demolition and additions/alterations/repairs and their characteristics
    * [2014 January to March Building Permit Listing](https://data.kcmo.org/Construction/2014-January-to-March-Building-Permit-Listing/me2w-29tx) 
listing of building permits for new construction, demolition and additions/alterations/repairs and their characteristics

* [Buildings](https://data.kcmo.org/Property/Buildings/s2zp-r9v6) list of buildings, housefacts, last updated September 25, 2014.  Contains  Building ID, Parcel ID, Building Type, address of building, Lat, Lng, owner name & address.

* City of Independence [Building Permits](http://www.ci.independence.mo.us/Open/BuildingPermits) issued in the past three months. Data formats available include csv and json. Available information includes permit number, type code, description, address, estimated cost, date issued, latitude, and longitude. 

* City of Independence active [rental properties](http://www.ci.independence.mo.us/Open/rentals). Formats include csv and json. Available information includes rental address, landlord name, landlord address, license number, and status. 

* City of Independence active [property maintenance violation cases](http://www.ci.independence.mo.us/Open/codeviolations). Formats include csv and json. Available information includes case number, status, case type, address, latitude, longitude, contact, description, case date. 

* City of Independence [Rental Unit Inspections](http://www.ci.independence.mo.us/Open/rentalready) within the last year. Formats include csv and json. Available information includes license number, owner, address, inspection date, and whether the inspection was pass or fail.

### Building Meta Data

* [KCMO Land Use Codes](https://data.kcmo.org/Land-Use/Land-Use-Codes/24u6-hh4w) This table contains a code for how land use is labeled, along with a description of what that code means.

* Approximate Building Area is now in the [Address API](http://address-api.codeforkc.org/) see [API Docs](http://dev-api.codeforkc.org/api-docs/#!//get_address_attributes_city_id_version_cityId) at the bottom.  The Microsoft Bldg Outline (https://github.com/Microsoft/USBuildingFootprints) file was used, converted the polygons to centroids, then determined which centroids fell within each of the KC Parcels (polygon) file from KCMO Parcel Finder.


## GIS Data \ API's \ Map Services(Free) \ Templates

### Data

* [KCMO DataLayers](https://maps.kcmo.org/kcgis/rest/services/external/DataLayers/MapServer)
* [KMCO Parcel Viewer](http://maps.kcmo.org/apps/parcelviewer/) go to the Download tab

### Map and Templates

* [Map Time](http://maptime.io/) is a great resource for OpenStreeMap and has a great "Resource" page. 

* [D3](http://exposedata.com/talk/d3-geo/#0) is a introduction to using D3 for mapping.

* [BootLeaf](https://github.com/bmcbride/bootleaf) A responsive template for building simple and elegant web mapping applications using Bootstrap, jQuery and Leaflet Map API, by Bryan McBride. [Demo](http://bmcbride.github.io/bootleaf/)

* [BootGMap](https://github.com/aimsmapper/BootGMap) Similar to and based upon BootLeaf, BootGMap was created for use with the Google Maps API and accesses data stored in Google Fusion Tables, also responsive using Bootstrap and jQuery - might be preferred if you require use of the Google Geocoding and GeoLocation API's. This is a work in progress, by Ron House - please fork and add functionality \ improvements. [Live Demo](http://ims.jocogov.org/staging/BikeJoCo/)

### Other

* [GIS and data analysts](https://jrdelisle.com/whos_mapping/)  highlights sources with interactive map interfaces to make accessing data at local and submarket levels easy.

### API's - just a few of the many, JavaScript only

[Leaflet](http://leafletjs.com/) Great open-source map API with a small footprint and a good selection of plugins (including Geocoding) and engaged community, ideal for mobile map apps. [Plugin Page](http://leafletjs.com/plugins.html) - [Tutorials:](http://leafletjs.com/examples.html)

[Google Maps](https://developers.google.com/maps/documentation/javascript/tutorial) The map API most users are familiar with - good if you can work within their licensing. Great if you need to use in conjunction with Google's vast list of API's, such as Geocoding and GeoLocation. [Tutorials:](https://developers.google.com/maps/documentation/javascript/examples/) - 

[Microsoft (Bing) Maps API](http://www.microsoft.com/maps/developers/web.aspx)

[Nokia Ovi (Here) Maps API](http://api.maps.ovi.com/)

MapQuest: (http://developer.mapquest.com/) - 

OpenStreetMap API: (http://wiki.openstreetmap.org/wiki/API_v0.6)

### Routing \ Geocoding \ Map Services with free (but limited) subscriptions - excluding those already mentioned above...
CartoDb: (https://cartodb.com/) - 

MapBox: (https://www.mapbox.com/)

GraphHopper Directions and Matrix API: (https://graphhopper.com/#directions-api) - 

TinyGeoCoder: (http://tinygeocoder.com/blog/about/) - 

Route-Me: (http://code.google.com/p/route-me/)

### MARC - Datasets
We need to detail these


* Top page for their data: http://www.marc.org/Data-Economy/Maps-and-GIS
* GIS Datasets http://www.marc.org/Data-Economy/Maps-and-GIS/GIS-Data/GIS-Datasets

### About City and State

* [U.S. City & County Web Data API](http://api.sba.gov/doc/geodata.html) This geographic names data set provides a “mashup” of URLs for official city and county government web sites and city and county location data from the [USGS Geographic Names Information System (GNIS)](http://geonames.usgs.gov/). GNIS data includes incorporated places, census designated areas, unincorporated places, counties, and populated places. [http://api.sba.gov/doc/geodata.html](http://api.sba.gov/doc/geodata.html)

# Future Datasets

### Code Violations
[Open Property Violations Pre Feb 2010, data.kcmo.gov](https://data.kcmo.org/Neighborhoods/Open-Property-Violations-Pre-Feb-2010/2fsb-zfd7) We would like to see over time to help identify problem properties.

Comment: Eric R. Working on it!
Should be our highest quality data yet. Also, about 250,000-300,000 observations in the dataset.

### Demographic data

Demographic data recent - ethnicity, race, median household income, age, education, owned versus rental, multi-family versus single family, population count and density.

Comment: Eric R. We are trying to assemble this in house but our timeline is 1-2 months out. It’s fairly challenging for us to assemble this data. The Census is where we get our info. We are going to talk with NYC and see how they pull their ACS/Census data. I’m guessing it’s via API.

### Property value
KIVA
This will be a great dataset. We are actively working with Jackson County to create an automatic feed of this data from them to our servers. Data would be available with keys to parcel id and such. We will have all 4 counties worth of data once we get Jackson counties feed built.
The Data would come from our Treasury division.
You may be able to scrape it via the county APN -> For example > http://maps.jacksongov.org/PropertyReport/propertyReport.cfm?pid=12-940-05-03-00-0-00-000




# Looking for sources

### Absentee owners
A list of absentee owners by address - currently they go through KIVA and find properties where the property address does not match the owners address.  [Buildings](https://data.kcmo.org/Property/Buildings/s2zp-r9v6) might be a way to find, it is a list of buildings, housefacts, last updated September 25, 2014.  Contains  Building ID, Parcel ID, Building Type, address of building, Lat, Lng, owner name & address.



### Foreclosures - county/state may be sources.

### Population
Population / number of households moving in/out of a neighborhood (census data, property tax data, car registrations, etc.)
Most of this would come from the ACS and Census data. Would be super interesting to see this over time. However, neighborhood boundaries shift over time too. Our neighborhood boundaries are presently mapped to census neighborhoods.

### Zoning variances
Eric R. is check with planning on this but it may be a long-term project.

### State Data
* Kansas -- Information about the Kansas Open Records Act is available from the [Kansas Attorney General's Office](http://www.ksag.org).
* Missouri -- Information about Missouri's Sunshine Law is available from the [Missouri Attorney General's Office](https://ago.mo.gov/missouri-law/sunshine-law).

### Kansas City Metropolitan Area Data
According to the U.S. Census Bureau, there are 14 counties in the metropolitan Kansas City area. The anchor city for this area is Kansas City, MO. So far most of the data gathered by Code for KC comes from there and from the Unified Government of Wyandotte County on the Kansas side of the state line. 

In order to serve the entire metro area, data from other cities and counties would be useful. In addition to the anchor city, there are four other large cities in the metro area. All have populations of at least 100,000: 
* Overland Park, KS -- For more information about access to open records, contact the city's Freedom of Information Officer at 913-895-6150.
* Kansas City, KS (included in the Unified Government of Wyandotte County) -- Open data is available through [UG Open Data](http://yourdata.wycokck.org/). Maps and tabular data are available through the Unified Government's [DotMaps Public Web Mapper](https://wycokck.org/GSS/DotMaps.aspx). To make a an open records request, contact the [Clerk's office](https://wycokck.org/Clerk/Records.aspx).
* Olathe, KS -- To make an open records request, contact the [City Clerk](https://www.olatheks.org/government/city-clerk/public-records-requests/request-for-public-records).
* Independence, MO -- Open data is available through [Open Independence](http://www.ci.independence.mo.us/open/). To obtain other public records, either contact the appropriate city office informally or submit an official request to the [City Clerk](http://www.ci.independence.mo.us/CityClerk/RecordsRequest).

Counties in the metro area (in order of population size) are:
* Jackson County, MO -- Information about how to obtain public records in accordance with the state's Sunshine Law is available [HERE](https://www.jacksongov.org/DocumentCenter/View/232/12-Records-Retention-and-Open-Records-PDF?bidId=).
* Johnson County, KS -- Online public datasets are available through the county's [Automated Information Mapping System](http://aims.jocogov.org/AIMSData/FreeData.aspx). To make an open recors request, contact the [County Manager](https://www.jocogov.org/dept/county-manager-office/home). 
* Clay County, MO -- Information about how to obtain public records in accordance with the state's Sunshine Law is available from the [County Administrator](https://www.claycountymo.gov/transparency).
* Wyandotte County, KS (included in the Unified Government of Wyandotte County) -- See Kansas City, KS listed above.
* Cass County, MO -- Information about how to obtain public records in accordance with the state's Sunshine Law is available from the [County Clerk](https://www.casscounty.com/directory.aspx?EID=33). 
* Platte County, MO -- Information about how to obtain public records in accordance with the state's Sunshine Law is available from the [County Clerk](https://www.co.platte.mo.us/sunshine-requests?rq=sunshine%20law).
* Leavenworth County, KS
* Miami County, KS -- Information about how to obtain public records in accordance with the state's Open Records Act is available from the [County Clerk](http://www.miamicountyks.org/261/Request-a-Record).
* Lafayette County, MO -- GIS maps are available [HERE](https://lafayettegis.integritygis.com/H5/Index.html?viewer=lafayette). 
* Ray County, MO -- Information about how to obtain public records in accordance with the state's Sunshine Law is available from the [County Clerk](http://raycountymo.com/raycountyclerk.html).
* Clinton County, MO -- Information about how to obtain public records in accordance with the state's Sunshine Law is available from the [County Clerk](http://clintoncomo.org/government/courthouse/county-clerk/), the [Circuit Clerk](http://clintoncomo.org/government/courthouse/circuit-clerk/), and the [Recorder of Deeds](http://clintoncomo.org/government/courthouse/recorder-of-deeds/).
* Bates County, MO --
* Linn County, KS -- Digital map files are available from the [GIS/Mapping Department](https://www.linncountyks.com/departments/gismapping). Information about how to obtain public records in accordance with the state's Open Records Law is available from the [Master County Clerk](https://www.linncountyks.com/elected-officials/county-clerk).
* Caldwell County, MO -- Information about how to obain public records in accordance with the state's Sunshine Law is available from the [County Clerk](https://www.caldwellco.missouri.org/county-clerk/).

More information about the metropolitan area (including lists of smaller municipalities) can be found [Metropolitan Kansas City Wiki](https://en.wikipedia.org/wiki/Kansas_City_metropolitan_area#Counties).

## Other Data Sites 

These have been suggested, so let us know if they are useful to you.

* [James R. DeLisle "Show Me the Data"](https://jrdelisle.com/wheres_it/). Their are non-traditional sources cited on this page, you can join our journey into the world of "big data." As you will find, this new regime is characterized by an explosion of data from disparate sources that are continuously expanding in scope and rapidly replenished.
* [http://data.world](http://data.world) Discover and share cool data, connect with interesting people, and work together to solve problems faster.
* [http://plenar.io/](http://plenar.io/) Plenario is a centralized hub for open datasets from around the world, ready to search and download.  You can add data at this site.
* [https://www.nhtsa.gov/research-data/fatality-analysis-reporting-system-fars](https://www.nhtsa.gov/research-data/fatality-analysis-reporting-system-fars) Detailing the Factors Behind Traffic Fatalities on our Roads - FARS is a nationwide census providing NHTSA, Congress and the American public yearly data regarding fatal injuries suffered in motor vehicle traffic crashes.