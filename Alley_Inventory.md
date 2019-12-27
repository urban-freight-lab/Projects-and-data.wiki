alley inventory table

|Attribute|Description|
|--|--|
|GLOBALID | Unique identifier of each survey |
|TNET_ID | King County - Metro Transportation Network (TNET) ID. NA: When the alley was not in the King County database. |
|TY_ED_RF | 1 = Access Point <br> 3 = Intersection with another alley <br> 4 = Dead end to a physical barrier <br> 5 =  Dead end to driveway with access to street <br> 6 = Dead end to open private property. Type of the alley’s end point of reference. See Section 10. Definitions for a further description of the categories of this variable. |
|X_ED_RF | In linear feet calculated with ArcGIS. GIS X coordinate of the reference end point. Projected Coordinate System: NAD_1983_HARN_StatePlane_Washington_North_FIPS_4601_Feet |
|Y_ED_RF | In linear feet calculated with ArcGIS. GIS Y coordinate of the reference end point. Projected Coordinate System: NAD_1983_HARN_StatePlane_Washington_North_FIPS_4601_Feet |
|LONG_ ED_RF | In decimal degrees calculated with ArcGIS. GIS Longitude of the reference end point. World Geodetic System: System: GCS_WGS_1984 |
|LAT_ ED_RF | In decimal degrees calculated with ArcGIS. GIS latitude of the reference end point. World Geodetic System: System: GCS_WGS_1984 |
|STREET_RF | If TY_ED_RF = “Intersection with another alley” or “Access Point”, name of the street closest to the reference end point. |
|ST_WYRF | 1 = One-way street <br> 2 = Two-way street <br> If TY_ED_RF = “Access Point”, traffic direction of the street closest to the reference end point.|
|AP_SLPE_RF | In decimal degrees. If TY_ED_RF = “Access Point”,  cross slope of the apron of the reference end point.|
|AP_WTH_RF | In feet. f TY_ED_RF = “Access Point”,  Apron width of the reference end point. |
|AP_LEN_RF | In feet. If TY_ED_RF = “Access Point”,  Length from the curb to the reference end point. |
|ONE_WY_ALY | Indicates if the alley has a one-way traffic direction. The indication may be vertical signs or pavement markings. |
|ALLEY_DIR | 1 = North  <br> 2 = South <br> 3 = East <br> 4 = West <br> 5 = Northeast <br> 6 = Northwest <br> 7 = Southeast <br> 8 = Southwest <br> If ONE_WY_ALY = “yes”, Traffic direction of the one-way alley.|
|BLOCKED | 1 = Construction <br> 2 = Gate <br> 3 = Blocked by a truck <br> 4 = Other  <br> Type of obstruction that impeded measuring inside the alley.|
|ALY_WTH_RF | In feet . Width of the reference end point measure as the narrowest width within 30ft of the alley. |
|SIGN_RES | Indicates the existence of a sign restricting the alley usage.  |
|ALY_LENGTH | In feet . Total length of the alleyway. |
|PAVE_TYP | 1 = Asphalt <br> 2 = Concrete  <br> 3 = Cobblestones <br> 4 = Other  <br> 5 = Gravel  <br>  Alley pavement surface type in the majority of the surface. |
|PAVE_COND | 1 =Good  <br> 2 = Bad  <br> Qualitative pavement condition assessment based on a subjective evaluation. Pavement in bad conditions are potentially bad for hand carts due to severity of irregular pavement. |
|GARB_CANS|Total number of garbage cans or bins found in the alley.|
|OIL_CANS|Total number of garbage cans or bins for oil found in the alley. |
|DEBRIS | Indicates the presence or not of debris in the alley. |
|FURNITURE | Indicates the presence or not of street furniture in the alley. |
|ALY_WTH_ED | In feet. Width of the opposite alley’s end point measure as the narrowest width within 30ft of the alley.|
|TY_ED|1 = Access Point <br> 3 = Intersection with another alley <br> 4 = Dead end to building outline <br> 5 =  Dead end to driveway with access to street <br> 6 = Dead end to open private property <br> Type of the opposite alley’s end point. See Section 10. Definitions for a further description of the categories of this variable. |
|X_ED|In linear feet calculated with ArcGIS. GIS X coordinate of the opposite end point. Projected Coordinate System: NAD_1983_HARN_StatePlane_Washington_North_FIPS_4601_Feet |
|Y_ED|In linear feet calculated with ArcGIS. GIS Y coordinate of the opposite end point. Projected Coordinate System: NAD_1983_HARN_StatePlane_Washington_North_FIPS_4601_Feet |
|LONG_ ED|In decimal degrees calculated with ArcGIS. GIS Longitude of the opposite end point. World Geodetic System: System: GCS_WGS_1984|
LAT_ ED | In decimal degrees calculated with ArcGIS. GIS latitude of the opposite end point. World Geodetic System: System: GCS_WGS_1984|
STREET_ED|If TY_ED_RF = “Access Point”,  name of the street closest to the reference end point.|
ST_WYED	|1 = One-way street <br> 2 = Two-way street  <br> If TY_ED_RF = “Access Point”,  traffic direction of the street closest to the reference end point. |
|AP_LEN_ED | In feet . If TY_ED_RF = “Access Point”,  name of the street closest to the opposite end point.|
|AP_SLPE_ED | In decimal degrees . If TY_ED_RF = “Access Point”,  cross slope of the apron of the reference end point. |
|AP_WTH_ED | In feet. If TY_ED_RF = “Access Point”,  Apron width of the reference end point. |
