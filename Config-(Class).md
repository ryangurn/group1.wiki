Authors:

* (Group 1)
* Alex Archer
* Naser Alkhateri
* Ryan Gurnick
* Cory Ingram
* Sean Wilson

Priority credit to:

Ryan Gurnick- 2/3/20  Creation

The config class handles the configurations for the application and allow the user to control it with ease. **(NOTE: All configuration information is within the [Installing & Running Guide](Installation-and-Running)

## Purpose

This class is intended to allow the user to change their specific configuration of the Cold Call Application to ensure it works best for them. This class provides the functionality to read from `*.ini` files and change application running state based on the configured values.

## Config

### command_line_args

This function will return some simple command line controls that the user can use when accessing via the command line interface. Currently this is stripped down to allow the user to specify another configuration file.



### fake_cli_args

This function will return some fake arguments to the user just for testing purposes to ensure the config class is being integrated properly. 

### config_file_args

This function returns a dictionary of configuration files. This ensures that the config file exists and tells us what configuration is being used via its logging interface.

### imply_types

This function will attempt to imply types that can be inferred so that the user can  perform actions upon the correct type for the configured option.

### configuration

This function returns all of the configuration information for use within other python files. Generally this will be set to a constant that can be used anywhere else to retrieve the configuration information needed.