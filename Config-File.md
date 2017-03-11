The config file contains various settings for Dimensional Pockets that can be tweaked as needed. The file's name is **DimensionalPockets.cfg**, and it will be generated after you first started your game with the Dimensional Pockets Mod added.

Listed here are the configuration categories of Dimensional Pockets and the config options that belong to them.
Config options are written down in the following form:

* **name_of_config_option**: (`allowed values` - Default: `default value`) Description Text.

---

### General

* **color_blind_mode**: (`true, false` - Default: `false`) If you have a hard time distinguishing colours, you can change this to `true`. Gameplay relevant parts of the mod will be displayed in a color independent way.
* **do_version_check**: (`true, false` - Default: `true`) If you do not want the mod to check for more recent versions, set this to ´false´.
* **keep_pocket_rooms_chunk_loaded**: (`true, false` - Default: `true`) This setting determines whether the Dimensional Pocket "Rooms" are always chunk loaded. If this is set to `false`, the transfer functionality will probably not work as intended anymore.

### Gameplay

* **biome_id**: (`integers` - Default: `99`) Biome ID of the Dimensional Pocket "Rooms".
* **name_of_config_option**: (`allowed values` - Default: `default value`) Description Text.
* **name_of_config_option**: (`allowed values` - Default: `default value`) Description Text.
* **name_of_config_option**: (`allowed values` - Default: `default value`) Description Text.
* **name_of_config_option**: (`allowed values` - Default: `default value`) Description Text.
* **name_of_config_option**: (`allowed values` - Default: `default value`) Description Text.

gameplay {
    #  [range: -2147483648 ~ 2147483647, default: 99]
    I:biome_id=99

    # This is the number of Dimensional Pockets you can craft with a pair of crystals before they break.
    # If set to 0, crystals will never break.
    #  [range: 0 ~ 2147483647, default: 4]
    I:craftings_per_crystal=4

    #  [range: -2147483648 ~ 2147483647, default: 33]
    I:dimension_id=33

    # You can change this to modify the resistance of the DP to explosions.
    #  [range: 0.0 ~ 6000000.0, default: 15.0]
    S:dimensional_pocket_resistance=15.0

    # Decides whether or not any player spawns with a book upon new spawn.
    #  [default: true]
    B:should_spawn_with_book=true

    # Decides if the Nether Crystal and End Crystal can be crafted without hostile mob drops.
    # The Nether Crystal will use gold nuggets instead of Ghast tears, and the End Crystal will use Quartz instead of Ender Eyes
    #  [default: false]
    B:use_peaceful_recipes=false
}





# Configuration file

analytics {
    # If this is set to true AND you have snooper enabled in Minecraft, the mod will collect anonymous usage data.
    # For example how much RF and Fluids pass through Pockets and how many players get trapped.
    #  [default: true]
    B:may_collect_anonymous_usage_data=true
}


debugging {
    # Set this to "true" if you desperately want to try to break your world :P
    #  [default: false]
    B:can_break_pocket_wall_in_creative=false

    # If set to "true" a RuntimeException will be thrown if there ever
    # is a client-only method called by the server or vice versa.
    #  [default: false]
    B:enforce_sided_methods=false
}


graphics {
    # 0 = Particle field appearance based on Minecraft's Graphics settings (fancy or fast)
    # 1 = Particle field appearance forced to non-fancy version
    # 2 = Particle field appearance forced to fancy version
    # (This setting only affects the client)
    #  [range: 0 ~ 2, default: 0]
    I:force_fancy_rendering=0

    # If you experience low FPS, try reducing this number first
    # before switching fancy rendering off entirely.
    # Or if you have render power to spare you could raise this value.
    # (This setting only affects the client. This setting will have no effect if you use the particle field shader)
    #  [range: 1 ~ 50, default: 15]
    I:number_of_particle_planes=15

    # If set to true, a shader will be used for the particle field rendering instead of the old method.
    #  [default: false]
    B:use_shader_for_particle_field=false
}


