# [Change Log 08.03.2026]()

# [Пожалуйста посмотрите последний showcase.lua что бы разобраться как происходит текущий рендер луа элементов в меню](https://github.com/Evire1337/evvware-api-docs/blob/main/showcase.lua)

## ui_widget_frame : class
Functions
- `:add_checkbox_settings(string text, c_key_bind keybind, string keybind_name, function callback)` -> menu checkbox & settings, returns `ui_checkbox_settings` class

## ui_checkbox_settings : class
- `:jump()` -> settings jump

- `:text(string text)` -> settings text

- `:add_checkbox(string text, bool variable)` -> settings checkbox, returns `menu_widget` class

- `:add_slider_int(string text, int variable, int min, int max)` -> settings slider int, returns `menu_widget` class

- `:add_slider_float(string text, float variable, float min, float max)` -> settings slider float, returns `menu_widget` class

- `:add_dropdown(string text, int variable, string items)` -> settings dropdown, returns `menu_widget` class

- `:add_multi_dropdown(string text, luatable variable, string items, bool clear_last_element, bool only_one_element)` -> settings multi dropdown, returns `menu_widget` class

- `:add_color_picker(string text, color variable, bool alpha_edit)` -> settings color picker, returns `menu_widget` class

- `:add_keybind(string text, c_key_bind keybind, string keybind_name)` -> settings keybind, returns `menu_widget` class

