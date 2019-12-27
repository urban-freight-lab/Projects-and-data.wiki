TO2Task1_DATABASE

|Attribute| Description|
|--|--|
| KEY_ID | Freight infrastructure ID |
|DATE|Date when the survey was taken|
|TIME|Time when the survey was taken|
| INF_TYPE | Type of freight infrastructure See Definitions in original metadata file for a further description of the categories of this variable. |
| ROAD_TYP | Type of public road for vehicles from where the facility may be accessed. <br> **Street**: infrastructure access point is accessible from a street. <br> **Alleyway**: infrastructure access point is accessible from an alleyway. <br> **One way alleyway**: infrastructure access point is accessible from alleyway with sign indicating one-way vehicular flow. |
| ALLEY_DIR | Traffic direction of one-way alleyway. Otherwise, “NA”. |
| STREET | Infrastructure access point located on street. Name of the street from which the facility access is located. Infrastructure access point located on alleyway. Name of the street closest to where the facility access is located |
|GATE|Indicates the need to cross a gate outside exterior building walls to access the infrastructure.|
| ACC_SEC | Type of security measure used to access the facility, and that was visible at the time of the survey. <br> Foldable security gate: Gates that control access to hallways and receiving doors without affecting ventilation or visibility. <br> Vehicle barrier: physical barrier on the drive to of the infrastructure. <br> Access code: keypad in which code must be inputted to access facility. <br> Personal interaction: access to facility granted via interaction with a gatekeeper such as a guard or receptionist. <br> Camera: surveillance cameras. <br> None: no barriers to access facility. |
|SEC_OTHER|If ACC_SEC = Other text description of the security measure specified as other |
|INF_VIS|Indicates if there is complete or partial visibility of infrastructure. Visible or partially visible infrastructure includes situations with enough visibility of the infrastructure from survey location to manually record GPS location by dropping a pin on mobile data collection app.|
|LOAD_USE|Describes if there is any indication that space is dedicated to loading or unloading goods. The Indication includes but it is not limited to pallets, signs and a parked truck.|
| POINT_X | X coordinate of the infrastructure access point from GIS coordinates. <br> Projected Coordinate System: NAD_1983_HARN_StatePlane_Washington_North_FIPS_4601_Feet <br> Accuracy 10 ft. In linear feet calculated with ArcGIS  |
| POINT_Y | Y coordinate of the infrastructure access point from GIS coordinates. <br> Projected Coordinate System: NAD_1983_HARN_StatePlane_Washington_North_FIPS_4601_Feet <br>  Accuracy 10 ft. In linear feet calculated with ArcGIS  |
| LONGITUDE | Longitude of the infrastructure access point from GIS coordinates. <br> World Geodetic System: System: GCS_WGS_1984. <br> Accuracy 10 ft. In decimal degrees calculated with ArcGIS |
| LATITUDE | Latitude of the infrastructure access point from GIS coordinates. <br> World Geodetic System: System: GCS_WGS_1984. <br> Accuracy 10 ft. In decimal degrees calculated with ArcGIS |
|INF_LEVEL|If INF_VIS = “yes”, indicates at what level the infrastructure is placed compared to the level of the street. Substructure indicates the infrastructure is below the level of the street. Superstructure refers to infrastructure above the level of the street. Level indicates that the infrastructure is at the level of the street.|
|TRK_DOOR|If INF_TPYE = Undefined, indicates if there is a vehicle door greater than 8ft.x8ft. at the surveyed location in the case of limited information regarding the preferred use of the space or visibility of infrastructure |
|TRKDR_HGT|If TRK_DOOR = “Yes,” height of vehicle door in case of limited information|
|TRKDR_WTH|If TRK_DOOR = “Yes,” width of vehicle door in case of limited information |
| VH_ACC_TYP | If INF_TYP = “Internal loading bay access,” the type of vehicle access to the internal loading bay|
|DR_ANGLE|If INF_TYP = “Internal loading bay access,” angle between a vector perpendicular to the internal loading bay door and towards the traffic flow outside the building and a vector parallel to the traffic flow. Angled refers to cases of Internal loading bays on bi-directional roads such as bi-directional alleyways, where the Internal loading bay door angle could be contrary or to traffic flow |
|ENT_ID|If VH_ACC_TYP = “Exit,” KEY_ID of the corresponding Internal loading bay entrance|
|EXT_ID|If VH_ACC_TYP = “Entrance,” KEY_ID of the respective  internal loading bay exit|
| EN_MANEUVR | For VH_ACC_TYP = Entrance and VH_ACC_TYP = Entrance and exit: Entrance manoeuvrability of trucks to enter loading bay |
|BAY_DOORS|If INF_TYP = “Internal loading bay access,” number of doors for vehicles to access the internal loading bay and with of the same type as indicated in VH_ACC_TYP|
|COVER|If INF_TYP is different to “Internal loading bay access,” indicates if the infrastructure is partially or entirely covered in the case of an infrastructure not enclosed within the exterior building walls (exterior loading area or exterior loading dock)|
|COV_HIGHT|If COVER = “Yes,” a measure of minimum clearance between coverture and ground of parking space in the case of infrastructures different to Internal loading bays and covered|
|CLEAR_SIGN|Indicates if there is any sign with maximum vertical clearance allowed to enter the infrastructure|
| CLEARANCE | In feet. If CLEAR_SIGN = “Yes,” maximum vertical clearance allowed to enter infrastructure as indicated in clearance sign |
|DR_HIGHT1|In feet. If BAY_DOORS = 1,  height of door of Internal loading bay. If BAY_DOORS > 1, height of door 1 of Internal loading bay|
|DR_WIDTH1|In feet. If BAY_DOORS = 1, width of door 1 of Internal loading bay. If BAY_DOORS > 1, width of door 1 of Internal loading bay|
|CL_DIF_YN1|If BAY_DOORS > 1 AND CLEAR_SIGN = “Yes,” indicates if there is a clearance sign specific to door 1 and different to the clearance sign of the infrastructure as collected in variable CLEARANCE|
|DR_CLEAR1|If CL_DIF_YN1 = “Yes,” maximum vertical clearance allowed at door 1 as indicated in clearance sign unique to this door|
|DR_HIGHT2|BAY_DOORS > 1, height of door 2 of Internal loading bay|
|DR_WIDTH2|BAY_DOORS > 1, width of door 2 of Internal loading bay|
|CL_DIF_YN2|if BAY_DOORS > 1 AND CLEAR_SIGN = “Yes,” indicates if there is a clearance sign specific to door 2 and different to the clearance sign of the infrastructure as collected in variable CLEARANCE|
|DR_CLEAR2|If CL_DIF_YN2 = “Yes,” maximum vertical clearance allowed at door 2 as indicated in clearance sign specific to this door|
|DR_HIGHT3|If BAY_DOORS > 2, height of door 3 of Internal loading bay|
|DR_WIDTH3|If BAY_DOORS > 2, width of door 3 of Internal loading bay|
|CL_DIF_YN3|If BAY_DOORS > 2 AND CLEAR_SIGN = “Yes,” indicates if there is a clearance sign specific to door 3 and different to the clearance sign of the infrastructure as collected in variable CLEARANCE|
|DR_CLEAR3|If CL_DIF_YN3 = “Yes,” maximum vertical clearance allowed at door 3 as indicated in clearance sign specific to this door|
|DOCK|If INF_TPY is different to “Undefined,” indicates the presence or not of a dock|
|SPACES|If INF_TPYE is different to “Undefined,” total number of truck spaces including those with loading dock in the case that DOCK = “Yes”, and without loading dock|
|DK_ANGLE|If INF_TPYE = “Exterior loading dock,” the angle between a vector perpendicular to the dock and towards the traffic flow outside the building and a vector parallel to the traffic flow. Angled refers to cases of exterior loading docks on bi-directional roads such as bi-directional alleyways, where the dock angle could be contrary or to traffic flow|
|IN_PLAT|If INF_TPYE = “Exterior loading dock” indicates if the exterior loading dock has the platform inside exterior building walls|
|SPACES_LD|If DOCK = “Yes”  number of truck spaces with loading dock|
|DOCK_HEIGHT |If DOCK = “Yes,”  indicates the fixed height of loading dock platform|
|DOCK_LEV|If DOCK = “Yes,”  indicates the presence or not of a dock leveler|
|DCK_DRS|If IN_PLAT = “Yes,”  number of exterior loading docks with platform inside exterior building walls and next to the one surveyed|
|BLDG_ADDR|If INF_TYPE = “Undefined” OR “Not an internal loading bay,” indicates the address of the building|
