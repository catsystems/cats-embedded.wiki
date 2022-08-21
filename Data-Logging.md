All CATS boards are equipped with a flash chip where flight logs can be saved.

In the default configuration, the logging starts just before the _Liftoff_ event and ends at _Touchdown_ event.

<describe pre-logging queue>

The easiest way to get the logs is to drag and drop them from the file explorer.

Additionally, the logs can be read out via the CLI, using the following commands:
* _flight_dump_  - Prints the logs in binary format. The binary output can be parsed by scripts in the [cats-logs](https://github.com/catsystems/cats-logs) repository.
* _flight_parse_ - Prints the parsed logs. The output of the parsed log can be filtered in order to print out only a subset of log types.

