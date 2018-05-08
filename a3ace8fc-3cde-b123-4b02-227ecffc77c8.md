# TemplateWriterModel.Settings Property 
Additional header content 

Gets or sets a reference to the settings defined for this writer.

**Namespace:**&nbsp;<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public TemplateWriterSettingsModel Settings { get; set; }
```

**VB**<br />
``` VB
Public Property Settings As TemplateWriterSettingsModel
	Get
	Set
```


#### Property Value
Type: <a href="2b287fb0-ece5-d0b6-bb0a-0d94023fad99">TemplateWriterSettingsModel</a><br />Reference to the settings defined for this writer.

## Remarks

**ITEE Object Element Usage**<br />
``` XML
<Writer>
  <Settings/>
<Writer/>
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
<a href="5fe2f173-be93-b284-c770-7ad9fbb19742">TemplateWriterModel Class</a><br /><a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model Namespace</a><br />