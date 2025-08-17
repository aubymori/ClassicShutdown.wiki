The `WriteSettingDWORD` function writes a user DWORD setting to the registry.

```c
HRESULT WINAPI WriteSettingDWORD(
	[in] DWORDSETTING setting,
	[in] DWORD        dwValue
);
```

## Arguments

## `setting`

**Type**: [`DWORDSETTING`](DWORDSETTING-enumeration)

The setting to write.

## `dwValue`

**Type**: `DWORD`

The value to write.

## Remarks

There is a templated version of this function for C++:

```cpp
template <typename T>
inline HRESULT WriteSettingDWORD(DWORDSETTING setting, T value);
```

The size of `T` must match the size of `DWORD` (4) in order for this version to be used.