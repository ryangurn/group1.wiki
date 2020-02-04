Authors:

* (Group 1)
* Alex Archer
* Naser Alkhateri
* Ryan Gurnick
* Cory Ingram
* Sean Wilson



Priority credit to:

Alex Archer- 01/23/20  Creation

Ryan Gurnick- 02/02/20  Last Updated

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
| 2/01/2020 | aa | Second Draft Started |
| 2/02/2020 | aa | Adding UML's, section 4 |

## System Overview

Cold Call Assist is python program designed to ease the burden of choosing students in class at random to speak in a cold calling fashion. Students are selected in an unbiased and randomized manner and loaded “on-deck” to be called upon. A python GUI library tkinter is used to display the students and allows for several interactions including marking a call successful or marking it for review later. A Student and Roster class hold student information in a StudentQueue data structure that reads from a comma or tab separated document. Several settings and configuration options are available for the user to  manipulate including color settings, image display settings and key  bindings and headers. StudentQueue logic ensures the students are randomly selected fairly with careful  consideration to power off and exit states. Cold Call Assist will also  export daily and term reports to help summarize activity. The main user  is expected to be the instructor of a class who uploads the associated  CSV or TSV class roster in order to run the program.

## Software Architecture

### Components

1. **Display Manager** – This includes all the code that is required to display a user-friendly GUI to the user of this product. Designed in python 3.7 using the tkinter library. Manages and shows the user interactions with the “on deck” students. Some examples of components managed are below with a brief description: 
* _Dashboard_:
  This Component includes the “on deck” list, with information such as the students first and  last name. This component will also act as the center of action to help  connect all the other components together visually. Displays several menus for various settings in conjunction with the Configuration Manager.
  * Interactions: StudentQueue, Configuration Manager, Import, Export, Roster  


2. **Roster** – The logic of this component will handle the Roster of Student objects and how it is imported to be shown by the Display Manager or exported for the user. Designed in python using standard library. Contains the data structure for a Roster object of Student objects.

* _*Import*_:
  This component is meant to handle importing data from the user prepared CSV or TSV data file containing student  information into a Roster object of Student objects.
  * Interactions: Interactions: Configuration Manager, StudentQueue 

* _Export_: 
  This component is meant to handle the exporting of the Roster of Students into a user configurable CSV or TSV end of term report.
  * Interactions: Configuration Manager, StudentQueue 


3. **StudentQueue**– A queue data structure that specifically works with a Roster of Student objects. The StudentQueue ensures that on deck Students are in appropriately random order. StudentQueue also generates a daily log of Student interactions with a given Roster based on when a Student is removed from being on deck. 

* _Randomizer_:
  Students must be in appropriately random order and not be favored or disfavored  unfairly by having been on deck during exit states. The front half of  the queue is randomized, and the deck of students is selected from this  pool. Students that are removed from being on deck are returned to the  second half of the queue. StudentQueue will ensure Students from a Roster are in random order before being handed to the Display Manager to be shown. 
  * Interactions: Configuration Manager, Display Manager, Roster

* _Data Saving_:
  Student interaction data must also be saved at any given point so that a  Student is not ignored or kept in the queue unfairly. A portion of StudentQueue is dedicated to storing data in the event of a power off or exit command by holding a temporary queue.
  * Interactions: Configuration Manager, Roster

* _Daily Log_: 
  As Students are removed from being on deck a daily log is generated that records the activity.
  * Interactions: Configuration Manager, Display Manager

4. **Configuration Manager**– Many settings have been designed to be user configurated including hotkeys,  path settings for file import and export, color settings and more as  defined by the app.ini file. The configuration manager is simply  applying those settings to the program logic. 

### Design Rationale

In this product we are approximating the MVC (Model-View-Controller)  structure. The reasoning for choosing MVC for this application is that  it allows for separation of concerns and workload between each major  component. For example, all the Display Manager components listed above could be changed with relative ease without needing to adjust anything in the StudentQueue or Roster data structures. This MVC structure helps with flexibility in the future by making it easy to change out background services that help support  this application such as perhaps moving to a sqlite3 database of  students. Being structured but flexible is one of the major design choices MVC assists with. The model also allows us to provide serval user changeable settings and configurations easily. Lastly, the MVC structure lends itself well to the task adding in  security to ensure that this application performs its actions properly  but does not expose participant information needlessly.

## Software Components

### Components

