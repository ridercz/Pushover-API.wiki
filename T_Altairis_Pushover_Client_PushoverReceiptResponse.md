# PushoverReceiptResponse Class


This record represents response for receipt status request.



## Definition
**Namespace:** <a href="N_Altairis_Pushover_Client">Altairis.Pushover.Client</a>  
**Assembly:** Altairis.Pushover.Client (in Altairis.Pushover.Client.dll) Version: 1.0.0

**C#**
``` C#
public class PushoverReceiptResponse : PushoverResponse, 
	IEquatable<PushoverReceiptResponse>
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  <a href="T_Altairis_Pushover_Client_PushoverResponse">PushoverResponse</a>  →  PushoverReceiptResponse</td></tr>
<tr><td><strong>Implements</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.iequatable-1" target="_blank" rel="noopener noreferrer">IEquatable</a>(PushoverReceiptResponse)</td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="M_Altairis_Pushover_Client_PushoverReceiptResponse__ctor">PushoverReceiptResponse</a></td>
<td>Initializes a new instance of the PushoverReceiptResponse class</td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverReceiptResponse_Acknowledged">Acknowledged</a></td>
<td>Gets a value indicating whether the message is acknowledged.</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverReceiptResponse_AcknowledgedAt">AcknowledgedAt</a></td>
<td>Gets the time when the message was acknowledged.</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverReceiptResponse_AcknowledgedBy">AcknowledgedBy</a></td>
<td>Gets the id of user who first acknowledged the message.</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverReceiptResponse_AcknowledgedByDevice">AcknowledgedByDevice</a></td>
<td>Gets the name of device who first acknowledged this message.</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverReceiptResponse_CalledBack">CalledBack</a></td>
<td>Gets a value indicating whether the callback URL was requested.</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverReceiptResponse_CalledBackAt">CalledBackAt</a></td>
<td>Gets the time when callback URL was requested.</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverResponse_Errors">Errors</a></td>
<td>Gets the collection of errors.<br />(Inherited from <a href="T_Altairis_Pushover_Client_PushoverResponse">PushoverResponse</a>)</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverReceiptResponse_Expired">Expired</a></td>
<td>Gets a value indicating whether the message is expired.</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverReceiptResponse_ExpiresAt">ExpiresAt</a></td>
<td>Gets the time when the message expires.</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverReceiptResponse_LastDeliveredAt">LastDeliveredAt</a></td>
<td>Gets the time of last notification.</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverResponse_Request">Request</a></td>
<td>Gets the request id.<br />(Inherited from <a href="T_Altairis_Pushover_Client_PushoverResponse">PushoverResponse</a>)</td></tr>
<tr>
<td><a href="P_Altairis_Pushover_Client_PushoverResponse_Status">Status</a></td>
<td>Gets a value indicating whether this <a href="T_Altairis_Pushover_Client_PushoverResponse">PushoverResponse</a> is successful.<br />(Inherited from <a href="T_Altairis_Pushover_Client_PushoverResponse">PushoverResponse</a>)</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.finalize#system-object-finalize" target="_blank" rel="noopener noreferrer">Finalize</a></td>
<td>Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.gettype#system-object-gettype" target="_blank" rel="noopener noreferrer">GetType</a></td>
<td>Gets the <a href="https://learn.microsoft.com/dotnet/api/system.type" target="_blank" rel="noopener noreferrer">Type</a> of the current instance.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.object.memberwiseclone#system-object-memberwiseclone" target="_blank" rel="noopener noreferrer">MemberwiseClone</a></td>
<td>Creates a shallow copy of the current <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>.<br />(Inherited from <a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>)</td></tr>
</table>

## See Also


#### Reference
<a href="N_Altairis_Pushover_Client">Altairis.Pushover.Client Namespace</a>  
<a href="T_Altairis_Pushover_Client_PushoverResponse">PushoverResponse</a>  
