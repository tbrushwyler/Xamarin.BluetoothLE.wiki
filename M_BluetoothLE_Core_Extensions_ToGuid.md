# Extensions.ToGuid Method 
 

Convert a UUID to a Guid by using it as the first part of the Guid {0}-0000-1000-8000-00805f9b34fb

**Namespace:**&nbsp;<a href="N_BluetoothLE_Core">BluetoothLE.Core</a><br />**Assembly:**&nbsp;BluetoothLE.Core (in BluetoothLE.Core.dll) Version: 1.0.5879.15767

## Syntax

**C#**<br />
``` C#
public static Guid ToGuid(
	this string uuid
)
```


#### Parameters
&nbsp;<dl><dt>uuid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The UUID to convert. If the string is 4 characters, "0000" will be appended before creating the Guid. If the string is 8 characters, nothing is appended before creating the Guid. If the string is not 4 characters or 8 characters, the exact Guid is parsed from the input.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />The Guid representing the supplied UUID.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BluetoothLE_Core_Extensions">Extensions Class</a><br /><a href="N_BluetoothLE_Core">BluetoothLE.Core Namespace</a><br />