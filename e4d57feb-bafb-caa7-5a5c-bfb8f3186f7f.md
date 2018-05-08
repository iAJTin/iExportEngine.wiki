# DocumentModel.Footer Property 
Additional header content 

Gets or sets a reference to footer document configuration, it allow define margin and data.

**Namespace:**&nbsp;<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public DocumentFooterModel Footer { get; set; }
```

**VB**<br />
``` VB
Public Property Footer As DocumentFooterModel
	Get
	Set
```


#### Property Value
Type: <a href="cefbe81a-a024-dc8a-bc8c-bc7cf73dd579">DocumentFooterModel</a><br />Reference to footer document configuration, it allow define margin and data.

## Remarks

**ITEE Object Element Usage**<br />
``` XML
<Document>
  <Footer .../>
  ...
</Document>
```


<strong>Compatibility table with native writers.</strong><table><tr><th>Comma-Separated Values<br />CsvWriter</th><th>Tab-Separated Values<br />TsvWriter</th><th>SQL Script<br />SqlScriptWriter</th><th>XML Spreadsheet 2003<br />Spreadsheet2003TabularWriter</th></tr><tr><td align="center">No has effect</td><td align="center">No has effect</td><td align="center">No has effect</td><td align="center">X</td></tr></table> A <strong>`X`</strong> value indicates that the writer supports this element.


## See Also


#### Reference
<a href="71e106d1-8d5a-0acb-64b2-8f455c2396da">DocumentModel Class</a><br /><a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model Namespace</a><br />