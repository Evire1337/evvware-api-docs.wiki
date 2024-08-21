## There are exists callbacks:

- `pre_create_move` -> before prediction
- `create_move` -> after prediction

- `pre_frame_stage_notify` -> before original call
- `frame_stage_notify` -> before original call

- `game_event_listener` -> events: `player_say`, `player_spawn`, `round_start`, `player_death`, `player_hurt`, `bullet_impact`

- `menu_render` -> 7th tab in menu aka `special tab` for lua elements

- `paint_traverse` -> after original call & after esp

