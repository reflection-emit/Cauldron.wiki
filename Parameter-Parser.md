## Execution Groups
## Default Parameter
The default parameter is the default behaviour of the application if no parameter or an unknown set of values without a parameter key are passed to the program. <br/>
For example: program.exe C:\temp\hello.txt<br/>
There are various ways of implementing the default parameter depending on the behaviour.
### Default behaviour requires no values
#### ParameterParser.Execute
The ParameterParser.Execute method will return _false_ if no execution group has been invoked. This can be used to invoke the default behaviour.
```cs
    if (!parser.Execute())
        DoAnyStuff();
```
#### ParameterAttribute
Adding an empty string to the parameter key set of the property will declare the parameter as a default parameter.
```cs
    [Parameter("Shows the help page", "help", "omg", "h", "")]
    public bool Help { get; private set; }
```
### Default behaviour requires one or more values
#### ParameterAttribute
In the following code example the CountWordsInFile property's setter is invoked if the program is executed with or without the key.
```
program.exe C:\Windows\win.ini
program.exe -count C:\Windows\win.ini
```
```cs
    [Parameter("Counts the words in a file", "count-word", "count", "")]
    public string CountWordsInFile { get; private set; }
```
## Multiple values in a parameter
## Help Page
## Error Handling
## Localization
## Example