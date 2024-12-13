# GVars Creation

To create a GVar TODO

# GVars Getting

## Example for Chapter
```cs

var list = GameDatabase.Instance.GVarDatabase.GetGVarListByName("WorldVars");
var gVar = list.GetGVarByName("CurrentChapter");
var chapterValue = (int)gVar.GetGenericValue();

// Or

var list = GameDatabase.Instance.GVarDatabase.GetGVarListByName("WorldVars");
var gVar = list.GetGVarByName("CurrentChapter") as GInt;
int chapterValue = gVar.GetValue();

``` 
_Code is from HanHan, thanks!_