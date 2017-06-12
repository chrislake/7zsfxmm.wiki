### History of changes

\#	- changed<br>
\*	- fixed<br>
\+	- added<br>
\-	- removed

### 1.2 RC1 (build 715) July 14, 2007<br>
\#	The source code of 7-Zip version 4.49 beta (July 11, 2007) is used

### 1.2 (build 704) July 3, 2007<br>
\#	Decreased the module size thanks to the text data optimization.

### 1.2 RC1 (build 702) July 1, 2007<br>
\#	Automatic user and system language detection

### 1.2 beta (build 699) June 28, 2007<br>
\#	The source code of 7-Zip version 4.48 beta (June 26, 2007) is used.<br>
\+	"Copy" method for uncompressed files (gora:forum.oszone.net)

### 1.2 beta (build 687) June 16, 2007<br>
\#	The source code of 7-Zip version 4.47 beta (May 27, 2007) is used.

### 1.2 beta (build 643) June 3, 2007<br>
\#	The source code of 7-Zip version 4.45 beta (17 april 2007) is used<br>
\*	Memory leak (especilly noticebale with archives containing many files)

### 1.2 beta (build 571) February 20, 2007<br>
\*	Missing `GUIFlags` in the config files caused incorrect dialog display (gora:forum.oszone.net)<br>
\*	`SelfDelete` didn`t work on "read only" SFX archives (SAOPP:forum.oszone.net)

### 1.2 beta (build 552) February 1, 2007<br>
\*	Extraction path interactively specified by user would not work (SAOPP:forum.oszone.net)

### 1.2 beta (build 551) January 31, 2007<br>
\*	Environment variables would not expand in `Directory` parameter

### 1.2 beta (build 549) January 29, 2007<br>
\#	The source code of 7-Zip version 4.44 beta (January 20, 2007) is used<br>
\#	`CancelPrompt` dialog window has "No" as default button<br>
\#	Dialog windows appearance completely rewritten<br>
\#	[Esc] key works in all dialog windows as "No" or "Cancel"<br>
\#	Only `CancelPrompt`, `Error` and `FinishMessage` dialog windows have sounds<br>
\*	`FinishMessage` malfunctions when `-y` switch is specified<br>
\*	`CancelPrompt` malfunctions when `-y` switch is specified<br>
\*	Windows Vista compatibility<br>
\+	Language for all default module messages is based on the OS user interface (Russian language for Russian UI and English language  for all other UIs)<br>
\+	Batch mode for automated installations (`-aiX` switch) (gora:forum.oszone.net)<br>
\+	`SetEnvironment` parameter for the config file (gora:forum.oszone.net)<br>
\+	`-sfxconfig` switch (gora:forum.oszone.net)<br>
\+	Time in `FinishMessage`<br>
\+	Displaying the module icon in stand-alone `BeginPrompt` and combined `BeginPrompt`+`ExtractPath` dialog windows<br>
\+	Ability to choose between "Yes" - "No" and  "OK" - "Cancel" button combinations in `BeginPrompt` dialog window

### 1.1 beta (build 516) December 27, 2006<br>
\#	`Directory` parameter works for the first `RunProgram` only<br>
\+	`-sfxversion` switch

### 1.1 beta (build 513) December 24, 2006<br>
\*	 `-?` (`-h`) switches are ignored if `HelpText` is absent from the config file (gora:forum.oszone.net)

### 1.1 beta (build 499) December 10, 2006<br>
\#	`nowait` prefix is ignored when unpacking to a temp folder<br>
\#	`-y` switch suppresses all dialog windows except for error messages and extraction dialog window (if used)<br>
\#	`ExecuteFile` and `ExecuteParameters` can not be used multiple times in the config file<br>
\*	`-nr` switch did not function

### 1.1 beta (build 463) November 4, 2006<br>
\#	Managing `FinishMessage` from the command line or with a prefix in the config file<br>
\#	Prefixes can be listed in any order within a value for the executable command<br>
\*	"setup.exe" would not launch if unpacked into a temp folder and `RunProgram`, `ExecuteFile` or `AutoInstall` were not specified (gora:forum.oszone.net)<br>
\*	`ExtractPathText` incorrectly displayed when more than two lines of text are used along with the icon (gora:forum.oszone.net)<br>
\+	Several flags to `GUIFlags`

### 1.1 beta (build 457) October 29, 2006<br>
\*	%%S variable did not work in `InstallPath` (gora:forum.oszone.net)<br>
\+	`FinishMessage` parameter (neitral72:forum.oszone.net)<br>
\+	Support for the new parameters of the original module: `ExecuteFile`, `ExecuteParameters`, `Progress` and  `Directory`<br>
\+	`RunProgram`, `ExecuteFile` and  `AutoInstall` can be used multiple times in the config file

### 1.1 beta (build 301) June 1, 2006<br>
\#	The source code of 7-Zip version 4.42 (May 14, 2006) is used<br>
\*	Browse button incorrectly displayed when XP styles are used<br>
\*	`ExtractDialogText` incorrectly displayed when more than two lines of text are used along with the icon (gora:forum.oszone.net)<br>
\*	Default beep (standard Windows sound) when displaying extraction dialog window (gora:forum.oszone.net)<br>
\*	Command line switches are passed incorrectly to the executable inside the archive (vampik:forum.oszone.net)<br>
\*	Paths with spaces are passed incorrectly via %%T variable (melato:forum.oszone.net)<br>
\+	Displaying icon in the extraction path dialog window (via `GUIFlags`)<br>
\+	Disallow running  `RunProgram` and `AutoInstall` by using the command line(`-nr` switch)<br>
\+	Variable %%S is the full path to the SFX folder (vampik:forum.oszone.net)<br>
\+	Setting shortcut icon with `Shortcut` parameter (YuriPet:forum.oszone.net)

### 1.1 beta (build 258) April 13, 2006<br>
\*	Default beep (standard Windows sound) when displaying extraction dialog window without the icon (gora:forum.oszone.net)

### 1.1 beta (build 257) April 12, 2006<br>
\*	Slow extraction (gora:forum.oszone.net)

### 1.1 beta (build 255) April 10, 2006<br>
\#	The source code of 7-Zip version 4.30 beta (18 March, 2006) is used<br>
\+	Overwrite files modes (`OverwriteMode` in the config file and  `-omX` in the command line)<br>
\+	Ability to confirm canceling the extraction/installation process<br>
\+	Allow user to edit/specify the extraction path<br>
\+	Displaying `HelpText` with command line switches `-h` or `-?`<br>
\+	Prevent icon appearance in dialog windows (via `GUIFlags`) (gora:forum.oszone.net)<br>
\+	Additional environment variables (%UserDesktop%, %MyDocuments%, etc ) during module operation<br>
\+	`nowait` prefix `RunProgram` and `AutoInstall` parameters<br>
\-	Support for ANSI operating systems (Win95, Win98, WinMe)

### 1.0.0.51123 (build 117) November 23, 2005<br>
\#	The source code of 7-Zip version 4.30 beta (November 18, 2005) is used<br>
\+	The new `-!` command line switch

### 1.0.0.51028 (build 91) October 28, 2005<br>
\#	The extraction folder is the current one for the `Delete` command<br>
\*	`RunProgram` and all `AutoInstall` parameters did not expand environment variables (Vadikan:forum.oszone.net)<br>
\+	The `Shortcut` and `Delete` parameters now expand `%%T` to the extraction folder path (used to work for `RunProgram` and all `AutoInstall` only)

### 1.0.0.51017 (build 80) October 17, 2005<br>
\#	The display/position/centering of the extraction dialog elements

### 1.0.0.51015 (build 78) October 15, 2005<br>
\*	Silent mode with hidden "Cancel" button and blocked "Close" button (GuiMode="1") could be interrupted from the keyboard with [Esc] or [Alt]+[F4] keys (Debby:forum.oszone.net)<br>
\+	Bold font for the percentage indicator (via `GUIFlags`) (Debby:forum.oszone.net)<br>
\+	Windows XP visual styles support (via `GUIFlags`)<br>
\+	Icon in the extraction dialog (via `GUIFlags`)

### 1.0.0.51012 (build 75) October 12, 2005<br>
\*	Clicking "Yes" while holding down the [SHIFT] button at the `BeginPrompt` dialog window did not work (command line was ok, though) (zvezduk:forum.oszone.net)<br>
\+	The shortcut's "Start in:" field now can be configured with the `Shortcut` parameter (zvezduk:forum.oszone.net)

### 1.0.0.51011 (build 74) October 11, 2005<br>
\*	A combination of specified `InstallPath` and missing `RunProgram` or `AutoInstall` caused abnormal program termination with "Memory cannot be read" error (HWG:forum.oszone.net)

### 1.0.0.51010 (build 73) October 10, 2005<br>
\*	Extracting the SFX into the drive root caused error (HWG:forum.oszone.net)<br>
\+	`SelfDelete` parameter and -sdX switch (HWG:forum.oszone.net)

### 1.0.0.51007 October 7, 2005<br>
 	The first public release
