## There are exists callbacks:

- `pre_create_move` -> before prediction
- `create_move` -> after prediction

- `pre_frame_stage_notify` -> before original call
- `frame_stage_notify` -> before original call

- `game_event_listener` -> events: `player_say`, `player_spawn`, `round_start`, `player_death`, `player_hurt`, `bullet_impact`

- `menu_render` -> 7th tab in menu aka `special tab` for lua elements

- `paint_traverse` -> after original call & after esp

- `on_antiaim` -> after all checks

## Function arguments

- `pre_create_move` & `create_move` -> [usercmd](https://github.com/Evire1337/evvware-api-docs/wiki/Classes#usercmd--class) ( example: local function on_function(cmd) )

- `pre_frame_stage_notify` & `frame_stage_notify` -> [client_frame_stage](https://github.com/Evire1337/evvware-api-docs/wiki/Classes#client_frame_stage--enum) ( example: local function on_function(stage) )

- `game_event_listener` -> [game_event](https://github.com/Evire1337/evvware-api-docs/wiki/Classes#game_event--class) ( example: local function on_function(event) )

- `menu_render` -> nothing ( example: local function on_function() )

- `paint_traverse` -> nothing ( example: local function on_function() )

- `on_antiaim` -> [usercmd](https://github.com/Evire1337/evvware-api-docs/wiki/Classes#usercmd--class) ( example: local function on_function(cmd) )

