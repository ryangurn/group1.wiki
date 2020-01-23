# Cold Call System 
# Software Design Specification

## Authors

| Authors |
| --- |
| A. Hornof (ajh) - 5/6/2019 |
| S. Wilson (spw) - 1/16/2020 |
| C. Ingram (cti) - 1/16/2020 |
| R. Gurnick (rg) - 1/15/2020 |
| N. Alkhateri (na) - 1/15/2020 | 
| A. Archer (aa) - 1/16/2020 | 

## SRS Revision History
| Date | Author | Description |
| --- | --- | --- |
|4/30/2019 | ajh  | Created the initial document |
|5/3/2019 | ajh | Finished "Section 0 - How to use this template." with a discussion of IEEE concerns, viewpoints, and views. |
| 5/6/2019 | ajh | Removed the section entitled "If this template does not seem right for you..." which discussed the IEEE "concerns, views, and viewpoints" |
| 1/15/2020 | rg | Updating template to project 1 design information |
| 1/15/2020 | rg | Adding software architecture (section 3), and design rationales (whole doc) |
| 1/16/2020 | na | Providing additional context to software components (section 4), providing escriptions for static models |
| 1/16/2020 | rg | Adding Static & Dynamic Model Diagrams | 
| 1/16/2020 | aa | First Draft Edits |
| 1/16/2020 | ra | Fixing formatting |  

## System Overview

This product aims to help ensure an unbiased way of selecting a k sized subset from the population of students. The main user of this product will be the instructor of the group of students, who will be able to load in metadata about each participant through modifications to a set of files. During instruction the Cold Call system will record when a participant has been removed from the list and will allow the instructor to mark specific students with reminder for a future interaction. The product will help generate reports and provide some email template for the instructor to easily interact with students outside the classroom. 

## Software Architecture

### Components

1. **Displays** -- This will include all the code that is required to display a user-friendly GUI to the user of this product. It will provide many different views to the user such as the dashboard which will contain the “on deck” list and participant pictures. Some examples of Display components are as follows with a brief description:
* _Dashboard Component_:
This Component will include the “on deck” list, with information such as the students first and last name. This component will also act as the center of action to help connect all the other components together visually. 
* * Interactions: Logic – IO and Logic – Trigger components 

* _Settings Component_:
This component will include the visual menus for controlling various settings such as the amount of information to display for the “on deck” list, the export file type, keybinds for triggers. This component is meant to help future proof this application as much as possible.  
* * Interactions: Logic – IO, Logic – Trigger.

* _Reporting Component_:
The reporting component will include the functionality related to extracting collected data from the application. This section will allow the instructor to view the daily logs, view flags and other notes with ease.  
* * Interactions: Data – Participant, Data – Daily Log, and Data – Flag

* _Roster Component_:
This component includes functionality allowing the instructor to create, read, update, and delete a singular participant and their metadata to a new or existing roster. In addition, this section will include a bulk importer for the instructor to quickly add a larger list of students using a standardized file format to import a roster. 
* * Interactions: Logic – IO, and Data – Participant

2. **Logic** -- The logic category of this application will handle getting the data ready for use in the Displays component and will also serve as the control center for general functionality that will need to be applied across the board.

* _I/O Component_:
This component is meant to handle all file, database, keyboard, USB and all other types of input/output from the system.  
* * Interactions: Display – Dashboard, and Data – Participant, Data – Daily Log, Data – Flag components.

* _Trigger Component_: 
This component will provide the more granular control for keybinding of specific keyboard keys, mouse keys, and presentation clickers.  
* * Interactions: Display – Dashboard, Display – Settings and Logic – IO. 

* _Import & Export Components_: 
This component will provide functionality for handling the import and export of data in a standardized form (eg: CSV, TSV) 
* * Interactions: Display – Settings, Display – Reporting and Display – Roster.

* _Test Component_:
This component will include functionality for debugging the application if it is ever needed. This will be available to the instructor only when in test mode.  
* * Interactions: Logic – IO, Logic – Trigger, Logic – Import & Export, and all components in the Data category. 

3. **Data** – The data category of this application will handle the easy access of the contained components. Its main purpose is to act as an interface between the Logic – IO component and the rest of the application. The data will help ensure data consistency for all components of this application.

