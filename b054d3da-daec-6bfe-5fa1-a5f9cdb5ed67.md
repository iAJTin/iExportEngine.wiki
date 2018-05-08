# StylesModel Class
Additional header content 

Root element of <strong>iTin Export Engine</strong> configuration file that contains a list with export definition.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="6632f561-4175-f1f2-939c-ac8b10159529">iTin.Export.Model.BaseModel</a>(<a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection</a>(<a href="baeb266c-8597-5b32-68a5-12c1b3e5d907">StyleModel</a>, <a href="e1dfde3f-9004-9952-67e4-86a67fb18e84">GlobalResourcesModel</a>))<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">iTin.Export.Model.BaseSimpleModelCollection</a>(<a href="baeb266c-8597-5b32-68a5-12c1b3e5d907">StyleModel</a>, <a href="e1dfde3f-9004-9952-67e4-86a67fb18e84">GlobalResourcesModel</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="1602f533-6779-8fab-d93a-b17fbbec4147">iTin.Export.Model.BaseComplexModelCollection</a>(<a href="baeb266c-8597-5b32-68a5-12c1b3e5d907">StyleModel</a>, <a href="e1dfde3f-9004-9952-67e4-86a67fb18e84">GlobalResourcesModel</a>, String)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iTin.Export.Model.StylesModel<br />
**Namespace:**&nbsp;<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class StylesModel : BaseComplexModelCollection<StyleModel, GlobalResourcesModel, string>, 
	ICloneable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class StylesModel
	Inherits BaseComplexModelCollection(Of StyleModel, GlobalResourcesModel, String)
	Implements ICloneable
```

The StylesModel type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="f2d82d64-c13e-0d40-851e-c37b43cb3e8a">StylesModel</a></td><td>
Initializes a new instance of the StylesModel class.</td></tr></table>&nbsp;
<a href="#stylesmodel-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7a6f572e-f4ae-0452-0539-e3bcbe7a9cfe">Count</a></td><td>
Gets the number of elements contained in the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="686d1ff7-8d7f-5376-0b19-65a98f12bfe2">IsDefault</a></td><td>
When overridden in a derived class, gets a value indicating whether this instance contains the default.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="70fc32c9-da58-7a92-a923-5d478d38a9de">IsReadOnly</a></td><td>
Gets a value indicating whether the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a> is read-only.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="6ca01c41-d983-5a0d-75f5-2ded5cd86224">Item(TSearch)</a></td><td>
Gets or sets the element specified by *value*.
 (Inherited from <a href="1602f533-6779-8fab-d93a-b17fbbec4147">BaseComplexModelCollection(TItem, TParent, TSearch)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="b3e389af-21e0-0e26-8fd6-d59b8a31f18b">Item(Int32)</a></td><td>
Gets or sets the element at the specified index.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="c0ae863e-1d6b-9c90-d114-23cca2eda582">List</a></td><td>
Gets a reference to the inner list.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="4a51807c-8d1d-d6df-124e-1bd5301b1a59">Parent</a></td><td>
Gets a reference to the owner of the collection
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7e88785e-5670-4515-defa-d3f60ae16111">Properties</a></td><td>
Gets or sets a reference to user-defined property list for this element.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr></table>&nbsp;
<a href="#stylesmodel-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4ed6daaa-faee-f11e-1b12-ba563e6d3971">Add</a></td><td>
Adds an object to the end of the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="76bb792f-bd32-5006-cc4d-4d4400bf1d92">Clear</a></td><td>
Removes all elements from the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="22866558-c24d-9bee-4676-e620b5f9f986">Clone</a></td><td>
Clones this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="8e8a3533-94f6-3848-f48e-51dce80cde55">Contains(TSearch)</a></td><td>
Determines whether an element is in the <a href="1602f533-6779-8fab-d93a-b17fbbec4147">BaseComplexModelCollection(TItem, TParent, TSearch)</a>.
 (Inherited from <a href="1602f533-6779-8fab-d93a-b17fbbec4147">BaseComplexModelCollection(TItem, TParent, TSearch)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="094f4ef0-80d2-e610-a775-07751cd4ec6d">Contains(TItem)</a></td><td>
Determines whether an element is in the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="953d74be-70d0-385c-e21d-ab71991e68b9">CopyTo</a></td><td>
Copies the entire <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a> to a compatible one-dimensional array, starting at the specified index of the target array.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="99d3244c-f5b7-c75d-39e1-c7d9322e6382">Find</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the first occurrence within the entire <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="7a9b94a8-e093-1452-76f1-9cda5fb8d8ba">GetBy</a></td><td>

 (Overrides <a href="47086b66-48a9-2161-3291-58f14ab5d329">BaseComplexModelCollection(TItem, TParent, TSearch).GetBy(TSearch)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="2dc923f3-699f-504c-b9dd-4e2821238d7c">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="4253f171-71af-35d6-e1b1-47af647eb205">GetStaticBindingValue</a></td><td>
Gets the static binding value by reflection.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="89eb6b27-8b1e-39f2-a41b-e563c6fba11a">IndexOf</a></td><td>
Searches for the specified object and returns the zero-based index of the first occurrence within the entire <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="17dc0b72-ba88-b43f-6354-42e25a04d0dc">Insert</a></td><td>
Inserts an item to the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a> at the specified index.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="b0f4c53d-f6de-de16-cda9-d369ae47a239">Remove</a></td><td>
Removes the first occurrence of a specific object from the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="b8d3bc5d-f312-1b52-8903-5e4502dca58b">RemoveAt</a></td><td>
Removes the element at the specified index of the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="60537b6c-f261-e08e-2eee-1007e9760316">SaveToFile(String)</a></td><td>
Saves to file.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="81bbc161-83e1-ff91-7904-4b6a5260f76c">SaveToFile(String, Exception)</a></td><td>
Serializes current BaseModel object into file
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d84fa1d2-692a-9e10-e839-60da45d50f19">Serialize</a></td><td>
Serializes current BaseModel object into an Xml document.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="2bb056b4-47b8-254f-a6d1-ebfee1f82262">SetOwner</a></td><td>

 (Overrides <a href="15d88ece-c829-d6c1-109c-f1288e60ece2">BaseSimpleModelCollection(TItem, TParent).SetOwner(TItem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="79c32584-b2b0-b6ca-0ade-5f0708e1a9b7">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr></table>&nbsp;
<a href="#stylesmodel-class">Back to Top</a>

## Remarks

Represents <strong>`TEE` root</strong> element of a configuration file. 
**TEE Object Element Usage**<br />
``` XML
<?xml version="1.0" encoding="utf-8"?>