1. **Roster.py** – This module is designed to store the Roster and Student class data structures. 

   ![Fig 2. UML of Roster.py](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFO6Y6FHQO6S34VCY72SJ6KVWXLEL%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=784&height=476&action=Access)

   Fig 2. “UML of Roster.py” 

   1.  *Student:* The student class is designed to be a representation of a student and  contains identifying information such as their name, contact info and  data associated with their activity within the program. 
      1. \_\_init\_\_ : The initialization function for the class. 
         First : First name of student in String form. 
         Last : Last name of student in String form. 
         ID : ID number of student in String form. 
         email : Email address in String form. 
         phonetic : Phonetic spelling of name in String form. 
         reveal : Toggle to reveal pictures of student. Boolean. 
         noFlag : Integer number of times student was flagged for review in String form. 
         noCalled : Integer number of times student was called on deck 
      2. \_\_repr\_\_ : The representation of the object. 
         Returns a string containing the students Name and ID. 
   2.  *Roster*: A Roster formally is a grouping of Student objects. It is a simple list of Student objects. There is an import function to turn a CSV or TSV of student information into a Roster of associated Student objects.  Similarly, there is an export function to take the program’s working  Roster and export it to a CSV or TSV. 
      1. \__init__ : The initialization function for the class. 
         **Args**: 
         students : List of Student objects. 
      2. import_roster : Function to import CSV or TSV file into a Roster object of Student objects. 
         **Args**: 
         filename : A String location of where the file to be imported is stored. 
      3. export_roster : Function to export the Roster object into a CSV or TSV of student listings by row. 
         **Args**: 
         filename : A String location of where the file is to be exported. 
         dlm : “Delimiter”, a String that allows the export function to write CSV or TSV by changing the delimiter. 
      4. export_term_report : Function to export a summary of each student’s activity in terms of  total times called on deck and times flagged for review. Exports the  Roster object stored within the program.  
         **Args**: 
         filename : A String location of where the file is to be exported. 
         dlm : “Delimiter”, a String that allows the export function to write CSV or TSV by changing the delimiter. 

   #### Design Rationale

   We felt that having a Student object to hold student information, and a  Roster object to hold Student objects was a natural first step.  Importing and exporting have the added challenge of having to  differentiate between comma and tab separated values. We chose to use a  global delimiter to that can be passed to functions to solve the issue  of accidentally reading or writing the wrong type. The export function  is also a relatively straightforward process of then copying the student information from the Student object back into a CSV or TSV. The only  confusing aspect is that “noCalls” is the number of times the student was placed on deck while “noFlags” is the number of times the student was flagged for review. A student with a high “noFlags” score would therefore be a student who needs special consideration for attendance issues or for academic help. 

2. **Main.py** – Main contains the Display Manager feature of our program. Designed with the python standard library tkinter. Overall Main simply contains the tkinter elements that are necessary to display to the user and to accept input necessary to manipulate the on deck Students in the queue. Many aesthetic features are user configurable through the menus provided. Since there is only one class object there it is broken into informal sections that define their behavior. 

   ![Fig2 Main.py UML Diagram](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFO5R5AJGFYODJBG2KN35ODFP3MQ5%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=771&height=344&action=Access)

   Fig2. “Main.py UML diagram”

   1. *coldCallGui*: This class contains all of the tkinter elements necessary to display the on deck students to the user and to accept input from the user to manipulate the on deck students. The initialization of the class is where many settings are defined and where the tkinter frames and labels are packed together. **(Note strong interactions with StudentQueue functions)**
      1. importRoster : Menu function to allow the User to open a dialog box to the path of the Roster file they would like to import. Uses StudentQueue to then create and load students into a que. A Deck of Students is selected and put into the associated tk elements for display.  
         Args : None 
      2. openDatafile : Menu function to open the data file as a sort direct shortcut. 
         Args : None 
      3. openDailyLog : Menu function to open the daily log as a sort of direct shortcut.
      4. exportcsv : Menu function to call Roster.export_roster function with CSV delimiter. Returns nothing. Exports a .csv roster. 
         Args : None 
      5. exporttsv : Menu function to call Roster.export_roster function with TSV delimiter. Returns nothing. Exports a .tsv roster. 
         Args : None 
      6. exporttxt : Meny function to call Roster.export_roster function with TXT delimiter. Returns nothing. Exports a .txt roster. 
         Args : None 
      7. usePics : Menu function to toggle the display of student pictures on and off. Adds in the necessary tk elements containing images to the dashboard. Returns nothing. 
         Args : None 
      8. path2image : A function that returns the String value representing a Student object’s associated image. Allows the display manager to show a Students image if specified and/or available. 
         Args:
         student : A Student object.
      9. leftKey : A event catching function that reacts when the user presses the left arrow key. This key can be changed in in user settings but the function is to move left across the grid of on deck students. Returns nothing. 
         Args: 
         event : Tkinter library event that represents a keystroke.  
      10. rightKey : A event catching function that reacts when the user presses the right arrow key. This key can be changed in in user settings but the function is to move right across the grid of on deck students. Returns nothing. 
          Args: 
          event : Tkinter library event that represents a keystroke.  
      11. upKey : A event catching function that reacts when the user presses the up arrow key. This key can be changed in in user settings but the function is to remove a student from being on-deck successfully. Returns nothing. 
          Args: 
          event : Tkinter library event that represents a keystroke 
      12. downKey : A event catching function that reacts when the user presses the down arrow key. This key can be changed in in user settings but the function is to remove a student from being on-deck and flag them for later review. Returns nothing. 
          Args: 
          event : Tkinter library event that represents a keystroke 

   #### Design Rationale

   Tkinter as a library provides an extremely easy to use GUI framework. In particular we used tkinter to quickly add menu options for already existing functions to improve the user experience. The labels and assets for images and text are extremely easy to manager through tkinter’s build in packing system. The heavy lifting so to speak was done for us. We added the configuration options to change nearly every key binding and file path option as well increase accessibility and portability. 

