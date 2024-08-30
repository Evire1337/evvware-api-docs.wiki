# [Temporary 08.30.2024]()

# Interfaces

## Render
- `create_font` -> now returns [font_structure]() struct

#

# Classes
## font_structure : structure
Values
- `.font` -> returns font_class class

Functions
- `:set_size(int new_size)` -> returns bool | Possible to change [font_structure]() size
- `:set_weight(int new_size)` -> returns bool | Possible to change [font_structure]() weight
- `:set_height(int new_size)` -> returns bool | Possible to change [font_structure]() height

#

# Callback Types
- [create_move](https://github.com/Evire1337/evvware-api-docs/wiki/callback-types) -> fixed issues with receiving fakelag


#
#

# [Change Log 08.24.2024]()

# Config Data Manipulations
- `removals.scope_render` -> int

#
#

# [Change Log 08.24.2024]()

# Interfaces

## Menu
- `add_multi_dropdown(string text, luatable variable, bool clear_last_element, bool only_one_element)` -> returns luatable

## Engine
- `get_local_player_index()` -> returns int | local player index
- `get_latency()` -> now works, returns float

#
#

# [Change Log 08.23.2024]()

# Classes
## base_entity : class
Functions
- `get_prop(string table, string prop)` -> returns netvar_array class

## cs_player : class
Functions
- `get_prop(string table, string prop)` -> returns netvar_array class
- `shots_fired()` -> returns int
- `is_scoped()` -> returns bool

## weapon_base_gun : class
Functions
- `get_prop(string table, string prop)` -> returns netvar_array class

## netvar_array : class
Functions
- `get_int_index(int index)` -> returns int
- `get_float_index(int index)` -> returns float
- `set_int_index(int index, int value)`
- `set_float_index(int index, float value)`

#

# Interfaces

## Menu
- `add_color_picker(string text, color variable, bool alpha_edit)` -> returns color class

#

# Callback Types
## [on_antiaim](https://github.com/Evire1337/evvware-api-docs/wiki/callback-types)