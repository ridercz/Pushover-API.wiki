# AddUserToGroup Method


Adds the user to a group.



## Definition
**Namespace:** <a href="N_Altairis_Pushover_Client">Altairis.Pushover.Client</a>  
**Assembly:** Altairis.Pushover.Client (in Altairis.Pushover.Client.dll) Version: 1.0.0

**C#**
``` C#
public Task<PushoverResponse> AddUserToGroup(
	string group,
	string user,
	string? device = null,
	string? memo = null,
	CancellationToken cancellationToken = default
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>The group id.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>The user id.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>The device name.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>The memo added to membership.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken" target="_blank" rel="noopener noreferrer">CancellationToken</a>  (Optional)</dt><dd>The cancellation token.</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1" target="_blank" rel="noopener noreferrer">Task</a>(<a href="T_Altairis_Pushover_Client_PushoverResponse">PushoverResponse</a>)  
\[Missing &lt;returns&gt; documentation for "M:Altairis.Pushover.Client.PushoverClient.AddUserToGroup(System.String,System.String,System.String,System.String,System.Threading.CancellationToken)"\]

## See Also


#### Reference
<a href="T_Altairis_Pushover_Client_PushoverClient">PushoverClient Class</a>  
<a href="N_Altairis_Pushover_Client">Altairis.Pushover.Client Namespace</a>  
