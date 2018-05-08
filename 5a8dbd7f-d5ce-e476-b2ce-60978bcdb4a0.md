# GroupModel Class
Additional header content 

Contains a collection of field names. Each element is result of the union of a field list.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="6632f561-4175-f1f2-939c-ac8b10159529">iTin.Export.Model.BaseModel</a>(GroupModel)<br />&nbsp;&nbsp;&nbsp;&nbsp;iTin.Export.Model.GroupModel<br />
**Namespace:**&nbsp;<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class GroupModel : BaseModel<GroupModel>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class GroupModel
	Inherits BaseModel(Of GroupModel)
```

The GroupModel type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="ecb15cb0-7e57-c4a9-1689-85a4f183cc8c">GroupModel</a></td><td>
Initializes a new instance of the GroupModel class</td></tr></table>&nbsp;
<a href="#groupmodel-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="b72f6f8a-2e9c-df85-2f5e-47193f23d6ab">Fields</a></td><td>
Gets or sets collection of fields contained within the group.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="c4088ca1-754e-c0c2-fbee-dcf71c85484e">Multiline</a></td><td>
Gets a value indicating whether this is a multiline field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="73fbd426-4655-82f4-8e2d-aee272c1e63b">Name</a></td><td>
Gets or sets the name of the group.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7e88785e-5670-4515-defa-d3f60ae16111">Properties</a></td><td>
Gets or sets a reference to user-defined property list for this element.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr></table>&nbsp;
<a href="#groupmodel-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="4253f171-71af-35d6-e1b1-47af647eb205">GetStaticBindingValue</a></td><td>
Gets the static binding value by reflection.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="60537b6c-f261-e08e-2eee-1007e9760316">SaveToFile(String)</a></td><td>
Saves to file.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="81bbc161-83e1-ff91-7904-4b6a5260f76c">SaveToFile(String, Exception)</a></td><td>
Serializes current BaseModel object into file
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d84fa1d2-692a-9e10-e839-60da45d50f19">Serialize</a></td><td>
Serializes current BaseModel object into an Xml document.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="751b2013-9c58-f61e-77f9-440087c1c16b">SetOwner</a></td><td>
Sets the element that owns this GroupModel.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="79c32584-b2b0-b6ca-0ade-5f0708e1a9b7">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr></table>&nbsp;
<a href="#groupmodel-class">Back to Top</a>

## Remarks

Belongs to: <strong>`Groups`</strong>. For more information, please see <a href="547a35f3-e686-253a-7e42-cf5bb8026131">GroupsModel</a>. 
**ITEE Object Element Usage**<br />
``` XML
<Group ...>
  <Field/>
  <Field/>
  ... 
</Group>
```


<strong>Attributes</strong><table><tr><th>Attribute</th><th>Optional</th><th>Description</th></tr><tr><td><a href="73fbd426-4655-82f4-8e2d-aee272c1e63b">Name</a></td><td align="center">No</td><td>Name of the group.</td></tr></table><strong>Elements</strong>
&nbsp;<table><tr><th>Element</th><th>Description</th></tr><tr><td><a href="b72f6f8a-2e9c-df85-2f5e-47193f23d6ab">Fields</a></td><td>Collection of fields contained within the group. Each element is composed of a field name and origin a field separator.</td></tr></table>&nbsp;
<strong>Compatibility table with native writers.</strong><table><tr><th>Comma-Separated Values<br />CsvWriter</th><th>Tab-Separated Values<br />TsvWriter</th><th>SQL Script<br />SqlScriptWriter</th><th>XML Spreadsheet 2003<br />Spreadsheet2003TabularWriter</th></tr><tr><td align="center">X</td><td align="center">X</td><td align="center">X</td><td align="center">X</td></tr></table> A <strong>`X`</strong> value indicates that the writer supports this element.


## See Also


#### Reference
<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model Namespace</a><br />