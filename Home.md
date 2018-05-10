Welcome to the UE4_SimpleWindows wiki!


***
**NOTE: THIS WIKI IS FOR VERSION 3.0 BETA**

If you don't have it, you can get it here: [https://github.com/Jordonbc/UE4_SimpleWindows/archive/3.0-Beta.zip](https://github.com/Jordonbc/UE4_SimpleWindows/archive/3.0-Beta.zip)
***


# Simple Windows setup
## Folder structure
Move the Simple Windows (SimpleMessages) plugin folder inside the plugins folder _**in the project directory**_. If the folder does not exist then create it. (this step requires restart of the editor if already open)

![](https://cdn.pbrd.co/images/HkA0db0.png)

## Enabling Functionality
Enable the simple windows in the plugin menu

![](https://cdn.pbrd.co/images/HkA5rQi.png)

# Your first window

Open your player blueprints and add the simple windows component

![](https://cdn.pbrd.co/images/HkA4FDv.png)

Drag out the simple windows component and search for "Display new Window".

![](https://cdn.pbrd.co/images/HkA6wCz.png)

Dragging out the "advanced message" allows you to set the title, window size, scale mode, mouse actions and if it can be closed.

![](https://cdn.pbrd.co/images/HkA8Q57.png)

To add text you use the "Add Text" function from the Window manager pin, give it some text, drag out the font pin, give it a font and size then hit "Play Level"

![](https://cdn.pbrd.co/images/HkAgkOw.png)

Whole Blueprints:

![](https://cdn.pbrd.co/images/HkAgXiN.png)

Result in-game:
![](https://cdn.pbrd.co/images/HkAhyjs.png)