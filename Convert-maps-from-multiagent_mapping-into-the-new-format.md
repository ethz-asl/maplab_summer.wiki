# Install multiagent_mapping
Install [multiagent_mapping](https://github.com/ethz-asl/multiagent_mapping) into a separate catkin workspace.
In the end, your folder structure should look something like this:
```
catkin_ws
├── ...
└── src
    ├── aslam_install
    ├── ...
    ├── maplab
    └── ...
catkin_ws_muma
├── ...
└── src
    ├── aslam_install
    ├── ...
    ├── multiagent_mapping
    └── ...
```
For the following steps, make sure that your catkin workspace with multiagent_mapping is sourced!

Build the conversion console:
```bash
cd catkin_ws_muma
catkin build conversion_console
# And make sure that the correct workspace is sourced!
source ~/catkin_ws_muma/devel/setup.bash
```

Now, you can run the conversion by [using the provided script](#using-the-included-conversion-script) or by [using the console](#using-the-conversion-console).

# Using the included conversion script
Launch the script:
```bash
rosrun conversion_console convert-single-map.sh <path_to_source_map> <path_to_save_converted_map>
```

If a map under the given path already exists, you can force the converter to overwrite it:

```bash
rosrun conversion_console convert-single-map.sh <path_to_source_map> <path_to_save_converted_map> -vi_map_overwrite
```

# Using the conversion console
Launch the conversion console:
```bash
rosrun conversion_console conversion_console
```

Load the map into the console:
```
load -vi_map_default_folder=<path_to_source_map>
```

Now, you have access to the basic maplab commands, like `v` to visualize the map.

To export your map into the new format, run:
```bash
export -vi_map_default_folder=<path_to_save_converted_map>
```

If a map under the given path already exists, you can force the converter to overwrite it:

```bash
export -vi_map_default_folder=<path_to_save_converted_map> -vi_map_overwrite
```

Close the console by typing `q`.