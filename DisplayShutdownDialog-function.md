The `DisplayShutdownDialog` function displays a shutdown dialog.

## Definition

```c
HRESULT WINAPI DisplayShutdownDialog(
	[in, optional] HWND             hwndParent,
	[in]           SHUTDOWNSTYLE    style,
	[in]           SHUTDOWNTYPE     type,
	[in, optional] PSHUTDOWNOPTIONS pOptions
);
```

## Arguments

### `hwndParent`

**Type**: `HWND`

Parent window of the shutdown dialog. If this argument is `NULL`, a background window will be created if the user is not in a remote session.

### `style`

**Type**: [`SHUTDOWNSTYLE`](SHUTDOWNSTYLE-enumeration)

Style of the shutdown dialog.

### `type`

**Type**: [`SHUTDOWNTYPE`](SHUTDOWNTYPE-enumeration)

Operations to display in the shutdown dialog. Ignored if `style` is `SDS_WINXP`. If this argument is `NULL`, the user's options will be read from registry instead.

### `pOptions`

**Type**: [`PSHUTDOWNOPTIONS`](SHUTDOWNOPTIONS-structure)

A pointer to a structure containing options for the dialog. Ignored if `style` is not `SDS_WIN2K`, `SDS_WINXP_GINA`, or `SDS_WIN03_GINA`. If this argument is `NULL`, the user's options will be read from registry instead.