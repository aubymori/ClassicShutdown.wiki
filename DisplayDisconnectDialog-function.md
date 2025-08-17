The `DisplayDisconnectDialog` function displays a disconnect dialog.

## Definition

```c
HRESULT WINAPI DisplayDisconnectDialog(
	[in, optional] HWND hwndParent
);
```

## Arguments

### `hwndParent`

**Type**: `HWND`

Parent window of the shutdown dialog. If this argument is `NULL`, a background window will be created if the user is not in a remote session.