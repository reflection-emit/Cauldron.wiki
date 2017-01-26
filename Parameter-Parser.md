## Execution Groups
The parameters are grouped in execution groups. The execution groups are invoked sequentially depending on their group index (Higher group index means lower priority).<br/>
An execution group is marked _active_ if one of its associated parameter is called. Only execution groups with an active status are invoked.<br/>
The class has to implement the _IExecutionGroup_ interface and has to be decorated with the _ExecutionGroupAttribute_ attribute.
```cs
    [ExecutionGroup("Installation", 2)]
    public sealed class InstallationExecutionGroup : IExecutionGroup
    {
    ...
        public void Execute(ParameterParser parser)
        {
        ...
        }
    }
```
## Default Parameter
The default parameter is the default behaviour of the application if no parameter or an unknown set of values without a parameter key are passed to the program. <br/>
For example: 
```
program.exe C:\temp\hello.txt
```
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
## Required Parameter
Required parameters are parameters that has to be set if the associated execution group is marked _active_.
## Optional Values
Optional values are parameters that can be called with or without a value. The program's behaviour can be different in each case.<br/>
For example:
```
program.exe -mode
```
The program could output the value of mode.
```
Mode is True
```
If the mode parameter is called with a value, then the program could set the value.
```
program.exe -mode false
Mode is False
```
## Multiple Values In A Parameter
In some cases it is required that a parameter key has multiple values.
For example:
```
program.exe -set hotdog food 66.90
```
### Property Return Type As Array
If the parser detects an array in the property return type, it will split the values using space as delimeter.<br/>
Example:
```cs
    [Parameter("Sets the food category and price", "set", "S")]
    public string[] FoodCategoryAndPrice { get; private set; }
```
The resulting array is:
```cs
    FoodCategoryAndPrice[0] // hotdog
    FoodCategoryAndPrice[1] // food
    FoodCategoryAndPrice[2] // 66.90
```
### Implicit / Explicit convertion
The parser uses the [Cauldron.Cores Convert extension method](https://reflection-emit.github.io/Cauldron/desktop/html/M_Cauldron_Core_Extensions_ExtensionsConvertions_Convert_3.htm) which means that it will try to invoke the implicit or explicit operator if the proper parameters are found.<br/>
Example:
```cs
    public sealed class FoodCategoryPrice
    {
        public string Category { get; set; }
        public string Food { get; set; }
        public double Price { get; set; }

        public static explicit operator FoodCategoryPrice(string value)
        {
             var splittedValue = value.Split(' ');
             return new FoodCategoryPrice 
             { 
                 Food = splittedValue[0], 
                 Category = splittedValue[1], 
                 Price = splittedValue[2].ToDoubleUS() 
             };
        }
    }
```
```cs
    [Parameter("Sets the food category and price", "set", "S")]
    public FoodCategoryPrice FoodCategoryAndPrice { get; private set; }
```
## Checking Parameters for Values
The Execute method provides the _ParameterParser_ instance which can return all active parameters of the current execution group.
```cs
    public void Execute(ParameterParser parser)
    {
        var parameters = parser.GetActiveParameters(this);
        ...
    }
```
_GetActiveParameters_ will return a list of property names of the active parameters. The parameters can be checked like following:
```cs
    if (parameters.Contains(nameof(PricesOf)))
    {
    }
```
It is also legitimate to check _boolean_ parameters directly for true or false and a _string_ for null or empty. 
## Exceptions
The parameter parser's execute method could raise the following exceptions:
- _RequiredParametersMissingException_ - Raised if the execution group is marked _active_ and one of its required parameter is not set.
- _RequiredValuesMissingException_ - Raised if a parameter is called, but no value is passed.
- _UnknownParameterException_ - Raised if an unknown parameter is passed.
<br/><br/>
The following is a typical implementation of the static Main Method.
```cs
    public static void Main(string[] args)
    {
        var parser = new ParameterParser(new MainExecutionGroup(), new InstallationExecutionGroup());
        parser.DescriptionColor = ConsoleColor.Cyan;

        try
        {
            parser.Parse(args);
            if (!parser.Execute())
                parser.ShowHelp();
        }
        catch (Exception e)
        {
           Console.ForegroundColor = ConsoleColor.Red;
           Console.WriteLine(e.Message);
        }
        finally
        {
            Console.ResetColor();
        }
    }
```
## Parameter Description
The parameter description should contain usage explanation and usage examples. Examples and explanation typically starts with the program name and the involved parameter. Writing these strings directly in the description could lead to inconsistency if the parameter key or the program name is changed.<br/>
To encounter this problem the description has 4 tags that are replaced by the following:
```
$ux$ - Replaced by \n!!USAGE EXAMPLE: executableName -parameterKey
$mm$ - Replaced by \n!!executableName -parameterKey
$me$ - Replaced by executableName
$pm$ - Replaced by parameterKey
```
Example:
```cs
[Parameter("Creates a backup of the hosts file. Requires the full path of the back-up target directory.$mm$ [Directory]$ux$ C:\\Temp", "backup", "B")]
```
![](https://github.com/reflection-emit/Cauldron/blob/master/images/ParameterParser2.GIF)
A description paragraph can be highlighted by adding _!!_ at the beginning of the line.
```cs
[Parameter("Removes the scheduled task if exist.\n!!Be careful!", "remove-task", "R")]
```
![](https://github.com/reflection-emit/Cauldron/blob/master/images/ParameterParser1.GIF)
## Help Page
The help page is automatically shown if an exception is raised during execution.<br/>
An example of the help page:
![](https://github.com/reflection-emit/Cauldron/blob/master/images/ParameterParser3.GIF)
## Localization
The localization is based on Cauldron.Localization and it only requires and implementation of the _ILocalizationSource_ interface. See [Localization](https://github.com/reflection-emit/Cauldron/wiki/Localization) for more information.<br/>
The parser will automatically interprete the description in the _ExecutionGroupAttribute_ and the _ParameterAttribute_ as a key in the localization table.<br/>
In the following example the parser will look-up for the _mainGroupDescription_ key in the dictionary and will output its value instead of the "mainGroupDescription" string.
```cs
[ExecutionGroup("mainGroupDescription")]
public class MainExecutionGroup
{
...
}
```
Same in this case. The parser will look-up for _analyseFileDescription_ in the dictionary.
```cs
[Parameter("analyseFileDescription", "analyse", "A")]
public string AnalyseFile {get; set;}
```
The strings in the help page can be localized as well. The following keys has to be available in localization source otherwise only their keys are displayed.
- application-name
- version
- description
- product-name
- publisher
- usage-example
- mandatory

## Example