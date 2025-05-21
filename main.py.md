main.py the main script (as its name implies) of PRL_SPLT. It is the first script read at runtime.
# Classes
## MyApp
MyApp is a child class of QWidget from the PyQt6 library. It's purpose is to manage switching between the different GUI panels and to apply appropriate cosmetic parameters to each GUI (i.e. Window Size, Style Sheets).

### Instance Attributes
| Attribute Name | Variable Type | Description |
| :---: | :---: | --- |
| stackedWidget | QStackedWidget | The only widget added to MyApp's layout. It can be thought of as an array of all GUI screens that switches to displaying a different index in the window when appropriate. |
| calibrationWindow | calibrationTab | Instance of the calibration GUI. Added to index 0 of stackedWidget. |
| timerWindow | timerTab | Instance of the timer GUI. Added to index 1 of stackedWidget. |

### Methods
| Method Name | Description |
| :---: | --- |
| __init__ | Class constructor. Creates instance attributes and sets appropriate parameters inherited from parent class. |
| onCalibrationComplete | Switches displayed index in stackedWidget to timerWindow and adjusts tab size. Connected to calibrationWindow's onCalibrationComplete signal. |