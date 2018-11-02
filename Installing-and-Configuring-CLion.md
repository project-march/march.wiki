## Motivation
For working with this project, CLion is our recommended IDE and the one used by the developers. The free community edition has all the tools needed to contribute to this project.  
You are welcome to use any IDE you want, but we won't be available for troubleshooting if you have any problems with it. If you are convinced another IDE is superior in any way, feel free to write an installation guide for that IDE.


## Install CLion
  * Download [CLion](https://www.jetbrains.com/clion/) and install.
* Install compiler 
  * Open CLion.
  * `ctrl + alt + s` (open settings).
  * Search for: `toolchains`.
  * Select "MinGW" as environment.
  * This is probably not installed, download and install this, restart CLion after the installation.
  * If the path is not correct set this path to MinGW (this probably looks like `C:\Program Files (x86)\mingw-w64\i686-8.1.0-posix-dwarf-rt_v6-rev0\mingw32` )

If there are no errors and the run is successful, everything is set-up correctly!

## Installing the Hatchery Plugin
It is advised to install the Hatchery Plugin as it has ROS support.  
You can install Hatchery directly through the IDE, via `File | Settings | Plugins | Search for "hatchery"`.

## Setup auto-formatting in CLion
Setting up a shortcut for auto-formatting code will save time when developing the exoskeleton. The styleguide check is mandatory for passing the build process.

* Install clang-format with `sudo apt-get install -y clang-format-3.8`.
* Go to `File->Preferences->Plugins` and search for `ClangFormatIJ`. Install this plugin.
It installs the context menu to invoke locally installed clang-format for a file or for a selection.
* Go to `Tools->clang-format` and change the `clang-format-binary` to `clang-format-3.8`.
* The path can stay empty.
* Go to `Keymap->Plugins->ClangFormatIJ->Reformat Code with clang-format` and setup a keyboard shortcut.

Your code is now properly formatted when you trigger your shortcut!

## Set copyright header and include guard
A copyright header in each file is mandatory to pass the build process.

* `Settings -> Editor -> File and Code Templates`
* Select Scheme: `Project`
* Select `C++ Class Header`` under the `files` tab
* Replace the content with the following code:
```
#parse("C File Header.h")
#[[#ifndef]]# ${INCLUDE_GUARD}
#[[#define]]# ${INCLUDE_GUARD}

${NAMESPACES_OPEN}

class ${NAME} {

};

${NAMESPACES_CLOSE}

#[[#endif]]#  // ${INCLUDE_GUARD}

```
* Click `Apply`
* Go to the `Includes` tab and select the `C File Header`
* Replace content with the following code:
```
#if ($HEADER_COMMENTS)
// Copyright $YEAR Project March.
#end

```
* `Apply` and click `OK`

## Fork the repository
Launch CLion, and create a new project by clicking on `Check out from Version Control`, and select `Git`.  
If you want to create a Pull Request, please fork the repository at `https://github.com/project-march/march-iv` and clone your own fork. Run in the `march_main` directory of the project the following command in your terminal
```
catkin_make
```