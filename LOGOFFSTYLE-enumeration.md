The `LOGOFFSTYLE` enumeration describes a style for the [DisplayLogoffDialog](DisplayLogoffDialog-function) function.

## Definition

```c
typedef enum _LOGOFFSTYLE
{
	LOS_USER = 0,
	LOS_WIN98,
	LOS_WIN2K,
	LOS_WINXP,
	LOS_WINXP_GINA,
	LOS_COUNT
} LOGOFFSTYLE;
```

## Values

`LOS_USER` - Use the user option from the registry. If the value in registry is also `LOS_USER`, the user's shutdown style will be mapped to an according logoff style.

`LOS_WIN98` - Use a logoff dialog styled like Windows 98.

`LOS_WIN2K` - Use a logoff dialog styled like Windows 2000.

`LOS_WINXP` - Use a logoff dialog styled like Windows XP.

`LOS_WINXP_GINA` - Use a logoff dialog styled like Windows XP with Fast User Switching disabled.

`LOS_COUNT` - The count of values in the enumeration.