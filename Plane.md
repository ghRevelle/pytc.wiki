# Properties
- callsign
- lat
- lon
- alt
- hdg
- gspd
- v_z
- state
- thistick (bool array representing if the plane has landed, taken off, or crashed)
- id
- traj
- next_pt
- model
- model info...

# Methods  
### get_state():  
- returns *dictionary* containing callsign, lat, lon, alt, hdg, gspd, v_z, traj  

### ⚠️Redundant? get_traj(): 
- returns *array* of the plane's upcoming trajectory  

### get_traj_line():  
- returns *shapely.geometry.LineString* of trajectory line  

### ⚠️Redundant? set_traj(): 
- sets trajectory of plane

### get_turn_radius():
- returns *float* turn radius

### find_turn_initiation_time(target_line: *shapely.geometry.LineString*, current_tick: *int = 0*):
- returns *int* tick at which turn should initiate

### _calculate_velocity():
- calculates the next point; changes self.next_pt

### _turn(current_hdg: *int*, desired_hdg: *int*):
- turns the plane to a new heading

### _calculate_tod(current_alt: *float*):
- returns *float* distance at which descent begins 

### _calculate_rod(current_speed: *float*):
- returns *float* rate of descent

### _calculate_target_acc_descend(current_speed: *float*, current_alt: *float*):
- returns *float* target acceleration for descent
- calls *_calculate_tod()*

### ❌DEPRECATED _apply_turn_rate_penalty(speed: *float*, turn_rate: *float*, stall_speed: *float*):
- returns *float* new slower speed due to planes slowing down during turning

### ❌DEPRECATED _apply_descent_boost(speed: *float*, v_speed: *float*, max_speed: *float*):
- returns *float* speed boost due to planes descending

### @staticmethod  
### proportional_change(current: *float*, target: *float*, min_value: *float*, max_value: *float*, max_change: *float*):
- returns *float* for a plane's new speed

### tick(tick: *int*):
- calls *CommandProcessor.process_command()* to process commands
- calls *_update_position()*
- calls *_update_trajectory()*

### _update_position():
- updates position
- calls ❌ *_apply_descent_boost()*
- calls *_calculate_velocity()*

### _update_trajectory():
- updates trajectory