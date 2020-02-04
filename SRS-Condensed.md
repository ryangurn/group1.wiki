

## Specific Requirements

### Must/Should/Could Have's

_Must Have_

* Instructor-System Interactions 

1. Call on students and remove them from the “on deck” list. Flag students if need be. 
   1. The entire application is centered around the instructors interaction with the application during class and their ability to utilize it with ease. There is only a single application display, "on-deck", which provided this functionality while remaining quick and simple.
2. Instructor should be able to input their own data into the system. 
   1. The instructor is able to input data in to the system using the menu options available when viewing the 'on-deck' display. The instructor can upload CSV files or TSV files that contain the student data. Within the 'on-deck' display you can select the File menu > Import Roster.
3. Instructor should be able to export files created by the system for reference 
   1. The instructor can export data from the system at in the form of a report that tracks the number of times a student has been flagged or called upon. This will be available via the File menu > Export Roster as > (CSV/TSV/TXT). 
   2. The instructor will also see the daily log automatically generated as they interact with the 'on-deck' display. This will show a chronological list of all students flagged or called upon, but will not list metadata such as the number of times being flagged.

* Display 

1. Both students and instructors need to easily see the UI 
   1. The user interface for this application was kept simple to ensure that there is ease of use for all parties. There is only one main portion to the user interface that is the center of all functionality and contains minimal information or clutter.
2. Indications of students flagged or removed should be extremely clear while not slowing the instructor down.
   1. We want to ensure that it is easy for the users to know when a user is flagged or removed from the queue when needed. We have provided the ability to color the window based on which action is being performed. For example, when flagging by default it will display a red border and when removing a student by default it will display a green border.

* The student data will reside in a roster file adhering to a specified format.
  * The students information will be stored in a single required application file that is named based on the config variable (`DATA_PATH`) (Reference the [configuration information](Installation-and-Running#file-paths)). It will be stored as a CSV using the [python standard library](https://docs.python.org/3.7/library/csv.html).
* Student data will be stored in a queue and saved to the file system when a change is made.
  * The information for the currently utilized queue will be stored in a file that is named based on the config variable ('`DATA_PATH`_queue.csv') (Reference the [configuration information](Installation-and-Running#file-paths)). It will be stored as a CSV using the [python standard library](https://docs.python.org/3.7/library/csv.html).
* Exiting the System/Autosave (No lost data at the end of use)
  * The application is intended to work without the need for saving information at any given time unless desired. All changes and data needed are saved in close to real time allowing the instructor to interact with the application without the need to worry about saving when closing the application. 

_Should Have_

* PowerPoint is the active application, but the Cold Call window is the foreground window. Keyboard input controls application. 
  * The application will reside in the foreground above the other windows. If the user decides to hide it they can use the global [macOS keyboard shortcuts](https://support.apple.com/en-us/HT201236) to hide the window, or click the yellow circle in the top left corner of the window. That being said there is no ability for the cold call application to utilize keybinds when the window is not in [focus](https://en.wikipedia.org/wiki/Focus_(computing)). Please note that the keybinds will work only when the user has selected the window, this is due to macOS permissions within the operating system.
* Roster Input and Output 
  * This feature has been completely implemented at this time and the user can input user data using the File menu > Import option.

1. Data is stored in roster files that are read and written to at each system open/close.
   1. The user can access the data file at any time by opening up the file located at the configuration variable named `DATA_PATH`.

* Realistic Sample Data 
  * We need this information when building this application and throughout testing. When looking in the [repository](https://github.com/ryangurn/group1/tree/master/testfiles) on github then there are files named: `csvtest.csv`, `csvtest.txt`, `tsvtest.csv`, `tsvtest.txt`, `tsvtest.tsv`

1. Test mode has sample data associated to make testing easier.
   1. This specific functionality was not included directly in the current version of the application as it adds extra complexity to the user interface. We decided that this would take more time to develop and would be something that could come in a future iteration of the prototyping cycle. (We need to determine more about risk vs reward for this feature to determine if the added complexity will provided a substantially more functional application.)

* System Startup (Double-Click) 
  * The cold call application will have a single file that will start it up and to make it easy and flexible it will be a normal sh script named `Start.sh` that will launch the application along with a terminal window to track progress.
* A subsystem to test the main system with, available only to power-users from the command line.
  * The application does not have a formal subsystem for testing the entire application however we have built tests that are interactive via the terminal interface for programmers and developers. 

_Could Have_

* Photo Integration with UI
  * The application does have photo integration within the UI mainly to help the user match the name to the students face within class time. We have noticed that a major issue is that the instructor does not have an easy way to determine attendance quickly and hypothesized that providing the students image would augment the instructors ability. 
* Flexible Key binding System
  * The application will have a way to change keybinds. Initially it will be pretty simple, just an `app.ini` file that will allow the user to specify the keybinds along with a variety of other configuration settings. At this point we attempted to provide a viable way of modifying configurations without adding too much technical complexity to the user interface.
  * We do think that adding functionality for the user in the form of a user interface for this would be a feature set that could be added in a future development cycle. 

_Will not have_

* Random Distribution Verification Mode 
  * The user will be able to determine this information via the end of term report. It calculates the total number of times the user has been called and the total number of times the user has been flagged. In general the total number of times the user has been called is the better metric but it will give the instructor an idea of the distribution. We did not include a specific mode that the user can go into in order to verify this however it will be calculable by the instructor to reassure students. 
* A Photo-Based Name-Learning System
  * The requirements at this point do not include a photo-based name learning system however we want to include flexibility for the future to add functionality for this feature. At this point there is noting precluding this from being added to another development cycle, in-fact we have included phonetic name even though we do not use it within the application at all.