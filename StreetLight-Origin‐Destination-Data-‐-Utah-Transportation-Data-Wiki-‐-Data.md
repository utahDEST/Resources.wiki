[Utah Transportation Data Wiki](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Data](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Data/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Tools](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Tools/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Products](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Products)

# StreetLight

# Accessing the data 

# OD Metrics Overview

This file contains the OD metrics for the time period specified in the file name.

## Fields

- **Mode of Travel**: Type of mode analyzed.
- **Origin zone ID**: ID for the origin zone as provided by the user.
- **Origin zone Is Pass-Through**: Indicates if the origin zone is pass-through or not as described under Terms. Values: “Yes” or “No."
- **Origin zone Direction (degrees)**: The direction in which trips pass through the origin zone as described under Terms.
- **Origin zone is Bi-Direction**: Indicates if the zones are bi-directional. Values: “Yes” or “No."
- **Destination zone ID**: ID for the destination zone as provided by the user.
- **Destination zone Is Pass-Through**: Indicates if the destination zone is pass-through or not as described under Terms. Values: “Yes” or “No."
- **Destination zone Direction (degrees)**: The direction in which trips pass through the destination zone as described in the Terms.
- **Destination zone is Bi-Direction**: Indicates if the zones are bi-directional. Values: “Yes” or “No."
- **Day Type**: Traffic segmentation by day types (e.g., All Days: Monday through Sunday).
- **Day Part**: User-defined time segments within the day for traffic analysis (e.g., All Day represents a 24-hour period). Reflects local time at the origin zone.
- **Data Period**: Months of data used in the analysis.
- **O-D Traffic**: Volume of trips from the origin zone to the destination zone.
- **Origin Zone Traffic**: Volume of trips originating from the origin zone, regardless of the destination.
- **Destination Zone Traffic**: Volume of trips ending at the destination zone, regardless of origin.
- **Trip Duration X-Y min (percent)**: Percentage of trips from the origin to the destination where the trip duration falls within the X to Y minute range.**
- **Trip Length X-Y mi (percent)**: Percentage of trips from the origin to the destination where the trip length falls within the X to Y mile range.**
- **Trip Speed X-Y mph (percent)**: Percentage of trips from the origin to the destination where the average speed falls within the X to Y mph range.**
- **Trip Circuity X-Y (percent)**: Percentage of trips from the origin to the destination where the trip circuity falls within the X to Y range.**
- **No High School Diploma (percent)**: Percentage of travelers over age 25 without a high school diploma.
- **High School Diploma (percent)**: Percentage of travelers over age 25 with a high school diploma.
- **Some College (percent)**: Percentage of travelers over age 25 with some college experience, including associate's degrees.
- **Bachelors Degree (percent)**: Percentage of travelers over age 25 with a bachelor's degree.
- **Graduate Degree (percent)**: Percentage of travelers over age 25 with a graduate degree.
- **With Kids (percent)**: Percentage of travelers living in households with children.
- **With No Kids (percent)**: Percentage of travelers living in households without children.
- **With Kids under 6 years (percent)**: Percentage of travelers living in households with children under 6 years old.
- **With Kids between 6-17 years (percent)**: Percentage of travelers living in households with children aged 6 to 17 years.
- **Income Less than 20K (percent)**: Percentage of travelers with a household income of less than $20,000.
- **Income 20K to 35K (percent)**: Percentage of travelers with a household income of $20,000 to $35,000.
- **Income 35K to 50K (percent)**: Percentage of travelers with a household income of $35,000 to $50,000.
- **Income 50K to 75K (percent)**: Percentage of travelers with a household income of $50,000 to $75,000.
- **Income 75K to 100K (percent)**: Percentage of travelers with a household income of $75,000 to $100,000.
- **Income 100K to 125K (percent)**: Percentage of travelers with a household income of $100,000 to $125,000.
- **Income 125K to 150K (percent)**: Percentage of travelers with a household income of $125,000 to $150,000.
- **Income 150K to 200K (percent)**: Percentage of travelers with a household income of $150,000 to $200,000.
- **Income More than 200K (percent)**: Percentage of travelers with a household income of more than $200,000.
- **White (percent)**: Percentage of travelers who self-identify as White.
- **Black (percent)**: Percentage of travelers who self-identify as Black or African American.
- **Indian (percent)**: Percentage of travelers who self-identify as American Indian or Alaska Native.
- **Asian (percent)**: Percentage of travelers who self-identify as Asian.
- **Islander (percent)**: Percentage of travelers who self-identify as Native Hawaiian or Other Pacific Islander.
- **Other Race (percent)**: Percentage of travelers who self-identify as Some Other Race.
- **Multiple Races (percent)**: Percentage of travelers who self-identify as Two or More Races.
- **Hispanic (percent)**: Percentage of travelers who self-identify as Hispanic or Latino.
- **Purpose HBW (percent)**: Percentage of travel that is home-based work (e.g., home-to-work or work-to-home).
- **Purpose HBO (percent)**: Percentage of travel that is home-based other (e.g., travel to or from home, excluding home-based work).
- **Purpose NHB (percent)**: Percentage of travel that is not home-based (e.g., not to or from home).
- **Utah resident (percent)**: Percentage of travelers determined to be residents of Utah.
- **Non-Utah resident (percent)**: Percentage of travelers determined to be non-residents of Utah.

**Each distribution bin is inclusive of the start value X and exclusive of the end value Y. For example, the bin (5-10) includes values greater than or equal to 5.0 and less than 10.0.
