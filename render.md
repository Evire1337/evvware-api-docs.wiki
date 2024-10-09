`text(font_class font, int centerx, bool centery, bool outline, int x, int y, color col, string text )`

`filled_rect(int x0, int y0, int x1, int y1, color col)`

`outlined_rect(int x0, int y0, int x1, int y1, color col)`

`circle(int x0, int y0, int x1, int y1, color col)`

`line(int x0, int y0, int x1, int y1, color col)`

`create_font(std::string name, int tall, int weight, int blur, int scanlines, int flags)` -> returns font_class

`get_bbox(base_entity entity)` -> returns rect structure

`get_player_bbox(cs_player player)` -> returns rect structure

`get_text_size(font_class font, string text)` -> returns vector2

`world2screen(vector3 in)` -> returns vector2, if `world2screen` is false then your returned value will be with vectors -1, -1

`polygon(int count, vertex_table vertexs, color col)`

`triangle(vector2 first, vector2 second, vector2 third, color col)`

`gradient_rect_vertical(vector2 pos, vector2 size, color first, color second)`

`gradient_rect_horizontal(vector2 pos, vector2 size, color first, color second)`

