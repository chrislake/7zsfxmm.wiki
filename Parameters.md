### Configuration file parameters

##### Extraction and execution (commands and paths)
| Parameter="Value" | Parameter description and allowed values |
| --- | --- |
| AutoInstall="command_auto_install" | Execution command (multiple instances are allowed). There are two modes: the usual `RunProgram` or `ExecuteFile` mode, and automated `AutoInstall` mode.<br>AUTOMATED installation mode will be invoked if you:<ul><li>Specify '-ai' command line switch<li>Click "Yes/OK" in `BeginPrompt` dialog window (if it was specified) WHILE HOLDING DOWN the [SHIFT] key</ul>If you do not do anything mentioned above, `RunProgram` or `ExecuteFile` will be used as a default command.<br>Environment variables supported by the module are allowed as well as relative paths. The syntax is the same as for `RunProgram`. |