## menu_widget : class
Functions
- `:set_pos(float x, float y) -> custom position for this element in the menu



# [Change Log 07.03.2026]()

# [Пожалуйста посмотрите последний showcase.lua что бы разобраться как происходит текущий рендер луа элементов в меню](https://github.com/Evire1337/evvware-api-docs/blob/main/showcase.lua)

# Callbacks
- `client.register_callback("menu_render")` is deprecated (no longer available)

# Interfaces

## Menu
- `.jump()` is deprecated (no longer available)

- `.space()` is deprecated (no longer available)

- `.same_line()` is deprecated (no longer available)

- `.add_text(string text)` is deprecated (no longer available)

- `.add_keybind(string text, c_key_bind keybind, string keybind_name)` is deprecated (no longer available)

- `.add_button(string text, vector2 size)` is deprecated (no longer available)

- `.add_color_picker(string text, color variable, bool alpha_edit)` is deprecated (no longer available)

- `.add_multi_dropdown(string text, luatable variable, bool clear_last_element, bool only_one_element)` is deprecated (no longer available)

- `.add_dropdown(string text, int variable, string items)` is deprecated (no longer available)

- `.add_slider_int(string text, int variable, int min, int max)` is deprecated (no longer available)

- `.add_slider_float(string text, float variable, float min, float max)` is deprecated (no longer available)

- `.add_checkbox(string text, bool variable)` is deprecated (no longer available)

## Engine
- `.get_game_directory()` -> returns game directory


## `create_ui_manager()` -> returns `ui_manager` class (1 per lua)

# Classes
## ui_manager : class
Functions
- `:add_frame()` -> returns `ui_widget_frame` class

## ui_widget_frame : class
Functions
- `:show()` -> set up visibility to true to this frame (for all elements in this frame)

- `:hide()` -> set up visibility  to false to this frame (for all elements in this frame)

- `:jump()` -> menu jump

- `:space()` -> menu space

- `:same_line()` -> menu same line

- `:text(string text)` -> menu text

- `:button(string text, vector2 size, function callback)` -> menu button, returns `menu_widget` class

- `:add_checkbox(string text, bool variable, function callback)` -> menu checkbox, returns `menu_widget` class

- `:add_slider_int(string text, int variable, int min, int max, function callback)` -> menu slider int, returns `menu_widget` class

- `:add_slider_float(string text, float variable, float min, float max, function callback)` -> menu slider float, returns `menu_widget` class

- `:add_dropdown(string text, int variable, string items, function callback)` -> menu dropdown, returns `menu_widget` class

- `:add_multi_dropdown(string text, luatable variable, string items, bool clear_last_element, bool only_one_element, function callback)` -> menu multi dropdown, returns `menu_widget` class

- `:add_color_picker(string text, color variable, bool alpha_edit)` -> menu color picker, returns `menu_widget` class

- `:add_keybind(string text, c_key_bind keybind, string keybind_name, function callback)` -> menu keybind, returns `menu_widget` class

## menu_widget : class
Functions
- `:visible(bool visible)` -> set up visibility for this menu widget

- `:get_bool()` -> returns bool

- `:get_int()` -> returns int

- `:get_float()` -> returns float

- `:get_color()` -> returns `color` class

- `:get_keybind()` -> returns `c_key_bind` class

- `:get_vector_int()` -> returns luatable



# [Change Log 25.11.2024]()

# Classes
## game_trace : structure
Initialization
- `.new()`

## game_ray : structure
Initialization
- `.new()`

#

# [Change Log 21.11.2024]()

# Interfaces

## Engine
- `.trace_ray(game_ray ray, int mask, trace_filter_default trace, game_trace trace)`

# Classes
## game_trace : structure
Values
- `.all_solid` -> returns bool
- `.start_solid` -> returns bool

- `.fraction` -> returns float

- `.hitgroup` -> returns int
- `.hitbox` -> returns int

- `.start_position` -> returns vector3
- `.end_position` -> returns vector3
- `.entity` -> returns base_entity ( if you want to know what player it is, add a check `trace.entity and trace.entity:is_player()` )

## game_ray : structure
Functions
- `:init(vector3 start_position, vector3 end_position)`

## trace_filter_default : class
Initialization
- `.new(base_entity entity)`

#

# [Change Log 18.11.2024]()

# Interfaces

## Menu
- `.is_open()` -> returns bool

## Engine
- `.get_cursor_pos()` -> returns vector2
- `.is_hold_lmb()` -> returns bool | if you hold down the left mouse button

# Classes
## base_entity : class
Functions
- `:is_dormant()` -> returns bool

## cs_player : class
Functions
- `:is_dormant()` -> returns bool

## weapon_base_gun : class
Functions
- `:is_dormant()` -> returns bool

#

# [Change log 05.11.2024]()

# Interfaces

## Client
- `add_esp_flag(esp_flag esp_flag_data)` -> add in esp flags your own flag

## Config
- `get_bool`, `get_int`, `get_float`, `get_color` -> removed, replaced with  `get_value`

- `set_bool`, `set_int`, `set_float`, `set_color` -> removed, replaced with `set_value`


# Classes
## menu_settings : class
Initialization
- `.new()`

Functions
- `:add_checkbox_settings(string name, bool variable)` -> creates preparation
- `:add_data(string name, DATA varaible)` -> returns DATA
- `:create()` -> create an checkbox with the settings

## esp_flag : structure
Initialization
- `.new(bool only_enemies, esp_flag_position position, string text, color col)`

## esp_flag_position : enum int
Values
- `top`
- `left`
- `right`
- `bottom`

# ⚠️ Some Info ⚠️
#### `DATA` means it only supports a specific `data variables`. In this case it means: `checkbox`, `slider_int`, `slider_float`, `color_picker`

#

# [Change Log 10.10.2024]()

# New Information

## [Keybind Key Symbols](https://github.com/Evire1337/evvware-api-docs/wiki/Keybind-Key-Symbols)

#

# [Change Log 09.10.2024]()

# Interfaces

## Menu
- `add_keybind(string text, c_key_bind keybind, string keybind_name)` -> added 3rd parameter

#

# [Change Log 09.04.2024]()

# Interfaces

## Engine
- `.is_thirdperson()` -> new | returns bool

## Render
- `.world2screen(vector3 in, vector2 out)` -> removed 2nd parameter, if `world2screen` is false then your returned value will be with vectors -1, -1

## Menu
- `add_keybind(string text, c_key_bind keybind)` -> returns c_key_bind class

#

# Classes
## c_key_bind : class
Initialization
- `.new(int key_index, key_bind_mode key_mode)`

Values
- `.key` -> returns key index
- `.mode` -> returns key mode
- `.toggle` -> returns key toggle

#

## key_bind_mode : enum
Values
- `.hold`
- `.toggle`
- `.always`

#
#


# [Change Log 09.14.2024]()

# Interfaces

## Client
- `.get_current_version()` -> new | returns string

#
#

# [Change Log 09.05.2024]()

# Interfaces

## Render
- `.polygon(int count, vertex_table vertexs, color col)` -> new
- `.triangle(vector2 first, vector2 second, vector2 third, color col)` -> new
- `.gradient_rect_vertical(vector2 pos, vector2 size, color first, color second)` -> new
- `.gradient_rect_horizontal(vector2 pos, vector2 size, color first, color second)` -> new

#

# Classes
## vertex : structure
Initialization
- `.new(vector2 start, vector2 end)`

#

# ⚠️ Some Info ⚠️
- `vertex_table` means in lua table for example:

- `1st example:`

`local vertex1 = vertex.new(vector2.new(0, 0), vector2.new(0, 0))`

`local vertex2 = vertex.new(vector2.new(100, 100), vector2.new(100, 100))`

`local t = { vertex1, vertex2 }` -> its [lua table](), but with vertexes, so its [vertex_table]()

- `2nd example:`

`local t = { vertex.new(vector2.new(0, 0), vector2.new(0, 0)), vertex.new(vector2.new(100, 100), vector2.new(100, 100)) }` -> its [lua table](), but with vertexes, so its [vertex_table]()

#
#

# [Change Log 08.30.2024]()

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