<Exports xmlns="http://schemas.iTin.com/export/engine/2013/configuration">
<Export/>
<Export/>
...
</Exports>
```


<strong>Attributes</strong>
&nbsp;<table><tr><th>Attribute</th><th>Description</th></tr><tr><td>xmlns</td><td>Namespace for the `iTin Export Engine (TEE)` configuration file.<br /></td></tr></table>&nbsp;
&nbsp;<table><tr><th>![Note](media/AlertNote.png) Note</th></tr><tr><td>The xsd schema file that will be used to validate the document are located in the location `VisualStudioInstallationFolder\Xml\Schemas`, also gives us the intellisense to write quickly the document.</td></tr></table>&nbsp;
<strong>Elements</strong>
&nbsp;<table><tr><th>Element</th><th>Description</th></tr><tr><td><a href="13f863a1-1fa2-f7f7-6e10-3b259f9afa3d">Items</a></td><td>Collection of export configurations. Each element is composed of a description and a data table definition.</td></tr></table>

## Examples
The following example shows a full configuration file. 
**XML**<br />
``` XML
<?xml version="1.0" encoding="utf-8"?>

<Exports xmlns="http://schemas.iTin.com/export/engine/2013/configuration">
<Export Name="iTin" Current="Yes">
<Description>Sample 1</Description>
<Table Name="SCR3SFL"
AutoFilter="Yes"
AutoFitColumns="Yes"
Alias="iTin Sample 1">
<Exporter>
<Writer Name="Spreadsheet2003TabularWriter"/>
<Behaviors>
<Download/>
<TransformFile Save="Yes"/>
</Behaviors>
</Exporter>
<Output>
<File>ExampleI</File>
<Path>~\Samples\Output\Writers\Demo\XML Spreadsheet</Path>
</Output>
<Styles>
<Style Name="Header">
<Content Color="#D9E1F2">
<Alignment Horizontal="Left"/>
<Text/>
</Content>
<Font Name="Calibri" Size="11" Bold="Yes"/>
</Style>
<Style Name="PeriodValue">
<Content Color="#B4C6E7">
<Alignment Horizontal="Right"/>
<DateTime Format="Year-Month"/>
</Content>
<Font Name="Calibri" Size="11"/>
</Style>
<Style Name="EuropeValue">
<Content Color="#B4C6E7">
<Alignment Horizontal="Right"/>
<Number Decimals="1" Separator="Yes"/>
</Content>
<Font Name="Calibri" Size="11"/>
</Style>
<Style Name="AfricaValue">
<Content Color="#B4C6E7">
<Alignment Horizontal="Right"/>
<Number Decimals="1" Separator="Yes"/>
</Content>
<Font Name="Calibri" Size="11"/>
</Style>
<Style Name="AsiaValue">
<Content Color="#B4C6E7">
<Alignment Horizontal="Right"/>
<Number Decimals="1" Separator="Yes"/>
</Content>
<Font Name="Calibri" Size="11"/>
</Style>
<Style Name="NorthAmericaValue">
<Content Color="#B4C6E7">
<Alignment Horizontal="Right"/>
<Number Decimals="1" Separator="Yes"/>
</Content>
<Font Name="Calibri" Size="11"/>
</Style>
<Style Name="SouthAmericaValue">
<Content Color="#B4C6E7">
<Alignment Horizontal="Right"/>
<Number Decimals="1" Separator="Yes"/>
</Content>
<Font Name="Calibri" Size="11"/>
</Style>
<Style Name="AustraliaValue">
<Content Color="#B4C6E7">
<Alignment Horizontal="Right"/>
<Number Decimals="1" Separator="Yes"/>
</Content>
<Font Name="Calibri" Size="11"/>
</Style>
</Styles>
<Fields>
<Field Name="PERIOD" Alias="Period">
<Header Style="Header"/>
<Value Style="PeriodValue"/>
</Field>
<Field Name="EUROPE" Alias="Europe">
<Header Style="Header"/>
<Value Style="EuropeValue"/>
</Field>
<Field Name="AFRICA" Alias="Africa">
<Header Style="Header"/>
<Value Style="AfricaValue"/>
</Field>
<Field Name="ASIA" Alias="Asia">
<Header Style="Header"/>
<Value Style="AsiaValue"/>
</Field>
<Field Name="NORTHAMERICA" Alias="North America">
<Header Style="Header"/>
<Value Style="NorthAmericaValue"/>
</Field>
<Field Name="SOUTHAMERICA" Alias="South America">
<Header Style="Header"/>
<Value Style="SouthAmericaValue"/>
</Field>
<Field Name="AUSTRALIA" Alias="Australia">
<Header Style="Header"/>
<Value Style="AustraliaValue"/>
</Field>
</Fields>
</Table>
</Export>
</Exports>
```


## See Also


#### Reference
<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model Namespace</a><br />