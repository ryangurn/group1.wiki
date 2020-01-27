# Software Requirements Specification

## Authors

| Authors |
| --- |
| A. Hornof (ajh) - 5/6/2019 |
| S. Wilson (spw) - 1/16/2020 |
| C. Ingram (cti) - 1/16/2020 |
| R. Gurnick (rg) - 1/15/2020 |
| N. Alkhateri (na) - 1/15/2020 | 
| A. Archer (aa) - 1/17/2020 | 

## SRS Revision History
| Date | Author | Description |
| --- | --- | --- |
|1/14/2020 | CTI/SW  | Initial modifications of the SRS document |
| 1/15/2020 | SW  | Added sections 2.3, 2.4, 2.5, 2.6 |
| 1/16/2020 | SW/AA | Continued Editing |
| 1/26/2020 | RG | Updating and adding specificity |

## The Concept of Operations (ConOps)

### Current System or Situation
Voluntary participation seems to be the norm in many classrooms today. A teacher will ask the class a question and then wait for a volunteer to answer it. If no student responds, then the teacher may either randomly choose a student to answer or answer the question themselves. Our team notes that using paper method while convenient it reduces the students faith in randomization. In most cases when instructors do cold call systems they will inadvertently select some of the same students over and over again without realizing. There do not appear to be any application that has the feature set which will be outlined below and in the Software Design Specification. 

### Justification for a New System
The problem that this application is attempting to fix is that many students are not engaged in the class and paper methods of randomizing students are not sufficient. The reason for developing this new system is an attempt to simplify the process of cold calling students and ensure randomization at the same time. That will help ensure that instructors are checking in with all students rather than an inadvertent subset. Moreover the application will help the instructor organize a variety of data that needs to be tracked and acted upon, thus reducing the workload on the instructor. 

### Operational Features of the Proposed System
Our proposed software will address the issues with the current system by not only selecting students in a fair and random manner but also by giving them an opportunity to warm up. The system will randomly shuffle all students into a queue each time it is started. The software will then show a list of the four students at top of the queue so that these students can prepare themselves to answer a question or otherwise participate. The advantage of this is that students are more likely to stay focused in class knowing they are going to be expected to participate, also by using software to randomly select students we eliminate any subconscious bias of the instructor. Another advantage to our proposed software is that it will provide a method to quickly and discreetly flag students for follow ups after class, giving more opportunities for student engagement. 

### User Classes
The users of the cold-call software will be both instructors and students alike, each filling a different role in the final system.
* We can assume that instructors will want a final product that is easy to use and will be quick to setup and interact with, as to maximize the amount of lecture time and minimize the amount of time interacting with the software. It’s hard to say how much technology the instructor is comfortable with, (besides owning a computer), so the simpler the software is, the better. 
* The students will also be passive users of the software as they are the ones the software is designed to engage. We can expect that they will understand technology well enough to be able to recognize their name or face when presented on a screen. 
* Administrators, developers and power-users alike will all have access to a test mode where they can interact with the system to test new features or work out bugs.

### Modes of Operation
There will be two modes of operation, the standard instructor mode and a test mode. The instructor mode is what will be used most often, it is what the instructor will be utilizing in the classroom. The test mode will be used just to test the functionality of the software. In either case the instructor will be the only person actively using the system under working conditions. 

### Operational Scenarios (Also Known as "Use Cases")
(From the SRS provided by Anthony Hornof for CIS422, 2020) 

_A. Day-to-day in-class usage_

**Preconditions:** An instructor wants to encourage students to participate in class discussions, is comfortable “cold calling” on students, wants to be egalitarian (treat students equally) with her cold-calling, and uses a computer as part of her in-class presentations.

