# Current Datasets

### Crime Data
* [KCPD Crime Data 2015, data.kcmo.gov](https://data.kcmo.org/Crime/KCPD-Crime-Data-2015/kbzx-7ehe) Crime data by address, type of crime, and over time. 
Eric: Crime Data is accurate, but rounded to the nearest 100 level block. So if a crime happened at 414 East 12th Street it’s location is noted as 400 East 12th Street. Police does this to protect victims’ identities.

### Land Bank Properties
* [Land Bank Data, data.kcmo.gov](https://data.kcmo.org/Property/Land-Bank-Data/2ebw-sp7f) 

### Buildings
* [Dangerous Buildings List, data.kcmo.org](https://data.kcmo.org/Property/Dangerous-Buildings-List/ax3m-jhxx)
Updated daily. Dangerous Buildings are scored according to several objective criteria. The higher the score, the more likely it is that the City will be forced to demolish the property, and the shorter the timeline the property owner has to avoid this. Non-emergency cases start with the owner being given a 30 day Order to Repair or Demolish.

* [2010-2013 Building Permit Listing, data.kcmo.gov](https://data.kcmo.org/Construction/2010-2013-Building-Permit-Listing/vcj3-ncb3)
listing of building permits for new construction, demolition and additions/alterations/repairs and their characteristics

### Business

You can also search through MO Open Data and see if they have any sort of information that would be useful.

* [Business License Holders, data.kcmo.org](https://data.kcmo.org/Business/Business-License-Holders/pnm4-68wg)
A business operating in the city must obtain an occupational license. This requirement applies to business entities regardless of their size or composition: corporation, partnership, association, company, individual, or any other type of business arrangement. A few professions, which are licensed by the state--most notably doctors, dentists, and lawyers--are not required to have occupational licenses. To verify if you need a business/occupational license, contact the Business License section at (816) 513-1135.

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

### Traffic
Are there online services that will share their data?  MARC may be another source.

* [Traffic Counts at Signals, data.kcmo.org](https://data.kcmo.org/Traffic/Traffic-Counts-at-Signals/s7kw-x59n)
Traffic Counts at signals include a link to the traffic study in a pdf. Status of signals is either warranted or under review.

### Misc

* GIS/Polygon data for Economic incentive districts - EDC and tax abatement boundaries (including MO 353), LCRA, historic, Urban Renewal - so we should show there outlines on a map..
GIS Data -> http://maps.kcmo.org/apps/parcelviewer/ Is it contained in the Download tab > “Other?” I can display them on the map via Layers > TIF, PIEA, ETC.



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
A list of absentee owners by address - currently they go through KIVA and find properties where the property address does not match the owners address. 

### Sexual offenders
Comment: Eric R. KC does not keep this data. The State usually keeps it and may have it on their data portal. Maybe google “sexual predators KC” and see where the other sites are getting their data from?

### Foreclosures - county/state may be sources.

### Population
Population / number of households moving in/out of a neighborhood (census data, property tax data, car registrations, etc.)
Most of this would come from the ACS and Census data. Would be super interesting to see this over time. However, neighborhood boundaries shift over time too. Our neighborhood boundaries are presently mapped to census neighborhoods.

### Zoning variances
Eric R. is check with planning on this but it may be a long-term project.







