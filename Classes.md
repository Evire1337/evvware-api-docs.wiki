## color : class
Initialization
- `.new(int r, int g, int b, int a)`

Values
- `.r` -> returns int
- `.g` -> returns int
- `.b` -> returns int
- `.a` -> returns int

## usercmd : class
Values
- `.command_number` -> returns int
- `.tickcount` -> returns int
- `.viewangles` -> returns vector3
- `.forwardmove` -> returns float
- `.sidemove` -> returns float
- `.upmove` -> returns float
- `.buttons` -> returns int
- `.impulse` -> returns int
- `.weaponselect` -> returns int
- `.weaponsubtype` -> returns int
- `.random_seed` -> returns int
- `.mousedx` -> returns int
- `.mousedy` -> returns int
- `.hasbeenpredicted` -> returns bool


## player_info : structure
Values
- `.name` -> returns char | use tostring() to get string
- `.userid` -> returns int
- `.guid` -> returns char | use tostring() to get string
- `.friend_id` -> returns int
- `.friends_id` -> returns int
- `.friends_name` -> returns char | use tostring() to get string
- `.fake_player` -> returns bool
- `.is_hltv` -> returns bool

## game_event : class
Functions
- `:get_name()` -> returns char* | use tostring() to get string
- `:get_int(string key_value)` -> returns int
- `:get_float(string key_value)` -> returns float
- `:get_bool(string key_value)` -> returns bool
- `:get_string(string key_value)` -> returns char* | use tostring() to get string

## con_var : class
Functions
- `:get_string()` -> returns char* | use tostring() to get string
- `:get_int()` -> returns int
- `:get_float()` -> returns float
- `:set_string(string value)`
- `:set_int(int value)`
- `:set_float(float value)`

## client_class : structure
Values
- `.class_id` -> returns int
- `.name` -> returns char* | use tostring() to get string

## vector3 : class
Initialization
- `.new(float x, float y, float z)`

Values
- `.x` -> returns float
- `.y` -> returns float
- `.z` -> returns float

Functions
- `:length()` -> returns float
- `:length_2d()` -> returns float
- `:length_sqr()` -> returns float
- `:normalize()` -> returns float
- `:distance(vector3 value)` -> returns float
- `:distance_sqr(vector3 value)` -> returns float
- `:dot(vector3 value)` -> returns float
- `:is_zero()` -> returns bool

## vector2 : class
Initialization
- `.new(float x, float y)`

Values
- `.x` -> returns float
- `.y` -> returns float

Functions
- `:length()` -> returns float
- `:length_sqr()` -> returns float
- `:distance(vector3 value)` -> returns float
- `:distance_sqr(vector3 value)` -> returns float
- `:dot(vector3 value)` -> returns float
- `:is_zero()` -> returns bool

## base_entity : class
Functions
- `:origin()` -> returns vector3
- `:get_index()` -> returns int
- `:get_client_class()` -> returns client_class
- `:is_player()` -> returns bool
- `:team()` -> returns int
- `:mins()` -> returns vector3
- `:maxs()` -> returns vector3
- `:get_netvar_int(string table, string prop)` -> returns int
- `:get_netvar_float(string table, string prop)` -> returns float
- `:get_netvar_bool(string table, string prop)` -> returns bool
- `:get_netvar_vector(string table, string prop)` -> returns vector3
- `:set_netvar_int(string table, string prop, int value)`
- `:set_netvar_float(string table, string prop, float value)`
- `:set_netvar_bool(string table, string prop, bool value)`
- `:set_netvar_vector(string table, string prop, vector3 value)`
- `get_prop(string table, string prop)` -> returns netvar_array class

## cs_player : class
Functions
- `:origin()` -> returns vector3
- `:velocity()` -> returns vector3
- `:eye_position()` -> returns vector3
- `:eye_angles()` -> returns vector3
- `:get_index()` -> returns int
- `:get_client_class()` -> returns client_class
- `:get_active_weapon()` -> returns weapon_base_gun
- `:next_attack()` -> returns float
- `:is_player()` -> returns bool
- `:is_alive()` -> returns bool
- `:get_health()` -> returns int
- `:get_armor()` -> returns int
- `:team()` -> returns int
- `:mins()` -> returns vector3
- `:maxs()` -> returns vector3
- `:flags()` -> returns int
- `:has_c4()` -> returns bool
- `:life_state()` -> returns int
- `:get_punch_angle()` -> returns vector3
- `shots_fired()` -> returns int
- `is_scoped()` -> returns bool
- `:get_netvar_int(string table, string prop)` -> returns int
- `:get_netvar_float(string table, string prop)` -> returns float
- `:get_netvar_bool(string table, string prop)` -> returns bool
- `:get_netvar_vector(string table, string prop)` -> returns vector3
- `:set_netvar_int(string table, string prop, int value)`
- `:set_netvar_float(string table, string prop, float value)`
- `:set_netvar_bool(string table, string prop, bool value)`
- `:set_netvar_vector(string table, string prop, vector3 value)`
- `get_prop(string table, string prop)` -> returns netvar_array class

## weapon_base_gun : class
Functions
- `:origin()` -> returns vector3
- `:ammo()` -> returns int
- `:next_primary_attack()` -> returns float
- `:is_grenade()` -> returns bool
- `:is_pin_pulled()` -> returns bool
- `:is_melee()` -> returns bool
- `:can_fire()` -> returns bool
- `:get_index()` -> returns int
- `:get_client_class()` -> returns client_class
- `:get_weapon_id()` -> returns int
- `:get_throw_time()` -> returns float
- `:get_netvar_int(string table, string prop)` -> returns int
- `:get_netvar_float(string table, string prop)` -> returns int
- `:get_netvar_bool(string table, string prop)` -> returns int
- `:get_netvar_vector(string table, string prop)` -> returns vector3
- `:set_netvar_int(string table, string prop, int value)`
- `:set_netvar_float(string table, string prop, float value)`
- `:set_netvar_bool(string table, string prop, bool value)`
- `:set_netvar_vector(string table, string prop, vector3 value)`
- `get_prop(string table, string prop)` -> returns netvar_array class

## rect : structure
Values
- `.left` -> returns int
- `.top` -> returns int
- `.right` -> returns int
- `.bottom` -> returns int

## client_frame_stage : enum
Values
- `.FRAME_UNDEFINED`
- `.FRAME_START`
- `.FRAME_NET_UPDATE_START`
- `.FRAME_NET_UPDATE_POSTDATAUPDATE_START`
- `.FRAME_NET_UPDATE_POSTDATAUPDATE_END`
- `.FRAME_NET_UPDATE_END`
- `.FRAME_RENDER_START`
- `.FRAME_RENDER_END`

## netvar_array : class
Functions:
- `get_int_index(int index)` -> returns int
- `get_float_index(int index)` -> returns float
- `set_int_index(int index, int value)`
- `set_float_index(int index, float value)`

## vertex : structure
Initialization
- `.new(vector2 start, vector2 end)`

## trace_filter_custom : class
Initialization
- `.new(function(entity, mask)`

- `end)`