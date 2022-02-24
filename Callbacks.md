The callbacks are as follow:

`on_paint`

`createmove` (before prediction)

`pred_createmove` (post prediction)

`on_event`

`frame_stage`

`menu_items`

`on_event`

How to use a callback in your lua script:

`cheat.register_callback("createmove", functionName)`