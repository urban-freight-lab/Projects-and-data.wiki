The entities (i.e., rows) of this table are 15 min intervals of daily traffic counts grouped by location, day of the week, date, vehicle size, vehicle activity type and flow direction.

| Attribute| Description| 
|--|--| 
| GATE_ID| Gateway’s unique identifier from Gateway Table. | 
| FLOW_DIR| If GATE_TYPE = “Ref”, “Int”, “On-Ramp” or “Off-Ramp”, Direction of traffic flow when crossing the cordon line. <br> **In**: Inbound flow. <br> **Out**: Outbound flow. <br> If GATE_TYPE = “Int_Inside” or “Int_Outside”, direction of traffic flow on the intersection leg (i.e., NB, SB, WB, EB). | 
| LEG| If GATE_TYPE = “Int_Inside” or “Int_Outside”, Intersection leg. <br> If GATE_TYPE = “Int”, Leg crossed by the cordon boundary. Equal to values of COR_LINE from Gateway Table.| 
| DAY_WEEK | Indicates the day of the week when the video footage was recorded. | 
| DATE| Date when the video was recorded.| 
| GEN_BODY | Indicate the general type of the vehicle. This attribute was created to help data collector during the video reduction. | 
| ACT_TYPE| Indicate the primarily purpose for which the vehicle was manufactured or its primarily usage purpose. Refer to Vehicle’s Category Table.| 
| BODY_TYPE| Indicate the vehicle’s body type. Refer to Vehicle’s Category Table.
| NO_AXLES| Refer to Vehicle’s Category Table. | 
| HH:MM| 96 columns of 15_MIN_COUNTS. From column 00:00 to 23:45:  15-min by time date, location, flow direction, vehicle body type and activity type. <br>The name of each column represents the interval’s start time. | 
