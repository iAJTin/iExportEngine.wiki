# ChartPlotsModel Class
Additional header content 

\[Missing <summary> documentation for "T:iTin.Export.Model.ChartPlotsModel"\]


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;<a href="6632f561-4175-f1f2-939c-ac8b10159529">iTin.Export.Model.BaseModel</a>(<a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection</a>(<a href="ea231265-fbd3-a14c-2772-7478f71a56e9">ChartPlotModel</a>, <a href="a8ddbbae-39bf-79b5-58c6-02bf57059871">ChartModel</a>))<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">iTin.Export.Model.BaseSimpleModelCollection</a>(<a href="ea231265-fbd3-a14c-2772-7478f71a56e9">ChartPlotModel</a>, <a href="a8ddbbae-39bf-79b5-58c6-02bf57059871">ChartModel</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="1602f533-6779-8fab-d93a-b17fbbec4147">iTin.Export.Model.BaseComplexModelCollection</a>(<a href="ea231265-fbd3-a14c-2772-7478f71a56e9">ChartPlotModel</a>, <a href="a8ddbbae-39bf-79b5-58c6-02bf57059871">ChartModel</a>, String)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iTin.Export.Model.ChartPlotsModel<br />
**Namespace:**&nbsp;<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model</a><br />**Assembly:**&nbsp;iTin.Export.Core (in iTin.Export.Core.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class ChartPlotsModel : BaseComplexModelCollection<ChartPlotModel, ChartModel, string>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class ChartPlotsModel
	Inherits BaseComplexModelCollection(Of ChartPlotModel, ChartModel, String)
```

The ChartPlotsModel type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="9eaa49a0-7f24-3116-831a-76758011f70e">ChartPlotsModel</a></td><td>
Initializes a new instance of the ChartPlotsModel class.</td></tr></table>&nbsp;
<a href="#chartplotsmodel-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="4c4bf083-be52-1922-28b8-0799343f13ff">Border</a></td><td>
Gets or sets a reference that contains the visual setting for common border of plots.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7a6f572e-f4ae-0452-0539-e3bcbe7a9cfe">Count</a></td><td>
Gets the number of elements contained in the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="cd3b80a6-0379-744c-ebdf-ed358cbebf85">IsDefault</a></td><td>
Gets a value indicating whether this instance contains the default.
 (Overrides <a href="686d1ff7-8d7f-5376-0b19-65a98f12bfe2">BaseSimpleModelCollection(TItem, TParent).IsDefault</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="70fc32c9-da58-7a92-a923-5d478d38a9de">IsReadOnly</a></td><td>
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
<a href="#chartplotsmodel-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4ed6daaa-faee-f11e-1b12-ba563e6d3971">Add</a></td><td>
Adds an object to the end of the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="76bb792f-bd32-5006-cc4d-4d4400bf1d92">Clear</a></td><td>
Removes all elements from the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="8e8a3533-94f6-3848-f48e-51dce80cde55">Contains(TSearch)</a></td><td>
Determines whether an element is in the <a href="1602f533-6779-8fab-d93a-b17fbbec4147">BaseComplexModelCollection(TItem, TParent, TSearch)</a>.
 (Inherited from <a href="1602f533-6779-8fab-d93a-b17fbbec4147">BaseComplexModelCollection(TItem, TParent, TSearch)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="094f4ef0-80d2-e610-a775-07751cd4ec6d">Contains(TItem)</a></td><td>
Determines whether an element is in the <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="953d74be-70d0-385c-e21d-ab71991e68b9">CopyTo</a></td><td>
Copies the entire <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a> to a compatible one-dimensional array, starting at the specified index of the target array.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td> (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td> (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="99d3244c-f5b7-c75d-39e1-c7d9322e6382">Find</a></td><td>
Searches for an element that matches the conditions defined by the specified predicate, and returns the first occurrence within the entire <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.
 (Inherited from <a href="b4adb97a-faa8-dcba-4b06-9f20cda532a6">BaseSimpleModelCollection(TItem, TParent)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="eb0ebffa-fd4a-5c64-38c8-42863c6fe823">GetBy</a></td><td>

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
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="523a8500-302f-22e6-4070-dd83819f2e9f">SetOwner</a></td><td>

 (Overrides <a href="15d88ece-c829-d6c1-109c-f1288e60ece2">BaseSimpleModelCollection(TItem, TParent).SetOwner(TItem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="79c32584-b2b0-b6ca-0ade-5f0708e1a9b7">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="6632f561-4175-f1f2-939c-ac8b10159529">BaseModel(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="f86a2f20-01d8-90ce-3102-607e38507292">Validate</a></td><td>
Validates chart definition list.</td></tr></table>&nbsp;
<a href="#chartplotsmodel-class">Back to Top</a>

## Remarks

The following table shows the different nodes of model which are of collection type.
&nbsp;<table><tr><th>Class</th><th>Description</th></tr><tr><td><a href="790c2cbf-8fc4-51cb-7dba-7cdc6b711b41">HostsModel</a></td><td /></tr><tr><td><a href="414cde2b-bdd9-347e-5753-c2fe9b5d3327">ImagesModel</a></td><td /></tr><tr><td><a href="af92041c-0246-54ab-9e61-08285978a102">BlockLinesModel</a></td><td /></tr><tr><td><a href="95d61acd-6f5f-0ee8-bc86-0540ddee801a">FixedModel</a></td><td /></tr><tr><td><a href="49a5a907-f35c-8597-54ea-c5614f7739b6">ColumnHeadersModel</a></td><td /></tr><tr><td><a href="67f244a8-b0dc-ea30-9ef6-fe4c85935202">FieldsModel</a></td><td /></tr><tr><td><a href="547a35f3-e686-253a-7e42-cf5bb8026131">GroupsModel</a></td><td /></tr><tr><td><a href="b054d3da-daec-6bfe-5fa1-a5f9cdb5ed67">StylesModel</a></td><td /></tr><tr><td><a href="123d986f-25fc-2080-3ace-3716c333d016">LinesModel</a></td><td /></tr><tr><td><a href="bc2c9bf4-e095-1e0c-6542-f1f0f28121a2">BordersModel</a></td><td /></tr><tr><td>ChartPlotsModel</td><td /></tr><tr><td><a href="7094ae9b-d15d-e552-ce39-6aee1ddbb317">ServerCredentialsModel</a></td><td /></tr><tr><td><a href="cc26cd36-7336-c8d7-a10c-62ea6560a304">PiecesModel</a></td><td /></tr></table>

## See Also


#### Reference
<a href="ef57ffcc-e95e-b212-5a46-9aa6f5a3511f">iTin.Export.Model Namespace</a><br />