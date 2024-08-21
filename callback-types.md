## There are exists callbacks:

- `pre_create_move` -> before prediction
- `create_move` -> after prediction

- `pre_frame_stage_notify` -> before original call
- `frame_stage_notify` -> before original call

- `game_event_listener` -> events: `player_say`, `player_spawn`, `round_start`, `player_death`, `player_hurt`, `bullet_impact`

- `menu_render` -> 7th tab in menu aka `special tab` for lua elements

- `paint_traverse` -> after original call & after esp

## Function arguments

- `pre_create_move` & `create_move` -> usercmd ( example: local function on_function(cmd) )

- `pre_frame_stage_notify` & `frame_stage_notify` -> client_frame_stage ( example: local function on_function(stage) )

- `game_event_listener` -> game_event ( example: local function on_function(event) )

- `menu_render` -> nothing ( example: local function on_function() )

- `paint_traverse` -> nothing ( example: local function on_function() )

