# AxisDefinitionValuesModel Class
Additional header content 

Represents the visual setting the values of a axis.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="6632f561-4175-f1f2-939c-ac8b10159529">iTin.Export.Model.BaseModel</a>(AxisDefinitionValuesModel)<br />&nbsp;&nbsp;&nbsp;&nbsp;iTin.Export.Model.AxisDefinitionValuesModel<br />
**Namespace:**&nbsp;<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class AxisDefinitionValuesModel : BaseModel<AxisDefinitionValuesModel>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class AxisDefinitionValuesModel
	Inherits BaseModel(Of AxisDefinitionValuesModel)
```

The AxisDefinitionValuesModel type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="98b06099-3855-fafc-9818-f327b8890236">AxisDefinitionValuesModel</a></td><td>
Initializes a new instance of the AxisDefinitionValuesModel class.</td></tr></table>&nbsp;
<a href="#axisdefinitionvaluesmodel-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="0a8de7c1-eb41-739b-671f-2b36349d1f16">HasMaximunValue</a></td><td>
Gets a value that indicates whether the axis maximum value is the default value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="887f8ae6-0f8e-d386-2235-05c2b8ac20c1">HasMinimunValue</a></td><td>
Gets a value that indicates whether the axis minimun value is the default value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="0f66b4de-3118-2588-12d2-d2dba29ffb07">IsDefault</a></td><td>
Gets a value indicating whether this instance contains the default.
 (Overrides BaseModel.IsDefault.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="b6fedd6c-4730-a6ed-6460-9d7c041f66fe">Maximun</a></td><td>
Gets or sets maximun value of axis.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="e0bcb224-a8bb-7830-f0c3-882ffea25fc7">Minimun</a></td><td>
Gets or sets maximun value of axis.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7e88785e-5670-4515-defa-d3f60ae16111">Properties</a></td><td>
Gets or sets a reference to user-defined property list for this element.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr></table>&nbsp;
<a href="#axisdefinitionvaluesmodel-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="4253f171-71af-35d6-e1b1-47af647eb205">GetStaticBindingValue</a></td><td>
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
<a href="#axisdefinitionvaluesmodel-class">Back to Top</a>

## Remarks

Belongs to: <strong>`Category`</strong>, or <strong>`Values`</strong>. For more information, please see <a href="e024e6f0-d771-be00-2a14-5c25143a0810">AxisDefinitionModel</a>. 
**ITEE Object Element Usage**<br />
``` XML
<Values/>
```


<strong>Attributes</strong><table><tr><th>Attribute</th><th>Optional</th><th>Description</th></tr><tr><td><a href="b6fedd6c-4730-a6ed-6460-9d7c041f66fe">Maximun</a></td><td align="center">Yes</td><td>A String that contains the maximun value of axis. Accepts only numbers in floating point. The default is "`Autodetect`".</td></tr><tr><td><a href="e0bcb224-a8bb-7830-f0c3-882ffea25fc7">Minimun</a></td><td align="center">Yes</td><td>A String that contains the minimun value of axis. Accepts only numbers in floating point. The default is "`Autodetect`".</td></tr></table><strong>Compatibility table with native writers.</strong><table><tr><th>Comma-Separated Values<br />CsvWriter</th><th>Tab-Separated Values<br />TsvWriter</th><th>SQL Script<br />SqlScriptWriter</th><th>XML Spreadsheet 2003<br />Spreadsheet2003TabularWriter</th></tr><tr><td align="center">No has effect</td><td align="center">No has effect</td><td align="center">No has effect</td><td align="center">No has effect</td></tr></table> A <strong>`X`</strong> value indicates that the writer supports this element.


## See Also


#### Reference
<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model Namespace</a><br />