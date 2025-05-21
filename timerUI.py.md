timerUI.py is a script which contains all of the timer windows GUI elements and functionality (screenshot of timer window below). All code is contained in a single class.

![timerExample](https://github.com/user-attachments/assets/359fa772-13f7-46ed-95a3-7cf9287d0e3b)

# Classes
## timerTab
timerTab is a child class of QWidget from the PyQt6 library. Its purpose is to create and organize GUI elements as well as add functionality to elements where applicable (Ex: Pushing a button).

### Instance Attributes
| Attribute Name | Variable Type | Description |
| :---: | :---: | --- |
| runStarted | bool | Tracks whether or not there is an active run. If true the start button doesn't do anything. |
| resetClicked | bool | Tracks whether or not resetButton was just pressed. Breaks loop being ran by t1 to allow it to be joined. |
| t1 | Thread | runs the timeScanThread method while there is an active run. Joined shortly after resetButton is clicked. |
| timerHeader | QLabel | Static text to provide context for timer. |
| timer | QLabel | Text to display formatTime from 'timeExtraction.py'. Updated when formatTime is updated. |
| startButton | QPushButton | Button connected to start method. Always clickable. |
| resetButton | QPushButton | Button connected to reset method. Always clickable. |


### Methods
| Method Name | Description |
| :---: | --- |
| __init__ | Class constructor. Creates instance attributes and sets appropriate parameters inherited from parent class. |
| closeEvent | Ran upon closing the application window. Ensures t1 has been joined before destroying as to ensure program closes properly. |
| start | Ran upon startButton emitting a clicked signal. If runStarted is false sets t1's target to the timeScanThread method and starts it. |
| timeScanThread | Ran exclusively by t1. Waits for the checkTime method from 'timeExtraction.py' to return a new time, update timer's text, and waits 7 seconds before repeating. ends loop when resetClicked is True. |
| reset | Ran upon resetButton emitting a clicked signal. Resets state of 'timeExtraction.py' and instance attributes to their appropriate state before starting a run. If applicable, joins t1. |