The `DWORDSETTING` enumeration describes a DWORD setting that is read or written to by the [ReadSettingDWORD](ReadSettingDWORD-function) or the [WriteSettingDWORD](WriteSettingDWORD-function), respectively.

## Definition

```c
typedef enum _DWORDSETTING
{
	CSDS_MIN = 0,
	CSDS_SHUTDOWNSTYLE = 0,
	CSDS_LOGOFFSTYLE,
	CSDS_SOLIDBANNER,
	CSDS_BANNERCOLOR,
	CSDS_SHUTDOWNSETTING,
	CSDS_SHUTDOWNTYPE,
	CSDS_COUNT
} DWORDSETTING;
```

## Values

`CSDS_MIN` - Minimum value for this enumeration.

`CSDS_SHUTDOWNSTYLE` - User's shutdown dialog style.

`CSDS_LOGOFFSTYLE` - User's logoff dialog style.

`CSDS_SOLIDBANNER` - Whether or not the user wants to use a background color on the shutdown dialog banner.

`CSDS_BANNERCOLOR` - The users' background color for the shutdown dialog banner.

`CSDS_SHUTDOWNSETTING` - Reserved for internal use.

`CSDS_SHUTDOWNTYPE` - The operations the users wishes the shutdown dialog to display.

`CSDS_COUNT` - Count of values in this enumeration.