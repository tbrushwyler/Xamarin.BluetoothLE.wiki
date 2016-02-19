# IAdapter Interface
 

Adapter interface that handles device discovery and connection.

**Namespace:**&nbsp;<a href="N_BluetoothLE_Core">BluetoothLE.Core</a><br />**Assembly:**&nbsp;BluetoothLE.Core (in BluetoothLE.Core.dll) Version: 1.0.5879.15767

## Syntax

**C#**<br />
``` C#
public interface IAdapter
```

The IAdapter type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IAdapter_ConnectedDevices">ConnectedDevices</a></td><td>
Gets the connected devices.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IAdapter_ConnectionTimeout">ConnectionTimeout</a></td><td>
Gets or sets the amount of time to attempt to connect to a device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IAdapter_DiscoveredDevices">DiscoveredDevices</a></td><td>
Gets the discovered devices.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IAdapter_IsScanning">IsScanning</a></td><td>
Gets a value indicating whether this instance is scanning.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_BluetoothLE_Core_IAdapter_ScanTimeout">ScanTimeout</a></td><td>
Gets or sets the amount of time to scan for devices.</td></tr></table>&nbsp;
<a href="#iadapter-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_IAdapter_ConnectToDevice">ConnectToDevice</a></td><td>
Connect to a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_IAdapter_DisconnectDevice">DisconnectDevice</a></td><td>
Discconnect from a device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_IAdapter_StartScanningForDevices">StartScanningForDevices()</a></td><td>
Start scanning for devices.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_IAdapter_StartScanningForDevices_1">StartScanningForDevices(String[])</a></td><td>
Start scanning for devices.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_BluetoothLE_Core_IAdapter_StopScanningForDevices">StopScanningForDevices</a></td><td>
Stop scanning for devices.</td></tr></table>&nbsp;
<a href="#iadapter-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_BluetoothLE_Core_IAdapter_DeviceConnected">DeviceConnected</a></td><td>
Occurs when device connected.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_BluetoothLE_Core_IAdapter_DeviceDisconnected">DeviceDisconnected</a></td><td>
Occurs when device disconnected.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_BluetoothLE_Core_IAdapter_DeviceDiscovered">DeviceDiscovered</a></td><td>
Occurs when device discovered.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_BluetoothLE_Core_IAdapter_DeviceFailedToConnect">DeviceFailedToConnect</a></td><td>
Occurs when a device failed to connect.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_BluetoothLE_Core_IAdapter_ScanTimeoutElapsed">ScanTimeoutElapsed</a></td><td>
Occurs when scan timeout elapsed.</td></tr></table>&nbsp;
<a href="#iadapter-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_BluetoothLE_Core">BluetoothLE.Core Namespace</a><br />