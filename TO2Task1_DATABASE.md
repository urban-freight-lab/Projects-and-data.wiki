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
|ENT_ID||
|EXT_ID||
| EN_MANEUVR | For VH_ACC_TYP = Entrance and VH_ACC_TYP = Entrance and exit: Entrance manoeuvrability of trucks to enter loading bay |
|BAY_DOORS||
|COVER||
|COV_HIGHT||
|CLEAR_SIGN||
| CLEARANCE | In feet. If CLEAR_SIGN = “Yes,” maximum vertical clearance allowed to enter infrastructure as indicated in clearance sign |
|DR_HIGHT1||
|DR_WIDTH1||
|CL_DIF_YN1||
|DR_CLEAR1||
|DR_HIGHT2||
|DR_WIDTH2||
|CL_DIF_YN2||
|DR_CLEAR2||
|DR_HIGHT3||
|DR_WIDTH3||
|CL_DIF_YN3||
|DR_CLEAR3||
|||
|||
|||
|||



| DOOR_WIDTH | In feet. <br> Loading bay entrance/exit: The width is the measure door width of the vehicle entrance/exit. Otherwise “NA”. |
| ENTR_ANGLE | Loading bay entrance/exit with: <br> <ul><li>VH_ACC_TYP = Entrance: Entrance angle refers to the angle between a vector perpendicular to the entrance towards the traffic flow outside the building and a vector parallel to the traffic flow from which the infrastructure is accessed.</li><li> VH_ACC_TYP = Entrance same as exit: Entrance angle refers to the angle between a vector perpendicular to the entrance towards the traffic flow outside the building and a vector parallel to the traffic flow from which the infrastructure is accessed. </li></ul> Exterior loading dock: Angle refers to the angle between a vector perpendicular to the plane of the loading dock platform towards the traffic flow and a vector parallel to the traffic flow.  <br> ENTR_ANGLE = Angled refers to facilities on bi-directional alleyways, where the entrance angle could be contrary or to traffic flow.  <br> Otherwise, “NA”.|
| EXIT_ANGLE | For VH_ACC_TYP = Exit: exit angle refers to the angle between a vector perpendicular to the entrance towards the traffic flow outside the building and a vector parallel to the traffic flow from where the vehicle exits the infrastructure.  <br> Angled refers to facilities on bi-directional alleyways, where the entrance angle could be contrary or to traffic flow. Otherwise, “NA”. |
| ENTR_ID | For VH_ACC_TYP = Exit: FAP_ID of the corresponding loading bay entrance/exit. Otherwise, “NA”  |
| SPACES | Total Number of Truck Spaces |
| SPACES_LD | Number of Truck Spaces with Loading Dock |
| DOCK_LEV | For FAP_ID = Loading bay or FAP_ID = loading dock: Indicates the presences or not of a dock leveler. Otherwise, “NA”  |
| DOCK_HEIGHT  | In feet. For FAP_ID = Loading bay or FAP_ID = loading dock: the height of loading dock platform. Otherwise, “NA”. |
| OBSERV | Specific observation about the location |