## Record a dataset using a Tango Yellowstone Tablet

1. Open the **Tango Mapper** app
2. Select **"App: Play/Record"**
3. Advanced Option: Check **"Enable recording"**
4. Start recording by tapping **"Live Sensor Data"** and then **"[Superframes]"**.

## Download datasets

Make sure ```adb``` is installed your machine.

***Download all datasets into the current folder:***
```
adb pull data/data/com.projecttango.tangomapper/files
```
***NOTE:*** you may need root access:
kill the adb server if it's running:
```
adb kill-server
```
restart with root: 
```
adb root
```

***Delete all datasets on the tablet:***
```
adb shell rm -rf /data/data/com.projecttango.tangomapper/files/*
```

***NOTE:*** downloaded datasets remain on the tablet and must be deleted to avoid re-downloading them later.

## Convert To ViMap using Jenkins

* Mount the `mapbox_public` share, see [[Mapbox Access]]
* Move the Tango datasets to `/media/mapbox_public/maplab/dataset_bot/input/<your_directory>/`.
* Go to [jenkins->maplab_tango_interface](https://jenkins.asl.ethz.ch/view/maplab/job/maplab_tango_interface/build?delay=0sec)
* Change the path in the `dataset_folder` field to your own subfolder, i.e. `/media/mapbox_public/maplab/dataset_bot/input/<your_subfolder>`. All tango folders in your subfolder will be processed.
* If you need the fish eye or the RGB camera images, select `export_fisheye` or `export_rgb_images`
* Once it is complete:
  * You will find the Tango maps and the VIMaps here:
    * Tango map: `/media/mapbox_public/maplab/dataset_bot/output/<username_and_tag>_conversion__<time_and_date>/<dataset_name>_processed/<dataset_name>.map`
    * ViMap folder: `/media/mapbox_public/maplab/dataset_bot/output/<username_and_tag>_conversion__<time_and_date>/<dataset_name>_processed/<dataset_name>_vi_map`
* Clean up the dataset_bot directories:
  * Move your Tango folders, Tango maps and ViMap folders to your own dataset folder, e.g. `/media/mapbox_public/student_projects/2015_FS_hans_muster`
  
## Convert To rosbag using Jenkins

* Mount the `mapbox_public` share, see [[Mapbox Access]]
* Move the Tango dataset to `/media/mapbox_public/maplab/dataset_bot/input/<your_name>/<your_dataset>/`.
* Go to [jenkins->maplab_tango_to_rosbag](https://jenkins.asl.ethz.ch/view/maplab/job/maplab_tango_to_rosbag/build?delay=0sec)
* Change the path in the `dataset_folder` field to your own dataset folder, i.e. `/media/mapbox_public/maplab/dataset_bot/input/<your_name>/<your_dataset>/`.
* Provide a username and a description of the dataset, this will help us to identify the processed datasets later, in case you forget to remove them after processing.
* Once it is complete:
  * You will find the rosbag here: `/media/mapbox_public/maplab/dataset_bot/output/<username_and_tag>/<dataset_name>.bag`
* Clean up the dataset_bot directories:
  * Move your Tango folders, Tango maps and ViMap folders to your own dataset folder, e.g. `/media/mapbox_public/student_projects/2015_FS_hans_muster`
  
# Troubleshooting

### libgflags issue

For running map api's tango_loader, which links against redwood, a doubly gflags reference needs to be removed:
```
cd redwood_ws/devel_linux/lib
mv libgflags.so libgflags.so.bak
```
Undo to compile or run redwood.

### Grosbag issues

If the tango interface cannot read your Grosbags try reindexing the rosbags. 

In order to do that, you first need to apply a patch to the rosbag python file.

**Ubuntu 14.04:**

```bash
# Apply patch to rosbag
sudo gedit /opt/ros/indigo/lib/python2.7/dist-packages/rosbag/bag.py

... apply patch, see below ...

# Force script to recompile
sudo rm /opt/ros/indigo/lib/python2.7/dist-packages/rosbag/bag.pyc

# IMPORTANT: Create backup of your datasets

# Run reindexer
rosbag reindex <dataset_folder>/bag/*.bag

# Remove rosbag backup bags
rm  <dataset_folder>/bag/*orig.bag
```

**Patch:** source: https://gist.github.com/wjwwood/9834880f3ad9dfb2102e
```diff
diff --git a/tools/rosbag/src/rosbag/bag.py b/tools/rosbag/src/rosbag/bag.py
index 97620b2..6ceaceb 100644
--- a/tools/rosbag/src/rosbag/bag.py
+++ b/tools/rosbag/src/rosbag/bag.py
@@ -1346,7 +1346,13 @@ class Bag(object):
             'conn_count':  _pack_uint32(connection_count),
             'chunk_count': _pack_uint32(chunk_count)
         }
-        _write_record(self._file, header, padded_size=_FILE_HEADER_LENGTH)
+        # Setup header padding to end on the first 4096 boundary.
+        padded_size = _FILE_HEADER_LENGTH  # 4096 to start
+        padded_size -= self._file.tell()  # account for the version string alread in the file
+        padded_size -= 4  # account for the 4 byte int that denotes the size of the header
+        padded_size -= 4  # account for the 4 byte int that denotes the size of the padding
+        print("here:", padded_size, self._file.tell())
+        _write_record(self._file, header, padded_size=padded_size)
 
     def _write_connection_record(self, connection_info):
         header = {
```
### rsync issue - .bag file has size 0
If you want to copy the tango folders to `/media/mapbox_public/maplab/dataset_bot/input/<your_directory>/`, but the process somehow hangs and the .bag files have size 0 it could be a problem with temporary files the copying process creates.
Use `--inplace` flag as a workaround, e.g.:
`rsync -avP --inplace <your Tango folder> /media/mapbox_public/maplab/dataset_bot/input/<your_directory`
Source: https://askubuntu.com/questions/303990/rsync-creating-0-byte-files-on-cifs-mounted-drive