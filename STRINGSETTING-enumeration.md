The `STRINGSETTING` enumeration describes a string setting that is read or written to by the [ReadSettingString](ReadSettingString-function) or the [WriteSettingString](WriteSettingString-function), respectively.

## Definition

```c
typedef enum _STRINGSETTING
{
	CSSS_MIN = 0,
	CSSS_BRANDBITMAP = 0,
	CSSS_BARBITMAP,
	CSSS_COUNT
} STRINGSETTING;
```

## Values

`CSSS_MIN` - Minimum value for this enumeration.

`CSSS_BRANDBITMAP` - User's branding bitmap path.

`CSSS_BARBITMAP` - User's bar bitmap path.

`CSSS_COUNT` - Count of values in this enumeration.