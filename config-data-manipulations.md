## Aimbot
- `"aimbot.active"` -> bool
- `"aimbot.autofire"` -> bool
- `"aimbot.autostop"` -> bool
- `"aimbot.autocrouch"` -> bool
- `"aimbot.autoreload"` -> bool
- `"aimbot.silent"` -> bool
- `"aimbot.scale_modifier"` -> bool
- `"aimbot.perfect_silent"` -> bool
- `"aimbot.auto_wall"` -> bool
- `"aimbot.min_damage_at_key"` -> bool
- `"aimbot.body_aim_at_key"` -> bool
- `"aimbot.ping_fix"` -> bool
- `"aimbot.perfect_accuracy"` -> bool
- `"aimbot.dont_shot_in_air"` -> bool

- `"aimbot.selected_type"` -> int
- `"aimbot.target_selection"` -> int
- `"aimbot.min_damage"` -> int
- `"aimbot.aim_target"` -> int
- `"aimbot.head_point_scale"` -> int


## Antiaim
- `"antiaim.active"` -> bool
- `"antiaim.target_active"` -> bool
- `"antiaim.conditions_active"` -> bool
- `"antiaim.manuals"` -> bool

- `"antiaim.target"` -> int
- `"antiaim.target_selection"` -> int


## Misc
- `"misc.fakeduck"` -> bool
- `"misc.roundsay"` -> bool
- `"misc.killsay"` -> bool
- `"misc.ping_spike"` -> bool
- `"misc.fakelag_disable_on_shot"` -> bool
- `"misc.grenade_silent"` -> bool
- `"misc.auto_knife"` -> bool
- `"misc.hitsound"` -> bool
- `"misc.double_tap"` -> bool
- `"misc.auto_buy_bot"` -> bool
- `"misc.notifications"` -> bool
- `"misc.console_logs"` -> bool

- `"misc.fakelag_type"` -> int
- `"misc.choke_packets"` -> int
- `"misc.fakeduck_delay"` -> int
- `"misc.ping_spike_value"` -> int
- `"misc.hitsound_list"` -> int
- `"misc.auto_buy_bot_primary_weapon"` -> int
- `"misc.auto_buy_bot_secondary_weapon"` -> int

- `"misc.thirdperson_distance"` -> float


## Esp
"esp.crosshair" -> bool
"esp.crosshair_outline" -> bool
"esp.drop_weapons_name" -> bool
"esp.drop_weapons_box" -> bool
"esp.watermark" -> bool
"esp.viewmodel_enabled" -> bool
"esp.screen_fov" -> bool
"esp.aspect_ratio" -> bool
"esp.bullet_tracer" -> bool
"esp.bullet_impacts" -> bool
"esp.world_color" -> bool
"esp.particle_emitter" -> bool
"esp.indicators" -> bool
"esp.bomb_timer" -> bool
"esp.fog_enable" -> bool
"esp.auto_knife_range" -> bool
"esp.draw_throwed_grenades" -> bool
"esp.grenade_trajectory" -> bool
"esp.static_legs" -> bool
"esp.draw_hitmarkers" -> bool
"esp.custom_skyboxes" -> bool

"esp.crosshair_type" -> int
"esp.viewmodel" -> int
"esp.viewmodel_fov" -> int
"esp.skybox_list" -> int
"esp.fog_distance" -> int
"esp.mouse_controller_position_x" -> int
"esp.mouse_controller_position_y" -> int

"esp.viewmodel_x" -> float
"esp.viewmodel_y" -> float
"esp.viewmodel_z" -> float
"esp.aspect_ratio_value" -> float



## Chams
"chams.hands" -> bool

"chams.chams_type" -> int


## Removals
"removals.no_recoil" -> bool
"removals.no_vis_recoil" -> bool
"removals.no_flash" -> bool
"removals.no_smoke" -> bool
"removals.no_scope" -> bool