* _Participant Data_:
Format participant records from the Display – Dashboard, Display – Roster, and Display – Reporting components with the correct parameters for the Logic – IO component to take over and vice versa.  
* * Interactions: Logic – IO, Display – Dashboard, Display – Roster, and Display – Reporting

* _Daily Log Data_:
Format the daily log records from the Display – Dashboard component with the correct parameters for the Logic – IO component to take over and vice versa.  
* * Interactions: Logic – IO, Display – Dashboard, Display – Roster, and Display – Reporting

* _Flag Data_: 
Flag Data: Format the flags records from the Display – Dashboard component with the correct parameters for the Logic – IO component to take over and vice versa.  
* * Interactions: Logic – IO, Display – Dashboard, Display – Roster, and Display – Reporting 

### Design Rationale

In this product we are approximating the MVC (Model-View-Controller) structure. The reasoning for choosing MVC for this application is that it allows for separation of concerns and workload between each major component. For example, all the Displays listed above could be changed with relative ease without needing to adjust anything in the Logic or Model categories. This will also make it easy to change out background services that help support this application such as moving to a sqlite3 database. This MVC structure will help with flexibility in the future. Being structured but flexible is one of the major design choices MVC assists with. Lastly, the MVC structure lends itself well to the task adding in security to ensure that this application performs its actions properly but does not expose participant information.

## Software Components

### Components

1. Dashboard – Provides the names of the students who are “on deck” 
* The dashboard gets the names from the queue and displays them on screen. The user can choose one of students while allowing actions such as “flag” or removing the student from deck which replaces that student with another from the queue.  

2. Settings – Allows user to modify what's on the display and the controls based on the instructor’s preference with reasonable limits.  
* The settings for the application will be saved in a separate file which the program will rely on to get information for the display and controls. 
* * Some options would be provided in terms what is displayed such as showing first names only or last names or both.
* Output file format for reports can be changed between CSV (comma separated values) and TSV (tab separated values). 

3. Reporting – Collected data from previous sessions of the application are organized for the instructor to view. 
* After each session, the report will be updated based on students' names and whether a student has a flag. Each session will be separated with the session’s date. 
* * Allow the instructor to see flags on students that the instructor may want to follow up with. 
* * Keeps logs of previous sessions which will include students who were “on deck” 
* * Allows the instructor to see which students were removed and at what time.

4. Roster – Keeps all the data that involves students' names and details which can be modified in-terms of adding/removing or editing students’ information. 
* All the students’ details will be derived from the roster. Other parts of the program will access the roster which will help generating the queue for the program.

5. I/O – Manages the program’s input and output from files, databases, and configurations.  
* The components that are in the data category will utilize this heavily

6. Trigger – Sends keystrokes for the program. 
* Based on the controls, the trigger component will send specific keystrokes that the program will receive and act on depending on the key and what its specified to do in the program. Useful for setting up external clickers or 3rd party devices.

7. Import & Export – Handles all files that are imported and exported. 
* Files that includes the roster and settings will be imported to the program, which will make it easier to modify. 
* Files that include daily logs and reports will be exported from the program to be viewed by the instructor.

8. App – Launches the program which triggers components to interact with each other. 
* Starts the program which enables it to display the dashboard for the instructor. 

9. Testing – Used for debugging purposes. 
* Allows development stages easier when identifying problems or to verify that the program works accurately.

10. Student – List of students' names. 
* Students’ names will be in a list to be used for the roster. It allows the instructor to easily modify the list by adding/deleting names.  

11. Daily Log – Record of logs for each session 
* Keeps record of action taken while the programming was running. Saves results in a separate file which helps in making the report. 

12. Flag – Optional function for the instructor to apply on specified students. 
* Each student that are “on deck” could be flagged by the instructor which will be shown in the daily log and the report.  
* The flag will be easily identified in the report next to the student name.

### Interface Specification
With this interface specification most of the methods and attributes here are just our best guess at this point. In theory things will work but we may be making modifications to this document as time passes and updating the specification that is currently down below. 

#### Work in progress adding these in

### Design Rationale

Let's go component by component and for right now the main thing that will be provided for the design rationale is its reason for existence. Over the development cycle of this project we will make modifications and adjust our rationale as we end up with challenges. However, this means that for now our rationale is only going to be for the creation. 

_General Themes_: 

These general themes will be referenced on the component specifics in the next section. 

