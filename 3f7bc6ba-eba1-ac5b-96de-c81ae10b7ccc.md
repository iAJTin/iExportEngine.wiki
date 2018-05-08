# ChartBorderModel.Style Property 
Additional header content 

Gets or sets preferred border line style.

**Namespace:**&nbsp;<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public KnownLineStyle Style { get; set; }
```

**VB**<br />
``` VB
Public Property Style As KnownLineStyle
	Get
	Set
```


#### Property Value
Type: <a href="875a56ff-2dbd-4d1b-2ef6-f799fddacf56">KnownLineStyle</a><br />Preferred border line style. The default is <a href="875a56ff-2dbd-4d1b-2ef6-f799fddacf56">Continuous</a>

## Remarks

**ITEE Object Element Usage**<br />
``` XML
<Border Style="Continuous|Dash|DashDot|DashDotDot|Dot" ...>
  ...
</Border>
```


<strong>Compatibility table with native writers.</strong><table><tr><th>Comma-Separated Values<br />CsvWriter</th><th>Tab-Separated Values<br />TsvWriter</th><th>SQL Script<br />SqlScriptWriter</th><th>XML Spreadsheet 2003<br />Spreadsheet2003TabularWriter</th></tr><tr><td align="center">No has effect</td><td align="center">No has effect</td><td align="center">No has effect</td><td align="center">No has effect</td></tr></table> A <strong>`X`</strong> value indicates that the writer supports this element.


## See Also


#### Reference
<a href="7fbcffe4-1777-14c9-77c4-ca1def41b61d">ChartBorderModel Class</a><br /><a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model Namespace</a><br />