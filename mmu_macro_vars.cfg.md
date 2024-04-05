### mmu_macro_vars.cfg  
This is where you'll likely spend most of your time tuning the MMU. The bulk of what the MMU does is controlled here. So, grab a cup of coffee, get ready, and let's dive in!

---
#### save_variables
`filename: /home/pi/printer_data/config/mmu/mmu_vars.cfg`
This is where Happy Hare saves all the variables and status information (remember, it's a state machine) for the operation of the MMU. You'll likely keep the default unless you have a super modified klipper install, in which case you probably have that all figured out anyway.

---

#### _MMU_SOFTWARE_VARS
This section controls the behavior of the start up and finalization of a print through Happy Hare. In [this document](https://github.com/moggieuk/Happy-Hare/blob/main/doc/slicer_setup.md), the operation and setup of the proper macro calls are explained in great detail. Since setting up the slicer is outside the scope of this document, be sure to read up there and get a good understanding of things before you edit this section.

`variable_user_pre_initialize_extension`  this tells Happy Hare what to use for your homing routine. Typically `G28`.

`variable_octoprint_compat`  allows Happy Hare to communicate via the Octoprint mechanism. Usually `True`.

`variable_home_mmu` tells Happy Hare if you want to include a homing move at the beginning of your print. Most likely `True` unless you call a homing move in your `START_PRINT` macro, in which case, set it to `False` to avoid unnecessary homing moves.
 
`variable_check_gates`  when set to `True` tells Happy Hare to check each gate used in the print for filament. This is helpful to make sure everything is ready. If you're certain you can print and you've loaded everything correctly, you can save a few seconds at the beginning of the print by turning it off. However, it's not a huge time savings and probably better to just leave on. Plus, it's pretty cool to watch. Usually `True`.

`variable_load_initial_tool`  set to `True` will automatically load the first tool in the print before the print starts. If your Slicer doesn't explicitly call the first tool, it will error if set to `False` because the tool isn't loaded. If the first tool is already loaded, then it just happily skips the load sequence. So, there's no drawback to leaving it on. Usually `True`.

`variable_eject_tool` tells Happy Hare whether or not to eject the filament back to the buffer at the end of the print. If set to `False` the filament will remain loaded. This one is up to your preference. Usually `True`.

`variable_reset_ttg` tells Happy Hare whether to reset the tool to gate map at the end of the print. Typically, the tool to gate map is not changed unless you switch filament colors or change the endless spool settings. Leaving this one `False` will save you from having to redo the tool to gate map on every print.  See [MMU_GATE_MAP](variable_user_pre_initialize_extension) for explaination on how to map the gates. Usually `False`.

`variable_dump_stats`  Tells Happy hare to display a popup on KlipperScreen and output in the console of the stats at the end of the print. It will look something like this:
```
MMU Statistics:  
+-----------+-----------------------+-----------------------+----------+  
| 586(1) | unloading | loading | complete |  
| swaps | pre | - | post | pre | - | post | swap |  
+-----------+------+---------+------+------+---------+------+----------+  
| total | 24.2 | 3:19:37 | 0.03 | 10.6 | 2:20:23 | 12.2 | 42:26 |  
| └ avg | 0.04 | 20.4 | 0.00 | 0.02 | 14.4 | 0.02 | 4.34 |  
| this job | 0.00 | 23.8 | 0.00 | 0.12 | 11.2 | 0.13 | 13.2 |  
| └ avg | 0.00 | 23.8 | 0.00 | 0.12 | 11.2 | 0.13 | 13.2 |  
| last | 0.00 | 23.8 | 0.00 | - | - | - | - |  
+-----------+------+---------+------+------+---------+------+----------+  
  
15:13:10 spent paused over 30 pauses (All time)  
0.00 spent paused over 0 pauses (This job)  
Number of swaps since last incident: 11 (Record: 21)  
  
Gate Statistics:  
#0: 99.0%, #1: 93.2%, #2: 100%, #3: 100%, #4: 99.8%, #5: 99.4%, #6: 100%, #7: 98.0%
```

That last part, `Record: 21` is good for bragging rights on Discord. Beware though, at the time of this writing, people are saying 1100+ swaps without issue! Amazing!

For more detailed info [see this document.](https://github.com/moggieuk/Happy-Hare/blob/main/doc/stats.md)
Usually `True`.

---
#### _MMU_STATE_VARS
This section allows you to extend the functionality of Happy Hare with custom commands made after an action is performed, the state of the MMU has changed, or the gate map has changed. A good explaination of what all this means is [here.](https://github.com/moggieuk/Happy-Hare/blob/main/doc/macro_customization.md)

`variable_user_action_changed_extension` runs a command or macro after Happy Hare executes an action.

`variable_user_print_state_changed_extension ` runs a command or macro after Happy Hare canges the MMU state.

`variable_user_gate_map_changed_extension` runs a command or macro after the gate status is changed.

As an example, if you have the [Klipper LED Effect module](https://github.com/julianschill/klipper-led_effect) installed and a custom status created that flashes all the LEDs in the printer three times, you could make the printer flash the lights after every action by Happy Hare by:
`variable_user_action_changed_extension: STATUS_FLASH3`
(Don't do this unless you want anyone watching to have a siezure though. Just saying.)

---
#### _MMU_LED_VARS
This section controls the MMU LEDs. This does not affect any of the printer LEDs controlled by the Klipper LED Effect module](https://github.com/julianschill/klipper-led_effect)

`variable_led_enable` allows Happy Hare to use the MMU leds. `True` if you have LEDs on the MMU.

`variable_default_exit_effect` sets the status of the MMU exit LEDs. Choose between:  
- `off` Turns exit LEDs off.
- `gate_status` Sets the exit LEDs based on the status of the gate. Orange for no filament, Green for filament at the gate.
- `filament_color` sets the LED color to the color of the filament in the gate map.
- `slicer_color` sets the LED color to the color the slicer passed in to Klipper. (This can be different than the gate map color, especialy if your filament color in the slicer isn't set correctly, or you haven't mapped your gates.)

`variable_default_entry_effect` sets the entry LEDs similar to above.

`variable_default_status_effect`  defines the default status of the LEDs when not affected by other events. Similar options to above.

`variable_white_light` defines the RGB color for white.

`variable_black_light` defines the color used for black filament.

`variable_empty_light` defines the color used for an empty gate.

---
### _MMU_SEQUENCE_VARS
These control the movement of the toolhead during a tool change.  
If `enable_park` is `False` all movement during a tool change is disabled during a print except when handling a filament runout where `enable_runout_park` controls parking. This allows for parking the toolhead only for filament runout handling or excludes parking the toolhead due to filament runout.  
Parking the tool head when not printing is controlled by `enable_standalone_park`.  
If parking is enabled, `restore_xy_pos` allows toolhead x,y position restoration to be deferred to the slicer, which results in less dwell time on the print. (CAUTION: Z-height will <ins>always</ins> be restored.)

`variable_enable_park` enables tool head parking during a print, but does not control filament runout parking.

`variable_enable_park_runout` enables tool head parking during a filament runout. Does not control other in-print parking. This is useful to keep nozzle ooze off your print when a filament runout occurs.

`variable_enable_park_standalone` allows Happy Hare to handle tool head parking when not in a print. For example, parking the tool head while the nozzle is heating.

`variable_restore_xy_pos` determines where to position the tool head AFTER a tool change.

`variable_park_xy` X and Y coordinates to place the tool head DURING a tool change.

`variable_park_z_hop` additional Z hop when performing a tool change. This works in or out of a print.

`variable_travel_speed` tells Happy Hare how fast to move in and out of the tool head parking position.

`variable_lift_speed` tells Happy Hare how fast to move Z during a Z hop.

`variable_auto_home` tells Happy Hare to automatically home, if necessary.

`variable_park_after_form_tip` set to `True` delays moving the tool head to the park position. Use this for tip cutting to allow Happy Hare to move to the filament cutting position (if you have filament cutting enabled) before parking. Otherwise, Happy Hare sends the tool head directly to the parking position and makes extra movements on filament cutting. Recommended to be `True` if cutting filament tips, or `False` if forming filament tips.

`variable_timelapse` if `True` Happy Hare will trigger a snapshot from a camera after a tool change successfully loads.

The following are similar to `_MMU_STATE_VARS` and allow user customization based on Happy Hare tool loading and unloading events.

`variable_user_pre_unload_extension` runs a command or macro after Happy Hare executes pre-unload logic.

`variable_user_post_unload_extension` runs a command or macro after Happy Hare executes post-unload logic.

`variable_user_pre_load_extension` runs a command or macro after Happy Hare executes pre-load logic.

`variable_user_post_load_extension` runs a command or macro after Happy Hare executes post-load logic.

[gcode_macro _MMU_CUT_TIP_VARS]
description: Happy Hare toolhead tip cutting macro configuration variables
gcode: # Leave empty

variable_restore_position       : True		; True = return to initial position, False = don't return
variable_blade_pos              : 61.03		; Distance in mm from internal nozzle tip
variable_retract_length         : 32.03		; (5mm less than 'blade_pos' is a good starting point)
variable_simple_tip_forming     : True		; True = Perform simple tip forming, False = skip
variable_pin_loc_xy             : 7.5, 347	; x,y coordinates of depressor pin
variable_pin_park_x_dist        : 5.0		; Distance in mm
variable_pin_loc_x_compressed   : 0.8		; x coordinate
variable_rip_length             : 1.0		; Distance in mm to retract to aid lever decompression (>= 0)
variable_rip_speed              : 3		; Speed mm/s
variable_pushback_length        : 31.03		; Distance in mm
variable_pushback_dwell_time    : 0		; Time in ms to dwell after the pushback
variable_travel_speed           : 150		; Speed mm/s
variable_cut_fast_move_speed    : 32		; Speed mm/s
variable_cut_slow_move_speed    : 8		; Speed mm/s
variable_evacuate_speed         : 150		; Speed mm/s
variable_cut_dwell_time         : 50		; Time in ms to dwell at the cut point
variable_cut_fast_move_fraction : 1.0		; Fraction of the move that uses fast move 
variable_extruder_move_speed    : 25		; Speed mm/s for all extruder movement
variable_safe_margin_xy         : 30, 30	; Approx toolhead width +5mm, height +5mm)
variable_gantry_servo_enabled   : False		; True = enabled, False = disabled
variable_gantry_servo_down_angle: 55		; Angle for when pin is deployed
variable_gantry_servo_up_angle  : 180		; Angle for when pin is retracted

[gcode_macro _MMU_FORM_TIP_VARS]
description: Happy Hare tip forming macro configuration variables
gcode: # Leave empty

variable_ramming_volume            : 0		; Volume in mm^3, 0 = disabled (optionally let slicer do it)
variable_ramming_volume_standalone : 0		; Volume in mm^3, 0 = disabled
variable_toolchange_temp        : 0		; 0 = don't change temp, else temp to set
variable_toolchange_fan_assist  : False		; Whether to use part cooling fan for quicker temp change
variable_toolchange_fan_speed   : 50		; Fan speed % if using fan_assist enabled
variable_unloading_speed_start  : 80		; Speed in mm/s for initial fast movement
variable_unloading_speed        : 18		; Speed in mm/s for slow move to cooling zone


variable_cooling_tube_position  : 35		; Start of cooling tube. DragonST:35, DragonHF:30, Mosquito:30, Revo:35, RapidoHF:43
variable_cooling_tube_length    : 10		; Movement length. DragonST:15, DragonHF:10, Mosquito:20, Revo:10, RapidoHF:22
variable_initial_cooling_speed  : 10		; Inital slow movement (mm/s) to solidify tip and cool string if formed
variable_final_cooling_speed    : 50		; Fast movement (mm/s) Too fast: tip deformation on eject, Too Slow: long string/no seperation
variable_cooling_moves          : 4		; Number of back and forth cooling moves to make (2-4 is a good start)


variable_use_skinnydip          : False		; True = enable skinnydip, False = skinnydip move disabled
variable_skinnydip_distance     : 30		; Distance to reinsert filament into hotend starting from end of cooling tube
variable_dip_insertion_speed    : 30		; Medium/Slow insertion speed mm/s - Just long enough to melt the fine hairs, too slow will pull up molten filament
variable_dip_extraction_speed   : 70		; Speed mm/s - Around 2x Insertion speed to prevents forming new hairs
variable_melt_zone_pause        : 0		; Pause if melt zone in ms. Default 0
variable_cooling_zone_pause     : 0		; Puase if cooling zone after dip in ms. Default 0
variable_use_fast_skinnydip     : False		; False = Skip the toolhead temp change wait during skinnydip move
variable_parking_distance       : 0		; Position mm to park the filament at end of tip forming, 0 = leave where filament ends up after tip forming
variable_extruder_eject_speed   : 25		; Speed mm/s used for parking_distance (and final_eject when testing)

[gcode_macro _MMU_CLIENT_VARS]
description: Happy Hare client macro configuration variables
gcode: # Leave empty

variable_retract                : 1.0		; Distance in mm to retract on pause or cancel
variable_retract_speed          : 2000		; Speed mm/s of retraction movement
variable_unretract              : 1.0		; Distance in mm to extruder to undo retraction
variable_unretract_speed        : 30		; Speed mm/s of extrusion movement
variable_user_pause_extension   : ''		; Executed after the klipper base pause
variable_user_resume_extension  : ''		; Executed before the klipper base resume
variable_user_cancel_extension  : ''		; Executed before the klipper base cancel_print

[gcode_macro T0]
gcode: MMU_CHANGE_TOOL TOOL=0
[gcode_macro T1]
gcode: MMU_CHANGE_TOOL TOOL=1
[gcode_macro T2]
gcode: MMU_CHANGE_TOOL TOOL=2
[gcode_macro T3]
gcode: MMU_CHANGE_TOOL TOOL=3
[gcode_macro T4]
gcode: MMU_CHANGE_TOOL TOOL=4
[gcode_macro T5]
gcode: MMU_CHANGE_TOOL TOOL=5
[gcode_macro T6]
gcode: MMU_CHANGE_TOOL TOOL=6
[gcode_macro T7]
gcode: MMU_CHANGE_TOOL TOOL=7


