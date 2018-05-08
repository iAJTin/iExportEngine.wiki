# PropertyModel.Value Property 
Additional header content 

Gets or sets value of custom property.

**Namespace:**&nbsp;<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public string Value { get; set; }
```

**VB**<br />
``` VB
Public Property Value As String
	Get
	Set
```


#### Property Value
Type: String<br />Value of custom property.

## Remarks

**TEE Object Element Usage**<br />
``` XML
<Property Value="string" .../>
```


<strong>Compatibility table with native writers.</strong><table><tr><th>Comma-Separated Values<br />CsvWriter</th><th>Tab-Separated Values<br />TsvWriter</th><th>SQL Script<br />SqlScriptWriter</th><th>XML Spreadsheet 2003<br />Spreadsheet2003TabularWriter</th></tr><tr><td align="center">X</td><td align="center">X</td><td align="center">X</td><td align="center">X</td></tr></table> A <strong>`X`</strong> value indicates that the writer supports this element.


## See Also


#### Reference
<a href="ea642bed-24ba-ed0b-e981-9c4e7b2cde82">PropertyModel Class</a><br /><a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model Namespace</a><br />