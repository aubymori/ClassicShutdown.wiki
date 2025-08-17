The `WriteSettingDWORD` function writes a user string setting to the registry.

```c
HRESULT WINAPI WriteSettingString(
	[in] STRINGSETTING setting,
	[in] LPCWSTR       szBuffer
);
```

## Arguments

## `setting`

**Type**: [`STRINGSETTING`](STRINGSETTING-enumeration)

The setting to write.

## `szBuffer`

**Type**: `LPCWSTR`

A buffer containing the string value to write.