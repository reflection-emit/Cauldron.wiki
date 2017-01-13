## Execution Groups
## Default Parameter
The default parameter is the default behaviour of the application if no parameter or an unknown set of parameters without a key are passed to the program. <br/>
For example: program.exe C:\temp\hello.txt<br/>
There are various ways of implementing the default parameter depending on the behaviour.
### Default behaviour requires no parameters
```c
    if (parser.Execute())
        DoAnyStuff();
```
## Help Page
## Example