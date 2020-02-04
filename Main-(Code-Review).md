Authors:

* (Group 1)
* Alex Archer
* Naser Alkhateri
* Ryan Gurnick
* Cory Ingram
* Sean Wilson

Priority credit to:

Alex Archer- 01/27/20  Creation

Ryan Gurnick - 02/02/20 Last Updated

***

```python
#
# Sean Wilson - 1/20/20, Reviewed Alex Archer - 1/21/20
# -GUI prototype v1.0
# -Group1 cis422 @ U of O W'20
# 

#-------------------------------------------------------------------------------

# imports
from tkinter import *

#-------------------------------------------------------------------------------
#---GUI Class-------------------------------------------------------------------
#-------------------------------------------------------------------------------

class coldCallGui: 
    # Is this what we want to name the class? 
	# Does it matter if we change this now or later? (It does not appear to matter all to much!)
    
#-------------------------------------------------------------------------------
#---Initializer-----------------------------------------------------------------
#-------------------------------------------------------------------------------

    def __init__(self):

        
        # I like that we are noting this is for testing... I am also glad that we have removed this in bringing the different components together
        
        # !!! TODO: FOR TESTING PURPOSES ONLY !!!
        self.head = -1
        # self.queue = ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11"]
        # self.max = 11
        self.queue = ["Alex Archer", "Naser Alkhateri", "Cory Ingram", "Ryan Gurnick", "Sean Wilson"]
        self.max = 5
        # !!! TODO: FOR TESTING PURPOSES ONLY !!!

        # main window
        self.main = Tk()

        # used to determine which student select is on
        self.select = 1

        # I like that this geometry is easy to change, lets consider setting the width using the system width. I think we have already made this adjustment.
        
        # size of main window (short and wide for top of screen)
        self.main.geometry("1500x200")
        self.main.title("Welcome to Cold-Call Assist")

        # the handling of the different frame is awesome. In future versions of this we should consider generalizing this code and functionality.
        
        # 4 frames for the 4 students on deck
        self.left = Frame(self.main, borderwidth=2, relief="solid")
        self.right = Frame(self.main, borderwidth=2, relief="solid")
        self.left2 = Frame(self.main, borderwidth=2, relief="solid")
        self.right2 = Frame(self.main, borderwidth=2, relief="solid")

        # string variables to store student names
        self.n1 = StringVar()
        self.n2 = StringVar()
        self.n3 = StringVar()
        self.n4 = StringVar()

        # names are set with the .set() command, queueTest() finds next name in queue
        self.n1.set(self.queueTest())
        self.n2.set(self.queueTest())
        self.n3.set(self.queueTest())
        self.n4.set(self.queueTest())

        # select autmatically starts at the first student, so highlight student1
        self.left['bg'] = 'yellow'

        # labels to be filled with student names
        self.label1 = Label(self.left, textvariable = self.n1)
        self.label2 = Label(self.right, textvariable = self.n2)
        self.label3 = Label(self.left2, textvariable = self.n3)
        self.label4 = Label(self.right2, textvariable = self.n4)
        self.label1.pack()
        self.label2.pack()
        self.label3.pack()
        self.label4.pack()

        # adding responive scaling to the columns
        self.left.pack(side="left", expand=True, fill="both")
        self.right.pack(side="left", expand=True, fill="both")
        self.left2.pack(side="left", expand=True, fill="both")
        self.right2.pack(side="left", expand=True, fill="both")

        # seems like keybinding is very simple but not global to macOS. It appears that it will only work when the window has focus. (Think of potential solutions to this, would we need third party libraries to deal with this?)
        
        # keybinding the arrows to their functions
        self.main.bind('<Left>', self.leftKey)
        self.main.bind('<Right>', self.rightKey)
        self.main.bind('<Up>', self.upKey)
        self.main.bind('<Down>', self.downKey)

        #main window loop initiaition
        self.main.mainloop()

#-------------------------------------------------------------------------------
#---Queue Function for Testing--------------------------------------------------
#-------------------------------------------------------------------------------

	# I am glad to see that this has already been removed in the next version. This was a great way to test but has been replaced by the StudentQueue as far as I can see.
    def queueTest(self):
        # iterates through the queue and loops back around at the end
       	# nice and simple solution
        if ((self.head + 1) >= self.max):
            self.head = 0
        else:
            self.head += 1
        return self.queue[self.head]

#-------------------------------------------------------------------------------
#---Key-Binding Functions-------------------------------------------------------
#-------------------------------------------------------------------------------

    def leftKey(self, event):
        print ("Left key pressed")

        #reset all colums color to white
        self.left['bg'] = 'white'
        self.right['bg'] = 'white'
        self.left2['bg'] = 'white'
        self.right2['bg'] = 'white'

        #if select not on leftmost student, move select left
        if(self.select != 1):
            self.select -= 1

        #recolor the frame the select is now on
        if (self.select == 1):
            self.left['bg'] = 'yellow'
        if (self.select == 2):
            self.right['bg'] = 'yellow'
        if (self.select == 3):
            self.left2['bg'] = 'yellow'
        if (self.select == 4):
            self.right2['bg'] = 'yellow'

#-------------------------------------------------------------------------------

    def rightKey(self, event):
        print ("Right key pressed")

        #reset all colums color to white
        self.left['bg'] = 'white'
        self.right['bg'] = 'white'
        self.left2['bg'] = 'white'
        self.right2['bg'] = 'white'

        #if select not on rightmost student, move select right
        if(self.select != 4):
            self.select += 1

        #recolor the frame the select is now on
        if (self.select == 1):
            self.left['bg'] = 'yellow'
        if (self.select == 2):
            self.right['bg'] = 'yellow'
        if (self.select == 3):
            self.left2['bg'] = 'yellow'
        if (self.select == 4):
            self.right2['bg'] = 'yellow'

#-------------------------------------------------------------------------------

    def upKey(self, event):
        print ("Up key pressed")

        #indicate the selected student was selected by coloring frame green
        # TODO: here is where the name will be swapped w/ next student in queue
        if (self.select == 1):
            self.n1.set(self.queueTest())
            self.left['bg'] = 'green'

        if (self.select == 2):
            self.n2.set(self.queueTest())
            self.right['bg'] = 'green'

        if (self.select == 3):
            self.n3.set(self.queueTest())
            self.left2['bg'] = 'green'

        if (self.select == 4):
            self.n4.set(self.queueTest())
            self.right2['bg'] = 'green'

#-------------------------------------------------------------------------------

    def downKey(self, event):
        print ("Down key pressed")

        #indicate the selected student has been flagged by coloring frame red
        # TODO: here is where the name will marked as flagged
        if (self.select == 1):
            # TODO: flag student1
            self.n1.set(self.queueTest()) # ensure that the record is removed when the downKey is pushed
            self.left['bg'] = 'red'

        if (self.select == 2):
            # TODO: flag student2
            self.n2.set(self.queueTest()) # ensure that the record is removed when the downKey is pushed
            self.right['bg'] = 'red'

        if (self.select == 3):
            # TODO: flag student3
            self.n3.set(self.queueTest()) # ensure that the record is removed when the downKey is pushed
            self.left2['bg'] = 'red'

        if (self.select == 4):
            # TODO: flag student4
            self.n4.set(self.queueTest()) # ensure that the record is removed when the downKey is pushed
            self.right2['bg'] = 'red'

#-------------------------------------------------------------------------------

if __name__ == '__main__':
    Gui = coldCallGui()

#-------------------------------------------------------------------------------
```

## Notes

1. I love how simplistic the code is compared to what we documented originally in the SDS. This allows for ease of development for the future. 
2. There are a variety of places where there are pieces of testing functionality which are wonderful to see in this prototype and we should work to remove that and replace it will the adequate connection to the integrated components.
3. Ensure that the code continues to be readable and most importantly the variable names are concise but descriptive. 