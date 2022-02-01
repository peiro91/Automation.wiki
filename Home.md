# Introduction
This program let user record some actions, define how many iteration he prefers and then execute those actions.

# Instructions


When launched, the program begins to record. It records only these events:

* Left-Click
* Right-Click
* Paste single value or a list (Function Button define and separator for list defined in config.txt)
* Select all with CTRL + A
* Backspace
* Enter
* Pause recording (Function Button define in config.txt)
* Continue recording (Function Button define in config.txt)
* Stop recording (Function Button define in config.txt)

After Stopping the recording, there will be a recap of all the action recorded, with this sintax (Button, X, Y, Text):
* Button is the button clicked (Right-Click, Left-Click, Paste)
* X, Y are coordinates of mouse, valued only in case of Right-Click or Left-Click
* Text is the text pasted, valued only in case of Paste

There also will be an input box, where user can input the number of iteration he wants to reproduce the tasks. After this, the tasks will be reproduced, waiting the seconds defined in config.txt.
