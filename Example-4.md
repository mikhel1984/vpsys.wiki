You can use variables and constants during the calculations, just start its name from the symbol '%'. For example, string

     %a = 0.1, %b

defines two variables, and one of them is initialised. If you try to use uninitialised variable, you will have an error message. If you want to transform variable into constant, just add keyword 'const' in front of it. Constant values can't be modified. Code

     const %a, %d = 1000

transforms variable _%a_ into constant and defines new variable _%d_. **VPSYS** saves the results of calculations into variable _%ans_ by default.

Every variables and constants are global, so use different names to avoid any mistakes. Variable names have following constraints: they must be written using Latin, can't begin from number and maximum length is 31 character. Variable can contain any accessible types. Type of data is defined dynamically during the interpretation. 

References are also can be used to get access to the values of variables. To initialise it use symbol _:=_.

     %x = 1, %y = %x, %z := %x   # %y - new variable, %z - reference
     %y = 2, %z = 3              # set new values
     %x, %y, %z                  # check current state
     >> 3 2 3  