# ICharacteristic Interface
 

Characteristic interface.

**Namespace:**&nbsp;<a href="N_BluetoothLE_Core">BluetoothLE.Core</a><br />**Assembly:**&nbsp;BluetoothLE.Core (in BluetoothLE.Core.dll) Version: 1.0.5879.15767

## Syntax

**C#**<br />
``` C#
public interface ICharacteristic
```

The ICharacteristic type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_ICharacteristic_CanRead">CanRead</a></td><td>
Gets a value indicating whether this instance can read.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_ICharacteristic_CanUpdate">CanUpdate</a></td><td>
Gets a value indicating whether this instance can update.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_ICharacteristic_CanWrite">CanWrite</a></td><td>
Gets a value indicating whether this instance can write.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_ICharacteristic_Id">Id</a></td><td>
Gets the unique identifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_ICharacteristic_NativeCharacteristic">NativeCharacteristic</a></td><td>
Gets the native characteristic. Should be cast to the appropriate type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_ICharacteristic_Properties">Properties</a></td><td>
Gets the characteristic's properties</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_ICharacteristic_StringValue">StringValue</a></td><td>
Gets the characteristic's value as a string.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_ICharacteristic_Uuid">Uuid</a></td><td>
Gets the UUID.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_ICharacteristic_Value">Value</a></td><td>
Gets the characteristic's value.</td></tr></table>&nbsp;
<a href="#icharacteristic-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_ICharacteristic_Read">Read</a></td><td>
Read the characteristic's value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_ICharacteristic_StartUpdates">StartUpdates</a></td><td>
Subscribe to the characteristic</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_ICharacteristic_StopUpdates">StopUpdates</a></td><td>
Unsubscribe from the characteristic</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_ICharacteristic_Write">Write</a></td><td>
Write the specified data to the characteristic</td></tr></table>&nbsp;
<a href="#icharacteristic-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_BluetoothLE_Core_ICharacteristic_ValueUpdated">ValueUpdated</a></td><td>
Occurs when value updated.</td></tr></table>&nbsp;
<a href="#icharacteristic-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_BluetoothLE_Core">BluetoothLE.Core Namespace</a><br />