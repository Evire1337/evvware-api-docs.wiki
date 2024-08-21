## color : class
Initialization
- `.new(int r, int g, int b, int a)`

Values
- `.r`
- `.g`
- `.b`
- `.a`

## usercmd : class
Values
- `.command_number`
- `.tickcount`
- `.viewangles`
- `.forwardmove`
- `.sidemove`
- `.upmove`
- `.buttons`
- `.impulse`
- `.weaponselect`
- `.weaponsubtype`
- `.random_seed`
- `.mousedx`
- `.mousedy`
- `.hasbeenpredicted`


## player_info : structure
Values
- `.name`
- `.userid`
- `.guid`
- `.friend_id`
- `.friends_id`
- `.friends_name`
- `.fake_player`
- `.is_hltv`

## game_event : class
Functions
- `.get_name()`
- `.get_int(string key_value)`
- `.get_float(string key_value)`
- `.get_bool(string key_value)`
- `.get_string(string key_value)`

## con_var : class
Functions
- `.get_string()`
- `.get_int()`
- `.get_float()`
- `.set_string(string value)`
- `.set_int(int value)`
- `.set_float(float value)`

## client_class : structure
## vector3 : class
## vector2 : class
## base_entity : class
## cs_player : class
## weapon_base_gun : class
## client_frame_stage : enum