1. The instructor arrives in the classroom for a lecture, connects her computer to the 		projector, opens Powerpoint, greets the class, announces the lecture topics, asks if anyone has any questions, and starts lecturing from the slides.
2. After lecturing for five minutes, the instructor wants to check in and see if students are understanding the material, and so she poses a question to the class. She waits ten seconds, but nobody answers.
3. The instructor recalls that she has the cold-call-assist software installed on her laptop, and so she searches her hard drive for the program (such as, on a Mac, by typing command-space and the name of the program). This entire step takes less than 5 seconds.
4. A list of four student names appears. They are “on deck” (as in baseball). Ideally, it is automatically positioned so that it minimally blocks the PowerPoint slide content, such as a horizontal list of names at the top of the display. The instructor switches the focus of the operating system back to the Powerpoint presentation, but the name window stays in front.
5. The instructor notes that none of these students were cold called at the beginning or the end of the previous lecture, reassuring her that the system re-jumbles the names between runs.
6. The instructor asks if any of the students in the list would like to answer the question. None volunteer, and so she cold calls on the third student in the list.
7. After the student responds, the instructor thanks the student and removes the student from the list in one of the following two manners:  
A. Arrow Key Input (preferred). (a) Press the left and right arrow keys to highlight the student’s name in the list. (b) Press a down arrow key to “drop” the name from the visible list without a flag, or (c) an up-arrow key to remove the name but also “raise” a flag for that student. 
8. The fourth student on the list moves into the third position. A new student’s name appears in the fourth position.
9. After class, the instructor reviews a list of students who responded to cold calls that day and notes a couple students who were flagged for one reason or another. She uses her mouse to copy from a list of preformatted strings of “Firstname Lastname ” that she can copy into the “To:” header of an email, and email encouragement to that student.

**Postconditions**: The system, though it is not running, is completely ready for its next usage.

_B. After class, the instructor reviews if any students might benefit from encouragement._

**Preconditions**: After class, in her office, the instructor knows that she did some cold calling in class that day, and that a student demonstrated special interest in a topic. She wants to email a conference paper on the topic to that student.  

1. After class, in her office, the instructor opens the daily log file and reviews its contents.
2. She sees the heading at the top of the file indicating that this is the daily log file for the coldcall-assist program.
3. She sees today’s date immediately under that heading, and then one line for each cold call that she made that day. Each line is formatted as follows: “<” “>” The is blank if there was no flag, and “X” if there was. Such as: X Fatima Patel
4. The instructor recalls that Fatima was breakdancing in class and did not hear when the instructor called on her, and wants to email a polite request to the student to practice her headspins outside of class. Or the instructor recalls that Fatima showed special interest in a topic, and wants to email a conference paper.
5. The instructor drags her mouse cursor across the portion of the line that includes the student’s name and email address in brackets, issues a “copy” command (such as using the right mousebutton), and then pastes the string into the “To:” header of her email client.
6. She composes and sends the email. 

**Postconditions**: The instructor is done with her after-class review. Students have been emailed.

_C. Adjust the contents of the system a week into the term._

**Preconditions**: The instructor needs to update the contents of the roster that is stored in cold-callassist but does not want to lose any of the data she already entered into the system.

1. The instructor exports the cold-call-assist roster into a tab-delimited file that is correctly formatted to be reloaded into the system later. She is confident that the exported file will not overwrite an existing file.
2. The instructor loads the tab-delimited file into Excel, adds some phonetic spellings based on what she learned from students in class, and exports from Excel into a tab-delimited file.
3. She issues a command to import the file into cold-call-assist. The system warns her that there is already data in the system and, before overwriting the data in the system, lists the students whose data will be changed in any manner (such as dropped from the roster, added to the roster, or any other change at all).

**Postconditions**: The instructor is ready for the next day of class, with current data.

_D. At the end of the term, the instructor reviews a summary of class participation_

**Preconditions**: The instructor wants to review a summary of each student’s performance across all of the times that each student was cold-called during the term.  

1. The instructor opens the summary performance file and reviews its contents.
2. She sees the heading at the top of the file indicating that this is the summary performance file for the cold-call-assist program, and headings for the “columns” in the tab-delimited file.
3. She sees a list of students with performance data after each student, each line formatted as: with a tab between each field, and a Unix linefeed at the end of the line. The list of dates includes all the days the student was cold-called, are formatted as YY/MM/DD, and are in chronological order.
4. The instructor imports the data into a spreadsheet and figures out an Excel formula that uses the two numbers at the start of each line to compute a cold-call participation score for each student. Now there are three numbers related to cold calls for each student.
5. The instructor imports all three numbers into Canvas so the students can see their cold-call performance for the term.

**Postconditions**: The instructor is done using the system for the term. Students have received feedback, the rewards of their preparation for being called-on in class. 

_E. Preparation at the start of the term._

**Preconditions**: The instructor, working in her office, prepares for the first day of class.  

1. The instructor logs on to Duckweb.  
2. The instructor downloads the student roster and reformats it into a tab-delimited file with a separate field for first name, last name, UO ID, and email address.  
3. The instructor opens up the student photo book for the class, and drags each photo to a “Photos” folder on her Macintosh. As she drags each photo, she replaces each filename with the student’s UO ID number, such as “950123456.jpg”.  
4. The instructor starts up the cold-call-assist program and does an initial import of the data into the system.  
5. The instructor reviews the data in the system for accuracy, reviewing students in alphabetical order by last name, either by flipping through them one at a time or by reviewing a photo roster that lists many students per page.

