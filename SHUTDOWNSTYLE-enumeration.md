The `SHUTDOWNSTYLE` enumeration describes a shutdown style that is passed to the [DisplayShutdownDialog](DisplayShutdownDialog-function) function.

## Definition

```c
typedef enum _SHUTDOWNSTYLE
{
	SDS_USER = 0,
	SDS_WIN95,
	SDS_WIN98,
	SDS_WINME,
	SDS_WIN2K,
	SDS_WINXP,
	SDS_WINXP_GINA,
	SDS_WIN03_GINA,
	SDS_COUNT
} SHUTDOWNSTYLE;
```

## Values

`SDS_USER` - Use the user option from the registry.

`SDS_WIN95` - Use a shutdown dialog styled like Windows 95.

`SDS_WIN98` - Use a shutdown dialog styled like Windows 98.

`SDS_WINME` - Use a shutdown dialog styled like Windows Me.

`SDS_WIN2K` - Use a shutdown dialog styled like Windows 2000.

`SDS_WINXP` - Use a shutdown dialog styled like Windows XP.

`SDS_WINXP_GINA` - Use a shutdown dialog styled like Windows XP with the Welcome screen disabled.

`SDS_WIN03_GINA` - Use a shutdown dialog styled like Windows Server 2003 or XP x64 with the Welcome screen disabled.

`SDS_COUNT` - The count of values in the enumeration.