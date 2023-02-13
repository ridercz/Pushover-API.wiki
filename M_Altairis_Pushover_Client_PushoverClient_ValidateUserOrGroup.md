# ValidateUserOrGroup Method


Validates if the user or group id belongs to existing user.



## Definition
**Namespace:** <a href="N_Altairis_Pushover_Client">Altairis.Pushover.Client</a>  
**Assembly:** Altairis.Pushover.Client (in Altairis.Pushover.Client.dll) Version: 1.0.0

**C#**
``` C#
public Task<PushoverValidateResponse> ValidateUserOrGroup(
	string userOrGroup,
	string? device = null,
	CancellationToken cancellationToken = default
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>The user or group id to validate.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd>The device name to validate.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.threading.cancellationtoken" target="_blank" rel="noopener noreferrer">CancellationToken</a>  (Optional)</dt><dd>The cancellation token.</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1" target="_blank" rel="noopener noreferrer">Task</a>(<a href="T_Altairis_Pushover_Client_PushoverValidateResponse">PushoverValidateResponse</a>)  
\[Missing &lt;returns&gt; documentation for "M:Altairis.Pushover.Client.PushoverClient.ValidateUserOrGroup(System.String,System.String,System.Threading.CancellationToken)"\]

## See Also


#### Reference
<a href="T_Altairis_Pushover_Client_PushoverClient">PushoverClient Class</a>  
<a href="N_Altairis_Pushover_Client">Altairis.Pushover.Client Namespace</a>  
