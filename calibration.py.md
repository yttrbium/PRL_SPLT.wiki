calibration.py is a script which contains all of the calibration windows GUI elements and functionality (screenshot of calibration window below). All code is contained within classes.

![calibrationExample](https://github.com/user-attachments/assets/5e6b7e52-d847-4196-9283-8474d9c8fccc)

# Classes
## customSignalEmitter
customSignalEmitter is a child class of QObject from the PyQt6 library. Its purpose as its name suggests, is to emit custom signals.

### Instance Attributes
| Attribute Name | Variable Type | Description |
| :---: | :---: | --- |
| completeSignal | pyqtSignal | Custom signal to be emitted once calibration sequence has been completed by the user. |

## croppableImage
croppableImage is a child class of QLabel from the PyQt6 library. Its purpose is to load into a QPixmap the user can click and drag on to draw a rectangle on top of. The coordinates of this rectangle are used to crop images captured in the getScreen method from 'timeExtraction.py'.

### Instance Attributes
| Attribute Name | Variable Type | Description |
| :---: | :---: | --- |
| image | QImage | Serves no purpose. This should be removed before v1.0 release. |
| cropArea | QRect | Coordinates of user drawn rectangle. Inputting coordinates into this object simplifies the process of painting rectangle to the window. |
| userHasCropped | bool | Tracks if user has drawn a rectangle yet. |
| xTopLeft | int | Piece of rectangle coordinate. |
| yTopLeft | int | Piece of rectangle coordinate. |
| xBottomRight | int | Piece of rectangle coordinate. |
| yBottomRight | int | Piece of rectangle coordinate. |

### Methods
| Method Name | Description |
| :---: | --- |
| __init__ | Class constructor. Creates instance attributes and sets appropriate parameters inherited from parent class. |
| changeImage | Loads new image into pixmap. |
| getUserHasCropped | Getter for userHasCropped attribute. |
| redrawCropBox | Updates cropArea coords and calls for screen update. |
| paintEvent | Overrides update function. runs parent classes paintEvent then draws rectangle on top of pixmap. |
| mousePressEvent | Ran upon instance being clicked on. Sets all coordinates to mouse position and calls redrawCropBox. |
| mouseMoveEvent | Ran upon mouse move while instance is being clicked on. Adjusts some coordinates to mouse position and calls redrawCropBox. |
| mouseReleaseEvent | Ran upon mouse click release after instance was clicked on. Sets userHasCropped to true, adjusts some coordinates to mouse position and calls redrawCropBox. |

## calibrationTab
calibrationTab is a child class of QWidget from the PyQt6 library. Its purpose is to create and organize GUI elements as well as add functionality to elements where applicable (Ex: Pushing a button).

### Instance Attributes
| Attribute Name | Variable Type | Description |
| :---: | :---: | --- |
| err | QMessageBox | Predefined error prompt to be displayed whenever program tries to access a tab that no longer exists. |
| guideText | QLabel | Static text to help user. |
| cropImage | croppableImage | Displays user chosen tab and allows them to draw a rectangle for cropping. |
| titles | String[] | Array of tab names. |
| windowList | QComboBox | Dropdown menu for users to select tabs from the titles attribute. |
| comboBoxUsed | bool | Tracks if the user has selected a tab yet. |
| refreshButton | QPushButton | Button to reload options in windowList. |
| newScreenshotButton | QPushButton | Button to get a new screenshot of selected window. |
| confirmButton | QPushButton | Button to complete calibration and switch to timer window. Cannot be clicked until comboBoxUsed and cropImage.userHasCropped is True. |
| signalEmitter | customSignalEmitter | Required to emit custom signals. |

### Methods
| Method Name | Description |
| :---: | --- |
| __init__ | Class constructor. Creates instance attributes and sets appropriate parameters inherited from parent class. |
| newTab | Attempts to grab screenshot of selected tab in windowList and change cropImage's image. Displays err and calls refreshCombo if unsuccessful. |
| refreshCombo | Clears and repopulates titles as well as windowList. |
| confirmCallibration | Attempts to call setUpCalibration from 'timeExtraction.py' and emit completeSignal. Displays err and calls refreshCombo if unsuccessful. |
| paintEvent | Overrides update function. runs parent classes paintEvent then makes confirmButton clickable if conditions are met. |
