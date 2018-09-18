# Coding Standards
## A list of all the coding standards that this group will use as a guideline to make the code easier to read for the entire group.

### Formatting
To make the coding done by one member of the team easy to read for the rest of the team we need to ensure that we apply a neat type of formatting to our code. Formatting code by using tabs to seperate sections allows people to easily recognise what sections rest inside others. We also need to ensure that our code is spaced out rather then a whole statement sitting on one line. 

**What not to do**

(for(i=0;i<s;i++){a[i]=b[i];})

**What to do instead** 

for(index = 0; index < size; index++)

{

arrayA[ index ] = arrayB[ index ];

}

***

### Naming conventions 
When naming our variables and classes within our code we need them all the follow the rules so when being edited you don't have to go and search for the variables name you can easily remember it. The naming conventions we will be following for variables are: 

***

### Commenting 
Commenting on code needs to be a small simple sentences or few that allow the reader to quickly and easily obtain the knowledge of what the code following it does and what it interacts with. Comments should not state how something works only what its purpose is. If you feel your comment is becoming too long or complex you need to either re-write your comment and make it shorter or re-write your code to make it easier to explain.

# Converter used for Code Conversion to C#
```
converter.telerik.com

Coding convention = PascalCaseMethods, _camelCaseVariables
```
# Other tools that could be used to convert VB.NET to C#
Other converters that we could've used included the "Code Converter C# to/from VB.NET" extension that is available for Visual Basic on the Visual Basic Marketplace. Once installed, it allows you to convert either snippets or whole files of code to C# from VB.NET by simply right-clicking.
Another potential converter was the "MindFusion" code converter. It has a similar interface to our prerfered option, "Telerik", but we chose Telerik over this converter as MindFusion was broken and did not convert code when it was prompted to.

# Naming Conventions
## Classes and Methods

```
public class ClientActivity {

    public void ClearStatistics() {
        //...
    }
    public void CalculateStatistics() {
        //...
    } 
}
```

## Arguments and Local Variables
```
public class Math {
    
    public void Add(LogEvent logEvent) {
        int itemCount = logEvent.Items.Count;
        // ...
    }
}
```

## Commenting
For comments longer than 2 lines use 

```
/* This is a comment
 * more than
 */ 2 lines
public void Add(LogEvent logEvent) {
    ....
}
```


