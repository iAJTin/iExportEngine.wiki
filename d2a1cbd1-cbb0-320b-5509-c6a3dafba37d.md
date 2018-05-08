# TemplateModel.File Property 
Additional header content 

Gets or sets template file name. To specify a relative path use the character (~).

**Namespace:**&nbsp;<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public string File { get; set; }
```

**VB**<br />
``` VB
Public Property File As String
	Get
	Set
```


#### Property Value
Type: String<br />The template file name. To specify a relative path use the character (~).

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentNullException</td><td>If *value* is <strong>null</strong>.</td></tr><tr><td><a href="e1597758-9845-9910-25a5-aeb6c889effb">InvalidPathNameException</a></td><td>If *value* is an invalid path.</td></tr></table>

## Remarks

**ITEE Object Element Usage**<br />
``` XML
<Template>
  <File>string</Path>
</Template>
```


## Examples
The following example shows how to use this element. 
**XML**<br />
``` XML
<?xml version="1.0" encoding="utf-8"?>

<Exports xmlns="http://schemas.iTin.com/export/engine/2013/configuration">
  <Export Name="Test" Current="Yes">
    <Description>Sample Export</Description>
    <Table Name="R740D01">
      <Exporter>
        <Template>
          <File>~\Samples\Input\Doc Templates\DocxSampleTemplate.docx</File>
          <Writer Name="DocxFreeTemplateWriter">
            <Settings FieldPrefix="@@" TrimFields="Yes"/>
          </Writer>
        </Template>
        <Behaviors>
          <Download/>
        </Behaviors>
      </Exporter>
      <Output>
        <File>SampleTemplate</File>
        <Path>~\Samples\Output\Templates</Path>
      </Output>
    </Table>
  </Export>
</Exports>
```


## See Also


#### Reference
<a href="c7dd52fd-80e8-a20b-b78f-9a20cbdfe6e6">TemplateModel Class</a><br /><a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model Namespace</a><br />