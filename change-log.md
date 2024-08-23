# Change Log 08.23.2024

# Classes
## base_entity : class
Functions:
- `get_prop(string table, string prop)` -> returns netvar_array class

## cs_player : class
Functions:
- `get_prop(string table, string prop)` -> returns netvar_array class
- `shots_fired()` -> returns int
- `is_scoped()` -> returns bool

## weapon_base_gun : class
Functions:
- `get_prop(string table, string prop)` -> returns netvar_array class

## netvar_array : class
Functions:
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