## Colors
setup_item(&config_vars->colors.esp_crosshair, Color::White, XorStr("colors.esp_crosshair"));
setup_item(&config_vars->colors.esp_drop_weapons_box, Color::White, XorStr("colors.esp_drop_weapons_box"));
setup_item(&config_vars->colors.esp_drop_weapons_name, Color::White, XorStr("colors.esp_drop_weapons_name"));
setup_item(&config_vars->colors.esp_bullet_tracer, Color::White, XorStr("colors.esp_bullet_tracer"));
setup_item(&config_vars->colors.esp_bullet_impacts, Color::White, XorStr("colors.esp_bullet_impacts"));
setup_item(&config_vars->colors.esp_world_color, Color::White, XorStr("colors.esp_world_color"));
setup_item(&config_vars->colors.fog, Color::White, XorStr("colors.fog"));
setup_item(&config_vars->colors.auto_knife_range, Color::White, XorStr("colors.auto_knife_range"));
setup_item(&config_vars->colors.draw_throwed_grenades, Color::White, XorStr("colors.draw_throwed_grenades"));
setup_item(&config_vars->colors.grenade_trajectory, Color::White, XorStr("colors.grenade_trajectory"));
setup_item(&config_vars->colors.draw_hitmarkers, Color::White, XorStr("colors.draw_hitmarkers"));

for (auto i = 0; i < visuals_esp_targets_count; ++i) {
	setup_item(&config_vars->colors.esp_name[i], Color::White, std::to_string(i) + XorStr("colors.esp_name"));
	setup_item(&config_vars->colors.esp_box[i], Color::White, std::to_string(i) + XorStr("colors.esp_box"));
	setup_item(&config_vars->colors.esp_weapon_ammo[i], Color(85, 185, 255), std::to_string(i) + XorStr("colors.esp_weapon_ammo"));
	setup_item(&config_vars->colors.esp_weapon_name[i], Color::White, std::to_string(i) + XorStr("colors.esp_weapon_name"));
	setup_item(&config_vars->colors.esp_skeleton[i], Color::White, std::to_string(i) + XorStr("colors.esp_skeleton"));
	setup_item(&config_vars->colors.esp_money[i], Color(150, 255, 148), std::to_string(i) + XorStr("colors.esp_money"));
	setup_item(&config_vars->colors.esp_defusing[i], Color(111, 153, 219), std::to_string(i) + XorStr("colors.esp_defusing"));
	setup_item(&config_vars->colors.esp_bomb[i], Color(233, 135, 131), std::to_string(i) + XorStr("colors.esp_bomb"));
	setup_item(&config_vars->colors.healthbar_gradient_start[i], Color(0, 255, 0), std::to_string(i) + XorStr("colors.healthbar_gradient_start"));
	setup_item(&config_vars->colors.healthbar_gradient_end[i], Color(255, 0, 0), std::to_string(i) + XorStr("colors.healthbar_gradient_end"));
	setup_item(&config_vars->colors.healthbar_color[i], Color(0, 255, 0), std::to_string(i) + XorStr("colors.healthbar_color"));
}

for (auto i = 0; i < render_targets_count; ++i) {
	for (auto k = 0; k < render_targets_count; ++k) {
		setup_item(&config_vars->colors.chams[i][k], Color::White, std::to_string(i) + std::to_string(k) + XorStr("colors.chams"));
	}
}



## Binds
setup_item(&config_vars->binds.thirdperson, c_key_bind(toggle), XorStr("binds.thirdperson"));
setup_item(&config_vars->binds.min_damage, c_key_bind(toggle), XorStr("binds.min_damage"));
setup_item(&config_vars->binds.body_aim, c_key_bind(toggle), XorStr("binds.body_aim"));
setup_item(&config_vars->binds.fakeduck, c_key_bind(toggle), XorStr("binds.fakeduck"));
setup_item(&config_vars->binds.antiaim_flip, c_key_bind(toggle), XorStr("binds.antiaim_flip"));
setup_item(&config_vars->binds.ping_spike, c_key_bind(toggle), XorStr("binds.ping_spike"));
setup_item(&config_vars->binds.double_tap, c_key_bind(toggle), XorStr("binds.double_tap"));
setup_item(&config_vars->binds.manual_left, c_key_bind(toggle), XorStr("binds.manual_left"));
setup_item(&config_vars->binds.manual_right, c_key_bind(toggle), XorStr("binds.manual_right"));
setup_item(&config_vars->binds.manual_back, c_key_bind(toggle), XorStr("binds.manual_back"));