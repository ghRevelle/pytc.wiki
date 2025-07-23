# Properties
- planes = []
- max_slots = 10
- id_to_callsign = [''] * max_slots
- callsign_to_id = {}

# Methods  
### add_plane(init_state: *dict*):
- adds a new plane to the planes array
- calls *get_id()*

### get_id(callsign: *str*):
- returns *int* ID to correspond to callsign
- raises *RunTimeError* if no slots are available

### delete_plane(id: *int*):
- removes plane from planes array by ID
- raises *ValueError* if ID is invalid

### delete_plane_by_callsign(callsign: *str*):
- removes plane from planes array by callsign
- raises *ValueError* if callsign does not exist

### get_callsign(slot_id: *int*):
- returns *str* callsign corresponding to ID

### show_ids():
- returns *array* id_to_callsign