**Postconditions**: The instructor is ready for the first day of class. 

## Specific Requirements

### Must/Should/Could Have's

_Must Have_
* Instructor-System Interactions 
1. Call on students and remove them from the “on deck” list. Flag students if need be. 
2. Instructor should be able to input their own data into the system 
3. Instructor should be able to export files created by the system for reference 
* Display 
1. Both students and instructors need to easily see the UI 
* The student data will reside in a roster file adhering to a specified format 
* Student data will be stored in a queue 
* Exiting the System/Autosave (No lost data at the end of use) 

_Should Have_
* PowerPoint is the active application, but the Cold Call window is the foreground window. Keyboard input controls application. 
* Roster Input and Output 
1. Data is stored in roster files that are read and written to at each system open/close 
* Realistic Sample Data 
1. Test mode has sample data associated to make testing easier 
* System Startup (Double-Click) 
1. Application boots-up on a double click 
* A subsystem to test the main system with, available only to power-users from the command line 

_Could Have_
* Change-related requirements 
1. Easily change comma separated vs. space separated roster files 
* Random Distribution Verification Mode 
* A Photo-Based Name-Learning System 

### External Interfaces

(From SRS provided by Anthony Hornof, 2020) 

**Input Roster**:

The input roster is the file that will contain all information about the students. The system will have a command to input the file. It will be a plain text file formatted in the following way or else the system will not read the file and display a useful error message:
 
```<first_name><tab><last_name><tab><UO ID><email_address><tab><phonetic_spelling><tab><reveal_code><LF>```

The `<reveal_code>` will be used to indicate details about this entry, such as if the photo will be displayed to other students in the classroom.

`<LF>` is a Unix line feed character.  

The first line of the file, up until the first `<LF>`, will be a comment that is not modified by the system, both when reading from and writing to the file. 

**Student photo data**: 

Student photos will be kept in a folder, where each file is named the ID of the student pictured. They will be used to allow the professor to identify their students.

**Keystrokes**: 

The instructor will interact with the system using keystrokes. There may be some mouse interaction, but overall use of the system will be in keystrokes to indicate when a student has spoken or whether they have been flagged or not. Valid range of input would be up, down, left and right. 

**Output Roster**:

The system will have a command to export the class roster. When exporting a roster file will be generated with the current roster in the same format as the roster input file. This is so the instructor can easily adjust the roster in the middle of the term and reimport. 

**Log File Output**: 

After each usage of the software a plain text file with a log of the days cold calls will 

be generated. The top of the file will indicate that it is the log file and will include the date           generated so that it will be easily recognizable. Then for each cold call made that day there will be a line formatted as follows: 

```<response_code><tab><first_name><last_name> <<email_address>>```

The response code will be an “X” if the student was flagged and blank otherwise.

**Summary Performance File**: 

The system will export a file similar to the output roster that includes data about each student's performance in the class. This file will show students participation as well as flags the student received.

**Display Names (student view)**: 

During classroom-use, the system will output names on the screen in plaintext as to allow students to see if they are on-deck to contribute to class discussion. 

### Functions

**Inputs**:

* Roster files:
1. System will use Roster files to store student data that is inputted into system at each start-up. See input roster (3.1) for format. 
2. To check validity, the program will parse the input and catch any errors or discrepancies between the new file and previous files. See use case (3). 
* Student photo data
1. The student's photos will be stored in a manner that allows access by the system 
2. If the image is corrupted or does not exist, the program will continue without one
* Keystrokes
1. Instructor will interact with the system before, during and after class time using the keyboard or optionally a 3rd party clicker device if compatible. 
2. Only the keys with assigned event listeners will respond. No other keys will interact with the system as to avoid errors 

**Outputs**: 

* Roster Files:
1. System will write to a roster file at each event handled thus allowing no lost information on application close or computer crash.
2. Output based directly off the roster file data inputted at the system start plus marks for Cold Call events that happened while system was running.
* Summary Performance File:
1. System constantly adds to a file that can be accessed by instructor whenever they wish to review overall class performance.
2. System will write to the summary file at each event handled thus allowing no lost information on application close or computer crash.
* Names (Pictures ideally)
1. While in instructor mode, the system will output names of students. If the disk is full, or the output file cannot be written to for some reason, the system will continue outputting names without the record-keeping functionality. 

