# SendMessage Method


Sends the notification message.



## Definition
**Namespace:** <a href="N_Altairis_Pushover_Client">Altairis.Pushover.Client</a>  
**Assembly:** Altairis.Pushover.Client (in Altairis.Pushover.Client.dll) Version: 1.0.0

**C#**
``` C#
public Task<PushoverMessageResponse> SendMessage(
	PushoverMessage message,
	string? attachmentFileName = null,
	Stream? attachmentStream = null,
	CancellationToken cancellationToken = default
)
```



#### Parameters
<dl><dt>  <a href="T_Altairis_Pushover_Client_PushoverMessage">PushoverMessage</a></dt><dd>The message.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>Name of the attachment file.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.io.stream" target="_blank" rel="noopener noreferrer">Stream</a>  (Optional)</dt><dd>The attachment stream. If set to <code>null</code> and the <code>attachmentFileName</code> is specified, the file will be used.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken" target="_blank" rel="noopener noreferrer">CancellationToken</a>  (Optional)</dt><dd>The cancellation token.</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1" target="_blank" rel="noopener noreferrer">Task</a>(<a href="T_Altairis_Pushover_Client_PushoverMessageResponse">PushoverMessageResponse</a>)  
\[Missing &lt;returns&gt; documentation for "M:Altairis.Pushover.Client.PushoverClient.SendMessage(Altairis.Pushover.Client.PushoverMessage,System.String,System.IO.Stream,System.Threading.CancellationToken)"\]

## Exceptions
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.exception" target="_blank" rel="noopener noreferrer">Exception</a></td>
<td>Error deserializing API response.</td></tr>
</table>

## See Also


#### Reference
<a href="T_Altairis_Pushover_Client_PushoverClient">PushoverClient Class</a>  
<a href="N_Altairis_Pushover_Client">Altairis.Pushover.Client Namespace</a>  
