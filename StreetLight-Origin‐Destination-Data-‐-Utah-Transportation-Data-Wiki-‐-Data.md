[Utah Transportation Data Wiki](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Data](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Data/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Tools](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Tools/)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Products](https://github.com/utahDEST/Resources/wiki/Utah-Transportation-Data-Wiki-%E2%80%90-Products)

# StreetLight

## Accessing the data 

The data is owned by Utah's partner transportation agencies. Agencies can use and publish data as needed, as long as the original StreetLight data files remain private. The data is housed on BigQuery by UDOT. Contact **[Natalia Brown](mailto:nataliabrown@utah.gov)** at UDOT for access to the data.


## Tables


## Personal Table Fields



## Commercial Table Fields




## State External Zone Names:

**1 FR NV 0050P**: Nevada Border US-50 (Baker)
**2 FR NV 0056P**: Nevada Border US-56 (Modena)
**3 FR AZ 0015P**: Arizona Border I-15
**4 FR AZ 0059P**: Arizona Border US-59 (Hilldale)
**5 FR AZ 089AP**: Arizona Border US-89A (Kanab)
**6 FR AZ 0089P**: Arizona Border US-89 (Page)
**7 FR AZ 0163P**: Arizona Border US-163 (Monument Valley)
**8 FR AZ 0191P**: Arizona Border US-191 (Mexican Water)
**9 FR CO 0162N**: Colorado Border SR-162 (Aneth)
**10 FR CO 0491N**: Colorado Border US-491 (Monticello)
**11 FR CO 0046N**: Colorado Border SR-46 (La Sal)
**12 FR CO 0070N**: Colorado Border I-70 
**13 FR CO 0040N**: Colorado Border US-40 (Dinosaur)
**14 FR WY 0191N**: Wyoming Border US-191 (Flaming Gorge)
**15 FR WY 0043N**: Wyoming Border SR-43 (Manila East)
**16 FR WY 0043P**: Wyoming Border SR-43 (Manila West)
**17 FR WY 0150N**: Wyoming Border SR-150 (Mirror Lake)
**18 FR WY 0080N**: Wyoming Border I-80
**19 FR WY 0016P**: Wyoming Border SR-16 (Woodruff)
**20 FR WY 0030N**: Wyoming Border SR-30 (Sage Creek Junction)
**21 FR ID 0089N**: Idaho Border US-89 (Bear River)
**22 FR ID 0091N**: Idaho Border US-91 (Cove)
**23 FR ID 0015N**: Idaho Border I-15
**24 FR ID 0084N**: Idaho Border I-84
**25 FR ID 0042N**: Idaho Border SR-42 (Cedar Creek)
**26 FR NV 0030P**: Nevada Border SR-30 (Lucin)
**27 FR NV 0080P**: Nevada Border I-80

**X1 FR AZ CO43**
**X2 FR NV 0021N**: Nevada Border SR-21 (Garrison)
**X3 FR ID CO23**
**X4 FR ID CO200**

### Fields


**mode_of_travel**: Type of mode analyzed.

Values: 
 - All Vehicles - StL All Vehicles Sample Trip Counts

**vehicle_weight**: 

Values:
 - Medium
 - Heavy

origin_zone_id: self-generated id 
origin_zone_name: ID for the origin zone as provided by the user, comprised of TAZID and StreetLight Piece ID.
origin_zone_is_pass_through: Indicates if the origin zone is pass-through or not as described above under Terms. Is either marked as “Yes” or “No."
origin_zone_is_bi_direction: Indicates if the zones are bi-directional. Is either marked as “Yes” or “No."
destination_zone_id: ID for the destination zone as provided by the user.
destination_zone_name
destination_zone_is_pass_through: Indicates if the destination zone is pass-through or not as described above under Terms. Is either marked as “Yes” or “No."
destination_zone_is_bi_direction: Indicates if the zones are bi-directional. Is either marked as “Yes” or “No."
data_periodMonths of data used in the analysis.
day_typeAll Days (traffic from Monday through Sunday), and other day type traffic segmentation as defined by user.
day_partSegments of the day defined by the user in intervals of hours to analyze traffic (All Day is always included as entire 24 hours). The day parts reflect the local time at the origin zone.
o_d_traffic_sample_trip_counts: The volume of tours from the origin zone to the destination zone, measured using one of the output units described above under the Output Unit Terms.
o_d_traffic_calibrated_trip_volume | FLOAT | NULLABLE | - | - | - | - | The volume of tours from the origin zone to the destination zone, measured using one of the output units described above under the Output Unit Terms.
total_origin_zone_traffic_sample_trip_counts: The volume of tours from the origin zone with no limitation on where they went, measured using one of the output units described above under the Output Unit Terms.
total_origin_zone_volume_calibrated_trip_volume
total_destination_zone_traffic_sample_trip_counts: The volume of tours to the destination zone with no limitation on where they came from, measured using one of the output units described above under the Output Unit Terms.
total_destination_zone_volume_calibrated_trip_volume
trip_duration_0_5_min_percent
trip_duration_5_10_min_percent
trip_duration_10_15_min_percent
trip_duration_15_20_min_percent
trip_duration_20_25_min_percent
trip_duration_25_30_min_percent
trip_duration_30_35_min_percent
trip_duration_35_40_min_percent
trip_duration_40_45_min_percent
trip_duration_45_50_min_percent
trip_duration_50_55_min_percent
trip_duration_55_60_min_percent
trip_duration_60_65_min_percent
trip_duration_65_70_min_percent
trip_duration_70_75_min_percent
trip_duration_75_80_min_percent
trip_duration_80_85_min_percent
trip_duration_85_90_min_percent
trip_duration_90_95_min_percent
trip_duration_95_100_min_percent
trip_duration_100_105_min_percent
trip_duration_105_110_min_percent
trip_duration_110_115_min_percent
trip_duration_115_120_min_percent
trip_duration_120_125_min_percent
trip_duration_125_130_min_percent
trip_duration_130_135_min_percent
trip_duration_135_140_min_percent
trip_duration_140_145_min_percent
trip_duration_145_150_min_percent
trip_duration_150_155_min_percent
trip_duration_155_160_min_percent
trip_duration_160_165_min_percent
trip_duration_165_170_min_percent
trip_duration_170_175_min_percent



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
