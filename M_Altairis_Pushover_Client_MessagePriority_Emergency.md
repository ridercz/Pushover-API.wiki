# Emergency Method


Gets the emergency priority.



## Definition
**Namespace:** <a href="N_Altairis_Pushover_Client">Altairis.Pushover.Client</a>  
**Assembly:** Altairis.Pushover.Client (in Altairis.Pushover.Client.dll) Version: 1.0.0

**C#**
``` C#
public static MessagePriority Emergency(
	TimeSpan retry,
	TimeSpan expires,
	Uri? callback = null,
	params string[] tags
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.timespan" target="_blank" rel="noopener noreferrer">TimeSpan</a></dt><dd>The notification retry time.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.timespan" target="_blank" rel="noopener noreferrer">TimeSpan</a></dt><dd>The notification retry expires.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.uri" target="_blank" rel="noopener noreferrer">Uri</a>  (Optional)</dt><dd>The callback URL.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>[]</dt><dd>The tags, may be used to cancel the message.</dd></dl>

#### Return Value
<a href="T_Altairis_Pushover_Client_MessagePriority">MessagePriority</a>  
\[Missing &lt;returns&gt; documentation for "M:Altairis.Pushover.Client.MessagePriority.Emergency(System.TimeSpan,System.TimeSpan,System.Uri,System.String[])"\]

## See Also


#### Reference
<a href="T_Altairis_Pushover_Client_MessagePriority">MessagePriority Class</a>  
<a href="N_Altairis_Pushover_Client">Altairis.Pushover.Client Namespace</a>  