1. A new component will be added if it allows for more separation of concerns in a reasonable way. 
2. A new component will be added if it allows for functionality to be generalized and reused multiple times 
3. A new component will be added if it will help future development challenges that might not be known. 

Component Specifics: 
1. Dashboard – The dashboard component really fits the first and third reasons listed under general themes. We want to ensure that its easily modified in the future, it will provide unique functionality from any other components (however it will rely on many other components) 
2. Settings – The purpose for existence for the settings display is to ensure that the user has some flexibility with using the application. In addition to reason one and two of the general themes section. 
3. Reporting – The purpose for existence for the reporting display is to allow the user to easily access all reports generated by the product. In addition to reason two of the general themes. 
4. Roster – The purpose for existence for the roster display is to allow the user to easily view and see changes 
5. I/O – The purpose for existence for the I/O component is to consolidate functionality mainly and prepare for implementing DRY code. In addition to reason one, two, and three of the general themes. 
6. Trigger – Reference reason two and three under the general themes section. 
7. Import & Export – The purpose for existence for the Import & Export component is to extend the functionality of the I/O to fix more specific use cases. These components are intended to handle mainly data processing and formatting rather than I/O. In addition to reason two and three of the general themes. 
8. App – The purpose for existence is to allow the bootstrapping of the application and prepare for future ease of use requirements. This will allow for an easy launch of this application. 
9. Testing – The purpose for existence is to provide a framework for providing diagnostics information during development and maintenance.  
10. Student – The purpose for existence is to provide data services specific to the student data structure. In addition to reason 1 of the general themes section. 
11. Daily Log – The purpose for existence is to provide data services specific to the daily log data structure. In addition to reason 1 of the general themes section. 
12. Flag – The purpose for existence is to provide data services specific to the flag data structure. In addition to reason 1 of the general themes section. 

### Alternative Designs

With the SDS put forward the main designs would come in the specifics of the modules and their implementation. This model should be resilient to the need for small/large changes with the correct planning and preparation. There are other ways which this model would be changed if the desired feature set was to be changed, such as removing the Trigger component if there was just the desire for a simpler button click on display. Another example would be that if there was a desire to add notes functionality that could easily be done by adding an additional model to process the data and connect it in with IO component. The intent with the design we have chosen is to allow for as much structured flexibility as possible.

## Dynamic Models of Operational Scenarios

#### Work in progress adding these to github.


## References
Faulk, Stuart. (2011-2017). CIS 422 Document Template. Downloaded from https://uocis.assembla.com/spaces/cis-f17-template/wiki in 2018. It appears as if some of the material in this document was written by Michal Young. 

IEEE Std 1016-2009. (2009). IEEE Standard for Information Technology—Systems Design— Software Design Descriptions. https://ieeexplore.ieee.org/document/5167255 

Parnas, D. L. (1972). On the criteria to be used in decomposing systems into modules. Commun. ACM, 15(12), 1053-1058.  

Burke, P., Martin, K., & Longtin, D. (2001, October 19). FOR A ONE RUNWAY AIRPORT/AIR TRAFFIC CONTROLLER SIMULATION. Retrieved January 15, 2020, from https://www2.rivier.edu/faculty/vriabov/CS552_SW_Design_Specification_Example.pdf 

Don't repeat yourself. (2019, December 18). Retrieved from https://en.wikipedia.org/wiki/Don't_repeat_yourself 

MVC Design Pattern. (2018, February 8). Retrieved from https://www.geeksforgeeks.org/mvc-design-pattern/ 

Unified Modeling Language (UML): An Introduction. (2019, April 1). Retrieved from https://www.geeksforgeeks.org/unified-modeling-language-uml-introduction/ 

UX Kits UML. (n.d.). Retrieved from https://stenciltown.omnigroup.com/stencils/ux-kits-uml/ 

Venners, B. (n.d.). All Programming is Maintenance Programming. Retrieved from https://www.artima.com/intv/dry.html 

Visual Communication Software To Make Pro Diagrams - OmniGraffle for Mac. (n.d.). Retrieved from https://www.omnigroup.com/omnigraffle/ 

## Acknowledgements

Acknowledge any sources used in your document and your project. 

This template builds slightly on a similar document produced by Stuart Faulk in 2017, and heavily on the publications cited within the document, such as IEEE Std 1016-2009. 