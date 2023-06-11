# Basic program installation and building
_Updated as of release v1.0.0_

When using this program you have two options:
* Use the pre-built release
* Build it yourself

By going to the [releases](https://github.com/Tatiman-Dev/space_scouter/releases) tab you will see the option to download the current version labelled "scouter_vX.X.X" and the option to download the source code of the project.

View the sections below for instructions on both

## Pre-Built release
Downloading the latest version of the scouter program allows you to simply unzip the file onto your desktop, and then run main.exe to pull up the GUI. All files and directories are handled automatically.

## Source code build
If you choose to download the source code and build it yourself, or clone the repository to make changes and build it yourself, the following contains instructions on how.

I would recommend using a python virtual environment to edit and build the code, the easiest way to do this is using an IDE like PyCharm community edition. When cloning this project, simply use PyCharm's built in tools to generate a virtual environment, then run `pip install -r requirements.txt` to install the needed packages.

After setting up your IDE and environment, you can simply run main.py to use the code. However if you would like to build it to an executable you will need to run `pip install pyinstaller` to install the tool necessary to do so. As this project using CustomTKinter I would recommend you look at the documentation on their GitHub on how to package a project as an executable. As well as using [Auto-py-to-exe](https://pypi.org/project/auto-py-to-exe/) to automatically generate the necessary command. Remembering to add the cfg, rankings, and scores directories with `--add-data`


