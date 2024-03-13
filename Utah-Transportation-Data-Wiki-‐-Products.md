[Utah Transportation Data Wiki](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Data](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Data)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Tools](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Tools/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Products**


# Operations

# Safety

Dashboard tools - Power BI, Tableau

# Planning

## R-Shiny Apps

### Utah Move Transportation Survey

The 2023 Utah Moves Transportation Survey was a statewide household travel survey (HTS) conducted in the Spring of 2023. The goal of the project was to collect day-to-day travel information from residents in the state to support travel demand modeling and other planning initatives.

This survey was administered by Resource Systems Group (RSG) and sponsored by the Utah Department of Transportation (UDOT), the Utah Transit Authority (UTA), and Utah’s four metropolitan planning organizations:

* Cache Metropolitan Planning Organization (Cache MPO)
* Dixie Metropolitan Planning Organization (Dixie MPO)
* Mountainland Association of Governments (MAG)
* Wasatch Front Regional Council (WFRC)

**Web App:** https://wfrc.shinyapps.io/2023-utah-household-travel-survey

**Contact:** [Chris Day](mailto:cday@wfrc.org)

## Jupyter Notebook

### UDOT Roadway Segment Factors

UDOT maintains 187 Continuous Count Stations throughout the state. Every two years the data is processed to prepare AADT seasonal and day-of-week adjustment factors for each class of roadway within the state. This information is used by WFRC and others for transportation planning purposes.

**Repo:** https://github.com/WFRCAnalytics/UDOT-Segment-Factors

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)

## ArcGIS Pro / Jupyter Notebook Tools

### Utah State K-12 Enrollment Calculation ArcGIS Pro Jupyter Notebook

This notebook contains In preparing data for statewide travel demand models, this notebook using data from the UGRC [Schools & Libraries datasets](https://gis.utah.gov/data/society/schools-libraries/).

**Repo:** https://github.com/WFRCAnalytics/K-12-Enrollment

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)

### WFRC Access-to-Opportunities (ATO) Impact Tool

This tool measures the change in access-to-opportunities around a proposed project.

**Repo:** https://github.com/WFRCAnalytics/ATO-Impact-Tool

**Contact:** [Josh Reynolds, WFRC](mailto:jreynolds@wfrc.org)

## ArcGIS Maps SDK for JavaScript

### Utah Planning Agencies _Adjust & Review Tool for Traffic Volume and Transit Ridership Forecasts_

The Adjust & Review Tool for Traffic Volume and Transit Ridership Forecasts app is a collaborative effort between planners at UDOT, WFRC, MAG, Cache MPO, Dixie MPO, Iron County, and Summit County. 

In addition to the science of travel demand modeling, there is an art to it. This app is designed to help planners refine and polish the sometimes rough or quirky results of these models. use this tool to make adjustments to forecasts based on their professional judgment and understanding, considering the context of planned roadway projects, land use changes, and local understanding of travel behavior and patterns.

Unique features: Uses html edit boxes to manipulate values in editable ArcGIS Online features that allows user to interact with and update chart and map values.

**Web App:** http://wfrc.org/art-of-forecasting

**Repo:** https://github.com/WFRCAnalytics/Traffic-Volume-Forecasts

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)

### WFRC Housing Inventory Explorer

Imagine a time machine that lets you view, from way up high, when and where housing of all types has been added to the Wasatch Front. That's what the [newly updated WFRC Housing Unit Inventory web map](https://wfrc.org/housing-inventory-explorer/?geom=pt&x=-12453786&y=4983462&zoom=12&op=And) lets you do. We've expanded the map's display and filtering capabilities and have updated the housing data to reflect conditions as of January 2022.

