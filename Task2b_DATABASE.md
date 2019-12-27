Task2b_DATABASE.xlsx

|Attribute| Description|
|--|--|
| KEY_ID | Freight infrastructure ID |
| POINT_X | X coordinate of the infrastructure access point from GIS coordinates. <br> Projected Coordinate System: NAD_1983_HARN_StatePlane_Washington_North_FIPS_4601_Feet <br> Accuracy 10 ft. In linear feet calculated with ArcGIS  |
| POINT_Y | Y coordinate of the infrastructure access point from GIS coordinates. <br> Projected Coordinate System: NAD_1983_HARN_StatePlane_Washington_North_FIPS_4601_Feet <br>  Accuracy 10 ft. In linear feet calculated with ArcGIS  |
| LONGITUDE | Longitude of the infrastructure access point from GIS coordinates. <br> World Geodetic System: System: GCS_WGS_1984. <br> Accuracy 10 ft. In decimal degrees calculated with ArcGIS |
| LATITUDE | Latitude of the infrastructure access point from GIS coordinates. <br> World Geodetic System: System: GCS_WGS_1984. <br> Accuracy 10 ft. In decimal degrees calculated with ArcGIS |
| STREET | Infrastructure access point located on street. Name of the street from which the facility access is located. Infrastructure access point located on alleyway. Name of the street closest to where the facility access is located |
| ROAD_TYP | Type of public road for vehicles from where the facility may be accessed. <br> **Street**: infrastructure access point is accessible from a street. <br> **Alleyway**: infrastructure access point is accessible from an alleyway. <br> **One way alleyway**: infrastructure access point is accessible from alleyway with sign indicating one-way vehicular flow. |
| ALLEY_DIR | Traffic direction of one-way alleyway. Otherwise, “NA”. |
| INF_TYPE | Type of freight infrastructure See Definitions in original metadata file for a further description of the categories of this variable. |
| CLEARANCE | In feet. <br> **Loading bay entrance/exit**: Clearance of vehicle entrance was collected from clearance signs at the location or it was measured as the vertical distance between the ground and upper inside border of the vehicle entrance. <br> **Exterior loading dock**: In the case of covered loading docks with loading platforms out of the exterior walls of the building, clearance is measured as the smallest vertical distance between the ground and the structure covering the loading platform. <br> **Exterior loading zone**: In the case of covered exterior loading zones, clearance is measured as the smallest vertical distance between the ground and the structure covering the loading zone. |
| DOOR_WIDTH | In feet. <br> Loading bay entrance/exit: The width is the measure door width of the vehicle entrance/exit. Otherwise “NA”. |
| VH_ACC_TYP | Loading bay entrance/exit: The type of vehicle access. Otherwise, “NA” |
| ENTR_ANGLE | Loading bay entrance/exit with: <br> <ul><li>VH_ACC_TYP = Entrance: Entrance angle refers to the angle between a vector perpendicular to the entrance towards the traffic flow outside the building and a vector parallel to the traffic flow from which the infrastructure is accessed.</li><li> VH_ACC_TYP = Entrance same as exit: Entrance angle refers to the angle between a vector perpendicular to the entrance towards the traffic flow outside the building and a vector parallel to the traffic flow from which the infrastructure is accessed. </li></ul> Exterior loading dock: Angle refers to the angle between a vector perpendicular to the plane of the loading dock platform towards the traffic flow and a vector parallel to the traffic flow.  <br> ENTR_ANGLE = Angled refers to facilities on bi-directional alleyways, where the entrance angle could be contrary or to traffic flow.  <br> Otherwise, “NA”.|
| EXIT_ANGLE | For VH_ACC_TYP = Exit: exit angle refers to the angle between a vector perpendicular to the entrance towards the traffic flow outside the building and a vector parallel to the traffic flow from where the vehicle exits the infrastructure.  <br> Angled refers to facilities on bi-directional alleyways, where the entrance angle could be contrary or to traffic flow. Otherwise, “NA”. |
| ENTR_ID | For VH_ACC_TYP = Exit: FAP_ID of the corresponding loading bay entrance/exit. Otherwise, “NA”  |
| EN_MANEUVR | For VH_ACC_TYP = Entrance and VH_ACC_TYP = Entrance and exit: Entrance manoeuvrability of trucks to enter loading bay. Otherwise, “NA”. |
| ACC_SEC | Type of security measure used to access the facility. <br> Access code: keypad in which code must be inputted to access facility. <br> Personal interaction: access to facility granted via interaction with a gatekeeper such as a guard or receptionist. <br> No barrier: no barriers to access facility |
| SPACES | Total Number of Truck Spaces |
| SPACES_LD | Number of Truck Spaces with Loading Dock |
| DOCK_LEV | For FAP_ID = Loading bay or FAP_ID = loading dock: Indicates the presences or not of a dock leveler. Otherwise, “NA”  |
| DOCK_HEIGHT  | In feet. For FAP_ID = Loading bay or FAP_ID = loading dock: the height of loading dock platform. Otherwise, “NA”. |
| OBSERV | Specific observation about the location |

