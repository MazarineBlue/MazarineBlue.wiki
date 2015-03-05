Procedures allows you to structure your script in to segments. A procedure is a group of statements and can be called from another part of your script. A procedures takes any number of parameters that allow you to pass information from a higher-level part of you script.

A procedure is defined by using the ```Procedure``` instruction. The name of the procedures and the parameters follow. The procedure ends by calling the ```En procedure``` instruction. The statements in between form the body of the procedure. The procedure can be called by simply using the name as you would with an instruction.

              |             |      |
--------------|-------------|------|
Hallo world   | Message     |      |
              |             |      |
Procedure     | Hallo world | Data |
Info          | Hallo world |      |
Info          | $Data       |      |
End procedure |             |      |

In this example the procedure ```Hallo world``` is called and ```Message``` is passed to as parameter. This parameter is available as a local variable.

You can find more detailed example in [[Writing scripts]]. 

# Using parameters
# Using variables
# Importing vs Calling