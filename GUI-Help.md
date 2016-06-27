The GUI help menu is displayed at the top left corner. Pressing the key 'h' toggles between showing and hiding the help menu. 

![Help Menu](https://github.com/asolis/Annotate/wiki/img/help.png)

## GUI Information Overview

The following information explains the meaning of keywords shown on top of the help bar.

### <a name="frameNumber"></a>Frame Number

This keyword shows the current frame you are annotating and the total frame of the sequence (video or image list).
(Remark: if the sequence is live sequence, the total frame number will be 0)


## GUI Options Overview

The following keyboard keys and mouse actions define an action while using the Annotate tool.

### 'm' key

The m key switches between the three different annotation modes: _axis align rectangle_, _rotated rectangle_ and _polygon_.

### '-' key 
It's used to reduce by 0.1 the aspect ratio of rectangles while in axis align and rotated mode. The ratio is ignored when 
defining a free polygon. If your ratio cannot be defined by the 0.1 increments/decrements refer to the command line arguments options for more options. 

The aspect radio defines the ratio between height/weight of the annotation. 

When decreasing the ratio, it becomes 0, the ratio constraint is removed. You can see the currently selected ratio next to the name of the selected mode. 

### '+' key 
It's used to increment the aspect ratio by 0.1. Refer to '-' for more details

### 'h' key
Hides and show the help menu


### 'p' key
Advances to the previous frame in the sequence. 


### 'n' key
Advances to the next frame in the sequence. 

### 'l' key
Open the [GUI action help menu](#actionHelp)

### 'a' key
Accepts a new annotation, changing its status from drawing to added (i.e. red color to yellow color with numbering).
This command is called automatically called in the modes: _axis align rectangle_ and _rotated rectangle_. 

In mode _polygon_, a new annotation needs to be accepted by inputting the key 'a'.


### 'd' key
Deletes the currently selected annotation. It must be in drawing mode (i.e., red color). 

### 'b' key
It removes the last point in the current annotation. It acts as a 'back' button. Once there are no 
more points to remove from the current drawing, it will start deleting previous annotations. 

### 't' key
While editing a selected annotation, instead of 'a' accepting the changes, we can force 
to track the current selection. It accepts the new location but forces the software to predict 
a new position for it.  

### 'c' key
Clear all annotations in the frame. 

### 'SPACE' key

Pause/play video sequence. 


### 'SHIFT + Mouse Left Click' 
Allows you the select any annotation. You could also drag the annotation for reposition. 

### 'ESC' key
Exits the Annotate tool

## <a name="actionHelp"></a>GUI Action Information Overivew

![Action Help Menu](https://github.com/asolis/Annotate/wiki/img/help_action.png)

The following information explains the meaning of keywords shown on top of the help bar.

### Frame Number
[link](#frameNumber)


## GUI Action Options Overview

The following keyboard keys and mouse actions define an action while using the Annotate tool.

### Usage

If you want to use the action annotation function, you need to import the `actionType.txt` file first. 
Check the [Command Line Options](https://github.com/asolis/Annotate/wiki/Command-Line-Options) WIKI 
page (the 'a' option). 

In the `actionType.txt` file, you can define up to 10 actions for action annotation, each action keyword 
is separated by a line break. 

### 'Number' key

You can use number key to select the corresponding action. The default number key '0' which is the first line 
in the `actionType.txt` file.

### 'Actions'
Display the list of actions currently in used for the annotation software. 
These can be modified by using the actionType file  format to supply different values. 
