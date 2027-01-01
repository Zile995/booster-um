# Config

booster-um config file is located at `/etc/booster-um.yaml`. It is empty by default, but here is an example configuration:

 ```YAML
 sign_uki: true
 sbsign: false
 colors: true
 efistub: false
 microcode: true
 verbose: false
 low_memory: false
 enable_splash: true
 remove_leftovers: true
 generate_fallback: false
 append_machine_id: false
 os_id: "arch"

 cmdline: >
   root=LABEL=arch_root
   rw
   quiet
   loglevel=3
   udev.log_level=3
   sysrq_always_enabled=1

 fallback_cmdline: >
   root=LABEL=arch_root
   rw
   sysrq_always_enabled=1

 kernel_config:
   cmdline_per_kernel: false
   share_default_cmdline: false
   default_initramfs: [default, fallback]
   excluded_kernels: ['linux-cachyos-eac', '*-hardened']
   default_splash: /usr/share/systemd/bootctl/splash-arch.bmp
   linux:
     # splash:
     # cmdline:
     # fallback_cmdline:
     sign_uki: true
     initramfs: [default]
     booster_config: |
       compression: zstd
       extra_files: busybox,fsck,fsck.ext4
   linux-lts:
     splash: false
     # cmdline:
     # fallback_cmdline:
     initramfs: [fallback]
   # linux-zen:
 
 efistub_config:
   default_entry: linux
   os_name: "Arch Linux"
   append_entries: true
 ```

## First level configuration

```YAML
sign_uki: true
sbsign: false
colors: true
efistub: false
microcode: true
verbose: false
low_memory: false
enable_splash: true
remove_leftovers: true
generate_fallback: false
append_machine_id: false
os_id: "arch"

cmdline: >
  root=LABEL=arch_root
  rw
  quiet

fallback_cmdline: "root=LABEL=arch_root rw"
```

* `sign_uki` manages the global default for UKI signing across all kernels. If enabled, `sbctl` (or `sbsign`), will sign generated UKI files. If not specified, it defaults to `true`.

* `sbsign` delegates UKI signing directly to `ukify`, using the signing tool and keys configured in `/etc/systemd/ukify.conf`. When enabled, `booster-um` allows `ukify` to sign the binary during the build process and skips external signing via `sbctl`. If not specified, its value defaults to `false`.

* `colors` colors the output of the booster-um. If not specified, it defaults to `true`.

* `efistub` manages EFI entries. If enabled, booster-um will create a new EFI entry. If not specified, it defaults to `false`.

* `microcode` manages the inclusion of the microcode images (intel-ucode and amd-ucode). If not specified, it defaults to `true`.

* `verbose` enables verbose output for `booster` during initramfs generation. When enabled, `low_memory` mode is automatically activated to build initramfs sequentially and prevent log output from overlapping. If not specified, it defaults to `false`.

* `low_memory` is an option that prevents high memory usage, especially when fallback images are generated. Instead of generating initramfs in parallel, booster-um will generate initramfs one by one. This is certainly slower, but takes up less memory. If not specified, it defaults to `false`.

* `enable_splash` is an option that enables splash screen. If you want to disable splash for **all specified or unspecified** kernels under `kernel_config` node, set it to `false`. By default this option is enabled and `/usr/share/systemd/bootctl/splash-arch.bmp` splash will be used (you can change it with `default_splash` option under `kernel_config` node).

* `remove_leftovers` manages the removal of leftovers when generating the UKI files. Besides the vmlinuz and booster files: EFI entries, fallback images and kernel cmdlines are also treated as leftovers. They will be checked if `efistub`, `cmdline_per_kernel` or `generate_fallback` options are changed. If enabled, leftovers will always be removed after generating UKI files. Leftovers will always be removed if you manually delete the UKI for the specified kernel, or all installed kernels (`booster-um -r <package>` or `booster-um -R`/`booster-um -C`). If not specified, it defaults to `true`.
    > **Note**: Kernels listed in `excluded_kernels` are skipped during UKI generation and keep their `/boot` initramfs images unless cleanup conditions trigger or a forced removal occurs (`booster-um -r <package>`, `booster-um -R`, `booster-um -C`).

* `generate_fallback` controls whether fallback UKI files (`*-fallback.efi`) are generated during builds and retained during cleanup. If not specified, it defaults to `false`.

    > **Note**: When `universal: true` is set in `/etc/booster.yaml` or under the per-kernel `booster_config`, it takes precedence as a forced override and keeps fallback UKI generation and retention enabled even if `generate_fallback` is set to `false`. So, booster-um will not create default, but only fallback images. Otherwise, `booster-um` follows `generate_fallback` and per-kernel configuration (`default_initramfs` or `initramfs` arrays), so `universal: false` (or omitting the flag) in `/etc/booster.yaml` does not disable fallback generation on its own.

