The `SHUTDOWNOPTIONS` structure describes options for the Windows 2000 and XP (classic) styled shutdown dialogs in the [DisplayShutdownDialog](DisplayShutdownDialog-function) function.

## Definition

```c
typedef struct _SHUTDOWNOPTIONS
{
	HBITMAP  hbmBrand;
	HBITMAP  hbmBar;
	BOOL     fSolidBanner;
	COLORREF crBanner;
} SHUTDOWNOPTIONS, *PSHUTDOWNOPTIONS;
```

## Members

### `hbmBrand`

**Type**: `HBITMAP`

The branding bitmap to use for the dialog.

### `hbmBar`

**Type**: `HBITMAP`

The bar bitmap to use for the dialog, which will display below the branding bitmap.

### `fSolidBanner`

**Type**: `BOOL`

Whether or not to use a background color for the banner.

### `crBanner`

**Type**: `COLORREF`

The background color for the banner. Ignored if `fSolidBanner` is `FALSE`.

## Remarks

If `hbmBrand` and `hbmBar` are supplied in [DisplayShutdownDialog](DisplayShutdownDialog-function), they are not deleted automatically. They must be deleted by the caller using DeleteObject.