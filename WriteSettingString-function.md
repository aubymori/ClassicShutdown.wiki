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

## Remarks

There is a templated version of this function for C++:

```cpp
template <typename T>
inline HRESULT WriteSettingDWORD(DWORDSETTING setting, T value);
```

The size of `T` must match the size of `DWORD` (4) in order for this version to be used.