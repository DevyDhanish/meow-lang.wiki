Now that your have installed meow-lang let's use it.

# video tutorial (They are cringe)
This video will show you how to use meowlang <br>
[How to use meowlang](https://www.youtube.com/watch?v=c-9On7MqDyU)

# Hello World
Let's start by writing a basic hello world program. Open the .meow file and write this in it.<br>
`show "hello world";` <br>
Save the file and use `meowlang <your file name>.meow` to run it and see the output. <br>

Now on to the next <br>

# variables
meow-lang is dynamic typed language meaning the data type of a variable can be changed over its runtime. <br>
Since meow-lang is very new it can only support 2 data types <br>
1 - string examples - `"this is a string with double quotes" in meow-lang from string to char they have to be inside "double quotes"` <br>
2 - int examples `1,2,3,028304802380482034 -3 +2 and so on` <br>
# cool now let's use them
`x = "hello";` <br>
`y = "world";` <br>
`show x y;` <br>
Run the program it should give us `helloworld`.
# you can also perform maths
`y = 1 * 2 + 3 / 8;` <br>
`x = y + 1;` <br>
You can see that after performing the above steps the contents of `x and y` was change they are int now not string <br>

# if n else <br>
`if x == 5:` <br>
    `show "x is 5";` <br>
`fi;` <br>

`else:` <br>
   `show "x is not 5";` <br>
`el;` <br>

every if has be ended with `fi;` and every else has to be ended with `el;` <br>