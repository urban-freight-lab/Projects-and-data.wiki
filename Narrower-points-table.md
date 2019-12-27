|Attribute|Description|
|--|--|
|GLOBALID | Foreign key corresponding to GlobalID in Table Alley Inventory. |
|NRW_X1 | In feet. Distance from the reference end point to the location of (1) the narrower point, or (2) the start of the narrower section.  Narrower points and sections are restrictions to the alley effective width (min. 1ft.) or effective height (below 16 ft.) |
|NRW_TYP | 1 = Bollards <br> 2 = Building outline  <br> 3 = Camera <br> 4 = Electric Panels <br> 5 = Fire escapes <br> 6 = Mirrors <br> 7 = Parking / Commercial ventilation intakes or exhaust <br> 8 = Projecting lights <br> 9 = Signs <br> 10 = Standpipes <br> 11= Transformer equipment <br> 12 = Trash chutes <br> 13 = Other <br> Type of physical obstruction(s) that results in narrower points or sections. |
|NRW_DIM | 1 = Point restricting width <br> 2 = Point restricting height and width <br> 3 = Section restricting width <br> 4 = Section restricting height and width <br> Dimension(s) restricted by the narrower point or section. |
|NRW_WTH1 | In feet. Effective width of the alley at the narrower point or the start of a narrower section.  | 
 | NRW_HGT | In feet. If NRW_DIM  = “Point restricting height and width” or NRW_DIM  = “Section restricting height and width”,   Effective height of the alley at the narrower point or section.  | 
 | NRW_WTH2 | In feet.  If NRW_DIM  = “Section restricting width” or NRW_DIM  = “Section restricting height and width”,  Effective width of the alley at the end of the narrower section. | 
 | NRW_X2  | In feet. If NRW_DIM  = “Section restricting width” or NRW_DIM  = “Section restricting height and width”,  Distance from the reference end point to end of the narrower section.  | 


