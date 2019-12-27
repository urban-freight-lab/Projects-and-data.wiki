#### Gateway database

| Attribute| Description| 
|--|--| 
| GATE_ID| Gateway’s unique identifier. | 
| GATE_LOC| Location of the cordon’s gateway | 
| GATE_TYPE | Type of gateway based on its roadway classification and the amount of video processed. The types are described as: <br> Ref: Gateway intersection selected as a reference location. 24/7 video was collected. <br> Int: Gateway intersection. 48hrs of video collected (Tuesday and Wednesday), except for I_16 -- Fairview Ave E & Eastlake Ave E (Wednesday and Thursday video). <br> Int_Inside: Intersection located inside the cordon area. 48hrs of video collected (Tuesday and Wednesday). <br> Int_Outside: Intersection located outside the cordon area. 48hrs of video collected (Tuesday and Wednesday). <br>  On-Ramp: I-5 entrance ramp. 48hrs of video collected (Tuesday and Wednesday)  <br>  Off-Ramp: I-5 exit ramp. 48hrs of video collected (Tuesday and Wednesday) | 
| NBHD| If GATE_TYP = “Ref” or “Int”, neighborhood in which the intersection is located.  | 
| RAMP_DIR | If GATE_TYP = “Off-Ramp” or “On-Ramp”, direction of traffic on the I-5 to which the ramp is associated to. | 
| SOURCE | Indicates the agency that collected the video footage. <br>  WSDOT: Washington Department of Transportation.  <br>  SDOT: Seattle Department of Transportation. | 
| VIDEO_DATE | Date interval when the video was collected. | 
| COR_LINES| Leg(s) crossed by the cordon boundary. | 
| DAYS_COLL| Days of the week when the video was recorded. | 

#### Vehicle database



