# IDevice Interface
 

The device interface.

**Namespace:**&nbsp;<a href="N_BluetoothLE_Core">BluetoothLE.Core</a><br />**Assembly:**&nbsp;BluetoothLE.Core (in BluetoothLE.Core.dll) Version: 1.0.5879.15767

## Syntax

**C#**<br />
``` C#
public interface IDevice
```

The IDevice type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IDevice_Id">Id</a></td><td>
Gets the unique identifier for the device</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IDevice_Name">Name</a></td><td>
Gets the device name</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IDevice_NativeDevice">NativeDevice</a></td><td>
Gets the native device object reference. Should be cast to the appropriate type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IDevice_Rssi">Rssi</a></td><td>
Gets the Received Signal Strength Indicator</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IDevice_Services">Services</a></td><td>
Gets the discovered services for the device</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IDevice_State">State</a></td><td>
Gets the state of the device</td></tr></table>&nbsp;
<a href="#idevice-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_IDevice_Disconnect">Disconnect</a></td><td>
Discconnect from the device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_IDevice_DiscoverServices">DiscoverServices</a></td><td>
Initiate a service discovery on the device</td></tr></table>&nbsp;
<a href="#idevice-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_BluetoothLE_Core_IDevice_ServiceDiscovered">ServiceDiscovered</a></td><td>
Occurs when services discovered.</td></tr></table>&nbsp;
<a href="#idevice-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_BluetoothLE_Core_Extensions_Write">Write</a></td><td>
Write the specified data to a device.
 (Defined by <a href="T_BluetoothLE_Core_Extensions">Extensions</a>.)</td></tr></table>&nbsp;
<a href="#idevice-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_BluetoothLE_Core">BluetoothLE.Core Namespace</a><br />