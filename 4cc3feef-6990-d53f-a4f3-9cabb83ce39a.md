# ExportSettings.ImportFrom Method (Uri)
Additional header content 

Returns a export settings object reference from a configuration file.

**Namespace:**&nbsp;<a href="3fffd16d-e8dd-a992-537b-8b7ec294fc13">iTin.Export</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ExportSettings ImportFrom(
	Uri configuration
)
```

**VB**<br />
``` VB
Public Shared Function ImportFrom ( 
	configuration As Uri
) As ExportSettings
```


#### Parameters
&nbsp;<dl><dt>configuration</dt><dd>Type: System.Uri<br />Configuration file path.</dd></dl>

#### Return Value
Type: <a href="d8d655e9-5d05-0438-ab78-0c8d4761dd06">ExportSettings</a><br />A <a href="d8d655e9-5d05-0438-ab78-0c8d4761dd06">ExportSettings</a> object that represents export settings.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>FileNotFoundException</td><td>File exception</td></tr></table>

## Remarks
\[Missing <remarks> documentation for "M:iTin.Export.ExportSettings.ImportFrom(System.Uri)"\]

## See Also


#### Reference
<a href="d8d655e9-5d05-0438-ab78-0c8d4761dd06">ExportSettings Class</a><br /><a href="d97872e3-fbc9-d3ad-4974-6d02431e55a9">ImportFrom Overload</a><br /><a href="3fffd16d-e8dd-a992-537b-8b7ec294fc13">iTin.Export Namespace</a><br />