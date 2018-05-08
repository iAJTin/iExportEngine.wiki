# ExportSettings.CreateFromModels Method (ExportsModel, String)
Additional header content 

Returns a reference which contains specified export data model from the specified data model.

**Namespace:**&nbsp;<a href="3fffd16d-e8dd-a992-537b-8b7ec294fc13">iTin.Export</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ExportSettings CreateFromModels(
	ExportsModel model,
	string from
)
```

**VB**<br />
``` VB
Public Shared Function CreateFromModels ( 
	model As ExportsModel,
	from As String
) As ExportSettings
```


#### Parameters
&nbsp;<dl><dt>model</dt><dd>Type: <a href="c5606475-afec-0e56-1277-644804e4b2ce">iTin.Export.Model.ExportsModel</a><br />The model.</dd><dt>from</dt><dd>Type: System.String<br />Name of the data model to use.</dd></dl>

#### Return Value
Type: <a href="d8d655e9-5d05-0438-ab78-0c8d4761dd06">ExportSettings</a><br />A <a href="d8d655e9-5d05-0438-ab78-0c8d4761dd06">ExportSettings</a> object that represents export settings.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>FileNotFoundException</td><td>File exception</td></tr></table>

## Remarks
\[Missing <remarks> documentation for "M:iTin.Export.ExportSettings.CreateFromModels(iTin.Export.Model.ExportsModel,System.String)"\]

## See Also


#### Reference
<a href="d8d655e9-5d05-0438-ab78-0c8d4761dd06">ExportSettings Class</a><br /><a href="308b41dd-1108-609c-e924-2bcc5d4975ca">CreateFromModels Overload</a><br /><a href="3fffd16d-e8dd-a992-537b-8b7ec294fc13">iTin.Export Namespace</a><br />