# Useful functions  

### lerp(amt, low, high (ALL *float*)):
- returns *float* linear interpolated value between two points

### get_turn_rate(bank_angle, gspd (ALL *float*)):
- returns *float* turn rate in *degrees/second*

### calculate_craft_distance(lat1, lon1, lat2, lon2, alt1, alt2 (ALL *float*)): 
- returns *float* 3D distance between two craft

### calculate_intersection(line1, line2 (ALL *shapely.geometry.LineString*)):
- returns *tuple* coordinates of an intersection between two lines
- raises *ValueError* if no intersection is found

### get_meters_per_degree_lat():
- returns 111320.0 (*float*)

### get_meters_per_degree_lon(lat: *float*):
- returns *float* conversion factor for meters per degree longitude, based on latitude

### meters_to_degrees(heading: *int*, meters: *float*):
- returns *float* distance in *degrees*

### degrees_to_meters(heading: *int*, degrees: *float*):
- returns *float* distance in *meters*

### degrees_to_nautical_miles(heading: *int*, degrees: *float*):
- returns *float* distance in *nautical miles*

### mps_to_knots(mps: *float*):
- returns *float* speed in *knots*

### knots_to_mps(knots: *float*):
- returns *float* speed in *meters per second*

### calculate_bearing(start_point, end_point (ALL *tuple*)):
- returns *int* heading formed by line in *degrees*

### point_to_line_distance(point, line_start, line_end (ALL *tuple*)):
- returns *float* distance if the line formed by the line segment is extended infinitely, and the point's closest distance is calculated

### heading_angle_to_unit_vector(angle: *float*):
- returns *numpy.array* unit vector components

### latlon_to_meters(lat: *float*, lon: *float*, origin_lat: *float = 32.7329*, origin_lon: *float = -117.1897*):
- returns *tuple* coordinates in *meters*

### meters_to_latlon(x_meters: *float*, y_meters: *float*, origin_lat: *float = 32.7329*, origin_lon: *float = -117.1897*):
- returns *tuple* latitude and longitude points in *degrees*

### extend_line(line: *shapely.geometry.LineString*, distance: *float*):
- returns *shapely.geometry.LineString* of the given line extended by given distance in both directions