3. **StudentQueue.py** – StudentQueue holds the logic for manipulating the Roster of Student objects in a queue. It ensures that students are selected fairly and randomly.  Careful consideration is made to ensure that intermediate states are  saved so that no student is removed from the deck and put at the end of  the que or left at the head of the que unfairly. 

   ![Fig 3. “UML of StudentQueue.py](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFO3UXJKIY6HSDVAI4H4HW7Z4QZGW%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=751&height=819&action=Access)

   Fig 3. “UML of StudentQueue.py 

   1. students_list : Function to read a data file of Students or a temporary Queue made in an interrupt state into a List. 
      Args:  
      filename : A string path to the datafile or queue. 
      startbool : A Boolean to differentiate if the user is actively changing the file or not. 
   2. create_queue : Function to take the list generated by students_list and put it into a Queue.  
      Args: 
      list : A List of Student objects made by student_list function. 
   3. randomizer : function to accept a List of Students and randomize the first half and returns the List. Ensures students are chosen at random.  
      Args: 
      studentList : a List of Student objects. Generated by students_list. 
   4. export_queue_during : A function to export the current stage of the queue after each change. This is done to prevent data loss in the case of a power outage or the program is not closed properly. It updates the Queue’s associated CSV or TSV  
      Args: 
      studentQ : A Queue of Student objects. Generated by create_queue. 
      deck : A list of four Students chosen from the StudentQueue 
   5. export_queue_after : A function designed to export the working stage of the queue before a successful exit code. This saves the queue order and flagging information so that students are equally called upon. 
      Args:  
      studentQ : A Queue of Student objects. Generated by create_queue. 
      deck : A list of four Students chosen from the StudentQueue 
   6. remove_students : A function to remove a Student from being on deck, returning them to the Queue and adding a new Student to be on deck. A daily log is kept of each interaction. A student can be removed from being OnCall without a flag (generally a non-negative interaction) or be removed with a flag. The flag increments a counter. A larger number of flags would indicate a student is a good  candidate for after class discussion and mentoring due to poor performance or attendance issues. 
      Args: 
      s_num : An integer that represents an Index to account for a particular student.  
      deck : A list of four Students chosen from the StudentQueue 
      studentQ : A Queue of Student objects. Generated by create_queue. 
      flag : A Boolean that distinguishes between a flagged or not flagged removal. 
   7. deck_to_queue : A function that returns the Students that are on deck back into the StudentQueue. Students “On Deck” are not part of the queue until they are returned.  
      Args: 
      studentQ : A Queue of Student objects. Generated by create_queue. 
      deck : A list of four Students chosen from the StudentQueue 
   8. on_deck : A function that returns a deck which is a List of four Student objects chosen from the StudentQueue. 
      Args: 
      studentQ : A Queue of Student objects. Generated by create_queue. 

   #### Design Rationale

   The logic is designed to try and manipulate the base classes in the program which is a Roster of Student objects. We decided to use the standard  library queue and randomizer features to assist in keeping students  ordered. We opted to use a temporary file to store a copy of the StudentQueue as it is being interacted with such that we don’t lose any data during  power off or unexpected exit states. This allows us to ensure that no  student is constantly available to be on deck or unfairly removed from being on deck and  returned to the end of the queue. The downside to this decision is we  have created a tightly coupled file to account for these changes. Any  user change to this temporary file will corrupt the Roster and Queue. Ideally we would have a system to catch these types of user errors. We hoped to reduce some of these user issues by offering a  configuration file to allow some settings to be changed, including the  locations and headers of the data files.  



