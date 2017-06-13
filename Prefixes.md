### Prefixes for the execution commands

- All prefixes can be used only with the execution parameters, namely: `RunProgram`, `ExecuteFile`, `AutoInstall` or `AutoInstallX`.
- Multiple prefixes can be listed in an arbitrary order for any of the above parameters.
- The prefixes are NOT case sensitive.
- The prefixes are separated from each other and from the parameter with a colon (:). For example:<br>
`RunProgram="hidcon:fm0:nowait:install.cmd"`<br>
`RunProgram="NoWait:HidCon:fM0:install.cmd"`
- If the file path and name have to be enclosed in double quotes, the prefixes SHOULD NOT be included in the part of the string enclosed in double quotes. For example<br>
`RunProgram="nowait:hidcon:\"%ProgramFiles%\\install.cmd\""`

| Prefix | Description |
| --- | --- |
| <a name="fmX"/>fmX | Appearance mode and display duration for `FinishMessage` dialog window, where X is:<ul><li>0 - do not display the windows<li>1 - display the window<li>N (N= 2...999) - display the window for N seconds. The countdown is displayed on the "OK" button. When time expires, the window closes and the module finishesits operation.</ul>You can force `FinishMessage` window appearance (`fm1`, `fmN` switches) or block it with `fm0` switch (if `FinishMessage` is present in the config file) by specifying the corresponding prefix before the command you need to execute. For example,<br>`RunProgram="fm0:setup.exe"<br>AutoInstall="fm1:setup.exe"`<br>`AutoInstall3="fm20:setup.exe"`<br>executes "setup.exe" and hides `FinishMessage` window in the first case (standard mode), but displays it in the second and third cases, even though an automated scenario (`AutoInstall` or `AutoInstallX`) blocks `FinishMessage` window by default.<br>For multiple instances of `RunProgram`, `AutoInstall`, and `AutoInstallX` parameters only the first `fmX` prefix found in the parameter value is used. It does not have to be in the first string of the installation scenario. For example, for<br>`RunProgram="setup1.exe"`<br>`RunProgram="fm0:setup2.exe"`<br>`RunProgram="fm1:setup3.exe"`<br>`fm0` prefix is used while `fm1` prefix is ignored.<br>If `FinishMessage` parameter is not present in the config file, all prefixes are ignored.<br> These prefixes can be OVERRIDDEN from the command line with `-fmX` switch. |
| <a name="hidcon"/>hidcon | Hides console windows. For example,<br>`RunProgram="hidcon:install.cmd"`<br>executes "install.cmd" and completely hides its console window. |
| <a name="nowait"/>nowait | Forces not to wait until an execution command completes its operation.<br>By default the execution commands within every installation scenario are processed according to the order of appearance in the config file, and the next command waits until the previous command is complete. If `nowait~' prefix is used, the commands that appear after the command with this prefix are executed immediately (i.e. launching the next executable, deleting folders, creating shortcuts, etc).<br>This prefix is disabled when the SFX archive is extracted to a temporary folder. |
