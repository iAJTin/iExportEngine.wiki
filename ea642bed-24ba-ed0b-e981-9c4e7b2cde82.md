# PropertyModel Class
Additional header content 

Represents a custom property, it contains name/value.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="6632f561-4175-f1f2-939c-ac8b10159529">iTin.Export.Model.BaseModel</a>(PropertyModel)<br />&nbsp;&nbsp;&nbsp;&nbsp;iTin.Export.Model.PropertyModel<br />
**Namespace:**&nbsp;<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class PropertyModel : BaseModel<PropertyModel>, 
	ICloneable
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class PropertyModel
	Inherits BaseModel(Of PropertyModel)
	Implements ICloneable
```

The PropertyModel type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="bff2b222-0c4f-83bd-4982-076cce8f1677">PropertyModel</a></td><td>
Initializes a new instance of the PropertyModel class</td></tr></table>&nbsp;
<a href="#propertymodel-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="a78de5ea-5c95-a082-b54e-ced0962bda72">Name</a></td><td>
Gets or sets name of custom property.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="fee7182e-8d69-f4d1-a1fc-e779a01af019">Owner</a></td><td>
Gets the <a href="b0b4af43-2796-737a-c6d3-c99da922e088">PropertiesModel</a> that owns this PropertyModel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7e88785e-5670-4515-defa-d3f60ae16111">Properties</a></td><td>
Gets or sets a reference to user-defined property list for this element.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="ddadef6f-cfbe-322d-e115-3ef6ce259b66">Value</a></td><td>
Gets or sets value of custom property.</td></tr></table>&nbsp;
<a href="#propertymodel-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="99a4a692-ff65-abd5-6c91-11b0e5a30256">Clone</a></td><td>
Clones this instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="4253f171-71af-35d6-e1b1-47af647eb205">GetStaticBindingValue</a></td><td>
Gets the static binding value by reflection.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="60537b6c-f261-e08e-2eee-1007e9760316">SaveToFile(String)</a></td><td>
Saves to file.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="81bbc161-83e1-ff91-7904-4b6a5260f76c">SaveToFile(String, Exception)</a></td><td>
Serializes current BaseModel object into file
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="d84fa1d2-692a-9e10-e839-60da45d50f19">Serialize</a></td><td>
Serializes current BaseModel object into an Xml document.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="79c32584-b2b0-b6ca-0ade-5f0708e1a9b7">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr></table>&nbsp;
<a href="#propertymodel-class">Back to Top</a>

## Remarks

Belongs to: <strong>`Properties`</strong>. For more information, please see <a href="b0b4af43-2796-737a-c6d3-c99da922e088">PropertiesModel</a>. 
**TEE Object Element Usage**<br />
``` XML
<Property/>
```


<strong>Attributes</strong><table><tr><th>Attribute</th><th>Optional</th><th>Description</th></tr><tr><td><a href="a78de5ea-5c95-a082-b54e-ced0962bda72">Name</a></td><td align="center">No</td><td>Name of property.</td></tr><tr><td><a href="ddadef6f-cfbe-322d-e115-3ef6ce259b66">Value</a></td><td align="center">No</td><td>Value of property.</td></tr></table><strong>Compatibility table with native writers.</strong><table><tr><th>Comma-Separated Values<br />CsvWriter</th><th>Tab-Separated Values<br />TsvWriter</th><th>SQL Script<br />SqlScriptWriter</th><th>XML Spreadsheet 2003<br />Spreadsheet2003TabularWriter</th></tr><tr><td align="center">X</td><td align="center">X</td><td align="center">X</td><td align="center">X</td></tr></table> A <strong>`X`</strong> value indicates that the writer supports this element.


## See Also


#### Reference
<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model Namespace</a><br />