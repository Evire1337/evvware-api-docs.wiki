`print(string message)` -> game console print

`print(string message, color col)` -> game console color print

`add_notify(string message, bool console_message, bool anims, color col, float survival_time)` -> notification

`register_callback(string event, function)`

`get_send_packet()` -> returns bool

`set_send_packet(bool packet)` -> possible to change bSendPacket

`get_current_version()` -> returns string

`get_hitbox_box(cs_player player, int id)` -> returns vector3, vector3 | returns HitboxBoxMinSize (vector3), HitboxBoxMaxSize (vector3)

`get_hitbox_position(cs_player player, int id)` -> returns vector3