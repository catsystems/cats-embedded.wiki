## All CLI commands

| Command  | Description | Comment |
| ------------- | ------------- | ------------- |
| bl            | Put the board into DFU mode  | |
| cd <path>            | Change the current working directory  | |
| config        | Print the flight config in a human-readable format  | |
| defaults [--no-outputs] | Reset to default settings | The default configuration triggers pyro channels. If `--no-outputs` is passed the pyro triggering will not be set. |
| dump | Print configurable settings in a paste-able format | |
| flash_erase | Erase all sectors on the flash chip, this might take a while | |
| flight_dump | Print a specific flight in binary format | |
| flight_parse | Print a specific flight in a human-readable format | |
| get | Get a variable value | |
| help | Display all commands with a description | |
| ls | List all files in current working directory | |
| reboot | Reboot the computer; this command does not save the changed settings by itself | |
| rec_info | Get information about flash usage | |
| save | Save flight configuration | |
| set | Set a variable | |
| stats | Print flight stats | |
| status | Show current sensor data, flight phase and other important information | |
| version | Show the firmware version | |