Authors:

* (Group 1)
* Alex Archer
* Naser Alkhateri
* Ryan Gurnick
* Cory Ingram
* Sean Wilson

Priority credit to:

Ryan Gurnick - 02/03/20 Created

The start.sh file acts as a bootstrapper to the application. Ensuring that we can change the boot process for it and setup preboot executions for the application. In this case the start.sh file will pretty much just launch the application but have have added a command specifically for macOS 10.13-10.14 that will resize the images that the user has put into the application.

## Purpose

This class will allow the user to start the application easily through the terminal on a mac.

```shell
>.\start.sh
```

Currently, the start.sh file will resize images first before launching the python code that allows the cold call application to work