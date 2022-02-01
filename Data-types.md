# frame_stage
Type: enumeration

Possibe Values:
* `FRAME_UNDEFINED`
* `FRAME_START`
* `FRAME_NET_UPDATE_START`
* `FRAME_NET_UPDATE_POSTDATAUPDATE_START`
* `FRAME_NET_UPDATE_POSTDATAUPDATE_END`
* `FRAME_NET_UPDATE_END`
* `FRAME_RENDER_START`
* `FRAME_RENDER_END`

# color
Type: color structure
* `.new{int r, int g, int b, int a}`

Getters

* `:r` 
* `:g`
* `:b`
* `:a`

Setters

* `:setred()`
* `:setgreen()`
* `:setblue()`
* `:setalpha()`

# vec3
Type: 3 point vector structure 
* `.new{float x, float y, float z}`

Fields

* `.x` 
* `.y`
* `.z`

Functions

* `:length()`
* `:length2d()`
* `:length_sqr()`
* `:clamp()`
* `:normalize()`
* `:distance(vec3 otherVec)`
* `:to_angle()`

# vec2
Type: 2 point vector structure 
* `.new{float x, float y}`

Fields

* `.x` 
* `.y`

Functions

* `:length()`

# usercmd
Type: user command

Fields

* `.cmd_number` 
* `.tick_count`
* `.tick_count`
* `.tick_count`
* `.tick_count`