### Previous and Alternative Designs  

This section outlines our previous design solutions and our initial static diagram.  

_General Themes_: 

These general themes will be referenced on the component specifics in the next section. 

* A new component will be added if it allows for more separation of concerns in a reasonable way. 
* A new component will be added if it allows for functionality to be generalized and reused multiple times 
* A new component will be added if it will help future development challenges that might not be known. 

Component Specifics: 

1. **Dashboard** – The dashboard component really fits the first and third reasons  listed under general themes. We want to ensure that its easily modified  in the future, it will provide unique functionality from any other  components (however it will rely on many other components)
2. **Settings** – The purpose for existence for the settings display is to ensure that  the user has some flexibility with using the application. In addition to reason one and two of the general themes section. 
3. **Reporting** – The purpose for existence for the reporting display is to allow the  user to easily access all reports generated by the product. In addition  to reason two of the general themes. 
4. **Roster** – The purpose for existence for the roster display is to allow the user to easily view and see changes 
5. **I/O** – The purpose for existence for the I/O component is to consolidate  functionality mainly and prepare for implementing DRY code. In addition  to reason one, two, and three of the general themes.
6. **Trigger** – Reference reason two and three under the general themes section. 
7. **Import & Export** – The purpose for existence for the Import & Export component is to *extend* the functionality of the I/O to fix more specific use cases. These  components are intended to handle mainly data processing and formatting  rather than I/O. In addition to reason two and three of the general  themes. 
8. **App** – The purpose for existence is to allow the bootstrapping of the  application and prepare for future ease of use requirements. This will  allow for an easy launch of this application. 
9. **Testing** – The purpose for existence is to provide a framework for providing  diagnostics information during development and maintenance. 
10. **Student** – The purpose for existence is to provide data services specific to the student data structure. In addition to reason 1 of the general themes  section. 
11. **Daily Log** – The purpose for existence is to provide data services specific to the daily log data structure. In addition to reason 1 of the general themes section. 

![Old Static Model](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFOZK43XTZJTVRFEJNSYMX7WPEVLW%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=958&height=440&action=Access)

## Dynamic Models of Operational Scenarios

1. ![Fig 5. "Use Case A from ICC SRS Section 2.6"](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFO3VK2ULPCOQPNC3ACO4I6N7F4YI%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=295&height=276&action=Access)
   1. **Fig 5. “Use Case A from ICC SRS Section 2.6”**
2. ![Fig 6. “Use Case B from ICC SRS Section 2.6”](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFO2SMRMNUFGF5RGJHC66G7G7SMVA%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=292&height=272&action=Access)
   1. **Fig 6. “Use Case B from ICC SRS Section 2.6”**
3. ![Fig 7. “Use Case C from ICC SRS Section 2.6” ](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFO5WJFXZ2EYBY5B2XUF6KWRGFBBK%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=441&height=269&action=Access)
   1. **Fig 7. “Use Case C from ICC SRS Section 2.6” **
4. ![Fig 8. “Use Case D from ICC SRS Section 2.6”](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFO5LNNSD7C7R5VGJV5O7ALJILZBT%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=178&height=310&action=Access) 
   1. **Fig 8. “Use Case D from ICC SRS Section 2.6”**
5. ![Fig 9. “Use Case E from ICC SRS Section 2.6”](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFO56QP4Z2NP6HBH3OQAVYOQPEONC%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=441&height=269&action=Access)
   1. **Fig 9. “Use Case E from ICC SRS Section 2.6”**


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

This template builds slightly on a similar document produced by Stuart Faulk in 2017, and heavily on the publications cited within the document,  such as IEEE Std 1016-2009. 

We bundle our program with config.py which is a configuration module developed and distributed by Ramakrishnan Durairajan in the University of Oregon CIS 322 Software Architecture class. We acknowledge and thank him for his extremely portable module. 

Images designed in OmniGraffe with the appropriate license to Ryan Gurnick are released under Creative Commons if appropriate. 

Images designed in draw.io (Atlassian) are released under Creative Commons if appropriate. 

We are thankful for the numerous content creators and question answerers on the internet who assist us with our programming learning. 