* `append_machine_id` appends the system machine ID (`/etc/machine-id`) to the generated UKI filename (e.g., `/EFI/Linux/<os_id>-<kernel_package>-<machine_id>[-fallback]`). This can be particularly useful when dual-booting two installations of the same distribution on a shared ESP to prevent file collisions. If not specified, it defaults to `false`.
    > **Note**: If you enabled this options, booster-um will not delete UKI files **with old names**, even if `remove_leftovers` is enabled. You will have to remove the EFI entry and UKI files from the ESP and the sbctl database manually.

    > **Note**: When `efistub` is enabled, booster-um automatically truncates the machine ID to its first 8 characters (e.g., `arch-linux-3b8c579a.efi`) to ensure compatibility with UEFI firmware path length limits. If you encounter issues creating EFI boot entries, keep this option set to `false`.

* `os_id` sets a custom OS identifier prefix for UKI filenames (`/EFI/Linux/<os_id>-<kernel_package>.efi`). If not set, the value of `ID` from `/etc/os-release` (e.g. `arch`) is used as the default. This option defines the prefix appended before the kernel package name in generated Unified Kernel Image (UKI) filenames: (e.g., /EFI/Linux/**arch**-linux.efi ). This is also useful when dual-booting two installations of the same distribution on a shared ESP.
    > **Note**: If you enabled this options, booster-um will not delete UKI files **with old names**, even if `remove_leftovers` is enabled. You will have to remove the EFI entry and UKI files from the ESP and the sbctl database manually.

    > **Note**: Keep `os_id` **short and simple**. Long identifiers result in extended EFI paths, which can cause buggy UEFI firmware to freeze or lock up when attempting to load the EFI entry.

* `cmdline` is the default kernel cmdline and is used by **all** kernels. If `cmdline` is not defined here, booster-um will try to use the cmdline from `/etc/kernel/cmdline` file. If cmdline is not defined neither in the config nor in the `/etc/kernel/cmdline` file, the current cmdline from `/proc/cmdline` will be used. Kernel parameters can be written in multiple lines after the `>` sign. For example:
  ```YAML
  cmdline: >
    root=LABEL=arch_root
    rw
    quiet
  ```
Also, you can write kernel parameters in multiple lines inside the cmdline files located in `/etc/kernel`. All sequences of whitespaces (newlines, tabs, spaces) will be replaced with single space.

* `fallback_cmdline` is same as `cmdline` but for fallback kernel images. If cmdline is not defined here, booster-um will try to use the default `cmdline`. If the global `cmdline` is not defined here, booster-um will try to use the cmdline from files in this order:
  * `/etc/kernel/cmdline-fallback` 
  * `/etc/kernel/cmdline`   
    If cmdline is not defined neither in the config nor in the mentioned files, the current cmdline from `/proc/cmdline` will be used.

## Kernel config (`kernel_config` node)

```YAML
 kernel_config:
   cmdline_per_kernel: false
   share_default_cmdline: false
   default_initramfs: [default, fallback]
   excluded_kernels: ['linux-cachyos-eac', '*-hardened']
   default_splash: /path/to/splash.bmp
   linux: 
     cmdline: >
       root=LABEL=arch_root
       rw
       quiet
     fallback_cmdline: "root=LABEL=arch_root rw"
     sign_uki: true
     initramfs: [default]
     booster_config: |
       compression: zstd
       extra_files: busybox,fsck,fsck.ext4
   linux-lts:
     splash: false
     cmdline: "root=LABEL=arch_root rw quiet"
     fallback_cmdline: "root=LABEL=arch_root rw"
     initramfs: [fallback]
```

> **Note:** `pkgbase` = kernel package name (linux, linux-lts, linux-zen, etc.)

`kernel_config` node provides kernel configuration:

  * `cmdline_per_kernel` enables setting a custom cmdline for each kernel. When enabled, a separate cmdline must be defined for each kernel under its respective pkgbase node. If not specified, it defaults to `false`.

  * `share_default_cmdline` allows the default command line to be shared with the kernel-specific `cmdline` defined under the `kernel_config` node. When enabled, the global command line (from `cmdline`, `fallback_cmdline`, or `/etc/kernel/cmdline` / `/etc/kernel/cmdline-fallback`) is prepended to the kernel's individual command line. When determining the shared base command line, `booster-um` prioritizes image-specific settings: for **fallback images**, it first looks for `fallback_cmdline` before falling back to `cmdline`. Conversely, for **default images**, `cmdline` is always preferred. This option only takes effect if `cmdline_per_kernel` is enabled. If not specified, it defaults to `false`.

  * `default_initramfs` array provides initramfs type configuration for all other unspecified kernels. You can specify up to two types, `default` and `fallback`. If not defined, its values ​​will be `default` and `fallback`.
    > **Note**: If you specified `fallback` type, you must enable `generate_fallback`, otherwise it will generate `default` images only. If you enabled `universal` parameter inside the booster config file (`/etc/booster.yaml`), booster-um will only create `fallback` images.

  * `excluded_kernels` is a list of kernel `pkgbase` names or glob patterns (e.g. `linux-cachyos-eac`, `*-hardened`) to skip during UKI generation. During normal runs, `booster-um` skips building UKIs for matching kernels and avoids deleting their `/boot` initramfs images unless fallback is disabled or the relevant `initramfs` / `booster_config` settings change. Manual or hook-driven removal (`booster-um -r <package>`, `booster-um -R`, `booster-um -C`) still purges their UKIs, EFI entries, `sbctl` records, cmdlines, and `/boot` leftovers. If not specified, it defaults to empty (no kernels excluded).
 
  * `default_splash` a picture to display during boot. This is the default splash for all kernels. The argument is a path to a **BMP** file. The default `/usr/share/systemd/bootctl/splash-arch.bmp` picture will be used if this path is invalid, or not specified. To disable splash screen for all **unspecified pkgbases** under `kernel_config` node, simply set this option to `false` or leave it blank, for example:
    ```YAML
      # valid options
      kernel_config:
        default_splash:
        default_splash: ''
        default_splash: ""
        default_splash: false
    ```
    > **Note**: Disabling this global option does not completely remove the ability to use a splash image, as you can still define a custom picture for specific kernels using the `splash` option per kernel.

  * `pkgbase` (kernel package name, below as `$pkgbase`) node provides additional configuration for **specified** kernel package name:

    * `splash` a picture to display during boot for the **specified** kernel. To disable splash screen for **specified** kernel pkgbase, simply set this option to `false` or leave it blank. If `splash` is not defined, the `default_splash` option outside the `$pkgbase` node, will be used.

    * `cmdline` is the cmdline for the **specified** kernel. This cmdline will be applied if the `cmdline_per_kernel` option is enabled. If cmdline is not defined here, booster-um will try to use the default global `cmdline` in the config file, outside the `kernel_config` node. If global `cmdline` is not defined here, booster-um will try to use the cmdline from files in this order:
      * `/etc/kernel/$pkgbase-cmdline` 
      * `/etc/kernel/cmdline` 
      If cmdline doesn't exist neither in the config nor in the mentioned files, booster-um will try to use the current cmdline from `/proc/cmdline`

    * `fallback_cmdline` is same as `cmdline` but for fallback kernel images. If cmdline is not defined here, booster-um will try to use the default cmdline for `$pkgbase`. If `$pkgbase` cmdlines are not defined, booster-um will try to use the default global cmdlines from the config files, outside the `kernel_config` node (first `fallback_cmdline`, then `cmdline`). If these cmdlines are not defined in the booster-um config file, booster-um will try to use the cmdline from files in this order:
      * `/etc/kernel/$pkgbase-cmdline-fallback` 
      * `/etc/kernel/$pkgbase-cmdline` 
      * `/etc/kernel/cmdline-fallback` 
      * `/etc/kernel/cmdline` 
      
        If cmdline doesn't exist neither in the config file nor in the mentioned files, booster-um will try to use the current cmdline from `/proc/cmdline`.

    * `sign_uki` controls whether UKI signing is enabled for the **specified** kernel (`kernel_config.<pkgbase>.sign_uki`). When set to `false`, `booster-um` skips signing for that kernel in both `ukify` (`sbsign`) and `sbctl` steps, even if global `sign_uki` is enabled. If not specified, it inherits the global `sign_uki` behavior (defaults to `true`).

    * `initramfs` provides initramfs type configuration for **specified** kernel. Here you can specify up to two types, `default` and `fallback`. If not defined, the `default_initramfs` will be used.

    * `booster_config` provides additional booster configuration for **specified** kernel. Booster configuration can be written in multiple lines after the `|` sign. You can read [here](https://github.com/anatol/booster/blob/master/docs/manpage.md#config-file) about booster configuration. For example:
      ```YAML
      booster_config: |
       compression: lz4
       extra_files: busybox,fsck,fsck.ext4
      ```
      > **Note**: If you enable `universal` flag here, booster-um will only create a fallback UKI for the **specified** kernel even if `generate_fallback` is disabled, or `initramfs` (`default_initramfs`) has type specified. So, the booster config is always respected.

## EFISTUB config

```YAML
efistub_config:
 default_entry: linux
 os_name: "Arch Linux"
 append_entries: true
```

* `efistub_config` node provides additional efistub configuration:
  * `default_entry` makes sure that the EFI entry of the **specified** kernel is the first in the EFI boot order. If fallback UKI is generated for the specified kernel, its EFI entry will be added after the default entry. After changing its value, it is enough to regenerate all images (`booster-um -G`).
  * `os_name` sets a custom OS display name prefix for EFI boot entry labels (`<os_name> (<kernel_package>)`). If not set, the value of `NAME` from `/etc/os-release` (e.g., `Arch Linux`) is used as the default. This option defines the OS display name prefix that appears before the kernel package name in EFI boot entry labels (e.g., **Arch Linux** (linux), **My Arch** (linux)).
  * `append_entries` takes care of where new EFI entries will be added to the boot order. If enabled , **newly** created EFI entries will be added to the end of the boot order, otherwise they will be added to the beginning. If not specified, it defaults to `true`.