A Roster is a Class that is a grouping of Student (Class) objects. 

## Purpose

This compoent contains two classes. The first is the roster class that will be the parent to the other class in this file. They work in tandem to provide a working data structure to manipulate as the application is running.

## Code Review 

1-27-20 - [Roster.py](https://github.com/ryangurn/group1/wiki/Roster-(Code-Review)) - AA

2-01-20 - [Roster.py](Roster-(Code-Review)-Secondary) - RG

## Figures

![Figure 2](https://eastus1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuoregon-my.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!v7gWUV3Rqk2Y2q0sjujOiAULmcMO_NpAnRDw4Yv2FLK502EyagQBR5PwO6dsGWgA%2Fitems%2F01ZFRQFO6Y6FHQO6S34VCY72SJ6KVWXLEL%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdW9yZWdvbi1teS5zaGFyZXBvaW50LmNvbUA4ZjBiMTk4Zi1mNDQ3LTRjZmUtYmEwMy01MjZiNDZjNjYxZjgiLCJpc3MiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAiLCJuYmYiOiIxNTgwNzQ5ODAxIiwiZXhwIjoiMTU4MDc3MTQwMSIsImVuZHBvaW50dXJsIjoiZ0ZZWkt6VVU4ZmJHRi9ieVJMNVAwVCsxWCtNOENDUG1vekhDZlpaOExoYz0iLCJlbmRwb2ludHVybExlbmd0aCI6IjExNyIsImlzbG9vcGJhY2siOiJUcnVlIiwiY2lkIjoiTkRsbE16TXhPV1l0WlRCalppMWhNREF3TFRoak16Z3RZVGsyWW1Sak9EZzVNemxoIiwidmVyIjoiaGFzaGVkcHJvb2Z0b2tlbiIsInNpdGVpZCI6Ik5URXhObUk0WW1ZdFpERTFaQzAwWkdGaExUazRaR0V0WVdReVl6aGxaVGhqWlRnNCIsInNpZ25pbl9zdGF0ZSI6IltcImttc2lcIl0iLCJuYW1laWQiOiIwIy5mfG1lbWJlcnNoaXB8cmd1cm5pY2tAdW9yZWdvbi5lZHUiLCJuaWkiOiJtaWNyb3NvZnQuc2hhcmVwb2ludCIsImlzdXNlciI6InRydWUiLCJjYWNoZWtleSI6IjBoLmZ8bWVtYmVyc2hpcHwxMDAzM2ZmZjk3NWQ1MTdjQGxpdmUuY29tIiwidHQiOiIwIiwidXNlUGVyc2lzdGVudENvb2tpZSI6IjMifQ.eWFLRUM3Ni9GZ2NpTm5EVFdYc3BHSmgzbkp4RnVwS2I1SFNxMGdQcEw2WT0&encodeFailures=1&srcWidth=&srcHeight=&width=784&height=476&action=Access)

## Students

### __init__

this function provides the class an initializer or constructor that will help store the various parameters into the student classes variables.

```
init(first, last, id, email, phonetic, reveal, noFlag=None, noCalled=None):
	if noFlag is None:
		nf = 0
	else:
		nf = noFlag
	
	if noCalled is None:
		nc = 0
	else:
		nc = noCalled
		
	self.first = first
	self.last = last
	self.id = id
	self.email = email
	self.phonetic = phonetic
	self.reveal = reveal
	self.noFlag = nf
	self.noCalled = nc
```

## Roster

### __init__

This function is the initialization for the roster and will allow a list of students to be provided as a parameter and inserted into the data structure.

```
init():
	self.students = []
```

### import_roster

This function will import a roster from file and insert it into the working memory for the application. It will loop through the file and import the information into student objects for storage in the roster list.

```
import_roster(filename):
	clear students in the roster class list
	
	determine the file type of the file located at filename
	
	ensure that there are the correct number of columns
	
	if there are two less than the correct number of columns then continue normally
	
	if there are less columns in the imported file then import placeholder data.
```

### export_roster

This function will prepare the formatting for exporting the roster file back to the user with some added metrics like number of flags, and number of times called.

```
export_roster(filename, dlm):
	exportfile = open filename with write permissions
	write the header to exportfile
	
	for students in self.students:
		output the roster information one student at a time using dlm to determine if TSV/CSV
	
	close the file
```

### export_term_report

This function will prepare the formatting for exporting the end of term report back to the user with the number of flags and number of times called.

```
export_term_report(filename, dlm):
	import the current queue back into the roster
	
	exportfile = open filename with write permissions
	write the header to exportfile
	
	for students in self.students:
		output the roster information one student at a time using dlm to determine if TSV/CSV
	
	close the file
```

