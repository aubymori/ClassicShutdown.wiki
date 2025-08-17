The `DisplayLogoffDialog` function displays a logoff dialog.

## Definition

```c
HRESULT WINAPI DisplayLogoffDialog(
	[in, optional] HWND        hwndParent,
	[in]           LOGOFFSTYLE style
);
```

## Arguments

### `hwndParent`

**Type**: `HWND`

Parent window of the shutdown dialog. If this argument is `NULL`, a background window will be created if the user is not in a remote session.

### `style`

**Type**: [`LOGOFFSTYLE`](LOGOFFSTYLE-enumeration)

Style of the logoff dialog.