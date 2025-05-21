timeExtraction.py is a script that handles all logic regarding getting screenshots and parsing/storing the run time. Since methods in this script are used in just about every other class and is used to store important information, (some of which must remain consistent regardless of which class accesses it) for the duration of runtime, it was concluded that for the current scope of the project, none of the code in this script should be contained within a class.

### Variables
| Variable Name | Variable Type | Description |
| :---: | :---: | --- |
| timer | int | Current run time in seconds. |
| formatTimer | String | Current time in 'xx:xx' format. If the time is such that it cannot be displayed in this format the user is most likely playing very slowly on purpose to break the program. |
| active | bool | Tracks if a run is currently active (start button pressed, reset button hasn't been pressed). |
| reader | easyocr.Reader | Used to read text from screenshots. Created once at runtime rather than in methods to save resources. |
| x1input | int | User inputted cropping coordinates from calibration. Created at runtime for readability. |
| y1input | int | User inputted cropping coordinates from calibration. Created at runtime for readability. |
| x2input | int | User inputted cropping coordinates from calibration. Created at runtime for readability. |
| y2input | int | User inputted cropping coordinates from calibration. Created at runtime for readability. |
| x1actual | int | Translated coordinates from user input to work with Pillow. |
| y1actual | int | Translated coordinates from user input to work with Pillow. |
| x2actual | int | Translated coordinates from user input to work with Pillow. |
| y2actual | int | Translated coordinates from user input to work with Pillow. |

### Methods
| Method Name | Parameters | Description |
| :---: | --- | --- |
| checkNewTime | Im: String (should be removed) | Checks most recent screenshot for timer text. If text is found that matches the appropriate format return True and the floor time, otherwise return False and 0. |
| getScreen | N/A | Takes screenshot and calls checkNewTime. Return results of checkNewTime. |
| checkTime | N/A | Infinite loop of calling getScreen then waiting 1.5 seconds. Upon successful time capture update timer/formatTime and return formatTime. If active is false then thread running this loop needs to be joined, function is returned. |
| getScreenPreview | tabName: String | Takes screenshot of tab that matches with tabName and writes it to 'tempScreenshots/TabPreview.jpg'. |
| toggleActive | N/A | Sets active to opposite of what it is. |
| newRun | N/A | Resets variable values to what they should be before starting a run. |
| setUpCalibration | coords: int[], tab: String | Translates coordinates from user input in calibration sequence to screen coordinates that work with Pillow. |