The [list of key features](https://docs.google.com/document/d/1dmgoN0SSVyjYOIDhS_r3c9cc5MlXL709iMiZwK8l1XA/edit) in our updated map includes the ability to filter the housing data by city, [Wasatch Choice Vision](https://wasatchchoice.org/) centers, housing types, year built, and proximate freeway exits, transit stations, parks and trailheads. In addition to coloring the map and charts by housing type, you can switch to color schemes for built decade, land use intensity, and valuation.

Enjoy your exploration of Wasatch Front's housing trends, choices, successes, and opportunities. We're partnering with [MAG](https://magutah.org/) to add data for Utah County in the near future.

**Web App:** https://wfrc.org/housing-inventory-explorer

**Repo:** https://github.com/WFRCAnalytics/Statewide-HH-Job-Forecast-Map

**Contact:** [Josh Reynolds, WFRC](mailto:jreynolds@wfrc.org)

### WFRC vizTool

How much data is in the TDM? If you put all the data from just one scenario run into MS Excel spreadsheet and printed it out on 8.5" x 11" paper and stacked it up, it would reach the height of a 46-story building. That's almost twice the height of the 26-story Wells Fargo building.

So of course, either we need a very tall storage unit to store all this paper, or we need a highly-sophisticated modular app to display results and analysis in an easy-to-use way. Can you tell which one we picked?

The vizTool is a programmatically-built web app that builds off a config file to fully customize the user experience in interacting with travel demand model data. The vizTool will be integrated with the Wasatch Front v9.1 TDM.

Unique features: Javascript classes that allow modularized development and implementation as controlled through a config.json file.

**Web App:** https://www.wfrc.org/viztool-beta

**Repo:** https://github.com/WFRCAnalytics/vizTool

**Wiki:** https://github.com/WFRCAnalytics/vizTool/wiki/vizTool-Wiki

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)

## ArcGIS Web AppBuilder (Developer Edition)

These products were built using the Developer Edition of Esri's Web App Builder. The structure of the app is created using Esri's online interface. And then a custom widget is typically added to the app where a user can modify html and javascript for custom functionality.

See [Web App Development Tools](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Tools#web-app-development-tools) for info on how to develop these types of apps.

### Utah Household and Job Forecast Map

The Utah Household and Job Forecast Map is an expansion statewide of the WFRC Household and Jobs Forecast web map.

**Web App:** https://unifiedplan.org/utah-household-job-forecast-map

**Contact:** [Josh Reynolds, WFRC](mailto:jreynolds@wfrc.org)

### WFRC Household and Jobs Forecast Map

What will the Wasatch Front look like in ten years? How about in 2050?

In support of WFRC’s long-range planning work, our Analytics Group is responsible for projecting where people will live and work in our region in the future. Our forecasting is done for traffic analysis zones (TAZs), which average about one square mile in size, and relies on real estate development modeling software, a diverse collection of input datasets, and input/feedback from local government and other stakeholders.

Important inputs to the forecasting process include parcel-level data from county assessors, current job counts and locations, local government general plans, the [Wasatch Choice Vision](https://wfrc.org/wasatch-choice-regional-vision-wcrv/) for transportation and land use, and county-level projections compiled by the Gardner Policy Institute.

WFRC’s current household and jobs forecast update is expected to be finalized in May of 2023 and will be used in conjunction with transportation investment decisions and other local and regional planning work. But you don’t have to wait until then to start exploring this current update at the TAZ and ‘city area’ levels in our [Household and Jobs Forecast web map](https://wfrc.org/household-job-forecast-map/).

The Household and Job Forecast Map lets you view projections for specific years, display and graph changes, intensities, and select from several geographic summary levels. Have fun touring our future projections, but don’t forget to come back to the present and do your part to keep us on the best path forward.

**Web App:** https://wfrc.org/household-job-forecast-map

**Contact:** [Josh Reynolds, WFRC](mailto:jreynolds@wfrc.org)

### Utah Traffic Volume Map

The Traffic Volume web app allows anyone to access forecasted and observed data for most major roads in the state of Utah. This viewer allows you to look at future years as well as changes in volume between years. Selecting any road summary segment from the county-based dropdown lists will graph out the history and volume for any modeled road. All volumes shown are expressed as Average Annual Daily Traffic (AADT) counts, but seasonal and other volume adjustment factors are also accessible from this web map and its accompanying downloadable datasets from data.wfrc.org.

**Web App:** https://unifiedplan.org/traffic-volume-map/

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)

### Utah CCS Factors Map

UDOT maintains 187 Continuous Count Stations throughout the state. Every two years the data is processed to prepare AADT seasonal and day-of-week adjustment factors for each class of roadway within the state. This information is used by WFRC and others for transportation planning purposes.

**Web App:** https://wfrc.org/ccs-factors-map

**Repo:** https://github.com/WFRCAnalytics/UDOT-CCS-Factors-Map

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)

### Wasatch Front Traffic Congestion V/C Map

What will congestion look like in the future. This map will show you.

**Web App:** https://wfrc.org/traffic-vc-map

**Repo:** https://github.com/WFRCAnalytics/V-over-C-Map

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)

### Wasatch Front StreetLight Index Trip Movement Estimates

“Where is everybody going?” – this is perhaps the key question for understanding how well our transportation system serves the region today, and for planning for our future.

UDOT, UTA, WFRC and the 3 other Utah MPO’s recently purchased access to a statewide trip movement data product -- licensed from a company called StreetLight -- that estimates travel between traffic analysis zones from an anonymized sample of mobile and onboard GPS devices.

Our “StreetLight Index” trip movements (a.k.a. origin - destination flows) map summarized across 123 small areas of the Wasatch Front. By default, the map provides trip information for your choice of StreetLight’s two mainstay travel modes – All Motorized Vehicles or Truck Freight.

With the map, you can get a good feel for the relative amount of travel being made to or from any area of the Wasatch Front, by month and time of day. Where are trips from the University of Utah coming from during the morning commute? Midday? Or the afternoon peak? And, you can graph how the travel volume changes across the past three (interesting) years, or even by weekday or weekend.

Click the link to toggle to the map’s advanced mode, which displays emerging StreetLight trip movement data for bike, pedestrian, bus transit, and rail transit modes. But, as the data for these modes is still maturing, there are a few key caveats that are explained as you make the switch to the advanced mode.

The StreetLight datasets are another great information resource to add to our growing collection of regional travel information. Other tools include: the regional travel model and forecast, UDOT and UTA vehicle and ridership counting systems, commuting patterns gathered by the Census Bureau, and the statewide household travel survey just to name a few.

**Web App:** https://wfrc.org/small-districts-od-map

**Repo:** https://github.com/WFRCAnalytics/Small-Districts-OD-Map

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)

