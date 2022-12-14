# $KIB^3$ Moodle Plugin: Student Report Generation (SRG) #

 
## English description
The plugin is developed to support the evaluation of a course. It provides "student report generation" type work material that allows learners to download a portion of their Moodle log data in anonymized form.

When learners click on this type of work material, they are shown a configurable description. There are also two buttons: on the one hand, a button to view the anonymized log data available for download. A second button allows to download this data as a file. The log data does not contain any names of persons, and the user ID has also been removed. Therefore, it is not possible to draw any conclusions about the respective person from the data. The downloaded log fileÂ has the extension .kib3. Therefore, if you want to check the contents of such a .kib3 file, simply change the extension to .zip and unzip it.


## How to use
### Configure
To enable the downloading of log data, you must first include the "Student Report Generation" activity in your course. To do this, activate the edit mode and then click on "Add an activity or resource".

![ENCourseEmpty](https://user-images.githubusercontent.com/29026528/207664069-cd66f30f-59c7-466e-b27e-29c3b9351cd0.png)

Search and then click on "Student Report Generation".

![ENNewActivity](https://user-images.githubusercontent.com/29026528/207664148-aeb173b4-5083-4a14-967c-d68147e494c3.png)

The activity has three important configurations.
1. ***Name*** is the name of the activity when it is displayed in the course overview.
2. ***Description*** is a small description of the activity which can be displayed in the course overview by activating "Display description on course page".
3. ***Instructions*** is the text that is visible after clicking on the activity and provides further information on the download button available there.

![ENCreateActivity](https://user-images.githubusercontent.com/29026528/207664216-05217c5f-ddc2-4336-aea0-00289b07c434.png)

### Usage
The activity can be seen in the course overview and the description already gives an overview of the activity here.

![ENCourse](https://user-images.githubusercontent.com/29026528/207664269-44c138f3-6e70-4b63-b122-9971c5468ba7.png)


After clicking on the activity, you will get to the activity view. Here you will see the description, which was also displayed on the course overview, and the instructions used for information that should not be displayed there, as well as the two buttons "View log data" and "Download log data".

![ENActivity](https://user-images.githubusercontent.com/29026528/207664323-edbf4d86-c7d9-4715-a545-f11abbf72340.png)

While "Download log data" downloads the log data immediately, you can also view the data to be downloaded by clicking on the "View log data" button.

![ENViewData](https://user-images.githubusercontent.com/29026528/207664410-90dee0f8-0541-4e62-b8c1-6e7aa0f69466.png)

## Installation
### Installing via uploaded ZIP file
1. Log in to your Moodle site as an admin and go to _Site administration >
   Plugins > Install plugins_.
2. Upload the ZIP file with the plugin code. You should only be prompted to add
   extra details if your plugin type is not automatically detected.
3. Check the plugin validation report and finish the installation.

### Installing manually
The plugin can be also installed by putting the contents of this directory to

    {your/moodle/dirroot}/mod/srg

Afterwards, log in to your Moodle site as an admin and go to _Site administration > Notifications_ to complete the installation.

Alternatively, you can run

    $ php admin/cli/upgrade.php

to complete the installation from the command line.

## License
2022 Universtity of Stuttgart <kasra.habib@iste.uni-stuttgart.de>

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with
this program.  If not, see <https://www.gnu.org/licenses/>.