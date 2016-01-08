
## Add GW-Basic in DOSBox `PATH` (Optional)

Although this is not necessary, it's rather convenient to have GW-Basic (or
any other program such as debug) into DOSBox path. This allows you to load any
Basic program from any path, for example.

To do so, just edit the default DOSBox preferences file. This file's location
is different for each environment:

| OS    | Path                                              |
| ----- | ------------------------------------------------- |
| OSX   | `~/Library/Preferences/DOSBox\ 0.74\ Preferences` |
| Linux | '~/.dosbox/DOSBox\ Preferences'                   |

While editing this file, change the section `[autoexec]` to include the next
command:

```
MOUNT C [path-to-your-C-folder]
PATH=Z:\;C:\GWBASIC
```

Each line of this section is treated as a command that will be executed when
DOSBox starts. And it assumes GW-Basic is in the folder specified in the path.
You may have to change the unit and the folder name specified in the preference
file.

## Set the keyboard layout (Optional)

You may change the DOSBox keyboard layout by changing the property 
`keyboardlayout` inside DOSBox's default preferences file.

## Compiling and executing a Basic program

Run GW-Basic by issuing the command `gwbasic`, or if you haven't set GW-Basic
in DOSbox, go to the folder where you have GW-Basic, and issue the command from
there.

Once in GW-Basic, you can load a program by executing the line:

```
LOAD "CTURT.BAS"
```

This Basic program should be available at the path where GW-Basic is being
executed. And you can load from a relative path, or an absolute path.

After the program has been loaded, you can review what has been loaded by
executing the `LIST` function:

![](https://dl.dropboxusercontent.com/u/9123154/cdn/cargadores/compile_basic_00.png)

As you can see, it shows all the program statements from the loaded file.

To compile and run the program, you just simply have to execute the `RUN`
function, and GW-Basic will do its stuff. While running, it will execute each
statement (seen before with the `LIST` function).
