The `SHUTDOWNTYPE` enumeration describes one or more power operations to be displayed for the [DisplayShutdownDialog](DisplayShutdownDialog-function) function.

## Definition

```c
typedef enum _SHUTDOWNTYPE
{
	SHTDN_NONE        = 0,
	SHTDN_LOGOFF      = (1 << 0),
	SHTDN_SHUTDOWN    = (1 << 1),
	SHTDN_RESTART     = (1 << 2),
	SHTDN_RESTART_DOS = (1 << 3),
	SHTDN_SLEEP       = (1 << 4),
	SHTDN_HIBERNATE   = (1 << 5),
	SHTDN_DISCONNECT  = (1 << 6),
	SHTDN_ALL         = SHTDN_LOGOFF | SHTDN_SHUTDOWN | SHTDN_RESTART |
						SHTDN_RESTART_DOS |SHTDN_SLEEP | SHTDN_HIBERNATE | 
						SHTDN_DISCONNECT
} SHUTDOWNTYPE;
```

## Values

`SHTDN_NONE` - No operation.

`SHTDN_LOGOFF` - Log off operation.

`SHTDN_SHUTDOWN` - Shut down operation.

`SHTDN_RESTART` - Restart operation.

`SHTDN_RESTART_DOS` - "Restart to MS-DOS mode" operation (opens Command Prompt). Does not display in Windows 2000 or above styles.

`SHTDN_SLEEP` - Stand by operation.

`SHTDN_HIBERNATE` - Hibernate operation.

`SHTDN_DISCONNECT` - Disconnect operation. Only displays in Windows 2000 or above styles in a remote session.

`SHTDN_ALL` - A combination of all the shutdown operations.