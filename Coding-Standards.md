converter.telerik.com

Coding convention = PascalCaseMethods, _camelCaseVariables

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


