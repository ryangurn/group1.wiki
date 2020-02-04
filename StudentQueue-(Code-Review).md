Authors:

* (Group 1)
* Alex Archer
* Naser Alkhateri
* Ryan Gurnick
* Cory Ingram
* Sean Wilson

Priority credit to:

Alex Archer - 01/27/20 Created

***

```python
# Basic Queue data structure to interact with Student and Roster objects.
# Author Naser. Reviewed by Alex Archer 
# Docstrings added by Alex Archer

#Imports from std library
import queue
import Roster
import random
import os
import csv
import copy
#os.path.isfile('./queue.csv')

#check which file to start
#returns a queue containing students to be 

def students_list():
        """
        Checks to see if there is an active Roster or if it needs to import a Roster. Then randomizes the Students in the Roster. Returns list of Students.
        Args:
        None
        """
    student_roster = Roster.Roster()
    isQueue = os.path.isfile('./queue.csv')

    #checks if there is an active and updated queue file
    if isQueue:
        student_roster.import_roster('queue.csv')
    else:
        student_roster.import_roster('csvtest.csv')
            #send list to randomizer
        student_roster.students = randomizer(student_roster.students)
    return student_roster.students

def create_queue(list):
        """
        Takes a list and returns a queue
        Args:
        list - a list to be converted to a queue
        """
    studentQ = queue.Queue()
    
    for i in range(len(list)):
        studentQ.put(list[i])
    return studentQ

def randomizer(studentList):
        """
        Randomizes the first half of a Roster's Students with shuffle to provide a randomized list for the queue. Returns a list.
        Args:
        studentList - a list of Students
        """
    first_half = len(studentList) // 2
    tempList = []
    for i in range(first_half):
        tempList.append(studentList[i])
    
    random.shuffle(tempList)
    for i in range(first_half):
        studentList[i] = tempList[i]

    return studentList

def export_queue_during(studentQ,deck):
        """
        A function to save data as the queue is being updated to the CSV. 
        Args:
        studentQ - a queue of Students.
        deck - A student "on deck", one of four randomly chosen student entries in a list.
        """
    #places on deck at the start of the queue.csv
    #to keep same students on deck for next use
    tempQ = queue.Queue()
    tempQ.queue = copy.deepcopy(studentQ.queue)
    size = tempQ.qsize()
    with open('queue.csv', 'w') as csvfile:
        filewriter = csv.writer(csvfile)
        #filewriter.writerow(['First', 'Last','UO ID','Email','Phonetic','Reveal'])
        for d in range(4):
            filewriter.writerow([deck[d].first, deck[d].last,deck[d].ID,deck[d].email,deck[d].phonetic,deck[d].reveal])
        for i in range(size-4):
            out = tempQ.get()
            filewriter.writerow([out.first, out.last,out.ID,out.email,out.phonetic,out.reveal])

def export_queue_after(studentQ):
        """
        A function to save the queue after it's been updated. Doesn't return anything, writes output.
        Args:
        studentQ: a queue of Students
        """
    size = studentQ.qsize()
    with open('queue.csv', 'w') as csvfile:
        filewriter = csv.writer(csvfile)
        #filewriter.writerow(['First', 'Last','UO ID','Email','Phonetic','Reveal'])
        for i in range(size):
            out = studentQ.get()
            filewriter.writerow([out.first, out.last,out.ID,out.email,out.phonetic,out.reveal])

def remove_student(s_num,deck,studentQ):
        """
        Takes the s_num student a deck out of of the queue and places them at end. Adds new student into the queue. 
        Returns a deck which is a list of exactly 4 students.
        Args:
        s_num - student number index
        deck - a list of Students on deck. Exactly 4 students.
        studentQ - a queue of students
        """    
    #decrement for list's index
    s_num -= 1
    deck[s_num] = studentQ.get()
    studentQ.put(deck[s_num])
    
    return deck

def on_deck(studentQ):
        """
        A function to grab Students from studentQ and and place them at the end of a queue. 
        Returns a tuple(?) of 4 student objects.
        Args:
        studentQ - a queue of Students.
        """
    student1 = studentQ.get()
    student2 = studentQ.get()
    student3 = studentQ.get()
    student4 = studentQ.get()
    #places those students end of the queue
    studentQ.put(student1)
    studentQ.put(student2)
    studentQ.put(student3)
    studentQ.put(student4)
    return student1, student2 , student3, student4
```