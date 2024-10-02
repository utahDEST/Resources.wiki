[Utah Transportation Data Wiki](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Data**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Tools](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Tools/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Products](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Products)



# Operations

## Utah Transit Authority (UTA) Data Portal

**Website:** https://data-rideuta.opendata.arcgis.com/

**Contact:** [Jim Wadley, UTA](mailto:jwadley@rideuta.com)

## Automated Traffic Signal Performance Measures

ATSPM's show real-time and historical functionality at signalized intersections. This allows traffic engineers to directly measure what previously could only be estimated and modeled.

**Website:** https://udottraffic.utah.gov/atspm

## UDOT Traffic Operations Data

UDOT’s Traffic Management Division manages two data sources: Point sensors and aggregate probe data.

Raw and aggregated speed, volume and classification data in 5-minute bins for all Traffic Monitoring Station (TMS) sensors on UDOT roads. Data is available within five minutes using the [Freeway PeMS](https://udot.iteris-pems.com/) website. See [training videos](https://www.udot.utah.gov/connect/business/traffic-data/traffic-operations-data/) for additional information.
Statewide speed, travel time, delay and reliability data are available through the [ClearGuide](https://ut.iteris-clearguide.com/) website. Data is available with 20 minutes. Access is restricted to UDOT projects. See [training videos](https://www.udot.utah.gov/connect/business/traffic-data/traffic-operations-data/) for additional information.

**Source Website:** https://www.udot.utah.gov/connect/business/traffic-data/traffic-operations-data/


### Statewide Speed Data (Probe data)

UDOT purchases aggregated speed data for all state roads. This data is used for traffic operations analysis and travel time messaging on Variable Message Signs and [UDOT Traffic](https://udottraffic.utah.gov/) maps.

This data is available through the [ClearGuide ](https://ut.iteris-clearguide.com/map)website. Access is currently limited to UDOT staff and consultants working on UDOT projects.

**Website:** https://www.iteris-clearguide.com

### Traffic Monitoring Stations (Point data)

UDOT has over 720 Traffic Monitoring Stations (TMS) installed on state roads, concentrated in urban areas. These sensors collect vehicle speed, volume and classification data by lane, including ramps.

The primary purpose of the TMS sensors is to provide real-time data to UDOT’s ramp meters, Express Lanes system, and travel time messaging on Variable Message Signs and [UDOT Traffic](https://udottraffic.utah.gov/) maps. This data is also used extensively for traffic operations analysis and transportation planning.

Data from TMS can be accessed through the [Freeway PeMS website](https://udot.iteris-pems.com/). [Click here](https://udot.iteris-pems.com/?dnode=apply) to apply for an account.

# Safety

* Statewide crash data: [Numetric](https://www.numetric.com/)

# Planning

## Planning Data Resources at Utah Geospatial Resource Center (URGC)

Website: https://gis.utah.gov/data/planning/

Contact: [Bert Granberg, WFRC](mailto:bgranberg@wfrc.org)

## Surveys

### Utah Household Travel Survey (2012, 2023)

Access questionnaire, codebook, data explorer: https://unifiedplan.org/household-travel-surveys/

BigQuery example of accessing data via API in jupyter notebook: https://github.com/WFRCAnalytics/Resources/tree/master/BigQuery/HTS

uDEST April 2024 Meeting recording: https://drive.google.com/file/d/16LVWwxNDR82ghMVAGWqzr_38rN0_vArR/view

### UTA On-Board Travel Survey (2023)

## UDOT Traffic Statistics

Traffic statistics include Annual Average Daily Traffic (AADT) and Vehicle Miles Traveled (VMT). Due to the large amount of statistically significant calculations and reporting regulations, this data typically takes several months to prepare.

**Source Website:** https://www.udot.utah.gov/connect/business/traffic-data/traffic-statistics/

### Annual Average Daily Traffic (AADT)

The total volume of vehicle traffic of a highway or road for a year divided by 365 days. It is meant to represent traffic on a typical day of the year. The AADT reports and map are updated annually and are available in the summer/fall after the completed year.
[Google Earth Map](https://www.udot.utah.gov/connect/docs/aadt-google-map/) – Click on the roadway sections colored in red, blue, and green to display the current and historical AADT. (NOTE: You must have Google Earth installed on your computer to view this map. Please click [here](https://www.google.com/earth/versions/) to download a free copy of Google Earth Pro for Desktop.) Updated annually by August after the previous year has been completed.

[AADT History](https://drive.google.com/drive/folders/12viSRNxzX25uKvS2I1tO0m9-42dRkTZo?usp=sharing) – Rounded and Unrounded AADT history for State and Federal-Aided roadways. Updated annually by August after the previous year has been completed.

[Truck Traffic](https://drive.google.com/drive/folders/12yEwu2zXh-FTB92O0l7TwjG8zBkJprTu?usp=sharing) – Unrounded AADT’s with Single Unit and Combination truck percentages for State routes only. Updated annually by August after the previous year has been completed.

### Hourly Volumes from Continuous Count Station (CCS)

[CCS Hourly Volumes](https://drive.google.com/drive/folders/1ZYy-WkICLOp1482vwEbTc5UvLItbWs4y) (1990-Present) – Google Sheet files that contain hourly volumes by lane. Updated annually within 6 weeks after the end each month.

WFRC processes the CCS factors for a statewide dataset of planning factors. These resources include:

* **CCS Factor Processing Repo:** https://github.com/WFRCAnalytics/UDOT-Segment-Factors
* **Demo Repo:** https://github.com/WFRCAnalytics/Demo-Jupyter-Notebook-with-CCS-Data
* **Web App**: https://wfrc.org/ccs-factors-map/
* **Web App Repo:** https://github.com/WFRCAnalytics/UDOT-CCS-Factors-Map

### Vehicle Miles of Travel (VMT)

Vehicle Miles of Travel (VMT) are a measure of the total amount of miles traveled in a year. This is calculated by taking Annual Average Daily Traffic (AADT) and mile length for a specific section and summing them by all sections being used and reported for. A key point in Daily VMT is that it is the daily average, not yearly. For yearly averages of VMT (Annual VMT), the daily calculation is multiplied by 365.25.
[Historical VMT Dashboard](https://datastudio.google.com/s/r6teyTHvusA) – Annual VMT matching UDOT’s HPMS submission to FHWA. Data within the dashboard is reported by Year, Functional Class, and Ownership. Updated Annually by August after the previous year has completed.
[Annual VMT by County (Google Sheet)](https://docs.google.com/spreadsheets/d/1XGWtTkC1h9U1Vfbq5TvFCa4w6fwf4hjSOOdWgtfGgYc/edit?usp=sharing) – Historical VMT and Cumulative Estimated VMT for the current year up to the present Month. Updated Monthly within 6 weeks after the end of each month.



## Origin-Destination Data

### StreetLight

StreetLight data is from GPS and location information from cell phones and other GPS devices through an agreement with data providers. The service can help analyze traffic over different time periods ranging from days to weeks to months.

#### 2019 Dataset Purchase

In 2020, a group of Utah transportation agencies bought a 2019 set of data that is still available. The data contains Origin-Destination flows by vehicle type for the entire state at the TAZ level.

Additionally, some TAZs were further split to obtain more refined data for recreational and education uses. The additional TAZ splits contained in the StreetLight data can be found at this webmap: [StreetLight TAZ 2019 Splits - Trailheads, High Schools, Etc.](https://wfrc.maps.arcgis.com/apps/mapviewer/index.html?webmap=677c18f5b99449b49cf04962d37e313a)

The following documentation was provided from the data vendor:
- <a href="https://drive.google.com/file/d/1dWxJSKcOnaeaG3lw2bSZ0vQejlq5VQNZ/view?usp=sharing" target="_blank">README_OD_PERSONAL</a>
 - [README_OD_COMMERCIAL](https://drive.google.com/file/d/1ao12H2HG2MNYz-yRlJ6F1inXqzYKw3Ex/view?usp=sharing)

One example of the data can be found in this WFRC app that looks at trips to and from TDM special generators: [Origin-Destination Data for Special Generator TAZs - StreetLight Data 2019](https://wfrc.org/special-generators-map/)

The data ownership is shared among Utah's partner transportation agencies. Agencies can use and publish data as needed, as long as any original StreetLight data files remain private. The data is housed in BigQuery by UDOT.

Contact **[Natalia Brown](mailto:nataliabrown@utah.gov)** at UDOT for access to the data.

#### AdHoc Queries through 2021



## WFRC

* Roadway and transit segments
* Socioeconomic forecast data
* Access to Opportunities forecasts
* Origin/destination flow forecasts
* Ridership forecasts
* Roadway volume forecasts
* Transit ridership forecasts
* Travel demand model results

**WFRC Data Portal:** https://data.wfrc.org/

# Storing data

* Google BigQuery
* SQL Databases