### Wasatch Front Commuter Flow Map

Where do a city's residents work? Where do those who work in a specific city live?

Our new Wasatch Front Commuter Patterns interactive map provides details to these questions, serving up a close look at the employment landscape and commuting flow between Wasatch Front and Back communities.

Select your city of interest -- or a county -- from the list and the map will display the commuter inflow and outflow locations and associated counts at the city, census tract, or census block group level.

This map features the most recent (2018) “origin - destination” data from the Census Bureau's Longitudinal Employer-Household Dynamics (LEHD) project, a partnership with the IRS. The LEHD data shown and downloadable from the map, includes all jobs that pay unemployment insurance -- which is thought to be 80-90% of total jobs.

As an example of the type of information you can access in the map, for Herriman, 3.7% of its 17,200 working residents are employed in town and 20.8% of Herriman’s residents work within Salt Lake City. For Ogden, the same metrics are 34.4% living and working within Ogden’s boundaries, and 9.2% of its workers commuting to SLC.

**Web App:** https://wfrc.org/testing/commuter-flow-map/

**Repo:** https://github.com/WFRCAnalytics/Census-LEHD-Commute-Patterns-Map

**Contact:** [Chris Day, WFRC](mailto:cday@wfrc.org)

### Wasatch Front Access-to-Opportunities

TAZ-based Access to Opportunities (ATO) data can now be accessed from the [WFRC ATO webmap](https://wfrc.org/ato-map/). The web map also displays a trend line for each TAZ that factors in future land use and transportation system performance at that location relative to the regional average. The ATO webmap now has the ability to display ATO adjusted for subsets (ex. Northern Davis County) of the Wasatch Front that was previously available in static PDF maps.

**Web App:** https://wfrc.org/ato-map

**Repo:** https://github.com/WFRCAnalytics/ATO-Web-App

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)

### Wasatch Front Housing ATO Calculator Map

Housing continues to be a key issue along the Wasatch Front. As communities work to address housing demand challenges, it’s important to understand the differing levels of access to opportunities (ATO) that various locations provide to their residents. As promised, we’ve expanded our Housing Suitability tool, originally built this summer for Weber County, to work for cities in Weber, Davis, Salt Lake, and Utah counties.

Simply put, the Housing Suitability Calculator tool lets you decide what criteria are most important for siting new housing and then does the calculations and mapping to show you how well locations your areas of interest perform in terms of ATO.

To get started, first use the map to click on a city or group of cities to analyze. Then, adjust the Custom Accessibility Factors and Weights to create a custom housing suitability map. After the map redraws, you can click on any single location and see how well it scores across all of the accessibility factors you’ve chosen. Here’s a more detailed ‘how-to’ walk through.

**Web App:** https://wfrc.org/housing-ato-calculator-map

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)

### Weber County Housing Suitability

Location, Location, Location. This age-old maxim still rings true.

As the Wasatch Front grows, the residential development market will continue to provide new housing options. If you’re thinking about where new housing might best fit within your community, there are a lot of factors to consider, including the level of access to basic needs at potential locations.

Our August Map of the Month is the new [Weber County Housing Suitability interactive map](https://wfrc.org/weber-housing-map/) that allows users to set their own criteria to create a custom housing suitability map for any single city or combination of cities in Weber County.

In the map a number of location-based factors are easily selected, prioritized, and displayed including urban form, access to jobs, major roads, transit, bike lanes/paths, and other community amenities. After selections are made, the map recalculates the suitability scores in real time to reflect priorities supplied by the user.

This map was created as part of the [Weber County Housing Affordability and Access Study](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data%2C-Tools%2C-and-Products/_edit), a project funded through the WFRC administered [Transportation and Land Use Connection (TLC) program](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data%2C-Tools%2C-and-Products/_edit). We’ll be working to provide similar information in a region-wide map expected later this year.

**Web App:** https://wfrc.org/weber-housing-map

**Contact:** [Bill Hereth, WFRC](mailto:bhereth@wfrc.org)