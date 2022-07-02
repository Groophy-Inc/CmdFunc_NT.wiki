Welcome to the CmdFunc_NT wiki!

Starting with importing libraries
```cs
using Groophy;
```

A quick example of usage
```cs
CmdFunc cmd = new CmdFunc("C:\\", Structes.ShellType.ChairmanandManagingDirector_CMD, false);

var _out = cmd.Input("echo hi");
```

```
CmdFunc(
        "C:\\"                                               -> Working directory
        Structes.ShellType.ChairmanandManagingDirector_CMD   -> Type of Instance [Cmd, PowerShell]
        false                                                -> Debug mode (false is recommended)
       ) 
 ```
```
_out(
        IsError                                              -> Error value [True, false]
        ProcID                                               -> Process ID of Instance [int]
        Std_Input                                            -> Your input
        Std_Out                                              -> Output of your execute [StringBuilder] (Use 'ToString()' for get string)
        Stopwatch                                            -> Time of your execute [Stopwatch]
    )

/-i---|-ID--|-Err-|-MS--|-Stdio--------------|-vp--|-vname----|-stdout-----------------------\
|0    |2584 |False|0,114|echo hi             |False|          |hi,                           |
\-----|-----|-----|-----|--------------------|-----|----------|------------------------------/
```