# Using the Command Line Interface (CLI)
Starting the MazarineBlue from the command line is done by running the command `java -jar MazarineBlue.jar console`. The files, with the feeds you like to execute, can be passed as arguments.

**example**  
java -jar MazarineBlue.jar console Script.xlsx Main

# Using the Graphical User Interface (GUI)
Starting the GUI is as simple as double clicking on ```MazarineBlue.bat``` or running the command `java -jar MazarineBlue.jar swing` from the shell. This opens the following window:

<a href="images/Standalone-GUI.png">[[/images/Standalone-GUI.png]]</a>

There are two ways of opening a script file. The select file button gives you an interface that allows you to navigate and select a file. After you have done this the file will be shown in the file dropdown and stored as a recent file. The location of this file is in your home directory (C:\Users\\\<user>). The second way is to use the file dropdown. In both cases the sheet dropdown will be loaded with the available sheets.

In the options field set you set the delay to take in to account after each individual instruction is executed. This value is available as the variable ```$delay```. This can be used in conjunction with the instruction ```Set delay```. And the afterwards field set allows you to select action to perform after the script is executed. The log and report can be opened. The mailing options do not work and may cause the application to crash.

Then the script can be executed or scheduled to run on a future date. After this a ticket appears in the right site of the screen. The tickets are sorted on the scheduling time. Each ticket contains the scheduled date, source file, sheet and the default delay. A link to the report and log are shown in the upper right side. Here you can also find the status of the ticket. Each ticket has a busy icon in the left that will be active whenever a ticket is being executed.

Finally there are three buttons below the tickets. With these buttons certain action can be performed such as hiding or canceling the ticket.

# FitNesse

MazarineBlue comes with a plugin for FitNesse. The plugin uses the slim tables and can be enabled by setting the ```TEST_SYSTEM``` variable to "MazarineBlue" instead of "slim" or "fit" i.e.

```
!define TEST_SYSTEM {mazarineblue}
```

You can find all the available slim tables here:  
http://www.fitnesse.org/FitNesse.UserGuide.WritingAcceptanceTests.SliM
