# CharacteristicPropertyType Enumeration
 

Characteristic property type.

**Namespace:**&nbsp;<a href="N_BluetoothLE_Core">BluetoothLE.Core</a><br />**Assembly:**&nbsp;BluetoothLE.Core (in BluetoothLE.Core.dll) Version: 1.0.5879.15767

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum CharacteristicPropertyType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:BluetoothLE.Core.CharacteristicPropertyType.Broadcast">**Broadcast**</td><td>1</td><td>The characteristic allows a broadcast</td></tr><tr><td /><td target="F:BluetoothLE.Core.CharacteristicPropertyType.Read">**Read**</td><td>2</td><td>The characteristic allows a read.</td></tr><tr><td /><td target="F:BluetoothLE.Core.CharacteristicPropertyType.AppleWriteWithoutResponse">**AppleWriteWithoutResponse**</td><td>4</td><td>The characteristic allows a write without response (Apple-specific)</td></tr><tr><td /><td target="F:BluetoothLE.Core.CharacteristicPropertyType.WriteWithoutResponse">**WriteWithoutResponse**</td><td>8</td><td>The characterisitic allows a write without response</td></tr><tr><td /><td target="F:BluetoothLE.Core.CharacteristicPropertyType.Notify">**Notify**</td><td>16</td><td>The characteristic allows notify</td></tr><tr><td /><td target="F:BluetoothLE.Core.CharacteristicPropertyType.Indicate">**Indicate**</td><td>32</td><td>The characterisitc allows indicate</td></tr><tr><td /><td target="F:BluetoothLE.Core.CharacteristicPropertyType.AuthenticatedSignedWrites">**AuthenticatedSignedWrites**</td><td>64</td><td>The characteristic allows authenticated signed writes</td></tr><tr><td /><td target="F:BluetoothLE.Core.CharacteristicPropertyType.ExtendedProperties">**ExtendedProperties**</td><td>128</td><td>The characteristic has extended properties</td></tr><tr><td /><td target="F:BluetoothLE.Core.CharacteristicPropertyType.NotifyEncryptionRequired">**NotifyEncryptionRequired**</td><td>256</td><td>The characterisitic requires notify subscription to be encrypted</td></tr><tr><td /><td target="F:BluetoothLE.Core.CharacteristicPropertyType.IndicateEncryptionRequired">**IndicateEncryptionRequired**</td><td>512</td><td>The characteristic requires indicate subscription to be encrypted</td></tr></table>

## See Also


#### Reference
<a href="N_BluetoothLE_Core">BluetoothLE.Core Namespace</a><br />