Authors:

* (Group 1)
* Alex Archer
* Naser Alkhateri
* Ryan Gurnick
* Cory Ingram
* Sean Wilson

Priority credit to:

Ryan Gurnick- 01/31/20  Creation

Sean Wilson - 02/03/20 Last Updated

# Installation

1. Go to [group1's repo](https://github.com/ryangurn/group1) and click the 'clone or download' button. Then click 'download zip'
<img width="315" alt="Screen Shot 2020-02-03 at 11 44 12 AM" src="https://user-images.githubusercontent.com/46804230/73685955-f2ffe600-467b-11ea-89c6-9aae8fe42f6a.png">

2. Put the downloaded directory on your computer into a location that can easily be accessed. We recommend `/Applications/Cold-Call` on mac 10.14.6. Expand the zip file by double-clicking.
<img width="619" alt="Screen Shot 2020-02-03 at 11 48 48 AM" src="https://user-images.githubusercontent.com/46804230/73686181-5853d700-467c-11ea-8c93-aadbd56493b6.png">

3. You may be asked for your administrator username and password to copy the directory into there.
4. Once the application is copied to the desired folder, the user has the ability to add some additional configurations in the `app.ini` file.

## Requirements for Installing
- [macOS 10.14.6](https://support.apple.com/en-us/HT210190)
- [Python 3.7.1 or newer](https://www.python.org/downloads/mac-osx/)

# Running Cold Call
1. Open up terminal on the computer
2. Change directory into the applications folder, if you followed the recommendation then run `cd /Applications/Cold-Call`
3. Run `./start.sh`
<img width="620" alt="Screen Shot 2020-02-03 at 11 50 10 AM" src="https://user-images.githubusercontent.com/46804230/73686281-8802df00-467c-11ea-9b33-9b6caf9b027f.png">

4. The graphical user interface will then launch and start the application initially with placeholder data until a roster file is selected using the 'import roster' feature
<img width="1440" alt="Screen Shot 2020-02-03 at 11 51 11 AM" src="https://user-images.githubusercontent.com/46804230/73686375-b2549c80-467c-11ea-9130-525a5fbe7e68.png">

## Features
### Import Roster
![chooses](https://user-images.githubusercontent.com/46804230/73701879-ca89e300-469f-11ea-8364-e9a4f0bcc57b.gif)
Use the import roster button to import your own data into cold-call assist in csv or tsv format

### Export Roster
![exportas](https://user-images.githubusercontent.com/46804230/73701144-6e25c400-469d-11ea-9764-4064217ab185.gif)
Use the export roster button to choose to export the roster data in csv, tsv or txt format

### Use Pictures
![usepicssmall](https://user-images.githubusercontent.com/46804230/73701603-ee98f480-469e-11ea-8436-6f579c7cb008.gif)
Use this selection to either show or hide student pictures

### Other Features
![OTHEROPTIONS](https://user-images.githubusercontent.com/46804230/73701271-dd9bb380-469d-11ea-8110-ef447a1aba40.gif)

#### Export Term Report
Exports the accumulated data for the entire term

#### Open Data File
Opens the data file for easy editing

#### Open Daily Log
Opens the daily log file for viewing

#### Exit
Quits the application saving all relevant data


# Configurations

**Please note that for any configuration changes to take effect you will need to restart the Cold Call Application for it to pick up the changes. (This should be very quick however so not to worry)**

## File Paths

* **DATA_PATH** is the name of the data file for the application, this is the file name that the application will look for respective to the applications current directory.
* **DAILY_LOG_PATH** is the name and relative location of the daily log file to the application directory.

## Pictures

* **PICTURES_BY_DEFAULT** allows the user to configure if pictures will be displayed overall or not. When this is `False` the 'on-deck' display will not show any student pictures, when it is `True` the 'on-deck' display will show all of the students pictures with the `reveal` is set to 1. (_Default:_ `False`)

## Colors

* **BACKGROUND_COLOR** is the color of the background as a normal string representation. (_Default_: white) [Reference [Symbolic Color Names](https://www.tcl.tk/man/tcl8.4/TkCmd/colors.htm)]
* **SELECTOR_COLOR** is the color of the selected element within the Cold Call applications graphical user interface. (_Default_: yellow) [Reference [Symbolic Color Names](https://www.tcl.tk/man/tcl8.4/TkCmd/colors.htm)]
* **FLAG_COLOR** is the color that will be displayed within the Cold Call applications graphical user interface when using the `KEYBIND_FLAG` key to remove the student from the "on-deck" display. _If the instructor wants to be more secretive about flagging students, set this to the same as the `REMOVE_COLOR`_. (_Default_: red) [Reference [Symbolic Color Names](https://www.tcl.tk/man/tcl8.4/TkCmd/colors.htm)]
* **REMOVE_COLOR** is the color that will be displayed within the Cold Call applications graphical user interface when using the `KEYBIND_REMOVE` key to remove the student from the "on-deck" display. (_Default_: green) [Reference [Symbolic Color Names](https://www.tcl.tk/man/tcl8.4/TkCmd/colors.htm)]

## Student Data Headers

* **STUDENT_FIRST** is the header value for the students _first name column_ throughout all data exports for the Cold Call Application. (_Default:_ First Name)
* **STUDENT_LAST** is the header value for the students _last name column_ throughout all data exports for the Cold Call Application. (_Default:_ Last Name)
* **STUDENT_ID** is the header value for the students _id column_ throughout all data exports for the Cold Call Application. (_Default:_ UO ID)
* **STUDENT_EMAIL** is the header value for the students _email column_ throughout all data exports for the Cold Call Application. (_Default:_ Email)
* **STUDENT_PHONETIC** is the header value for the students _phonetic name column_ throughout all data exports for the Cold Call Application. (_Default:_ Phonetic)
* **STUDENT_REVEAL** is the header value for the students _reveal column_ throughout all data exports for the Cold Call Application. (_Default:_ Revealable)
* **STUDENT_FLAGS** is the header value for the students _number of flags column_ throughout all data exports for the Cold Call Application. (_Default:_ Number of Flags)
* **STUDENT_CALLS** is the header value for the students _number of calls column_ throughout all data exports for the Cold Call Application. (_Default:_ Number of Calls)

## Keybinds

For the keybinds, if you would like to adjust this please reference: [Events and Bindings](http://effbot.org/tkinterbook/tkinter-events-and-bindings.htm) for the specific format that is needed. In general for any letter you will want to provide `<A>` for a capital 'A' and `<a>` for a lower case 'a'. You can also combine multiple keys such as `<Control-a>` for the keybind for control with 'a'. Keep in mind that if the keybind chosen is `<Control-A>` then you will in fact need to press control, shift, and a due to requiring a capital 'A'.

* **KEYBIND_FLAG** is the keybind value for removing the selected user from the 'on-deck' display and will flag them within the daily log. (_Default:_ `<Up>`)
* **KEYBIND_REMOVE** is the keybind value for removing the selected user from the 'on-deck' display **without** flagging the user. (_Default:_ `<Down>`)
* **KEYBIND_LEFT** is the keybind value for moving the selector over to the left side on the 'on-deck' display. (_Default:_ `<Left>`)
* **KEYBIND_RIGHT** is the keybind value for moving the selector over to the right side on the 'on-deck' display. (_Default:_ `<Right>`)
* **IMPORT_KEYBIND** provides the option for the user to enable or disable a keybind for triggering the import display. (_Default:_ `True`)
* **KEYBIND_IMPORT** is the keybind value for opening the import display, this can also be accessed via the File Menu > Import Roster. (_Default:_ `<I>`)
* **EXPORT_CSV_KEYBIND** provides the option for the user to enable or disable a keybind for triggering the export display specifically for CSV files. (_Default:_ `False`)
* **KEYBIND_EXPORT_CSV** is the keybind value for opening the export display, this can also be accessed via the File Menu > Export Roster As > CSV. (_Default:_ `<Alt-c>`)
* **EXPORT_TSV_KEYBIND** provides the option for the user to enable or disable a keybind for triggering the export display specifically for TSV files. (_Default:_ `False`)
* **KEYBIND_TSV_EXPORT** is the keybind value for opening the import display, this can also be accessed via the File Menu > Export Roster As > TSV. (_Default:_ `<Alt-t>`)
* **USE_PICTURES_KEYBIND**  provides the option for the user to setup a keybind to show pictures from the 'on-deck' display. (_Default:_ `True`)
* **KEYBIND_PICTURES** is the keybind value for showing pictures in the 'on-deck' display, normally accessible from the Options Menu > Include Pictures? > Use pictures. (_Default:_ `<Control-p>`)
* **NO_PICTURES_KEYBIND** provides the option for the user to setup a keybind to hide pictures from the 'on-deck' display. (_Default:_ `True`)
* **KEYBIND_NO_PICTURES** is the keybind value for showing pictures in the 'on-deck' display, normally accessible from the Options Menu > Include Pictures? > Do not use pictures. (_Default:_ `<Alt-p>`)