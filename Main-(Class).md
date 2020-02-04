Authors:

* (Group 1)
* Alex Archer
* Naser Alkhateri
* Ryan Gurnick
* Cory Ingram
* Sean Wilson

Priority credit to:

Ryan Gurnick- 02/02/20  Creation

Ryan Gurnick - 02/03/20 Last Updated

## Purpose

The purpose for this class is to provide functionality for the Display Manager feature set. Overall the system is broken down into a set of event driven functions that allow the main class to operate and change the Display Managers various states. This ensures that there is a visual interface for observing the 'on-deck' portion of the queue, which is the 4 at the front of the queue after being shuffled. 

## Code Review 

1-27-20 - [GuiPrototype.py](https://github.com/ryangurn/group1/wiki/Main-(Code-Review)) - AA

2-01-20 - [Main.py](Main-(Code-Review)-Secondary) - RG

## Figures

![Figure 2](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFO5R5AJGFYODJBG2KN35ODFP3MQ5%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=771&height=344&action=Access)

## Keybinding Events

### leftKey

Provide a function binding for the main `__init__` method to call when desired. The intent of this function is to move the selector over to the left and to wrap around when getting to the left edge without any other options to the left. This ensures that the user can easily operate the application and adjust the configuration as desired. 



```
leftKey(event):
	if debug:
		print "Left Key pressed"
    
    reset all 4 students back to the background color
    
    if not leftmost:
    	select -= 1 # move over one
    else:
    	select = 4 # last
    	
    color select to the selector color
    	
```

### rightKey

Provide a function binding for the main `__init__` method to call when desired. The intent of this function is to move the select over to the right and to wrap around when getting to the right edge without any other options to the right. This ensures that the user can easily operate the application and adjust the configuration as needed. 

```
rightKey(event):
	if debug:
		print "Right Key pressed"
    
    reset all 4 students back to the background color
    
    if not rightmost:
    	select += 1 # move over one
    else:
    	select = 1 # right
    	
    color select to the selector color
    	
```

### upKey

The upKey function is here to provide functionality to the user to remove the selected student from the queue. This will also update the images displayed and reveal the next entry from the queue. 

```
upKey(event):
	if debug:
		print "Up Key pressed"
		
    if select = 1:
    	remove the student at the selected position
    	update the name on the selected position
    	update the image on the selected position
    	
    	highlight the frame with the remove color
    if select = 2:
    	remove the student at the selected position
    	update the name on the selected position
    	update the image on the selected position
    	
    	highlight the frame with the remove color    
    if select = 3:
     	remove the student at the selected position
    	update the name on the selected position
    	update the image on the selected position
    	
    	highlight the frame with the remove color   
    if select = 4:
       	remove the student at the selected position
    	update the name on the selected position
    	update the image on the selected position
    	
    	highlight the frame with the remove color
   	
   	export the queue and save to disk
```



### downKey

The downKey function is here to provide functionality to the user to remove the selected student from the queue and flag them for further review later on. This will also update the images displayed when the student is removed from the 'on-deck' display, and reveal the next entry from the queue. 

```
downKey(event):
	if debug:
		print "Down Key pressed"
		
    if select = 1:
    	remove the student at the selected position and flag them
    	update the name on the selected position
    	update the image on the selected position
    	
    	highlight the frame with the flag color
    if select = 2:
    	remove the student at the selected position and flag them
    	update the name on the selected position
    	update the image on the selected position
    	
    	highlight the frame with the flag color    
    if select = 3:
     	remove the student at the selected position and flag them
    	update the name on the selected position
    	update the image on the selected position
    	
    	highlight the frame with the flag color   
    if select = 4:
       	remove the student at the selected position and flag them
    	update the name on the selected position
    	update the image on the selected position
    	
    	highlight the frame with the flag color
   	
   	export the queue and save to disk
```

## Display Settings

### openDataFile

This allows the user to easily open the data file without the need to navigate through the file system. Easily bindible to a button, menu, keybind and more.

```
openDataFile():
	if debug:
		print "Opening Data File"
		
	open the data file using default csv editor for macOS
```

### openDailyLog

This allows the user to easily open the daily log file without the need to navigate through the file system. Easily bindible to a button, menu, keybind and more.

```
openDailyLog():
	if debug:
		print "Opening Daily Log"
		
	open the daily log using default csv editor for macOS
```

### usePics

This allows the user to display the student pictures in the 'on-deck' display. 

```
usePics():
	if debug:
		print Using Picutres
		print Display Dimensions
		
	update the display dimensions
	
	add all four of the images back into the frames
```

### noPics

This allows the user to hide the student pictures in the 'on-deck' display.

```
noPics():
	if debug:
		print Not Using Pictures
		print Display Dimensions
		
	update the display dimensions
	
	remove and forget all pictures from the frames
```

## I/O Settings

### importRoster

This allows the user to import the roster file that they have for easy updating of the student lists.

```
importRoster():
	if debug:
		print import roster selected
		
	file = open the macOS file opener
	
	pass the file to the roster import function
	update the student queue and get on_deck list
	update all four names on the display
	update all four images on the display
	export the current student queue state to file
```

### exportCSV

Allows the user to export a roster to CSV based on what the application is currently using. This will use the roster classes export ability to provide that easily to the user.

```
exportcsv():
	if debug:
		print exporting csv
		
	path = open the macOS file opener
	
	pass the path to the roster export function and get CSV output
```

### exportTSV

Allows the user to export a roster to TSV based on what the application is currently using. This will use the roster classes export ability to provide that easily to the user.		

	exportcsv():
		if debug:
			print exporting csv
			
		path = open the macOS file opener
	
		pass the path to the roster export function and get TSV output
### exportTermReport

Allows the user to export a term report that is put at the users specified location.

```
exportTermReport():
	if debug:
		print exporting term report
		
	path = open the macOS file opener
	
	pass the path to the roster export term report function and get CSV output
```

### path2image

Allows the application to find the path to the students photo in the images directory. Just a simple helper!

```
path2image():
	check if student wants to be revealed:
		get the students ID and return the path using the ID
	if the student does not want to be revealed:
		return the default image
```

# Citations

Icons made by <a href="https://www.flaticon.com/authors/smashicons" title="Smashicons">Smashicons</a> from  www.flaticon.com