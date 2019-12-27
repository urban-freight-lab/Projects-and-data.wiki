Video data is received from SDOT includes street camera views at 2 intersection locations. The video data is converted to vehicle counts and recorded on this csv file.

There are 326 videos in total covering 7-day period, 10 videos are missing. Each video is 1-hr long. Humans count the total number of vehicles passing through during 15 min intervals. 

For related report, see Freight and Transit Lane Case Study report submitted to SDOT in October, 19. (not finalized yet).

Collected: between January 24-30, 2019 

Processed on: August-September 2019

Last update: September 2019

| Attribute| Description| 
|--|--| 
| DATE| Date of the video that is being counted| 
| TIME| Time of day of the video that is being counted| 
| GATE_ID| Camera locations <br> F_1: S Alaskan Way& S Jackson St, <br> F_2: S Alaskan Way& S King St| 
| LANE| Freight and Transit (FAT) lane, regular travel lane. FAT lane is restricted to only bikes, freight and transit vehicles and is the focus of this study. | 
| FLOW_DIR| Direction of flow: <br> South: vehicles going straight or <br> West vehicles making a right turn | 
| DAY_WEEK| Day of week| 
| GEN_BODY| Vehicle type, the detailed explanation for this categorization can be found in the related report. <br> Bus/Transit<br> Bicycles<br> Passenger/Car & Other transit<br> Truck/freight: Drayage with container<br> Truck/freight: Drayage without container<br> Truck/freight: Construction& waste<br> Truck/freight: Work vans<br> Truck/freight: others<br> Emergency Vehicles <br> Other vehicles| 
| COUNT| The total number of vehicles counted during the given HOUR and MINUTE in 15 minute intervals.| 
| HOUR| 24 hr format| 
| MINUTE| | 
| Authorization| Whether or not the vehicle type is authorized on the FAT lane| 


