# Extensions.Write Method 
 

Write the specified data to a device.

**Namespace:**&nbsp;<a href="N_BluetoothLE_Core">BluetoothLE.Core</a><br />**Assembly:**&nbsp;BluetoothLE.Core (in BluetoothLE.Core.dll) Version: 1.0.5879.15767

## Syntax

**C#**<br />
``` C#
public static void Write(
	this IDevice device,
	string serviceUuid,
	string characteristicUuid,
	byte[] data
)
```


#### Parameters
&nbsp;<dl><dt>device</dt><dd>Type: <a href="T_BluetoothLE_Core_IDevice">BluetoothLE.Core.IDevice</a><br />The device to write the data to.</dd><dt>serviceUuid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The service to write the data to.</dd><dt>characteristicUuid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The characteristic to write the data to.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The data to write to the device.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_BluetoothLE_Core_IDevice">IDevice</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BluetoothLE_Core_Extensions">Extensions Class</a><br /><a href="N_BluetoothLE_Core">BluetoothLE.Core Namespace</a><br />