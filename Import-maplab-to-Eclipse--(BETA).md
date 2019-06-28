**Adapted from the Google wiki page by Simon**

### Install LLVM plugin:
* Help -> "Install New Software".
* From the "Work With" dropdown list select "All available Sites".
* Un-Select "Hide Items that are already installed".
* Enter "LLVM" into the search bar, press "Enter" and wait.
* Make sure the entry "C/C++ LLVM-Familiy Compiler Build Support" is checked.
* Click the "Next" button etc. to finish the installation.

## Configure LLVM plugin:
* Click on "Window" -> "Preferences"
* Under "C/C++" select "LLVM"
* Set the llvm installation directory:

  `/opt/llvm-3.7.0-iwyu/bin`

* Press the "New" button next to "Include directories" and add:

  `/opt/llvm-3.7.0-iwyu/include`

* Press the "New" button next to "Library search path directories" and add:

  `/opt/llvm-3.7.0-iwyu/lib`

### Create project for maplab mapping
Select "File" -> "New" -> "C++-Project"
* Set a project name
* Set "[PATH_TO_CATKIN_WS]/src/maplab" as project location.
* Select "Makefile Project" -> "Empty Project"
* Select "LLVM with Clang (Linux)" from the box on the right.
Click "Finish"

### Set additional indexer settings
* Select "File" -> "Properties"
* Expand "C++-General" and select "Paths and Symbols"
* In the "Includes" tab select "GNU C++" under "Languages" click "Add" and add:

   ```
   /opt/llvm-3.7.0-iwyu/include
   /usr/include/c++/4.8
   /usr/include/x86_64-linux-gnu/c++/4.8
   [PATH_TO_CATKIN_WS]/devel/include
   ```

* In the "Libraries" tab make sure you have an entry "stdc++"
* In the "Library Paths" tab click "Add" and add:

    ```
    /opt/llvm-3.7.0-iwyu/lib
    /usr/lib/gcc/x86_64-linux-gnu/4.8
    ```

* Open in project settings "C/C++ General", "Indexer", and click on "Enable project specific settings" and "Allow heuristic resolution of includes".
* Close the properties window by hitting "OK".
* If using gcc 4.8, Select Window / Preference
    * Under C/C++ / Build / Settings / Discovery / CDT GCC Built-In Compiler Settings, add "-std=c++11" to the command line, i.e. it should say "${COMMAND} ${FLAGS} -E -P -v -dD "${INPUTS}" -std=c++11".

* Rebuild the index
  * Right click on your project
  * Select "Index" -> "Rebuild" (Note: Until the background process is done some symbols will not resolve).

### Configure build targets
*For every package you want to build in Eclipse:*
* Select "File" -> "Properties"
* Click on "C++ Build" in the menu on the left.
* Click the "Manage Configurations"
* Click "New" and enter the package name as "Name" for the configuration.
* Back at the "C++ Build" page enter ```make -j8``` (or ```make tests -j8``` for test building) as build command.
* Navigate to `[PATH_TO_CATKIN_WS]/build/[PACKAGE_NAME]` as the build location.

The individual packages appear now as targets to build in the menu denoted by the "hammer" symbol.




## THIS PART IS EXPERIMENTAL



### Disable clang color diagnostics
You need to disable clang color diagnostics for the packages you want to build in Eclipse since the Eclipse error parser doesn't understand them and you don't get error annotations on the code-lines in Eclipse otherwise:
```
cd ~/[PATH_TO_CATKIN_WS]
catkin build --force-cmake --no-deps \
    package_name --cmake-args -DCOLOR_DIAGNOSTICS=OFF
```

### Configuring Eclipse for debugging targets
*For every executable for which you want to run a debugger from within Eclipse:*
* Click on "File" -> "Debug As" -> "Debug Configurations"
* Select "C/C++ Application" in the menu on the left and press the "New Configuration" button in the top menu.
* Provide a name for the configuration at the top.
* Click the "Browse" button and select the binary you want to debug from ```[PATH_TO_CATKIN_WS]/devel/bin```
* Specify flag values and other parameters for the executable.
* Select the "Environment" tab and click the "New" button, add the following entry:
    * Name: `LOOPCLOSURE_DIR`, 
    * Value: `[PATH_TO_CATKIN_WS]/devel/share/loopclosure` where you replace HOME with the path to your home directory.

* On the "Debugger" tab:
  * select the "Stop at startup on main" check-box.
  * select the "Main" tab and delete the content of the "GDB command file" text-box.
  * select the "Shared Libraries" tab, click "Add" and enter the path to ```[PATH_TO_CATKIN_WS]/devel/lib```

Before starting a debugging session you need to change the package you want to debug to be compiled in debug mode:
* In a terminal navigate to the build folder of the package, i.e.: ```[PATH_TO_CATKIN_WS]/build/[PACKAGE]```
* Run ```ccmake .```
* Use the cursor keys to navigate to ```CMAKE_BUILD_TYPE``` and press Enter to select "Debug"
* Press in order the "c" key to configure, the "g" key to generate", and "q" key to quit.
* Run ```make -j8``` to rebuild the package.

Run the debugger:
* Click on "File" -> "Debug As" -> "NAME OF YOUR DEBUG TARGET"
* The application will stop at the main() method, click the "Play" or "Step" buttons in the top menu.