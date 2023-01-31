The libretro memory is being corrupted by a simple pointer assignment, causing bugs like #68 and #70.

Example:
```
retro_variable_pointers *gvp = (retro_variable_pointers*)data;
string key = Marshal.PtrToStringAnsi(new IntPtr(gvp->key));
WriteConsole("[LibRetroMameCore.environmentCB] RETRO_ENVIRONMENT_GET_VARIABLE key " + key);
switch (key) {
   case "mame2003-plus_frameskip":
      gvp->value = (char *)PtrVault.GetPtr(FrameSkip);
      WriteConsole("FrameSkip value to return:" + FrameSkip);
      return true;
```

A value assigned to 'gvp->value' corrupts the libretro memory. Whatever the method you employ (`char*`, `string`, pointers, etc.)

This was solved with a workaround in `v0.2.0-rc1`
Sadly, the workaround was to create a new function in libretro to pass parameters from AGE of Joy to Libretro, which broke the Libretro compatibility.

The code is published in the `Libretro/mame2003` folder.
