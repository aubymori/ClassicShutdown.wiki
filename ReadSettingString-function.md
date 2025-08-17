The `ReadSettingString` function reads a user string setting from the registry.

```c
HRESULT WINAPI ReadSettingString(
	[in]  STRINGSETTING setting,
	[out] LPWSTR        szBuffer,
	[in]  DWORD         cchBuffer
);
```

## Arguments

## `setting`

**Type**: [`STRINGSETTING`](STRINGSETTING-enumeration)

The setting to read.

## `szBuffer`

**Type**: `LPWSTR`

A buffer that will receive the string setting.

## `cchBuffer`

**Type**: `DWORD`

The maximum amount of characters to be received by `szBuffer`, including the null terminator.