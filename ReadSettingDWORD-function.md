The `ReadSettingDWORD` function reads a user DWORD setting from the registry.

```c
HRESULT WINAPI ReadSettingDWORD(
	[in]  DWORDSETTING setting,
	[out] LPDWORD      lpdwValue
);
```

## Arguments

## `setting`

**Type**: [`DWORDSETTING`](DWORDSETTING-enumeration)

The setting to read.

## `lpdwValue`

**Type**: `LPDWORD`

A pointer to a `DWORD` that will receive the setting value.

## Remarks

There is a templated version of this function for C++:

```cpp
template <typename T>
inline HRESULT ReadSettingDWORD(DWORDSETTING setting, T *lpValue);
```

The size of `T` must match the size of `DWORD` (4) in order for this version to be used.