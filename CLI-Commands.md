## All CLI commands

Command syntax meaning:
 - `[]` - optional argument
 - `<>` - parameter name

| Command  | Description | Comment |
| ------------------------ | ---------------------------- | ------------- |
| bl                       | Put the board into DFU mode  | |
| cd <path>                | Change the current working directory  | |
| config                   | Print the flight config in a human-readable format  | |
| defaults [--no-outputs]  | Reset to default settings | The default configuration triggers pyro channels. If `--no-outputs` is passed the pyro triggering will not be set. |
| dump                     | Print configurable settings in a paste-able format | |
| flash_erase              | Erase all sectors on the flash chip, this might take a while | |
| flash_test               | Test writing and reading from the flash | Only for testing purposes, should not be used! |
| flash_start_write        | Start writing to flash | Only for testing purposes, should not be used! |
| flash_stop_write         | Stop writing to flash | Only for testing purposes, should not be used! |
| flight_dump <flight_id>  | Print a specific flight in binary format | |
| flight_parse <flight_id> | Print a specific flight in a human-readable format | |
| get <variable>           | Get a variable value | |
| help [\<command name\>]  | Display all commands with a description | |
| lfs_format               | Reformat flash file system | |
| log_enable               | Enable log output on the terminal | |
| ls [\<path\>]            | List all files in current working directory | |
| reboot                   | Reboot the computer | This command does not save the changed settings by itself |
| rec_info                 | Get information about flash usage | |
| rm [\<path\>]              | Remove a file | |
| save                     | Save flight configuration | |
| set [\<variable\>=\<value\>] | Set a variable | |
| sim                      | Simulate a flight  | Experimental! |
| stats <flight_id>        | Print flight stats | |
| status                   | Show current sensor data, flight phase and other important information | |
| version                  | Show the firmware version | |