### Usability Requirements

(Taken in part from SRS provided by Anthony Hornof, 2020) 

1. Instructor Interaction

Call on students and remove them from the “on deck” list. 

The instructor can call on any student in the visible queue, and remove that student from the queue by pressing the left and right arrow keys. As soon as the first arrow key is pressed, some sort of simple highlighting will appear such as by simply inverting the text (to white on black).  

If the left arrow key is pressed, the highlighting starts at position 1.  
If the right arrow key is pressed, the highlighting starts at position 4.  

For example, if the following students are currently visible in the queue, and the left arrow key is pressed, the highlighting starts like this:  

      ```**Maria Diego**   Anna Cavendish    Yunfeng Zhang    Aniyah Jackson ``` 

Pressing the right-arrow key moves the highlighting to the right, and it does not cycle back around to position 1. Pressing the down arrow key removes highlighted name from the list, and pushing the up arrow key removes it and sets a flag for that removal instance.  

All of the names on the list shift to the left, and a new name appears at position 4. 

2. PowerPoint is the active application, but the Cold Call window is the foreground window.

For the instructor to have full control over course presentations (PowerPoint, Firefox, etc.), the Cold Call system must sit in the background. However, for its window to be seen, it must sit in the foreground of these other applications. Through all of this, Cold call also needs to be listening for the keystrokes specified above, even though it is the background application. 

3. Display (Class View)

A compact horizontal list of names that appears on the screen above lecture materials. The very top of the window showing the student names should be configured as follows: 

     ```Next Student: <first> <last>   <first> <last>   <first> <last>   <first> <last>``` 

This way, provided that the very top of the display is visible to students, everyone can see who is up next and who is “on deck”. 

4. Roster Files

All data is available for edit and upload/download by the instructor at any given time. If data is not available, software continues running with what data remains. 

### Performance Requirements

(From the SRS provided by Anthony Hornof, 2020) 

It must be possible to start the system by double-clicking on an application that has a unique application name. That is, it cannot require the opening of a Terminal window and the typing of a command at the command line.  

The system must start up within one second of double-clicking on the icon.  

At startup, and while using the system, the system should not generate any error messages that interfere with the running of the program, such as by putting a “modal” dialog box that requires user input to proceed. The system will always forge ahead as best as it can. For example:  

(a) If, during execution, the program can suddenly no longer read from disk, the program will work with a copy of the roster that was already loaded into memory.  
(b) If, during execution, the program can suddenly no longer write to disk, such as if the disks full, the program will still provide a continuous random list of names for cold-calling but not write any logging information to disk.  
(c) If the program cannot find a file that is expected to exist, such as to append data to that file, the program will create a new file with an appropriate name and use that file but will never overwrite an existing disk file. At system startup, the random number generator will be re-seeded with a different seed 

While the system is running, new names should be populated immediately either at start-up, or whenever a name is called and subsequently dropped from the list.

### Software System Attributes

Overall, this software must be robust and reliable. The main users of the system, the instructors, will quickly give it up if it hinders the time and quality of their lectures instead of adding value to them. Because of this, our goal is for the software to continue running without pause in a variety of edge cases including incorrect roster files, full or empty hard drives or missing information.  

Security and privacy are also attributes to be considered. Our software will be generating files full of personal student data including names, ID’s, pictures and email. Because of this, we will need to make sure the files outputted are kept to a minimum. This, as well as only displaying relevant information to other classmates during lecture, make up the extent that the software will consider security and privacy.  

The instructor will need to maintain and update the software throughout the term, as well as enter and remove student data at the beginning and end of the term as outlined in the use cases in section 2.6 of this SRS. Because of this, maintainability will be implemented through a few means. The instructor will have access to the roster files at any given time and will be able to make edits to the information at any given time. With this system, adding a new terms class to the system is as easy as deleting a file and adding in a new one. With this, the software should be easy for instructors to maintain. 

Regarding the testability of the software, we will include the addition of a test display for power-users to debug with. This should allow development of a final product, and maintenance of the final product to allow easy testing and debugging.

## References

Software Requirement Specification (SRS) for a Classroom Cold-Call Assist Software Program (A. Hornof, 2020) 

## Acknowledgements

This template builds on a similar document template produced by Anthony Hornof in 2020, which was based slightly off a similar document by Staurt Faulk in 2017, and heavily on the publications cited within the document, such as IEEE Std 1362-1998 and ISO/IEC/IEEE Intl Std 29148:2018. 