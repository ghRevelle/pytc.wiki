# Properties
- base_tps
- airport
- plane_manager
- pg_display
- command_queue = []
- current_tick = 0

# Methods  

### pass_airport_to_pm(airport: *Airport*):
- calls *PlaneManager.set_airport()*

### get_tps():
- returns *int* ticks per second

### add_plane_to_manager(plane: *Plane*):
- calls *PlaneManager.add_plane()*

### delete_plane_from_manager(id = *None*, callsign = *None*):
- calls either *PlaneManager.delete_plane()* or *PlaneManager.delete_plane_by_callsign()*

### add_command(command: *Command*):
- appends command to self.command_queue

### add_command_by_callsign(callsign: *str*, command_type: *CommandType*, last_update: *int*, argument: *OPTIONAL int*):
- calls *add_command()*

### run(ticks = 500):
- runs the simulator for a number of ticks

### tick():
- advances simulator by a tick

### ⚠️compute_reward(): UNDER CONSTRUCTION
- computes reward